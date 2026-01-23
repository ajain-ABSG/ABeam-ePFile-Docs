````markdown
# ePFile System - Technical Implementation Guide

## **Database Architecture: PostgreSQL + Redis**

The ePFile system uses a robust, production-ready database stack:

```
PRIMARY LAYER               CACHING LAYER            SEARCH LAYER
┌────────────────────┐    ┌──────────────────┐    ┌──────────────────┐
│   PostgreSQL 15+   │    │    Redis 7+      │    │  PostgreSQL FTS  │
├────────────────────┤    ├──────────────────┤    ├──────────────────┤
│ Users (SF sync)    │    │ Sessions (fast)  │    │ Full-text search │
│ Files & metadata   │    │ Rate limits      │    │ Document index   │
│ Audit logs         │    │ Notifications    │    │ (MVP)            │
│ Permissions        │    │ Cache queries    │    │                  │
├────────────────────┤    ├──────────────────┤    ├──────────────────┤
│ ACID guarantee     │    │ <1ms response    │    │ PostgreSQL FTS   │
│ Relational model   │    │ Pub/Sub support  │    │ or Elasticsearch │
│ 100M+ scale ✅     │    │ High availability│    │ for scale (yr 2) │
└────────────────────┘    └──────────────────┘    └──────────────────┘
     $0-$300/mo              $0-$150/mo              $0-$500/mo
  Development-ready       Ultra-fast caching     Enterprise search
```

**Why this stack?** See [DATABASE_STACK_COMPARISON.md](./DATABASE_STACK_COMPARISON.md) for detailed analysis comparing PostgreSQL with MySQL, MongoDB, DynamoDB, SAP HANA, and other alternatives. ⭐

---

## **Project Setup Structure**

```
ePFile/
├── frontend/                 # Next.js web application
│   ├── app/
│   │   ├── (auth)/          # Login, SSO
│   │   ├── (dashboard)/     # Main dashboard
│   │   ├── files/           # File management
│   │   ├── employees/       # Employee directory
│   │   └── admin/           # Admin panel
│   ├── components/
│   │   ├── FileUpload/
│   │   ├── FileViewer/
│   │   ├── SearchBar/
│   │   └── PermissionManager/
│   ├── services/
│   │   ├── api.ts           # API client
│   │   ├── auth.ts          # Auth service
│   │   └── successfactors.ts
│   └── package.json
│
├── backend/                  # NestJS API server
│   ├── src/
│   │   ├── modules/
│   │   │   ├── auth/        # Authentication
│   │   │   ├── files/       # File operations
│   │   │   ├── employees/   # Employee management
│   │   │   ├── permissions/ # RBAC
│   │   │   ├── search/      # Full-text search
│   │   │   ├── audit/       # Audit logging
│   │   │   └── integration/
│   │   │       └── successfactors/  # SF integration
│   │   ├── common/
│   │   │   ├── decorators/
│   │   │   ├── filters/
│   │   │   ├── guards/
│   │   │   └── pipes/
│   │   ├── database/
│   │   │   ├── migrations/
│   │   │   └── seeders/
│   │   ├── jobs/            # Background jobs
│   │   └── main.ts
│   ├── test/
│   ├── Dockerfile
│   └── package.json
│
├── shared/                   # Shared types & interfaces
│   ├── types/
│   │   ├── user.ts
│   │   ├── file.ts
│   │   ├── employee.ts
│   │   └── successfactors.ts
│   └── constants/
│
├── infrastructure/           # Terraform / Cloud configs
│   ├── aws/
│   │   ├── vpc.tf
│   │   ├── eks.tf
│   │   ├── rds.tf
│   │   └── s3.tf
│   ├── docker-compose.yml
│   └── k8s/                 # Kubernetes manifests
│       ├── deployment.yaml
│       ├── service.yaml
│       └── configmap.yaml
│
└── docs/
    ├── ARCHITECTURE.md
    ├── API_DOCUMENTATION.md
    ├── SUCCESSFACTORS_INTEGRATION.md
    └── DEPLOYMENT.md
```

---

## **Database Schema (PostgreSQL)**

### **Core Tables**

```sql
-- Users (synced from SuccessFactors)
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sf_user_id VARCHAR(100) UNIQUE NOT NULL,  -- SuccessFactors user ID
    email VARCHAR(255) UNIQUE NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    department VARCHAR(255),
    manager_id UUID REFERENCES users(id),
    company_id UUID NOT NULL,
    role ENUM('EMPLOYEE', 'MANAGER', 'ADMIN', 'HR'),
    is_active BOOLEAN DEFAULT true,
    last_login TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_sf_user_id (sf_user_id),
    INDEX idx_company_id (company_id)
);

-- Companies (Tenants)
CREATE TABLE companies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) UNIQUE NOT NULL,
    sf_company_id VARCHAR(100),  -- SuccessFactors company ID
    subscription_tier ENUM('STARTER', 'PROFESSIONAL', 'ENTERPRISE'),
    storage_limit_gb BIGINT,
    user_limit INT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Employees (Master data)
CREATE TABLE employees (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    sf_id VARCHAR(100) UNIQUE NOT NULL,  -- SuccessFactors ID
    company_id UUID NOT NULL REFERENCES companies(id),
    employee_id VARCHAR(50),
    job_title VARCHAR(255),
    department VARCHAR(255),
    manager_id UUID REFERENCES employees(id),
    hire_date DATE,
    termination_date DATE,
    status ENUM('ACTIVE', 'ON_LEAVE', 'TERMINATED') DEFAULT 'ACTIVE',
    last_synced TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_sf_id (sf_id),
    INDEX idx_company_id (company_id)
);

-- Files
CREATE TABLE files (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id UUID NOT NULL REFERENCES employees(id),
    company_id UUID NOT NULL REFERENCES companies(id),
    file_name VARCHAR(255) NOT NULL,
    file_key VARCHAR(500) NOT NULL,  -- S3 key
    file_size BIGINT,
    file_type VARCHAR(50),
    category ENUM('IDENTIFICATION', 'EMPLOYMENT', 'PERFORMANCE', 'COMPLIANCE', 'PERSONAL', 'OTHER'),
    document_type VARCHAR(100),  -- Passport, License, etc.
    expiry_date DATE,
    is_encrypted BOOLEAN DEFAULT true,
    version INT DEFAULT 1,
    created_by UUID NOT NULL REFERENCES users(id),
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP,  -- Soft delete
    INDEX idx_employee_id (employee_id),
    INDEX idx_company_id (company_id),
    INDEX idx_category (category),
    INDEX idx_uploaded_at (uploaded_at)
);

-- File Versions
CREATE TABLE file_versions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    file_id UUID NOT NULL REFERENCES files(id),
    version INT NOT NULL,
    file_key VARCHAR(500),
    file_size BIGINT,
    created_by UUID NOT NULL REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(file_id, version)
);

-- Permissions
CREATE TABLE permissions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    file_id UUID NOT NULL REFERENCES files(id),
    user_id UUID NOT NULL REFERENCES users(id),
    permission_type ENUM('VIEW', 'DOWNLOAD', 'EDIT', 'DELETE', 'SHARE'),
    granted_by UUID NOT NULL REFERENCES users(id),
    granted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP,
    UNIQUE(file_id, user_id, permission_type)
);

-- Audit Log
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id UUID NOT NULL REFERENCES companies(id),
    user_id UUID REFERENCES users(id),
    action VARCHAR(100) NOT NULL,
    entity_type VARCHAR(50),  -- FILE, USER, PERMISSION, etc.
    entity_id UUID,
    old_values JSONB,
    new_values JSONB,
    ip_address INET,
    user_agent TEXT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_company_id (company_id),
    INDEX idx_user_id (user_id),
    INDEX idx_action (action),
    INDEX idx_timestamp (timestamp)
);

-- SuccessFactors Sync Log
CREATE TABLE sf_sync_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id UUID NOT NULL REFERENCES companies(id),
    sync_type ENUM('EMPLOYEE', 'JOB', 'ORGANIZATION'),
    status ENUM('PENDING', 'IN_PROGRESS', 'SUCCESS', 'FAILED'),
    total_records INT,
    processed_records INT,
    error_message TEXT,
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP,
    INDEX idx_company_id (company_id),
    INDEX idx_status (status),
    INDEX idx_started_at (started_at)
);

-- Notifications
CREATE TABLE notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    type VARCHAR(50),  -- DOCUMENT_EXPIRY, FILE_SHARED, etc.
    title VARCHAR(255),
    message TEXT,
    is_read BOOLEAN DEFAULT false,
    action_url VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user_id (user_id),
    INDEX idx_is_read (is_read)
);
```

---

## **Backend API Endpoints**

### **Authentication**
```
POST /api/auth/login              # Email/password login
GET  /api/auth/sso/successfactors # SSO redirect
GET  /api/auth/sso/callback       # SSO callback
POST /api/auth/logout             # Logout
POST /api/auth/refresh            # Refresh token
```

### **Files**
```
POST   /api/files                  # Upload file
GET    /api/files                  # List files (with pagination, filtering)
GET    /api/files/:id              # Get file metadata
GET    /api/files/:id/download     # Download file
PUT    /api/files/:id              # Update metadata
DELETE /api/files/:id              # Delete file (soft delete)
GET    /api/files/:id/versions     # File version history
POST   /api/files/:id/share        # Share file with user
GET    /api/files/search           # Full-text search
```

### **Employees**
```
GET    /api/employees              # List employees
GET    /api/employees/:id          # Get employee details
GET    /api/employees/:id/files    # Get all files for employee
POST   /api/employees/:id/sync     # Manual sync with SF
```

### **Permissions**
```
GET    /api/permissions/:fileId    # Get file permissions
POST   /api/permissions            # Grant permission
DELETE /api/permissions/:id        # Revoke permission
```

### **Audit**
```
GET    /api/audit/logs             # Get audit logs
POST   /api/audit/export           # Export compliance report
```

### **Admin**
```
GET    /api/admin/dashboard        # Admin dashboard
GET    /api/admin/users            # List all users
GET    /api/admin/sync-status      # SF sync status
POST   /api/admin/settings         # Update settings
```

---

## **SuccessFactors Integration Code Example**

### **Authentication Module (NestJS)**

```typescript
// src/modules/integration/successfactors/sf-auth.service.ts

import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import axios, { AxiosInstance } from 'axios';

@Injectable()
export class SFAuthService {
  private sfClient: AxiosInstance;

  constructor(private configService: ConfigService) {
    this.sfClient = axios.create({
      baseURL: this.configService.get('SUCCESSFACTORS_URL'),
    });
  }

  async getOAuth2Token(
    username: string,
    password: string,
  ): Promise<{ access_token: string; expires_in: number }> {
    const clientId = this.configService.get('SF_CLIENT_ID');
    const clientSecret = this.configService.get('SF_CLIENT_SECRET');

    try {
      const response = await this.sfClient.post('/oauth/token', {
        grant_type: 'password',
        username,
        password,
        client_id: clientId,
        client_secret: clientSecret,
      });

      return {
        access_token: response.data.access_token,
        expires_in: response.data.expires_in,
      };
    } catch (error) {
      throw new Error(`SF OAuth failed: ${error.message}`);
    }
  }

  async getUserProfile(accessToken: string) {
    try {
      const response = await this.sfClient.get('/odata/v2/User', {
        headers: { Authorization: `Bearer ${accessToken}` },
      });
      return response.data;
    } catch (error) {
      throw new Error(`Failed to fetch user profile: ${error.message}`);
    }
  }
}
```

### **Employee Sync Service**

```typescript
// src/modules/integration/successfactors/sf-sync.service.ts

import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { SFAuthService } from './sf-auth.service';
import { Employee } from '../../employees/entities/employee.entity';
import { SFSyncLog } from '../entities/sf-sync-log.entity';

@Injectable()
export class SFSyncService {
  constructor(
    @InjectRepository(Employee)
    private employeeRepo: Repository<Employee>,
    @InjectRepository(SFSyncLog)
    private syncLogRepo: Repository<SFSyncLog>,
    private sfAuthService: SFAuthService,
  ) {}

  async syncEmployeeData(companyId: string, accessToken: string) {
    const syncLog = await this.syncLogRepo.save({
      company_id: companyId,
      sync_type: 'EMPLOYEE',
      status: 'IN_PROGRESS',
    });

    try {
      // Fetch employees from SuccessFactors OData
      const employees = await this.fetchEmployeesFromSF(accessToken);

      let processedCount = 0;
      for (const sfEmployee of employees) {
        await this.upsertEmployee(companyId, sfEmployee);
        processedCount++;
      }

      await this.syncLogRepo.update(syncLog.id, {
        status: 'SUCCESS',
        processed_records: processedCount,
        completed_at: new Date(),
      });

      return { success: true, processedCount };
    } catch (error) {
      await this.syncLogRepo.update(syncLog.id, {
        status: 'FAILED',
        error_message: error.message,
        completed_at: new Date(),
      });
      throw error;
    }
  }

  private async fetchEmployeesFromSF(accessToken: string) {
    const sfUrl = process.env.SUCCESSFACTORS_URL;
    const response = await axios.get(`${sfUrl}/odata/v2/Employee`, {
      headers: { Authorization: `Bearer ${accessToken}` },
      params: {
        $select:
          'personIdExternal,firstName,lastName,email,department,jobTitle,managerId',
        $top: 1000,
      },
    });
    return response.data.d.results;
  }

  private async upsertEmployee(
    companyId: string,
    sfEmployee: any,
  ): Promise<Employee> {
    return this.employeeRepo.upsert(
      {
        sf_id: sfEmployee.personIdExternal,
        company_id: companyId,
        first_name: sfEmployee.firstName,
        last_name: sfEmployee.lastName,
        email: sfEmployee.email,
        job_title: sfEmployee.jobTitle,
        department: sfEmployee.department,
        last_synced: new Date(),
      },
      ['sf_id'],
    );
  }
}
```

### **Webhook Handler (Receiving Employee Changes)**

```typescript
// src/modules/integration/successfactors/sf-webhook.controller.ts

import { Controller, Post, Body, Headers } from '@nestjs/common';
import { SFSyncService } from './sf-sync.service';

@Controller('webhooks/successfactors')
export class SFWebhookController {
  constructor(private sfSyncService: SFSyncService) {}

  @Post('employee-updated')
  async handleEmployeeUpdated(
    @Body() payload: any,
    @Headers('x-sf-signature') signature: string,
  ) {
    // Verify webhook signature
    if (!this.verifySignature(payload, signature)) {
      return { error: 'Invalid signature' };
    }

    const { personIdExternal, companyId } = payload;

    // Trigger employee sync
    await this.sfSyncService.syncEmployeeData(companyId, process.env.SF_TOKEN);

    return { success: true, message: 'Employee data synced' };
  }

  private verifySignature(payload: any, signature: string): boolean {
    // Implement HMAC signature verification
    return true; // Placeholder
  }
}
```

---

## **Frontend Implementation (Next.js)**

### **Login with SuccessFactors SSO**

```typescript
// app/(auth)/login/page.tsx

'use client';

import { signIn } from 'next-auth/react';
import { useRouter } from 'next/navigation';

export default function LoginPage() {
  const router = useRouter();

  const handleSSOLogin = () => {
    signIn('successfactors', {
      redirect: true,
      callbackUrl: '/dashboard',
    });
  };

  return (
    <div className="flex items-center justify-center min-h-screen">
      <button
        onClick={handleSSOLogin}
        className="px-6 py-3 bg-blue-600 text-white rounded"
      >
        Login with SuccessFactors
      </button>
    </div>
  );
}
```

### **File Upload Component**

```typescript
// components/FileUpload/FileUpload.tsx

'use client';

import { useState } from 'react';
import { useDropzone } from 'react-dropzone';
import { uploadFile } from '@/services/api';

export const FileUpload = ({ employeeId }: { employeeId: string }) => {
  const [uploading, setUploading] = useState(false);

  const onDrop = async (acceptedFiles: File[]) => {
    setUploading(true);

    for (const file of acceptedFiles) {
      // Get presigned URL from backend
      const presignedUrl = await fetch(`/api/files/presigned-url`, {
        method: 'POST',
        body: JSON.stringify({ fileName: file.name, fileSize: file.size }),
      }).then((r) => r.json());

      // Upload to S3
      await fetch(presignedUrl.url, {
        method: 'PUT',
        headers: { 'Content-Type': file.type },
        body: file,
      });

      // Create file record in database
      await uploadFile({
        employeeId,
        fileName: file.name,
        fileKey: presignedUrl.key,
        fileSize: file.size,
        fileType: file.type,
      });
    }

    setUploading(false);
  };

  const { getRootProps, getInputProps } = useDropzone({ onDrop });

  return (
    <div
      {...getRootProps()}
      className="border-2 border-dashed rounded p-4 cursor-pointer"
    >
      <input {...getInputProps()} />
      <p>Drag files here or click to select</p>
      {uploading && <p>Uploading...</p>}
    </div>
  );
};
```

---

## **Environment Variables**

```bash
# .env.local

# SuccessFactors
SUCCESSFACTORS_URL=https://api.successfactors.com
SF_CLIENT_ID=your_client_id
SF_CLIENT_SECRET=your_client_secret
SF_OAUTH_REDIRECT_URI=http://localhost:3000/api/auth/callback/successfactors

# AWS
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
AWS_S3_BUCKET=epfile-documents

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/epfile

# Redis
REDIS_URL=redis://localhost:6379

# Elasticsearch
ELASTICSEARCH_URL=http://localhost:9200

# API
JWT_SECRET=your_secret_key
JWT_EXPIRATION=3600

# Email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email
SMTP_PASSWORD=your_password
```

---

## **Running Locally**

### **1. Prerequisites**
```bash
Node.js 18+
Docker & Docker Compose
PostgreSQL 15
Redis 7
Elasticsearch 8
```

### **2. Clone and Setup**
```bash
git clone <repo>
cd ePFile

# Install dependencies
npm install --workspace=frontend
npm install --workspace=backend
```

### **3. Start Services**
```bash
docker-compose up -d
```

### **4. Run Migrations**
```bash
cd backend
npm run typeorm migration:run
```

### **5. Start Development**
```bash
# Terminal 1: Backend
cd backend && npm run dev

# Terminal 2: Frontend
cd frontend && npm run dev
```

**Access:**
- Frontend: http://localhost:3000
- Backend API: http://localhost:3001
- Adminer (DB): http://localhost:8080


````
