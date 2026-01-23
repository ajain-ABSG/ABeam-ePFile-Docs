````markdown
# SuccessFactors Integration Guide for ePFile System

## **1. SuccessFactors API Overview**

SuccessFactors provides multiple APIs for integration:

### **1.1 Available APIs**

| API | Purpose | Authentication |
|-----|---------|-----------------|
| **OAuth 2.0** | User authentication & authorization | Client ID/Secret |
| **OData v4** | Data read/write (CRUD operations) | OAuth 2.0 Token |
| **Webhooks** | Real-time event notifications | Signature verification |
| **REST API** | Custom endpoints | OAuth 2.0 Token |
| **SFTP** | Batch file transfers | User credentials |

---

## **2. Getting Started with SuccessFactors**

### **2.1 Register as SuccessFactors Partner**

1. Go to [SAP SuccessFactors Partner Portal](https://www.successfactors.com)
2. Create a company account
3. Request API access from your SAP account executive
4. Complete security assessment
5. Receive OAuth credentials

### **2.2 Get API Credentials**

**Credentials You'll Need:**
- **Company ID**: Unique identifier for your SF instance
- **Client ID**: OAuth application ID
- **Client Secret**: OAuth application secret
- **SF URL**: API endpoint (e.g., api.successfactors.com)
- **Data Center**: Region where your SF instance is hosted

### **2.3 Register ePFile App in SuccessFactors**

In SuccessFactors Admin Center:

1. Go to **Integrations → Connected Systems**
2. Create new OAuth application
   - Name: "ePFile System"
   - Callback URL: `https://yourdomain.com/api/auth/callback`
   - Scope: `USER`, `EMPLOYEE`, `JOB`, `ORGANIZATION`
3. Save and note down Client ID & Secret

---

## **3. OAuth 2.0 Implementation**

### **3.1 Authorization Flow**

```
┌─────────────┐
│   ePFile    │
│   Frontend  │
└──────┬──────┘
       │ 1. Redirect to SF login
       ▼
┌────────────────────┐
│  SuccessFactors    │
│  Login Portal      │
└──────┬─────────────┘
       │ 2. User authenticates
       │ 3. SF returns auth code
       ▼
┌──────────────────────────────────┐
│  ePFile Backend                   │
│  /api/auth/callback              │
│  (Exchanges code for access token)│
└──────┬───────────────────────────┘
       │ 4. Creates JWT for frontend
       ▼
┌─────────────┐
│   ePFile    │
│   Frontend  │
│  (Logged In)│
└─────────────┘
```

### **3.2 Authorization Code Flow (Recommended)**

```typescript
// backend/src/modules/integration/successfactors/sf-oauth.service.ts

import { Injectable } from '@nestjs/common';
import axios from 'axios';

@Injectable()
export class SFOAuthService {
  private readonly sfUrl = process.env.SUCCESSFACTORS_URL;
  private readonly clientId = process.env.SF_CLIENT_ID;
  private readonly clientSecret = process.env.SF_CLIENT_SECRET;
  private readonly redirectUri = process.env.SF_OAUTH_REDIRECT_URI;

  // Step 1: Generate authorization URL
  getAuthorizationUrl(state: string): string {
    const params = new URLSearchParams({
      response_type: 'code',
      client_id: this.clientId,
      redirect_uri: this.redirectUri,
      scope: 'USER EMPLOYEE JOB ORGANIZATION',
      state, // CSRF protection
    });

    return `${this.sfUrl}/oauth/authorize?${params.toString()}`;
  }

  // Step 2: Exchange authorization code for access token
  async exchangeCodeForToken(code: string): Promise<{
    access_token: string;
    refresh_token: string;
    expires_in: number;
    token_type: string;
  }> {
    try {
      const response = await axios.post(`${this.sfUrl}/oauth/token`, {
        grant_type: 'authorization_code',
        code,
        client_id: this.clientId,
        client_secret: this.clientSecret,
        redirect_uri: this.redirectUri,
      });

      return response.data;
    } catch (error) {
      throw new Error(
        `Failed to exchange code: ${error.response?.data?.error_description || error.message}`,
      );
    }
  }

  // Step 3: Refresh access token
  async refreshAccessToken(
    refreshToken: string,
  ): Promise<{ access_token: string; expires_in: number }> {
    try {
      const response = await axios.post(`${this.sfUrl}/oauth/token`, {
        grant_type: 'refresh_token',
        refresh_token: refreshToken,
        client_id: this.clientId,
        client_secret: this.clientSecret,
      });

      return response.data;
    } catch (error) {
      throw new Error('Failed to refresh token');
    }
  }
}
```

### **3.3 Auth Controller**

```typescript
// backend/src/modules/auth/auth.controller.ts

import {
  Controller,
  Get,
  Query,
  Session,
  Redirect,
  UseGuards,
} from '@nestjs/common';
import { crypto } from 'crypto';
import { SFOAuthService } from '../integration/successfactors/sf-oauth.service';
import { AuthService } from './auth.service';

@Controller('api/auth')
export class AuthController {
  constructor(
    private sfOAuthService: SFOAuthService,
    private authService: AuthService,
  ) {}

  // Step 1: Initiate OAuth flow
  @Get('login')
  login(@Session() session: any) {
    // Generate state token for CSRF protection
    const state = crypto.randomBytes(32).toString('hex');
    session.oauthState = state;

    const authUrl = this.sfOAuthService.getAuthorizationUrl(state);
    return { authUrl };
  }

  // Step 2: OAuth callback
  @Get('callback')
  async callback(
    @Query('code') code: string,
    @Query('state') state: string,
    @Session() session: any,
  ) {
    // Verify state for CSRF protection
    if (state !== session.oauthState) {
      throw new Error('Invalid state parameter');
    }

    try {
      // Exchange code for token
      const tokenData = await this.sfOAuthService.exchangeCodeForToken(code);

      // Fetch user info from SuccessFactors
      const userInfo = await this.getUserInfoFromSF(tokenData.access_token);

      // Create or update user in ePFile system
      const user = await this.authService.upsertUserFromSF(userInfo, {
        accessToken: tokenData.access_token,
        refreshToken: tokenData.refresh_token,
        expiresAt: new Date(Date.now() + tokenData.expires_in * 1000),
      });

      // Generate JWT for ePFile frontend
      const jwtToken = this.authService.generateJWT(user);

      // Redirect to frontend with token
      return {
        redirect: `${process.env.FRONTEND_URL}/auth/success?token=${jwtToken}`,
      };
    } catch (error) {
      console.error('OAuth callback error:', error);
      return {
        redirect: `${process.env.FRONTEND_URL}/auth/error?message=${error.message}`,
      };
    }
  }

  private async getUserInfoFromSF(accessToken: string) {
    const response = await axios.get(`${process.env.SUCCESSFACTORS_URL}/odata/v2/User`, {
      headers: { Authorization: `Bearer ${accessToken}` },
    });
    return response.data.d.results[0];
  }
}
```

---

## **4. OData API for Data Synchronization**

### **4.1 SuccessFactors OData Entities**

**Key Entities for ePFile:**

```typescript
// Available OData endpoints

// Employees
GET /odata/v2/Employee?$select=personIdExternal,firstName,lastName,email,status

// Jobs/Positions
GET /odata/v2/EmpJob?$select=personIdExternal,jobTitle,department,manager

// Organization
GET /odata/v2/EmpCompRelationship?$select=personIdExternal,company

// User Accounts
GET /odata/v2/User?$select=userId,email,username,status

// Employee Documents (if available in your instance)
GET /odata/v2/Attachment?$filter=ownerId eq 'EMPLOYEE_ID'
```

### **4.2 OData Query Examples**

```typescript
// src/modules/integration/successfactors/sf-odata.service.ts

import { Injectable } from '@nestjs/common';
import axios, { AxiosInstance } from 'axios';

@Injectable()
export class SFODataService {
  private client: AxiosInstance;

  constructor() {
    this.client = axios.create({
      baseURL: process.env.SUCCESSFACTORS_URL,
    });
  }

  /**
   * Fetch all employees
   */
  async getEmployees(
    accessToken: string,
    skip: number = 0,
    top: number = 100,
  ): Promise<any[]> {
    try {
      const response = await this.client.get('/odata/v2/Employee', {
        headers: { Authorization: `Bearer ${accessToken}` },
        params: {
          $select: [
            'personIdExternal',
            'firstName',
            'lastName',
            'email',
            'jobTitle',
            'department',
            'managerId',
            'hireDate',
            'terminationDate',
            'status',
          ].join(','),
          $skip: skip,
          $top: top,
          $inlinecount: 'allpages',
        },
      });

      return response.data.d.results;
    } catch (error) {
      console.error('Failed to fetch employees:', error);
      throw error;
    }
  }

  /**
   * Fetch single employee
   */
  async getEmployeeById(
    accessToken: string,
    personIdExternal: string,
  ): Promise<any> {
    try {
      const response = await this.client.get(
        `/odata/v2/Employee(${personIdExternal}',${personIdExternal}')`,
        {
          headers: { Authorization: `Bearer ${accessToken}` },
          params: {
            $select: [
              'personIdExternal',
              'firstName',
              'lastName',
              'email',
              'jobTitle',
              'department',
              'phone',
              'address',
            ].join(','),
          },
        },
      );

      return response.data.d;
    } catch (error) {
      throw new Error(`Failed to fetch employee: ${error.message}`);
    }
  }

  /**
   * Get employee's manager hierarchy
   */
  async getEmployeeHierarchy(
    accessToken: string,
    personIdExternal: string,
  ): Promise<any> {
    try {
      const response = await this.client.get(
        `/odata/v2/Employee(${personIdExternal}',${personIdExternal}')/manager`,
        {
          headers: { Authorization: `Bearer ${accessToken}` },
        },
      );

      return response.data.d;
    } catch (error) {
      throw new Error(`Failed to fetch manager: ${error.message}`);
    }
  }

  /**
   * Get employee's reports (direct reports)
   */
  async getEmployeeReports(
    accessToken: string,
    personIdExternal: string,
  ): Promise<any[]> {
    try {
      const response = await this.client.get(
        `/odata/v2/Employee('${personIdExternal}','${personIdExternal}')/directReports`,
        {
          headers: { Authorization: `Bearer ${accessToken}` },
          params: {
            $select: [
              'personIdExternal',
              'firstName',
              'lastName',
              'email',
            ].join(','),
          },
        },
      );

      return response.data.d.results;
    } catch (error) {
      throw error;
    }
  }

  /**
   * Get job information
   */
  async getJobInfo(accessToken: string, personIdExternal: string): Promise<any> {
    try {
      const response = await this.client.get('/odata/v2/EmpJob', {
        headers: { Authorization: `Bearer ${accessToken}` },
        params: {
          $filter: `personIdExternal eq '${personIdExternal}'`,
          $select: [
            'personIdExternal',
            'jobTitle',
            'department',
            'company',
            'startDate',
            'endDate',
            'manager',
          ].join(','),
        },
      });

      return response.data.d.results;
    } catch (error) {
      throw error;
    }
  }

  /**
   * Get organization information
   */
  async getOrganization(
    accessToken: string,
    personIdExternal: string,
  ): Promise<any> {
    try {
      const response = await this.client.get('/odata/v2/EmpCompRelationship', {
        headers: { Authorization: `Bearer ${accessToken}` },
        params: {
          $filter: `personIdExternal eq '${personIdExternal}'`,
          $select: [
            'personIdExternal',
            'company',
            'department',
            'location',
          ].join(','),
        },
      });

      return response.data.d.results;
    } catch (error) {
      throw error;
    }
  }
}
```

### **4.3 Batch Data Sync Job**

```typescript
// src/modules/jobs/sf-sync.job.ts

import { Injectable } from '@nestjs/common';
import { Cron } from '@nestjs/schedule';
import { SFODataService } from '../integration/successfactors/sf-odata.service';
import { EmployeeRepository } from '../employees/repositories/employee.repository';
import { CompanyRepository } from '../companies/repositories/company.repository';
import { SFSyncLogRepository } from '../integration/repositories/sf-sync-log.repository';

@Injectable()
export class SFSyncJob {
  constructor(
    private sfODataService: SFODataService,
    private employeeRepository: EmployeeRepository,
    private companyRepository: CompanyRepository,
    private syncLogRepository: SFSyncLogRepository,
  ) {}

  /**
   * Run daily sync at 2 AM
   */
  @Cron('0 2 * * *')
  async syncEmployeeDataDaily() {
    console.log('Starting daily SF employee sync...');

    const companies = await this.companyRepository.findActive();

    for (const company of companies) {
      await this.syncCompanyEmployees(company.id);
    }
  }

  private async syncCompanyEmployees(companyId: string) {
    const syncLog = await this.syncLogRepository.create({
      company_id: companyId,
      sync_type: 'EMPLOYEE',
      status: 'IN_PROGRESS',
      total_records: 0,
      processed_records: 0,
      started_at: new Date(),
    });

    try {
      // Get SF access token for company (from company settings or vault)
      const sfToken = await this.getSFTokenForCompany(companyId);

      let skip = 0;
      const pageSize = 1000;
      let totalProcessed = 0;

      // Paginate through all employees
      while (true) {
        const employees = await this.sfODataService.getEmployees(
          sfToken,
          skip,
          pageSize,
        );

        if (employees.length === 0) break;

        // Upsert employees
        for (const employee of employees) {
          await this.employeeRepository.upsert({
            company_id: companyId,
            sf_id: employee.personIdExternal,
            first_name: employee.firstName,
            last_name: employee.lastName,
            email: employee.email,
            job_title: employee.jobTitle,
            department: employee.department,
            manager_id: employee.managerId,
            hire_date: new Date(employee.hireDate),
            status: this.mapSFStatus(employee.status),
            last_synced: new Date(),
          });

          totalProcessed++;
        }

        skip += pageSize;
      }

      // Update sync log as success
      await this.syncLogRepository.update(syncLog.id, {
        status: 'SUCCESS',
        processed_records: totalProcessed,
        total_records: totalProcessed,
        completed_at: new Date(),
      });

      console.log(
        `Synced ${totalProcessed} employees for company ${companyId}`,
      );
    } catch (error) {
      // Update sync log as failed
      await this.syncLogRepository.update(syncLog.id, {
        status: 'FAILED',
        error_message: error.message,
        completed_at: new Date(),
      });

      console.error(
        `Failed to sync employees for company ${companyId}:`,
        error,
      );
    }
  }

  private mapSFStatus(sfStatus: string): 'ACTIVE' | 'ON_LEAVE' | 'TERMINATED' {
    const statusMap = {
      A: 'ACTIVE',
      L: 'ON_LEAVE',
      T: 'TERMINATED',
    };
    return statusMap[sfStatus] || 'ACTIVE';
  }

  private async getSFTokenForCompany(companyId: string): Promise<string> {
    // Retrieve SF token from vault or company settings
    // This should be securely stored
    return process.env.SF_ACCESS_TOKEN;
  }
}
```

---

## **5. Webhooks for Real-time Updates**

### **5.1 Setup Webhooks in SuccessFactors**

In SuccessFactors Admin:

1. Go to **Integrations → Webhooks**
2. Create new webhook subscription
   - **Topic**: `employee.updated`, `employee.created`, `employee.terminated`
   - **URL**: `https://yourdomain.com/webhooks/successfactors`
   - **Authentication**: Use signature verification

### **5.2 Webhook Receiver**

```typescript
// src/modules/webhooks/successfactors.webhook.ts

import { Controller, Post, Body, Headers } from '@nestjs/common';
import { createHmac } from 'crypto';
import { SFSyncService } from '../integration/successfactors/sf-sync.service';

@Controller('webhooks')
export class WebhooksController {
  constructor(private sfSyncService: SFSyncService) {}

  @Post('successfactors')
  async handleSFWebhook(
    @Body() payload: any,
    @Headers('x-sf-signature') signature: string,
    @Headers('x-sf-timestamp') timestamp: string,
  ) {
    // Verify webhook signature
    if (!this.verifySignature(payload, signature, timestamp)) {
      return { error: 'Invalid signature', status: 401 };
    }

    try {
      const { eventType, data } = payload;

      switch (eventType) {
        case 'employee.created':
          await this.sfSyncService.syncNewEmployee(data);
          break;

        case 'employee.updated':
          await this.sfSyncService.syncEmployeeUpdate(data);
          break;

        case 'employee.terminated':
          await this.sfSyncService.markEmployeeTerminated(data);
          break;

        default:
          console.log(`Unknown event type: ${eventType}`);
      }

      return { success: true, message: 'Webhook processed' };
    } catch (error) {
      console.error('Webhook processing error:', error);
      return { error: error.message, status: 500 };
    }
  }

  private verifySignature(
    payload: any,
    signature: string,
    timestamp: string,
  ): boolean {
    const secret = process.env.SF_WEBHOOK_SECRET;
    const message = `${timestamp}.${JSON.stringify(payload)}`;
    const expectedSignature = createHmac('sha256', secret)
      .update(message)
      .digest('hex');

    return expectedSignature === signature;
  }
}
```

---

## **6. Data Mapping: SuccessFactors ↔ ePFile**

### **6.1 Employee Data Mapping**

| SuccessFactors | ePFile System | Type | Notes |
|----------------|-------------|------|-------|
| personIdExternal | sf_id | String | Unique identifier |
| firstName, lastName | first_name, last_name | String | User name |
| email | email | Email | Primary contact |
| jobTitle | job_title | String | Current position |
| department | department | String | Organizational unit |
| managerId | manager_id | UUID | FK to manager |
| hireDate | hire_date | Date | Employment start |
| terminationDate | termination_date | Date | Employment end |
| status | status (A/L/T) | Enum | ACTIVE/ON_LEAVE/TERMINATED |

### **6.2 Transformation Logic**

```typescript
// src/modules/integration/successfactors/sf-transformer.ts

export class SFTransformer {
  static transformEmployee(sfEmployee: any): EmployeeDTO {
    return {
      sf_id: sfEmployee.personIdExternal,
      first_name: sfEmployee.firstName,
      last_name: sfEmployee.lastName,
      email: sfEmployee.email,
      job_title: sfEmployee.jobTitle,
      department: sfEmployee.department,
      manager_id: this.transformManagerId(sfEmployee.managerId),
      hire_date: new Date(sfEmployee.hireDate),
      termination_date: sfEmployee.terminationDate
        ? new Date(sfEmployee.terminationDate)
        : null,
      status: this.transformStatus(sfEmployee.status),
    };
  }

  private static transformManagerId(managerId: string): string | null {
    // Map SF manager ID to ePFile user UUID
    return managerId ? managerId : null;
  }

  private static transformStatus(sfStatus: string): string {
    const map = {
      A: 'ACTIVE',
      L: 'ON_LEAVE',
      T: 'TERMINATED',
    };
    return map[sfStatus] || 'ACTIVE';
  }

  static transformUser(sfUser: any): UserDTO {
    return {
      sf_user_id: sfUser.userId,
      email: sfUser.email,
      first_name: sfUser.firstName || '',
      last_name: sfUser.lastName || '',
      role: this.transformRole(sfUser.userRole),
    };
  }

  private static transformRole(sfRole: string): string {
    const map = {
      'Employee': 'EMPLOYEE',
      'Manager': 'MANAGER',
      'Admin': 'ADMIN',
      'HR': 'HR',
    };
    return map[sfRole] || 'EMPLOYEE';
  }
}
```

---

## **7. Permission Inheritance from SuccessFactors**

### **7.1 Role-Based Access Control**

```typescript
// When user logs in via SF, inherit permissions based on SF role

interface SFUserContext {
  userId: string;
  email: string;
  role: string;
  department: string;
  managerId?: string;
}

// Map SF roles to ePFile permissions
const rolePermissions = {
  EMPLOYEE: {
    // Can view own file
    canViewOwnFiles: true,
    canDownloadOwnFiles: true,
    canUploadToOwnFile: false,
  },
  MANAGER: {
    // Can view team's files
    canViewTeamFiles: true,
    canDownloadTeamFiles: true,
    canApproveUploads: true,
  },
  HR: {
    // Can view all files (within company)
    canViewAllFiles: true,
    canDownloadAllFiles: true,
    canExportReports: true,
    canManageSettings: true,
  },
  ADMIN: {
    // Full access
    canViewAllFiles: true,
    canDeleteFiles: true,
    canManageUsers: true,
    canManageCompany: true,
  },
};

// Middleware to enforce permissions
@Injectable()
export class SFPermissionGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    const user = request.user;

    // Check required permission
    const requiredPermission = this.reflector.get<string>(
      'requiredPermission',
      context.getHandler(),
    );

    const userPermissions = rolePermissions[user.role];
    return userPermissions[requiredPermission] === true;
  }
}
```

---

## **8. Error Handling & Retry Strategy**

### **8.1 Sync Error Handling**

```typescript
@Injectable()
export class SFSyncErrorHandler {
  async handleSyncError(
    error: any,
    context: { companyId: string; entityType: string },
  ) {
    if (error.response?.status === 401) {
      // Token expired - refresh token
      await this.refreshToken(context.companyId);
      return 'RETRY';
    }

    if (error.response?.status === 429) {
      // Rate limited - wait and retry
      await this.delay(60000); // 1 minute
      return 'RETRY';
    }

    if (error.response?.status === 403) {
      // Permission denied
      console.error('SF permission denied:', error);
      return 'FATAL';
    }

    // Network error - retry with exponential backoff
    return 'RETRY_WITH_BACKOFF';
  }

  private async delay(ms: number) {
    return new Promise((resolve) => setTimeout(resolve, ms));
  }
}
```

---

## **9. Testing SuccessFactors Integration**

### **9.1 Mock SuccessFactors Responses**

```typescript
// test/integration/successfactors.mock.ts

export const mockSFEmployee = {
  personIdExternal: '12345',
  firstName: 'John',
  lastName: 'Doe',
  email: 'john.doe@company.com',
  jobTitle: 'Software Engineer',
  department: 'Engineering',
  managerId: '67890',
  hireDate: '2020-01-15',
  status: 'A',
};

export const mockSFToken = {
  access_token: 'mock_token_12345',
  expires_in: 3600,
  token_type: 'Bearer',
};
```

### **9.2 Integration Tests**

```typescript
describe('SuccessFactors Integration', () => {
  let service: SFODataService;

  beforeEach(() => {
    service = new SFODataService();
  });

  it('should fetch employees', async () => {
    jest.spyOn(axios, 'get').mockResolvedValue({
      data: { d: { results: [mockSFEmployee] } },
    });

    const employees = await service.getEmployees('token');
    expect(employees).toHaveLength(1);
    expect(employees[0].email).toBe('john.doe@company.com');
  });

  it('should handle auth errors', async () => {
    jest.spyOn(axios, 'get').mockRejectedValue({
      response: { status: 401, data: { error: 'Invalid token' } },
    });

    await expect(service.getEmployees('invalid_token')).rejects.toThrow();
  });
});
```

---

## **10. Troubleshooting Common Issues**

| Issue | Cause | Solution |
|-------|-------|----------|
| 401 Unauthorized | Token expired | Implement token refresh logic |
| 429 Too Many Requests | Rate limit exceeded | Implement exponential backoff |
| 404 Not Found | Invalid OData path | Check SF entity names, may vary by instance |
| Field not available | SF field doesn't exist in instance | Contact SAP to enable field exposure |
| Webhook not triggering | Webhook not configured | Verify webhook URL and signature |
| Slow data sync | Large dataset | Implement pagination and batch processing |

---

## **11. Security Checklist**

- [ ] Store SF credentials in vault (AWS Secrets Manager, HashiCorp Vault)
- [ ] Use HTTPS for all SF API calls
- [ ] Implement token refresh before expiry
- [ ] Verify webhook signatures
- [ ] Encrypt sensitive data (tokens, personal info)
- [ ] Log all SF API access for audit
- [ ] Implement rate limiting on webhook endpoint
- [ ] Use VPN/IP whitelisting for SF connections
- [ ] Regular security audit of SF integration
- [ ] Implement data masking in logs


````
