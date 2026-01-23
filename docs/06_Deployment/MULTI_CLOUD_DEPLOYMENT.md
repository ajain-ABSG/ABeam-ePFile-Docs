# ePFile Multi-Cloud Deployment Architecture

## **Executive Summary**

ePFile is designed to be deployed on **multiple cloud platforms** with minimal code changes. While **SAP BTP** is the recommended primary platform for SAP Store, the architecture supports seamless switching to **AWS**, **Azure**, or other cloud providers based on customer requirements.

**Key Benefit:** Switching clouds requires **only configuration and infrastructure changes**, not application code rewrites.

---

## **1. Cloud Deployment Strategy**

### **Recommended Approach: BTP-First with Cloud Flexibility**

```
┌─────────────────────────────────────────────────────┐
│          ePFile Application Core                    │
│    (NestJS Backend + Next.js Frontend)              │
│    • Technology-Agnostic                            │
│    • Cloud-Agnostic Services                        │
│    • Containerized (Docker)                         │
└──────────────┬──────────────────────────────────────┘
               │
   ┌───────────┴───────────┬──────────────┐
   │                       │              │
┌──▼──────────────┐  ┌────▼────────┐  ┌──▼──────────┐
│  Configuration  │  │   Storage   │  │     DB      │
│  Management     │  │   Adapter   │  │  Adapter    │
│  (Environment)  │  │   Pattern   │  │  Pattern    │
└─────────────────┘  └─────────────┘  └─────────────┘
   │
   ├─ **BTP (Primary - SAP Store)**
   │  └─ SAP Cloud Platform services
   │
   ├─ **AWS (Alternative)**
   │  └─ EC2/ECS, RDS, S3
   │
   ├─ **Azure (Alternative)**
   │  └─ App Service, Azure SQL, Blob Storage
   │
   └─ **On-Premises (Enterprise)**
      └─ Kubernetes, managed services
```

### **Deployment Matrix**

| Aspect | BTP | AWS | Azure | On-Prem |
|--------|-----|-----|-------|---------|
| **Recommended For** | SAP Store | Cost-conscious | Enterprise MS shops | Legacy SAP |
| **SuccessFactors Integration** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| **Setup Complexity** | Medium | Medium | Medium | High |
| **Cost** | Medium-High | Low-Medium | Medium | High (infra) |
| **Switching Effort** | - | 2-3 weeks | 2-3 weeks | 4-6 weeks |
| **Support Level** | Enterprise | Community/Paid | Enterprise | Self-managed |

---

## **2. Cloud-Agnostic Architecture**

### **Design Principles**

1. **Abstract All Infrastructure Concerns**
   - Use adapter patterns for storage, database, queues
   - No hardcoded cloud-specific APIs
   - Configuration-driven deployments

2. **Containerization**
   - All services run in Docker containers
   - Kubernetes-ready
   - Consistent across environments

3. **Infrastructure as Code**
   - Terraform for cloud resources
   - Separate IaC for each cloud
   - Reusable modules

4. **Standard APIs**
   - Use OData/REST (not proprietary APIs)
   - Standard authentication (OAuth2/OIDC)
   - Open protocols (AMQP, HTTP)

### **Architecture Diagram**

```
┌───────────────────────────────────────────────────────────┐
│                   Application Layer                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │ File Service │  │ Auth Service │  │Search Service│   │
│  └────────┬─────┘  └──────┬───────┘  └────────┬─────┘   │
│           │                │                   │          │
└───────────┼────────────────┼───────────────────┼──────────┘
            │                │                   │
┌───────────▼────────────────▼───────────────────▼──────────┐
│               Abstraction Layer (Adapters)                │
├───────────────────────────────────────────────────────────┤
│                                                            │
│  ┌──────────────────┐      ┌──────────────────┐          │
│  │ Storage Service  │      │ Database Service │          │
│  │ (S3/Blob/GCS)    │      │ (SQL/NoSQL)      │          │
│  └──────────────────┘      └──────────────────┘          │
│                                                            │
│  ┌──────────────────┐      ┌──────────────────┐          │
│  │ Queue Service    │      │ Cache Service    │          │
│  │(RabbitMQ/SQS)    │      │(Redis/Memcached) │          │
│  └──────────────────┘      └──────────────────┘          │
│                                                            │
└───────────┬────────────────┬───────────────────┬──────────┘
            │                │                   │
   ┌────────▼──────┐ ┌──────▼──────┐ ┌─────────▼────────┐
   │      BTP      │ │     AWS     │ │     Azure        │
   │  Cloud Stack  │ │ Cloud Stack │ │ Cloud Stack      │
   └───────────────┘ └─────────────┘ └──────────────────┘
```

---

## **3. Deployment Options**

### **Option 1: SAP BTP (Recommended for SAP Store)**

**Best For:** SAP customers, SAP Store marketplace, enterprise SAP environments

#### **Architecture**
```yaml
Compute:
  - SAP CAP (Node.js or Java)
  - Cloud Foundry runtime
  - Auto-scaling enabled

Database:
  - SAP HANA Cloud
  - Or PostgreSQL on BTP

Storage:
  - SAP Cloud Storage
  - Object store for file uploads

Integration:
  - SAP Integration Suite
  - Direct SuccessFactors connector
  - Destination Service (for external APIs)

Authentication:
  - SAP IAS (Identity Authentication Service)
  - Single Sign-On with SAML 2.0
```

#### **Deployment Steps**

1. **Prepare Application**
```bash
# Build Docker image
docker build -t epfile-backend:latest ./backend
docker build -t epfile-frontend:latest ./frontend

# Push to BTP Container Registry
docker tag epfile-backend:latest your-btp-registry/epfile-backend:latest
docker push your-btp-registry/epfile-backend:latest
```

2. **Deploy to BTP**
```yaml
# manifest.yml (BTP Cloud Foundry)
applications:
  - name: epfile-backend
    buildpack: https://github.com/cloudfoundry/nodejs-buildpack.git
    memory: 1G
    instances: 2
    env:
      DB_HOST: ${vcap.services.postgres.credentials.host}
      DB_PASSWORD: ${vcap.services.postgres.credentials.password}
      STORAGE_TYPE: btp-cloud-storage
      SF_API_URL: ${SF_API_ENDPOINT}
    services:
      - postgres
      - redis

  - name: epfile-frontend
    buildpack: https://github.com/cloudfoundry/staticfile-buildpack.git
    memory: 512M
    instances: 2
```

3. **Connect SuccessFactors**
```bash
# Use BTP Destination Service
# Create destination for SuccessFactors API
- Name: SuccessFactors
  Type: HTTP
  URL: https://api.successfactors.com
  Authentication: OAuth2ClientCredentials
  Client ID: ${SF_CLIENT_ID}
  Client Secret: ${SF_CLIENT_SECRET}
```

#### **Configuration**
```env
# .env.btp
PLATFORM=btp
DB_TYPE=postgres
DB_HOST=btp-postgres.servicebroker.sap.hana.ondemand.com
STORAGE_ADAPTER=btp-cloud-storage
SF_DESTINATION=SuccessFactors
CACHE_ADAPTER=btp-redis
AUTH_PROVIDER=sap-ias
```

#### **Estimated Cost**
- Compute (Cloud Foundry): $300-500/month
- Database (HANA Cloud): $500-1000/month
- Storage: Pay-per-use ($0.02/GB)
- **Total: ~$1000-1500/month**

---

### **Option 2: AWS Deployment**

**Best For:** Cost-conscious enterprises, AWS-first organizations, global distribution

#### **Architecture**
```yaml
Compute:
  - ECS Fargate (serverless containers)
  - Or EC2 with auto-scaling groups
  - Application Load Balancer

Database:
  - Amazon RDS PostgreSQL
  - ElastiCache Redis

Storage:
  - Amazon S3 (file uploads)
  - CloudFront CDN

Integration:
  - AWS Secrets Manager
  - AWS EventBridge (async tasks)
  - VPC for security

Authentication:
  - Amazon Cognito
  - Or Okta/Auth0 via API Gateway
```

#### **Infrastructure as Code (Terraform)**

```hcl
# aws/main.tf

provider "aws" {
  region = "us-east-1"
}

# ECS Cluster
resource "aws_ecs_cluster" "epfile" {
  name = "epfile-cluster"
  
  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

# RDS PostgreSQL
resource "aws_db_instance" "epfile" {
  identifier     = "epfile-db"
  engine         = "postgres"
  engine_version = "15.3"
  instance_class = "db.t3.medium"
  allocated_storage = 100
  
  db_name  = "epfile"
  username = "admin"
  password = random_password.db_password.result
  
  skip_final_snapshot = false
  backup_retention_period = 30
}

# S3 for file storage
resource "aws_s3_bucket" "epfile_files" {
  bucket = "epfile-files-${data.aws_caller_identity.current.account_id}"
}

resource "aws_s3_bucket_versioning" "epfile_files" {
  bucket = aws_s3_bucket.epfile_files.id
  versioning_configuration {
    status = "Enabled"
  }
}

# ElastiCache Redis
resource "aws_elasticache_cluster" "epfile" {
  cluster_id           = "epfile-cache"
  engine               = "redis"
  node_type            = "cache.t3.micro"
  num_cache_nodes      = 2
  parameter_group_name = "default.redis7"
  port                 = 6379
  
  automatic_failover_enabled = true
}

# Load Balancer
resource "aws_lb" "epfile" {
  name               = "epfile-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id
}

# ECS Task Definition
resource "aws_ecs_task_definition" "epfile_backend" {
  family                   = "epfile-backend"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = "512"
  memory                   = "1024"

  container_definitions = jsonencode([{
    name  = "epfile-backend"
    image = "${aws_ecr_repository.epfile_backend.repository_url}:latest"
    
    portMappings = [{
      containerPort = 3001
      hostPort      = 3001
      protocol      = "tcp"
    }]
    
    environment = [
      { name = "DB_HOST", value = aws_db_instance.epfile.endpoint },
      { name = "DB_NAME", value = "epfile" },
      { name = "REDIS_URL", value = "redis://${aws_elasticache_cluster.epfile.cache_nodes[0].address}:6379" },
      { name = "S3_BUCKET", value = aws_s3_bucket.epfile_files.id },
      { name = "S3_REGION", value = "us-east-1" },
      { name = "PLATFORM", value = "aws" }
    ]
    
    secrets = [
      { name = "DB_PASSWORD", valueFrom = "${aws_secretsmanager_secret.db_password.arn}:password::" },
      { name = "JWT_SECRET", valueFrom = "${aws_secretsmanager_secret.jwt_secret.arn}:secret::" }
    ]
    
    logConfiguration = {
      logDriver = "awslogs"
      options = {
        "awslogs-group"         = aws_cloudwatch_log_group.epfile.name
        "awslogs-region"        = "us-east-1"
        "awslogs-stream-prefix" = "ecs"
      }
    }
  }])
}

# ECS Service
resource "aws_ecs_service" "epfile_backend" {
  name            = "epfile-backend-service"
  cluster         = aws_ecs_cluster.epfile.id
  task_definition = aws_ecs_task_definition.epfile_backend.arn
  desired_count   = 2
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = aws_subnet.private[*].id
    security_groups  = [aws_security_group.ecs.id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.epfile_backend.arn
    container_name   = "epfile-backend"
    container_port   = 3001
  }
}

# Auto Scaling
resource "aws_appautoscaling_target" "epfile_ecs" {
  max_capacity       = 10
  min_capacity       = 2
  resource_id        = "service/${aws_ecs_cluster.epfile.name}/${aws_ecs_service.epfile_backend.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
}

resource "aws_appautoscaling_policy" "epfile_cpu" {
  policy_name            = "epfile-cpu-scaling"
  policy_type            = "TargetTrackingScaling"
  resource_id            = aws_appautoscaling_target.epfile_ecs.resource_id
  scalable_dimension     = aws_appautoscaling_target.epfile_ecs.scalable_dimension
  service_namespace      = aws_appautoscaling_target.epfile_ecs.service_namespace

  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
    target_value = 70.0
  }
}
```

#### **Deployment Commands**

```bash
# 1. Build and push to ECR
aws ecr create-repository --repository-name epfile-backend
docker tag epfile-backend:latest [ACCOUNT_ID].dkr.ecr.us-east-1.amazonaws.com/epfile-backend:latest
docker push [ACCOUNT_ID].dkr.ecr.us-east-1.amazonaws.com/epfile-backend:latest

# 2. Deploy infrastructure
cd infrastructure/aws
terraform init
terraform plan
terraform apply

# 3. Deploy application
aws ecs update-service \
  --cluster epfile-cluster \
  --service epfile-backend-service \
  --force-new-deployment
```

#### **Configuration**
```env
# .env.aws
PLATFORM=aws
DB_TYPE=postgres
DB_HOST=epfile-db.c8xzvd8x.us-east-1.rds.amazonaws.com
DB_PORT=5432
STORAGE_ADAPTER=aws-s3
S3_BUCKET=epfile-files-12345
S3_REGION=us-east-1
REDIS_URL=redis://epfile-cache.5xz6np.0001.use1.cache.amazonaws.com:6379
CACHE_ADAPTER=redis
AUTH_PROVIDER=cognito
COGNITO_DOMAIN=epfile.auth.us-east-1.amazoncognito.com
```

#### **Estimated Cost**
- ECS Fargate: $100-200/month
- RDS PostgreSQL: $150-300/month
- S3 Storage: $0.023/GB (typical: $50-100/month)
- ElastiCache: $50-100/month
- Data Transfer: $0.09/GB (typical: $20-50/month)
- **Total: ~$400-750/month**

---

### **Option 3: Azure Deployment**

**Best For:** Microsoft-first enterprises, Azure investments, hybrid cloud

#### **Architecture**
```yaml
Compute:
  - Azure Container Instances or App Service
  - Virtual Machine Scale Sets (auto-scaling)
  - Application Gateway

Database:
  - Azure Database for PostgreSQL
  - Azure Cache for Redis

Storage:
  - Azure Blob Storage
  - Azure CDN

Integration:
  - Azure Key Vault (secrets)
  - Azure Service Bus (messaging)
  - Azure Virtual Network (security)

Authentication:
  - Azure AD (Entra ID)
  - Integration with Office 365/SharePoint
```

#### **Infrastructure as Code (Bicep)**

```bicep
// azure/main.bicep

param location string = 'eastus'
param environment string = 'prod'
param appName string = 'epfile'

// Resource Group
resource resourceGroup 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: '${appName}-${environment}-rg'
  location: location
}

// App Service Plan
resource appServicePlan 'Microsoft.Web/serverfarms@2022-03-01' = {
  name: '${appName}-asp'
  location: location
  sku: {
    name: 'P1v2'
    tier: 'PremiumV2'
    capacity: 2
  }
  kind: 'linux'
}

// Web App
resource webApp 'Microsoft.Web/sites@2022-03-01' = {
  name: '${appName}-backend-${uniqueString(resourceGroup.id)}'
  location: location
  kind: 'app,linux,container'
  properties: {
    serverFarmId: appServicePlan.id
    siteConfig: {
      linuxFxVersion: 'DOCKER|${containerRegistry.loginServer}/epfile-backend:latest'
      appSettings: [
        {
          name: 'WEBSITES_ENABLE_APP_SERVICE_STORAGE'
          value: 'false'
        }
        {
          name: 'DB_HOST'
          value: postgresServer.properties.fullyQualifiedDomainName
        }
        {
          name: 'REDIS_URL'
          value: 'redis://${redisCache.properties.hostName}:6379'
        }
        {
          name: 'STORAGE_ACCOUNT_NAME'
          value: storageAccount.name
        }
        {
          name: 'PLATFORM'
          value: 'azure'
        }
      ]
      connectionStrings: [
        {
          name: 'DefaultConnection'
          connectionString: 'Server=${postgresServer.properties.fullyQualifiedDomainName};Database=epfile;Uid=admin;Pwd=${dbPassword};'
          type: 'PostgreSQL'
        }
      ]
    }
  }
}

// PostgreSQL Database
resource postgresServer 'Microsoft.DBforPostgreSQL/servers@2017-12-01' = {
  name: '${appName}-db'
  location: location
  sku: {
    name: 'B_Gen5_2'
    tier: 'Basic'
    capacity: 2
  }
  properties: {
    createMode: 'Default'
    version: '15'
    administratorLogin: 'dbadmin'
    administratorLoginPassword: dbPassword
    storageMB: 51200
  }
}

// Blob Storage
resource storageAccount 'Microsoft.Storage/storageAccounts@2021-04-01' = {
  name: '${replace(appName, '-', '')}storage'
  location: location
  kind: 'StorageV2'
  sku: {
    name: 'Standard_GRS'
  }
  properties: {
    accessTier: 'Hot'
  }
}

// Redis Cache
resource redisCache 'Microsoft.Cache/redis@2021-06-01' = {
  name: '${appName}-cache'
  location: location
  properties: {
    sku: {
      name: 'Standard'
      family: 'C'
      capacity: 1
    }
    enableNonSslPort: false
    minimumTlsVersion: '1.2'
  }
}

// Application Insights
resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: '${appName}-insights'
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
  }
}

// Key Vault
resource keyVault 'Microsoft.KeyVault/vaults@2021-06-01-preview' = {
  name: '${appName}-kv-${uniqueString(resourceGroup.id)}'
  location: location
  properties: {
    enabledForDeployment: true
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    accessPolicies: [
      {
        tenantId: subscription().tenantId
        objectId: webApp.identity.principalId
        permissions: {
          secrets: ['get', 'list']
        }
      }
    ]
  }
}
```

#### **Deployment Commands**

```bash
# 1. Build and push to ACR
az acr create --resource-group epfile-rg --name epfileacr --sku Basic
az acr build --registry epfileacr --image epfile-backend:latest ./backend

# 2. Deploy infrastructure
az deployment group create \
  --resource-group epfile-rg \
  --template-file azure/main.bicep \
  --parameters location=eastus environment=prod

# 3. Deploy application
az webapp deployment container config \
  --name epfile-backend \
  --resource-group epfile-rg \
  --docker-custom-image-name epfileacr.azurecr.io/epfile-backend:latest
```

#### **Configuration**
```env
# .env.azure
PLATFORM=azure
DB_TYPE=postgres
DB_HOST=epfile-db.postgres.database.azure.com
DB_USER=admin@epfile-db
STORAGE_ADAPTER=azure-blob
STORAGE_ACCOUNT=epfilestorage
STORAGE_CONTAINER=epfile-files
REDIS_URL=redis://epfile-cache.redis.cache.windows.net:6379
CACHE_ADAPTER=redis
AUTH_PROVIDER=azure-ad
AZURE_AD_TENANT=common
```

#### **Estimated Cost**
- App Service (P1v2): $150-200/month
- PostgreSQL (General Purpose): $200-300/month
- Blob Storage: $0.0184/GB (typical: $30-60/month)
- Redis Cache: $100-150/month
- Data Transfer: $0.087/GB (typical: $20-50/month)
- **Total: ~$550-800/month**

---

## **4. Cloud Abstraction Patterns**

### **Storage Adapter Pattern**

```typescript
// src/common/storage/storage.interface.ts

export interface IStorageProvider {
  uploadFile(bucket: string, key: string, file: Buffer): Promise<string>;
  downloadFile(bucket: string, key: string): Promise<Buffer>;
  deleteFile(bucket: string, key: string): Promise<void>;
  getPresignedUrl(bucket: string, key: string, expirySeconds: number): Promise<string>;
  listFiles(bucket: string, prefix: string): Promise<string[]>;
}

// src/common/storage/aws-s3.provider.ts
import { S3Client, PutObjectCommand, GetObjectCommand, DeleteObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
import { IStorageProvider } from "./storage.interface";

export class AwsS3Provider implements IStorageProvider {
  private s3Client: S3Client;

  constructor() {
    this.s3Client = new S3Client({ region: process.env.AWS_REGION });
  }

  async uploadFile(bucket: string, key: string, file: Buffer): Promise<string> {
    const command = new PutObjectCommand({
      Bucket: bucket,
      Key: key,
      Body: file,
    });
    await this.s3Client.send(command);
    return `s3://${bucket}/${key}`;
  }

  async downloadFile(bucket: string, key: string): Promise<Buffer> {
    const command = new GetObjectCommand({ Bucket: bucket, Key: key });
    const response = await this.s3Client.send(command);
    return Buffer.from(await response.Body?.transformToByteArray() || []);
  }

  async getPresignedUrl(bucket: string, key: string, expirySeconds: number): Promise<string> {
    const command = new GetObjectCommand({ Bucket: bucket, Key: key });
    return getSignedUrl(this.s3Client, command, { expiresIn: expirySeconds });
  }

  async deleteFile(bucket: string, key: string): Promise<void> {
    const command = new DeleteObjectCommand({ Bucket: bucket, Key: key });
    await this.s3Client.send(command);
  }

  async listFiles(bucket: string, prefix: string): Promise<string[]> {
    // Implementation
    return [];
  }
}

// src/common/storage/azure-blob.provider.ts
import { BlobServiceClient } from "@azure/storage-blob";
import { IStorageProvider } from "./storage.interface";

export class AzureBlobProvider implements IStorageProvider {
  private blobServiceClient: BlobServiceClient;

  constructor() {
    this.blobServiceClient = BlobServiceClient.fromConnectionString(
      process.env.AZURE_STORAGE_CONNECTION_STRING!
    );
  }

  async uploadFile(bucket: string, key: string, file: Buffer): Promise<string> {
    const containerClient = this.blobServiceClient.getContainerClient(bucket);
    const blockBlobClient = containerClient.getBlockBlobClient(key);
    await blockBlobClient.upload(file, file.length);
    return blockBlobClient.url;
  }

  async downloadFile(bucket: string, key: string): Promise<Buffer> {
    const containerClient = this.blobServiceClient.getContainerClient(bucket);
    const blockBlobClient = containerClient.getBlockBlobClient(key);
    const downloadBlockBlobResponse = await blockBlobClient.download();
    return Buffer.from(await downloadBlockBlobResponse.blobBody as any);
  }

  async getPresignedUrl(bucket: string, key: string, expirySeconds: number): Promise<string> {
    const containerClient = this.blobServiceClient.getContainerClient(bucket);
    const blockBlobClient = containerClient.getBlockBlobClient(key);
    // Azure implementation for presigned URL
    return blockBlobClient.url;
  }

  async deleteFile(bucket: string, key: string): Promise<void> {
    const containerClient = this.blobServiceClient.getContainerClient(bucket);
    const blockBlobClient = containerClient.getBlockBlobClient(key);
    await blockBlobClient.delete();
  }

  async listFiles(bucket: string, prefix: string): Promise<string[]> {
    // Implementation
    return [];
  }
}

// src/common/storage/storage.factory.ts
export class StorageFactory {
  static createProvider(platform: string): IStorageProvider {
    switch (platform) {
      case 'aws':
        return new AwsS3Provider();
      case 'azure':
        return new AzureBlobProvider();
      case 'btp':
        return new BtpCloudStorageProvider();
      default:
        throw new Error(`Unsupported storage platform: ${platform}`);
    }
  }
}
```

### **Usage in Service**

```typescript
// src/modules/files/files.service.ts

import { Injectable } from '@nestjs/common';
import { StorageFactory } from '../../common/storage/storage.factory';
import { IStorageProvider } from '../../common/storage/storage.interface';

@Injectable()
export class FilesService {
  private storageProvider: IStorageProvider;

  constructor() {
    this.storageProvider = StorageFactory.createProvider(process.env.PLATFORM);
  }

  async uploadFile(file: Express.Multer.File, employeeId: string): Promise<any> {
    const fileName = `${employeeId}/${Date.now()}-${file.originalname}`;
    const url = await this.storageProvider.uploadFile(
      process.env.STORAGE_BUCKET,
      fileName,
      file.buffer
    );
    return { url, fileName };
  }

  async downloadFile(fileName: string): Promise<Buffer> {
    return this.storageProvider.downloadFile(
      process.env.STORAGE_BUCKET,
      fileName
    );
  }

  async getDownloadUrl(fileName: string): Promise<string> {
    return this.storageProvider.getPresignedUrl(
      process.env.STORAGE_BUCKET,
      fileName,
      3600 // 1 hour expiry
    );
  }
}
```

---

## **5. Configuration Management**

### **Environment-Based Configuration**

```yaml
# Directory structure
config/
├── base.config.ts          # Common settings
├── aws.config.ts           # AWS-specific
├── azure.config.ts         # Azure-specific
├── btp.config.ts           # BTP-specific
└── .env.example            # Example variables
```

### **Configuration Service**

```typescript
// src/config/config.service.ts

import { Injectable } from '@nestjs/common';

interface CloudConfig {
  platform: 'aws' | 'azure' | 'btp';
  database: {
    host: string;
    port: number;
    username: string;
    password: string;
    database: string;
  };
  storage: {
    bucket: string;
    region?: string;
    endpoint?: string;
  };
  cache: {
    url: string;
  };
  auth: {
    provider: string;
    issuer: string;
    clientId: string;
  };
}

@Injectable()
export class ConfigService {
  private config: CloudConfig;

  constructor() {
    this.config = this.loadConfig();
  }

  private loadConfig(): CloudConfig {
    const platform = process.env.PLATFORM as any;

    return {
      platform,
      database: {
        host: process.env.DB_HOST!,
        port: parseInt(process.env.DB_PORT || '5432'),
        username: process.env.DB_USER!,
        password: process.env.DB_PASSWORD!,
        database: process.env.DB_NAME || 'epfile',
      },
      storage: {
        bucket: process.env.STORAGE_BUCKET!,
        region: process.env.STORAGE_REGION,
        endpoint: process.env.STORAGE_ENDPOINT,
      },
      cache: {
        url: process.env.REDIS_URL!,
      },
      auth: {
        provider: process.env.AUTH_PROVIDER!,
        issuer: process.env.AUTH_ISSUER!,
        clientId: process.env.AUTH_CLIENT_ID!,
      },
    };
  }

  getConfig(): CloudConfig {
    return this.config;
  }

  getPlatform(): string {
    return this.config.platform;
  }
}
```

---

## **6. Switching Between Clouds**

### **Migration Checklist**

#### **BTP → AWS**

- [ ] Update environment variables
- [ ] Deploy infrastructure using Terraform
- [ ] Migrate database (using `pg_dump` and `pg_restore`)
- [ ] Migrate files from BTP Cloud Storage to S3
- [ ] Update SuccessFactors API endpoints
- [ ] Update authentication provider
- [ ] Run smoke tests
- [ ] Update DNS/load balancer
- [ ] Monitor for 24-48 hours

**Timeline:** 2-3 weeks

#### **AWS → Azure**

- [ ] Update environment variables
- [ ] Deploy infrastructure using Bicep
- [ ] Migrate database to Azure Database for PostgreSQL
- [ ] Migrate files from S3 to Blob Storage
- [ ] Update authentication to Azure AD
- [ ] Update SuccessFactors credentials
- [ ] Run integration tests
- [ ] Implement Azure-specific monitoring
- [ ] Cutover and rollback plan

**Timeline:** 2-3 weeks

#### **BTP ↔ On-Premises**

- [ ] Set up Kubernetes cluster
- [ ] Deploy helm charts
- [ ] Install and configure databases
- [ ] Set up networking and security
- [ ] Migrate data
- [ ] Configure backup and disaster recovery
- [ ] Test failover scenarios

**Timeline:** 4-6 weeks

### **Automated Migration Script**

```bash
#!/bin/bash
# scripts/migrate-cloud.sh

set -e

SOURCE_CLOUD=$1
TARGET_CLOUD=$2

echo "Starting migration from $SOURCE_CLOUD to $TARGET_CLOUD..."

# 1. Backup current state
echo "Creating backup..."
./scripts/backup-database.sh $SOURCE_CLOUD
./scripts/backup-storage.sh $SOURCE_CLOUD

# 2. Export data
echo "Exporting data..."
pg_dump $SOURCE_CLOUD_DB_URL > backup/database.sql

# 3. Migrate storage
echo "Migrating files..."
./scripts/migrate-files.sh $SOURCE_CLOUD $TARGET_CLOUD

# 4. Deploy to new cloud
echo "Deploying to $TARGET_CLOUD..."
export PLATFORM=$TARGET_CLOUD
source .env.$TARGET_CLOUD

if [ "$TARGET_CLOUD" == "aws" ]; then
  cd infrastructure/aws && terraform apply -auto-approve
elif [ "$TARGET_CLOUD" == "azure" ]; then
  az deployment group create --template-file azure/main.bicep
elif [ "$TARGET_CLOUD" == "btp" ]; then
  cf push
fi

# 5. Restore data
echo "Restoring data..."
psql $TARGET_CLOUD_DB_URL < backup/database.sql

# 6. Run tests
echo "Running tests..."
npm test

echo "Migration complete!"
```

---

## **7. Cost Comparison**

### **Monthly Cost Estimate (Standard Setup)**

| Component | BTP | AWS | Azure | On-Prem |
|-----------|-----|-----|-------|---------|
| Compute | $300-500 | $100-200 | $150-200 | $500-1000 |
| Database | $500-1000 | $150-300 | $200-300 | $200-400 |
| Storage | $50-100 | $50-100 | $30-60 | $100-200 |
| Cache | Included | $50-100 | $100-150 | $50-100 |
| Networking | Included | $20-50 | $20-50 | $50-100 |
| Support | Included | Optional | Included | N/A |
| **Total** | **$850-1600** | **$370-750** | **$500-810** | **$900-1800** |

---

## **8. Best Practices**

### **General Guidelines**

1. **Always use Infrastructure as Code**
   - Version control all infrastructure
   - Reproducible deployments
   - Easy rollback

2. **Implement Cloud-Specific Secrets**
   ```env
   # Don't hardcode secrets
   DB_PASSWORD=${vault:db-password}
   JWT_SECRET=${vault:jwt-secret}
   SF_API_KEY=${vault:sf-api-key}
   ```

3. **Monitoring and Logging**
   - Centralized logging (CloudWatch, Azure Monitor, etc.)
   - APM tools for performance tracking
   - Alerts for critical metrics

4. **Backup and Disaster Recovery**
   - Daily automated backups
   - Test restore procedures
   - Multi-region replication (optional)

5. **Security**
   - Encryption in transit (TLS 1.3)
   - Encryption at rest (AES-256)
   - Network segmentation (VPC/VNet)
   - Regular security audits

---

## **9. Decision Matrix**

### **When to Choose Each Cloud?**

| Scenario | Recommendation | Reason |
|----------|----------------|--------|
| **SAP Store Launch** | **BTP** | Native SAP integration, marketplace credibility |
| **Cost-Conscious (Global)** | **AWS** | Cheapest, global infrastructure |
| **Enterprise Microsoft Shop** | **Azure** | Integration with Office 365, Teams, SharePoint |
| **Existing AWS Investment** | **AWS** | Leverage existing infrastructure |
| **Existing Azure Investment** | **Azure** | Leverage existing infrastructure |
| **On-Premises Mandate** | **Kubernetes** | Maximum control, meets compliance |
| **Multi-Cloud Strategy** | **All** | Deploy simultaneously, avoid vendor lock-in |

---

## **10. Implementation Timeline**

### **Phase 1: Foundation (Weeks 1-4)**
- [ ] Design cloud-agnostic architecture
- [ ] Create abstraction layers
- [ ] Set up Terraform/IaC templates
- [ ] Document configurations

### **Phase 2: Primary Deployment (Weeks 5-8)**
- [ ] Deploy to BTP (SAP Store)
- [ ] Configure SuccessFactors integration
- [ ] Run UAT
- [ ] Launch to production

### **Phase 3: Multi-Cloud Support (Weeks 9-16)**
- [ ] Deploy to AWS template
- [ ] Deploy to Azure template
- [ ] Create migration scripts
- [ ] Document switching procedures

### **Phase 4: Optimization (Weeks 17+)**
- [ ] Cost optimization
- [ ] Performance tuning
- [ ] Security hardening
- [ ] Continuous monitoring

---

## **11. Support & Maintenance**

### **Cloud-Specific Support Contacts**

**SAP BTP Support:**
- Portal: https://support.sap.com
- Severity Levels: P1 (4 hours), P2 (8 hours), P3 (24 hours)
- License: Included in subscription

**AWS Support:**
- Portal: https://console.aws.amazon.com/support
- Plans: Basic (free), Developer ($29+), Business ($100+), Enterprise (custom)

**Azure Support:**
- Portal: https://portal.azure.com
- Plans: Basic (free), Developer ($29+), Standard ($100+), Professional Direct (custom)

---

## **Conclusion**

ePFile's cloud-agnostic architecture ensures:
- ✅ Flexibility to choose the right cloud for each customer
- ✅ Minimal switching costs ($0 code, $10-50K infrastructure)
- ✅ Future-proof against cloud-specific lock-in
- ✅ Competitive advantage in multi-cloud market
- ✅ Strong SAP Store positioning with BTP as default

**Start with BTP for SAP Store credibility, but maintain flexibility for customer choice.**
