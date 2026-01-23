# ePFile SAP BTP Deployment Guide

## **Executive Summary**

This guide provides a complete SAP BTP deployment architecture for ePFile, optimized for SAP Store distribution. It covers how to leverage SAP BTP native services while integrating non-SAP technologies (Node.js/NestJS, PostgreSQL, etc.) with minimal friction.

**Key Approach:** Use SAP BTP for platform services and security, while keeping application code cloud-agnostic through abstraction layers.

---

## **1. Why SAP BTP for ePFile?**

### **Advantages for SAP Store**

| Aspect | Benefit |
|--------|---------|
| **SuccessFactors Integration** | Native OData, direct API integration, no translation layer |
| **SAP Marketplace** | Better positioning, trust from SAP customers |
| **Enterprise Security** | Built-in compliance, certifications (ISO, SOC 2) |
| **Single Sign-On (SSO)** | SAP Identity Authentication Service (IAS) |
| **Multi-Tenancy** | Built-in for SaaS model |
| **Cloud Integration** | SAP Integration Suite pre-integrated |
| **Licensing Model** | Consumption-based, scalable pricing |

---

## **2. SAP BTP Architecture Overview**

### **Complete System Architecture**

```
┌─────────────────────────────────────────────────────────────┐
│                     SAP BTP Account                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         SAP BTP Subaccount (Production)              │  │
│  ├──────────────────────────────────────────────────────┤  │
│  │                                                       │  │
│  │  ┌────────────────────────────────────────────────┐ │  │
│  │  │  Cloud Foundry (Compute Runtime)               │ │  │
│  │  ├────────────────────────────────────────────────┤ │  │
│  │  │                                                 │ │  │
│  │  │  ┌─────────────────┐  ┌──────────────────┐    │ │  │
│  │  │  │ ePFile Backend  │  │ ePFile Frontend  │    │ │  │
│  │  │  │ (NestJS)        │  │ (Next.js)        │    │ │  │
│  │  │  │ (2 instances)   │  │ (2 instances)    │    │ │  │
│  │  │  └─────────────────┘  └──────────────────┘    │ │  │
│  │  │                                                 │ │  │
│  │  │  ┌─────────────────────────────────────────┐  │ │  │
│  │  │  │     Application Router (SAP Router)     │  │ │  │
│  │  │  │  • Route requests to services           │  │ │  │
│  │  │  │  • Handle authentication (JWT)          │  │ │  │
│  │  │  │  • CSRF protection                      │  │ │  │
│  │  │  └─────────────────────────────────────────┘  │ │  │
│  │  │                                                 │ │  │
│  │  └────────────────────────────────────────────────┘ │  │
│  │                                                      │  │
│  │  ┌────────────────────────────────────────────────┐ │  │
│  │  │      SAP BTP Services (Service Instances)      │ │  │
│  │  ├────────────────────────────────────────────────┤ │  │
│  │  │                                                 │ │  │
│  │  │  ┌──────────────┐      ┌──────────────────┐   │ │  │
│  │  │  │ PostgreSQL   │      │ Redis (Cache)    │   │ │  │
│  │  │  │ (SAP HANA    │      │                  │   │ │  │
│  │  │  │  Cloud or    │      └──────────────────┘   │ │  │
│  │  │  │  ext DB)     │                              │ │  │
│  │  │  └──────────────┘      ┌──────────────────┐   │ │  │
│  │  │                        │ Cloud Storage    │   │ │  │
│  │  │  ┌──────────────┐      │ (Object Store)   │   │ │  │
│  │  │  │ SAP IAS      │      └──────────────────┘   │ │  │
│  │  │  │ (Identity)   │                              │ │  │
│  │  │  └──────────────┘      ┌──────────────────┐   │ │  │
│  │  │                        │ Message Service  │   │ │  │
│  │  │  ┌──────────────┐      │ (Async Tasks)    │   │ │  │
│  │  │  │ Destination  │      └──────────────────┘   │ │  │
│  │  │  │ Service      │                              │ │  │
│  │  │  │(SF, ext APIs)│      ┌──────────────────┐   │ │  │
│  │  │  └──────────────┘      │ Logging Service  │   │ │  │
│  │  │                        │ (Application     │   │ │  │
│  │  │  ┌──────────────┐      │  Insights)       │   │ │  │
│  │  │  │ Key Vault    │      └──────────────────┘   │ │  │
│  │  │  │ (Credentials)│                              │ │  │
│  │  │  └──────────────┘                              │ │  │
│  │  │                                                 │ │  │
│  │  └────────────────────────────────────────────────┘ │  │
│  │                                                      │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         External Services (Destinations)              │  │
│  ├──────────────────────────────────────────────────────┤  │
│  │ • SAP SuccessFactors (OData v4)                     │  │
│  │ • SAP Integration Suite (RFC, REST)                 │  │
│  │ • Email Service (SendGrid, AWS SES)                 │  │
│  │ • Elasticsearch (external)                           │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### **Multi-Environment Setup**

```
┌─────────────────────────────────────────┐
│     SAP BTP Global Account              │
└────────┬────────────────┬───────────────┘
         │                │
    ┌────▼────┐      ┌────▼────┐
    │  Dev    │      │   Prod  │
    │Subaccount       │Subaccount
    │ (Free)  │      │ (Paid)  │
    └────┬────┘      └────┬────┘
         │                │
    ┌────▼────┐      ┌────▼────┐
    │ Shared  │      │ Backup/ │
    │Services │      │ Staging │
    │ (DB,    │      │         │
    │ Cache)  │      │         │
    └─────────┘      └─────────┘
```

---

## **3. SAP BTP Service Selection**

### **Recommended Services**

| Service | Purpose | Alternative | Notes |
|---------|---------|-------------|-------|
| **Cloud Foundry** | Application runtime | Kyma (k8s) | CF simpler for Node.js |
| **PostgreSQL** | Primary database | SAP HANA Cloud | HANA overkill, use external PostgreSQL |
| **Redis** | Session/cache | In-app memory | BTP native Redis available |
| **Cloud Storage** | File storage | AWS S3 via Destination | Use BTP native first |
| **SAP IAS** | Authentication | Any OIDC provider | Native SSO with SF |
| **Destination Service** | External APIs | Connectivity | Route to SF, email, etc. |
| **Key Vault** | Secrets management | Secure storage | Store credentials safely |
| **Kyma** | Event mesh | Kafka | For advanced integrations |

### **Service Tier Selection**

```yaml
Development Subaccount:
  - Cloud Foundry: 2 GB memory (free tier)
  - PostgreSQL: Small instance (shared)
  - Redis: Minimal
  - Cost: ~$0 (free tier)

Production Subaccount:
  - Cloud Foundry: 4-8 GB memory
  - PostgreSQL: Medium instance (dedicated)
  - Redis: High availability
  - Backup Storage: 500 GB
  - Cost: $2000-3000/month (typical)
```

---

## **4. Application Architecture for BTP**

### **Modified Architecture (BTP-Optimized)**

```
┌─────────────────────────────────────────────────────────┐
│                  User Layer                             │
├─────────────────────────────────────────────────────────┤
│  • SAP SuccessFactors (Fiori UI)                        │
│  • ePFile Web Portal (Next.js)                          │
│  • Mobile Apps (iOS/Android)                            │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│            SAP BTP Application Router                   │
├─────────────────────────────────────────────────────────┤
│  • Route /api/* → NestJS Backend                        │
│  • Route /* → Next.js Frontend                          │
│  • JWT authentication middleware                        │
│  • CORS & Security headers                              │
└────────────────────┬────────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
┌───────▼──────────┐    ┌────────▼──────────┐
│  NestJS Backend  │    │  Next.js Frontend  │
│  (Node.js)       │    │  (React)           │
│                  │    │                    │
│  • File Service  │    │ • Dashboard        │
│  • Auth Service  │    │ • File Upload UI   │
│  • Employee Sync │    │ • Search Interface │
│  • Workflow      │    │ • Reports          │
│  • Audit Log     │    └────────────────────┘
└───────┬──────────┘
        │
┌───────▼──────────────────────────────────────────────────┐
│         Data & Integration Abstraction Layer            │
├─────────────────────────────────────────────────────────┤
│  • Database Adapter (PostgreSQL)                        │
│  • Storage Adapter (Cloud Storage)                      │
│  • Cache Adapter (Redis)                                │
│  • Search Adapter (Elasticsearch or SAP Search)         │
│  • Queue Adapter (SAP Cloud Message Bus)                │
│  • Identity Adapter (SAP IAS)                           │
└───────┬──────────────────────────────────────────────────┘
        │
┌───────▼──────────────────────────────────────────────────┐
│      SAP BTP Managed Services                           │
├─────────────────────────────────────────────────────────┤
│  ┌────────────┐  ┌──────────────┐  ┌─────────────┐    │
│  │ PostgreSQL │  │ Redis Cache  │  │ Cloud Store │    │
│  └────────────┘  └──────────────┘  └─────────────┘    │
│  ┌────────────┐  ┌──────────────┐  ┌─────────────┐    │
│  │ SAP IAS    │  │ Destination  │  │ Key Vault   │    │
│  │(Auth)      │  │Service       │  │(Secrets)    │    │
│  └────────────┘  └──────────────┘  └─────────────┘    │
│  ┌────────────┐  ┌──────────────┐  ┌─────────────┐    │
│  │ App Insights│  │ Event Mesh   │  │ Logging     │    │
│  │(Monitoring)│  │(Kyma/Events) │  │(Cloudlogging│    │
│  └────────────┘  └──────────────┘  └─────────────┘    │
└───────┬──────────────────────────────────────────────────┘
        │
┌───────▼──────────────────────────────────────────────────┐
│         Destination Service (External APIs)              │
├─────────────────────────────────────────────────────────┤
│  • SAP SuccessFactors (Primary)                         │
│  • SAP Integration Suite                                │
│  • Email Service (SendGrid/AWS SES)                     │
│  • Elasticsearch (if using external)                    │
│  • Webhook endpoints                                    │
└─────────────────────────────────────────────────────────┘
```

### **Key Components for BTP**

#### **1. Application Router (SAP Router)**

```json
{
  "name": "epfile-router",
  "version": "1.0.0",
  "dependencies": {
    "@sap/approuter": "^13.0.0"
  }
}
```

```yaml
# xs-app.json (Routing configuration)
{
  "authenticationMethod": "route",
  "logout": {
    "logoutEndpoint": "/logout"
  },
  "routes": [
    {
      "source": "^/api(.*)",
      "destination": "backend",
      "authenticationType": "xsuaa",
      "csrfProtection": true
    },
    {
      "source": "^/successfactors/(.*)",
      "destination": "successfactors",
      "authenticationType": "xsuaa"
    },
    {
      "source": "^/(.*)",
      "destination": "frontend",
      "authenticationType": "xsuaa"
    },
    {
      "source": "^/healthz$",
      "authenticationType": "none"
    }
  ],
  "destinations": [
    {
      "name": "backend",
      "url": "http://localhost:3001"
    },
    {
      "name": "frontend",
      "url": "http://localhost:3000"
    }
  ]
}
```

#### **2. NestJS Backend on BTP**

```typescript
// src/main.ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  
  // CORS configuration for BTP
  app.enableCors({
    origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
    credentials: true,
    allowedHeaders: ['Content-Type', 'Authorization', 'X-CSRF-Token'],
  });

  // Health check for BTP (Cloud Foundry expects this)
  app.get('/healthz', () => ({ status: 'ok' }));
  
  const port = process.env.PORT || 3001;
  await app.listen(port);
  console.log(`ePFile Backend running on port ${port}`);
}

bootstrap();
```

```typescript
// src/config/btp.config.ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class BtpConfigService {
  // Parse VCAP_SERVICES environment variable
  getDbConfig() {
    const vcapServices = JSON.parse(process.env.VCAP_SERVICES || '{}');
    const postgresBinding = vcapServices['postgresql-db']?.[0]?.credentials;
    
    return {
      host: postgresBinding?.host,
      port: postgresBinding?.port,
      username: postgresBinding?.user,
      password: postgresBinding?.password,
      database: postgresBinding?.dbname,
    };
  }

  getCacheConfig() {
    const vcapServices = JSON.parse(process.env.VCAP_SERVICES || '{}');
    const redisBinding = vcapServices['redis']?.[0]?.credentials;
    
    return {
      host: redisBinding?.host,
      port: redisBinding?.port,
      password: redisBinding?.password,
    };
  }

  getStorageConfig() {
    const vcapServices = JSON.parse(process.env.VCAP_SERVICES || '{}');
    const storageBinding = vcapServices['cloud-storage']?.[0]?.credentials;
    
    return {
      bucket: storageBinding?.bucket,
      endpoint: storageBinding?.endpoint,
      accessKey: storageBinding?.access_key,
      secretKey: storageBinding?.secret_key,
    };
  }

  // SAP IAS Configuration
  getAuthConfig() {
    return {
      issuer: process.env.IAS_ISSUER,
      clientId: process.env.IAS_CLIENT_ID,
      clientSecret: process.env.IAS_CLIENT_SECRET,
      audience: process.env.IAS_AUDIENCE,
    };
  }

  // SuccessFactors Destination
  getSuccessFactorsDestination() {
    // Retrieved from Destination Service
    return process.env.SF_DESTINATION_NAME || 'SuccessFactors';
  }
}
```

#### **3. Next.js Frontend on BTP**

```typescript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  basePath: '/',
  assetPrefix: process.env.ASSET_PREFIX || '/',
  reactStrictMode: true,
  
  // BTP environment variables
  env: {
    NEXT_PUBLIC_API_URL: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:3001',
    NEXT_PUBLIC_IAS_ISSUER: process.env.NEXT_PUBLIC_IAS_ISSUER,
    NEXT_PUBLIC_IAS_CLIENT_ID: process.env.NEXT_PUBLIC_IAS_CLIENT_ID,
  },

  // Build optimization for BTP
  swcMinify: true,
  compress: true,
};

module.exports = nextConfig;
```

#### **4. BTP Authentication Integration**

```typescript
// src/modules/auth/strategies/btp-jwt.strategy.ts
import { Injectable } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';
import axios from 'axios';
import * as jwksClient from 'jwks-rsa';

@Injectable()
export class BtpJwtStrategy extends PassportStrategy(Strategy, 'btp-jwt') {
  private jwksClient: jwksClient.JwksClient;

  constructor() {
    const issuer = process.env.IAS_ISSUER;
    const audience = process.env.IAS_AUDIENCE;

    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      audience,
      issuer,
    });

    // Initialize JWKS client for key rotation
    this.jwksClient = jwksClient({
      jwksUri: `${issuer}/.well-known/jwks.json`,
      cache: true,
      cacheMaxEntries: 5,
      cacheMaxAge: 600000, // 10 minutes
    });
  }

  async validate(payload: any) {
    return {
      sub: payload.sub,
      email: payload.email,
      name: payload.name,
      roles: payload.roles || [],
      scopes: payload.scope?.split(' ') || [],
    };
  }

  async getKey(header: any, callback: any) {
    this.jwksClient.getSigningKey(header.kid, (err: any, key: any) => {
      if (err) {
        callback(err);
      } else {
        callback(null, key.getPublicKey());
      }
    });
  }
}
```

```typescript
// src/modules/auth/services/btp-destination.service.ts
import { Injectable, HttpException, HttpStatus } from '@nestjs/common';
import axios, { AxiosInstance } from 'axios';

@Injectable()
export class BtpDestinationService {
  private destinationServiceUrl = process.env.DESTINATION_SERVICE_URL;
  private destinationServiceSecret = process.env.DESTINATION_SERVICE_SECRET;

  async getDestination(name: string): Promise<any> {
    try {
      const response = await axios.get(
        `${this.destinationServiceUrl}/v1/destinations/${name}`,
        {
          headers: {
            Authorization: `Bearer ${this.destinationServiceSecret}`,
          },
        }
      );
      return response.data;
    } catch (error) {
      throw new HttpException(
        `Failed to get destination: ${name}`,
        HttpStatus.INTERNAL_SERVER_ERROR
      );
    }
  }

  async callDestination(
    destinationName: string,
    path: string,
    method: 'GET' | 'POST' | 'PUT' | 'DELETE' = 'GET',
    data?: any
  ): Promise<any> {
    const destination = await this.getDestination(destinationName);
    
    const client: AxiosInstance = axios.create({
      baseURL: destination.destinationConfiguration.URL,
      headers: {
        Authorization: `Basic ${Buffer.from(
          `${destination.authTokens[0].http_header.split('=')[1]}:`
        ).toString('base64')}`,
      },
    });

    const response = await client({
      method,
      url: path,
      data,
    });

    return response.data;
  }
}
```

---

## **5. Deployment to SAP BTP**

### **Step 1: Prepare BTP Account**

```bash
# Install SAP Cloud CLI
npm install -g @sap/cds-dk
btp --version

# Login to BTP
btp login --url https://emea.cockpit.btp.cloud.sap

# Create subaccount
btp create accounts/subaccount \
  --display-name "ePFile Production" \
  --region eu10 \
  --subdomain epfile-prod
```

### **Step 2: Configure Entitlements**

```bash
# Subscribe to Cloud Foundry
btp assign security/entitlement \
  --subaccount epfile-prod \
  --service cloudfoundry \
  --plan standard

# Subscribe to PostgreSQL
btp create accounts/entitlement \
  --subaccount epfile-prod \
  --service postgresql-db \
  --plan standard

# Subscribe to Redis
btp create accounts/entitlement \
  --subaccount epfile-prod \
  --service redis \
  --plan standard

# Subscribe to Cloud Storage
btp create accounts/entitlement \
  --subaccount epfile-prod \
  --service cloud-storage \
  --plan standard
```

### **Step 3: Package Application**

```bash
# Directory structure for deployment
epfile-btp/
├── router/                          # Application Router
│   ├── package.json
│   ├── xs-app.json
│   └── index.js
├── backend/                         # NestJS Backend
│   ├── src/
│   ├── Dockerfile
│   ├── package.json
│   ├── package-lock.json
│   └── .env.example
├── frontend/                        # Next.js Frontend
│   ├── app/
│   ├── Dockerfile
│   ├── package.json
│   └── .env.example
├── manifest.yml                     # Cloud Foundry manifest
├── .env.btp                         # BTP-specific variables
└── mtad.yaml                        # Multi-target app descriptor
```

### **Step 4: Create manifest.yml**

```yaml
# manifest.yml
---
version: 1
applications:
  # Application Router
  - name: epfile-router
    path: router
    buildpack: nodejs_buildpack
    memory: 256M
    instances: 2
    routes:
      - route: epfile-prod.eu10.hana.ondemand.com
    env:
      TENANT_HOST_PATTERN: "^(.*)\\.epfile-prod\\.eu10\\.hana\\.ondemand\\.com"
      SKIP_WHITELIST_VALIDATION: "true"
    requires:
      - name: backend
      - name: frontend

  # NestJS Backend
  - name: epfile-backend
    path: backend
    buildpack: nodejs_buildpack
    memory: 1G
    instances: 2
    processes:
      - type: web
        command: npm start
    env:
      VCAP_SERVICES: '${VCAP_SERVICES}'
      NODE_ENV: production
      LOG_LEVEL: info
      PLATFORM: btp
    requires:
      - name: postgres-db
      - name: redis-cache
      - name: cloud-storage
      - name: btp-auth
      - name: btp-destination
    provides:
      - name: backend
        public: true

  # Next.js Frontend
  - name: epfile-frontend
    path: frontend
    buildpack: nodejs_buildpack
    memory: 512M
    instances: 2
    env:
      NODE_ENV: production
      NEXT_PUBLIC_API_URL: "https://epfile-backend.eu10.hana.ondemand.com/api"
      NEXT_PUBLIC_IAS_ISSUER: "${IAS_ISSUER}"
      NEXT_PUBLIC_IAS_CLIENT_ID: "${IAS_CLIENT_ID}"
    requires:
      - name: btp-auth
    provides:
      - name: frontend
        public: true

# SAP BTP Services
resources:
  - name: postgres-db
    type: org.cloudfoundry.managed-service
    parameters:
      service: postgresql-db
      service-plan: standard
      config:
        dbname: epfile
        username: epfile_user
        backup_count: 7

  - name: redis-cache
    type: org.cloudfoundry.managed-service
    parameters:
      service: redis
      service-plan: standard
      config:
        maxmemory-policy: "allkeys-lru"
        save: "900:1"

  - name: cloud-storage
    type: org.cloudfoundry.managed-service
    parameters:
      service: cloud-storage
      service-plan: standard
      config:
        bucket: epfile-documents

  - name: btp-auth
    type: org.cloudfoundry.user-provided-service
    parameters:
      IAS_ISSUER: "${IAS_ISSUER}"
      IAS_CLIENT_ID: "${IAS_CLIENT_ID}"
      IAS_CLIENT_SECRET: "${IAS_CLIENT_SECRET}"
      IAS_AUDIENCE: "${IAS_AUDIENCE}"

  - name: btp-destination
    type: org.cloudfoundry.user-provided-service
    parameters:
      DESTINATION_SERVICE_URL: "${DESTINATION_SERVICE_URL}"
      DESTINATION_SERVICE_SECRET: "${DESTINATION_SERVICE_SECRET}"
```

### **Step 5: Deploy to BTP**

```bash
# Login to Cloud Foundry
cf login -a https://api.eu10.hana.ondemand.com

# Set target
cf target -o epfile-org -s production

# Build and push
cf push

# Check deployment status
cf apps
cf logs epfile-router --recent
```

### **Step 6: Configure Services**

```bash
# Create PostgreSQL instance
cf create-service postgresql-db standard epfile-postgres \
  -c '{"dbname":"epfile","username":"epfile_user"}'

# Create Redis instance
cf create-service redis standard epfile-redis \
  -c '{"maxmemory-policy":"allkeys-lru"}'

# Create Cloud Storage bucket
cf create-service cloud-storage standard epfile-storage \
  -c '{"bucket":"epfile-documents"}'

# Bind services to apps
cf bind-service epfile-backend epfile-postgres
cf bind-service epfile-backend epfile-redis
cf bind-service epfile-backend epfile-storage
cf bind-service epfile-frontend epfile-auth
```

---

## **6. SuccessFactors Integration on BTP**

### **Configuration**

```typescript
// src/modules/sf-integration/sf-integration.service.ts
import { Injectable } from '@nestjs/common';
import { HttpService } from '@nestjs/axios';
import { BtpDestinationService } from '../auth/services/btp-destination.service';
import { ConfigService } from '../config/config.service';

@Injectable()
export class SfIntegrationService {
  constructor(
    private httpService: HttpService,
    private destinationService: BtpDestinationService,
    private configService: ConfigService
  ) {}

  // Fetch employee from SuccessFactors
  async getEmployee(externalId: string): Promise<any> {
    const response = await this.destinationService.callDestination(
      'SuccessFactors',
      `/odata/v2/Employee?$filter=personIdExternal eq '${externalId}'&$format=json`,
      'GET'
    );
    return response.d.results[0];
  }

  // Sync employees in batch
  async syncEmployees(): Promise<any> {
    const response = await this.destinationService.callDestination(
      'SuccessFactors',
      `/odata/v2/Employee?$select=personIdExternal,firstName,lastName,email,dateOfBirth&$top=1000&$format=json`,
      'GET'
    );
    return response.d.results;
  }

  // Get employee job information
  async getEmployeeJob(userId: string): Promise<any> {
    const response = await this.destinationService.callDestination(
      'SuccessFactors',
      `/odata/v2/EmpJob?$filter=userId eq '${userId}'&$select=userId,jobTitle,department,costCenter&$format=json`,
      'GET'
    );
    return response.d.results[0];
  }

  // Setup webhook for real-time updates
  async setupWebhook(): Promise<any> {
    // Configure SF event-driven subscriptions
    // This triggers employee change events
    const webhookUrl = `${process.env.APP_URL}/api/sf/webhooks/employee`;
    
    // Implementation depends on your SF instance configuration
    console.log(`Webhook URL: ${webhookUrl}`);
  }
}
```

### **BTP Destination Configuration**

In SAP BTP Cockpit:

1. **Navigate to:** Connectivity → Destinations
2. **Create New Destination:**

```
Name: SuccessFactors
Type: HTTP
URL: https://api.successfactors.com
Authentication: OAuth2ClientCredentials
Client ID: [Your SF OAuth Client ID]
Client Secret: [From Key Vault]
Token Service URL: https://api.successfactors.com/oauth/token
Token Service User: [SF User]
Additional Properties:
  sap.cloud.service: com.sap.successfactors
  sap.destination.name: SuccessFactors
```

---

## **7. Non-SAP Technologies on BTP**

### **Integration Strategy**

| Technology | BTP Service | Setup | Notes |
|------------|------------|-------|-------|
| **PostgreSQL** | PostgreSQL DB | Managed service | Fully supported |
| **Redis** | Redis Cache | Managed service | High availability option |
| **Node.js/NestJS** | Cloud Foundry | Standard buildpack | Fully supported |
| **React/Next.js** | Cloud Foundry | Standard buildpack | Fully supported |
| **Elasticsearch** | External service | Via Destination Service | Not managed on BTP |
| **RabbitMQ** | Cloud Message Bus | SAP alternative | Can use external |
| **Docker** | Not directly | Buildpacks only | CF uses buildpacks, not Docker |
| **Kubernetes** | Kyma (optional) | Advanced feature | Not needed for MVP |

### **What Needs to Change?**

#### **1. Storage (S3 → Cloud Storage)**

Before (AWS S3):
```typescript
import { S3Client } from "@aws-sdk/client-s3";
const s3 = new S3Client({ region: "eu-west-1" });
```

After (BTP Cloud Storage):
```typescript
// Use BTP Cloud Storage via Destination Service
const storageUrl = await this.destinationService.getDestination('CloudStorage');
// Or use the native BTP Storage SDK
```

#### **2. Database (Any PostgreSQL → BTP PostgreSQL)**

No code changes needed! BTP's PostgreSQL is standard PostgreSQL. Only connection string changes:

```env
# AWS PostgreSQL
DB_HOST=epfile-db.c8xzvd8x.us-east-1.rds.amazonaws.com
DB_USER=admin
DB_PASSWORD=...

# BTP PostgreSQL (from VCAP_SERVICES)
# Automatically injected via Cloud Foundry
```

#### **3. Caching (Redis remains the same)**

BTP Redis is standard Redis. No code changes required.

#### **4. Authentication (Local → SAP IAS)**

Before:
```typescript
// Local auth with JWT
const token = jwt.sign(payload, JWT_SECRET);
```

After:
```typescript
// SAP IAS JWT validation
const jwtStrategy = new BtpJwtStrategy();
// Passport validates tokens from SAP IAS automatically
```

#### **5. External APIs (Destination Service)**

Before:
```typescript
// Direct HTTPS calls to SuccessFactors
axios.post('https://api.successfactors.com/...');
```

After:
```typescript
// Via Destination Service (BTP benefit)
this.destinationService.callDestination('SuccessFactors', path);
```

---

## **8. Running Locally vs BTP**

### **Local Development Setup**

```bash
# .env.local
PLATFORM=local
DB_HOST=localhost
DB_PORT=5432
DB_USER=epfile
DB_PASSWORD=password
REDIS_URL=redis://localhost:6379
IAS_ISSUER=http://localhost:8080/realms/epfile
IAS_CLIENT_ID=epfile-local
JWT_SECRET=local-development-secret
STORAGE_BUCKET=epfile-local
```

```bash
# Start local services
docker-compose -f docker-compose.local.yml up -d

# Start apps
npm run dev
```

### **BTP Development Setup**

```bash
# .env.btp
PLATFORM=btp
# All from VCAP_SERVICES

cf local start
# or
btp --help
```

---

## **9. Monitoring & Operations on BTP**

### **Key Monitoring Points**

```typescript
// src/modules/monitoring/monitoring.service.ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class MonitoringService {
  // Log to SAP Application Insights
  logEvent(eventName: string, data: any) {
    console.log(JSON.stringify({
      timestamp: new Date().toISOString(),
      event: eventName,
      data,
      platform: 'btp',
    }));
  }

  // Health check for Cloud Foundry
  getHealth() {
    return {
      status: 'UP',
      timestamp: new Date().toISOString(),
      db: this.checkDatabase(),
      cache: this.checkCache(),
      storage: this.checkStorage(),
    };
  }
}
```

### **BTP Cockpit Checks**

- **Applications:** Monitor running instances, memory, CPU
- **Service Bindings:** Verify all services bound correctly
- **Cloud Connector:** If connecting to on-premises systems
- **Destinations:** Check health of external API connections
- **Logs:** View logs in real-time via Cockpit or CLI

```bash
# View logs via CLI
cf logs epfile-backend --recent
cf logs epfile-backend -f  # follow mode

# Check service status
cf services
cf service epfile-postgres

# Check application status
cf app epfile-backend
```

---

## **10. Scaling on BTP**

### **Vertical Scaling (Memory)**

```bash
# Increase memory for backend
cf scale epfile-backend -m 2G

# Increase memory for frontend
cf scale epfile-frontend -m 1G
```

### **Horizontal Scaling (Instances)**

```bash
# Increase instances
cf scale epfile-backend -i 5

# Or in manifest.yml
instances: 5

# CF Auto-scaling (if enabled)
cf create-auto-scaling-policy epfile-backend \
  --min-instances 2 \
  --max-instances 10 \
  --cpu-threshold 70
```

### **Database Scaling**

In SAP BTP Cockpit:
1. Go to Service Instances
2. Select `epfile-postgres`
3. Update plan (small → medium → large)
4. No downtime for most updates

---

## **11. Cost Estimation**

### **SAP BTP Production Setup**

```yaml
Monthly Costs:

Compute (Cloud Foundry):
  - Backend: 2 instances × 1GB × 24h × 30 days = ~$120/month
  - Frontend: 2 instances × 512MB × 24h × 30 days = ~$60/month
  - Router: 2 instances × 256MB × 24h × 30 days = ~$30/month
  Subtotal: ~$210/month

Database (PostgreSQL):
  - Standard plan (20GB, HA): ~$400/month
  
Cache (Redis):
  - Standard plan (HA): ~$100/month

Storage (Cloud Storage):
  - 100GB documents: ~$5/month
  
Monitoring & Logging:
  - Application Insights: ~$50/month

Additional Services:
  - Destination Service: Included
  - SAP IAS: Included
  - Key Vault: Included
  - Cloud Connector: ~$50/month (if needed)

TOTAL: ~$815-900/month
```

**Compare to AWS: $400-750/month**
**Difference: +$150-250/month, but includes SAP integration & support**

---

## **12. Deployment Checklist**

### **Pre-Deployment**

- [ ] BTP account created with required entitlements
- [ ] Cloud Foundry CLI installed
- [ ] Docker images built and tested locally
- [ ] Environment variables defined
- [ ] Database migrations prepared
- [ ] SuccessFactors destination configured
- [ ] SAP IAS connected and tested
- [ ] SSL certificate configured
- [ ] Backup strategy defined

### **Deployment**

- [ ] Push application to Cloud Foundry
- [ ] Bind all services
- [ ] Run database migrations
- [ ] Configure destinations
- [ ] Test SuccessFactors integration
- [ ] Verify authentication flow
- [ ] Load test before production cutover
- [ ] Set up monitoring & alerting
- [ ] Document runbooks

### **Post-Deployment**

- [ ] Monitor error rates
- [ ] Verify all integrations
- [ ] Test user workflows
- [ ] Check performance metrics
- [ ] Update documentation
- [ ] Prepare disaster recovery procedures
- [ ] Plan maintenance windows

---

## **13. Migration from AWS to BTP**

### **High-Level Migration Plan**

```
Week 1: Foundation
  ├─ Set up BTP account & services
  ├─ Prepare code for BTP (VCAP_SERVICES)
  └─ Deploy to staging subaccount

Week 2: Testing
  ├─ Migration testing in staging
  ├─ SuccessFactors connectivity tests
  ├─ Load testing
  └─ UAT sign-off

Week 3: Production Cutover
  ├─ Database migration (minimal downtime)
  ├─ File migration to Cloud Storage
  ├─ DNS cutover
  ├─ Monitor for issues
  └─ Have rollback plan ready
```

---

## **14. Reference Architecture Decision**

### **Recommended Architecture for SAP Store**

```
┌─────────────────────────────────────────┐
│     SAP BTP (PRIMARY)                   │
│                                         │
│  ✅ Uses SAP IAS for auth               │
│  ✅ Uses Cloud Storage for files        │
│  ✅ Uses PostgreSQL for database        │
│  ✅ Uses Redis for caching              │
│  ✅ Uses Destination Service for SF     │
│  ✅ Full multi-tenancy support          │
│  ✅ Built-in monitoring                 │
│  ✅ SAP Store credibility                │
│                                         │
│  Pros:                                  │
│  • Native SAP integration               │
│  • Enterprise support included          │
│  • Automatic scaling                    │
│  • Strong security model                │
│                                         │
│  Cons:                                  │
│  • ~15% more expensive than AWS         │
│  • Slightly less flexible               │
│  • Learning curve for BTP               │
│                                         │
└─────────────────────────────────────────┘

But maintain cloud-agnostic code!
So switching later is easy if needed.
```

---

## **Conclusion**

ePFile can be fully deployed on SAP BTP with:
- ✅ Minimal code changes (mainly configuration)
- ✅ Full integration with SuccessFactors
- ✅ Enterprise-grade security & compliance
- ✅ Strong SAP Store positioning
- ✅ Multi-tenancy for SaaS model
- ✅ Scalable pricing model

**The key advantage:** Use BTP's managed services while keeping application code cloud-agnostic through abstraction layers. This gives you SAP Store credibility without vendor lock-in.
