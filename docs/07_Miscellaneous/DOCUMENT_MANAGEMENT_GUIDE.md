# Document Management Guide for ePFile

**Comprehensive Strategy for Enterprise Document Management**  
**Last Updated:** January 21, 2026

---

## **Table of Contents**

1. [Document Management Overview](#overview)
2. [Core Document Management Features](#core-features)
3. [Document Lifecycle Management](#lifecycle)
4. [Storage Architecture](#storage)
5. [Organization & Categorization](#organization)
6. [Version Control](#versioning)
7. [Access Control & Permissions](#permissions)
8. [Document Retention & Compliance](#retention)
9. [Search & Retrieval](#search)
10. [Implementation Roadmap](#roadmap)

---

## **Document Management Overview**

Your ePFile system is fundamentally a **Document Management System (DMS)** designed for enterprise HR. Unlike generic file storage, DMS requires:

- **Structured organization** (documents belong to employees)
- **Metadata management** (document type, expiry, category)
- **Version control** (track changes and revisions)
- **Access control** (who can see what)
- **Compliance tracking** (audit trails, retention policies)
- **Intelligent retrieval** (search, categorization)

### **ePFile as a DMS**

```
Traditional File Storage (e.g., Dropbox, OneDrive)
├─ Generic file folders
├─ No context about files
├─ Basic sharing
└─ Limited compliance features

ePFile Document Management System
├─ Files linked to employees
├─ Rich metadata and categorization
├─ Smart permissions based on org hierarchy
├─ Automatic expiry tracking
├─ Compliance and retention policies
├─ Audit trails for every action
└─ Intelligent document discovery
```

---

## **Core Document Management Features**

### **1. Document Upload & Ingestion**

```typescript
// Backend: src/modules/files/files.service.ts

interface DocumentUploadRequest {
  employeeId: string;
  documentType: 'PASSPORT' | 'VISA' | 'OFFER_LETTER' | 'CERTIFICATION';
  category: 'IDENTIFICATION' | 'EMPLOYMENT' | 'PERFORMANCE' | 'COMPLIANCE';
  expiryDate?: Date;  // Optional for documents that expire
  tags?: string[];
  file: Express.Multer.File;
}

interface DocumentMetadata {
  id: string;
  fileKey: string;  // S3 key
  fileName: string;
  fileSize: number;
  fileType: string;
  mimeType: string;
  documentType: string;
  category: string;
  employeeId: string;
  uploadedBy: string;
  uploadedAt: Date;
  expiryDate?: Date;
  daysUntilExpiry?: number;
  isExpired: boolean;
  tags: string[];
  version: number;
  isLatestVersion: boolean;
}

@Injectable()
export class FilesService {
  constructor(
    private s3Service: S3Service,
    private filesRepository: Repository<File>,
    private auditService: AuditService,
    private searchService: SearchService,
  ) {}

  async uploadDocument(
    request: DocumentUploadRequest,
    uploadedBy: string,
  ): Promise<DocumentMetadata> {
    // 1. Validate file size and type
    this.validateFile(request.file);

    // 2. Generate S3 key
    const s3Key = this.generateS3Key(request);
    
    // 3. Upload to S3 with encryption
    await this.s3Service.uploadFile(
      s3Key,
      request.file.buffer,
      {
        contentType: request.file.mimetype,
        metadata: {
          employeeId: request.employeeId,
          documentType: request.documentType,
        },
      },
    );

    // 4. Create database record
    const fileRecord = await this.filesRepository.save({
      employeeId: request.employeeId,
      fileName: request.file.originalname,
      fileKey: s3Key,
      fileSize: request.file.size,
      fileType: request.file.mimetype,
      documentType: request.documentType,
      category: request.category,
      expiryDate: request.expiryDate,
      tags: request.tags || [],
      uploadedBy: uploadedBy,
      version: 1,
      isLatestVersion: true,
    });

    // 5. Index for search
    await this.searchService.indexDocument(fileRecord);

    // 6. Log audit trail
    await this.auditService.log({
      action: 'DOCUMENT_UPLOADED',
      entityType: 'FILE',
      entityId: fileRecord.id,
      userId: uploadedBy,
      changes: {
        documentType: request.documentType,
        category: request.category,
        fileName: request.file.originalname,
      },
    });

    return this.mapToMetadata(fileRecord);
  }

  private generateS3Key(request: DocumentUploadRequest): string {
    // Structure: company/{companyId}/employees/{employeeId}/{category}/{timestamp}-{filename}
    // This enables efficient filtering and organization at storage layer
    const timestamp = Date.now();
    const fileName = `${timestamp}-${request.file.originalname}`;
    
    return `documents/employees/${request.employeeId}/${request.category}/${fileName}`;
  }

  private validateFile(file: Express.Multer.File): void {
    const MAX_FILE_SIZE = 50 * 1024 * 1024; // 50MB
    const ALLOWED_TYPES = [
      'application/pdf',
      'application/msword',
      'application/vnd.openxmlformats-officedocument.wordprocessingml.document',
      'application/vnd.ms-excel',
      'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',
      'image/jpeg',
      'image/png',
    ];

    if (file.size > MAX_FILE_SIZE) {
      throw new BadRequestException(`File exceeds maximum size of 50MB`);
    }

    if (!ALLOWED_TYPES.includes(file.mimetype)) {
      throw new BadRequestException(`File type not allowed`);
    }
  }
}
```

### **2. Document Organization & Categorization**

```typescript
// Document Categories in ePFile

enum DocumentCategory {
  IDENTIFICATION = 'IDENTIFICATION',      // Passport, License, ID Card
  EMPLOYMENT = 'EMPLOYMENT',              // Offer, Contract, Promotion
  PERFORMANCE = 'PERFORMANCE',            // Reviews, Appraisals
  COMPLIANCE = 'COMPLIANCE',              // I9, Background Check
  TRAINING = 'TRAINING',                  // Certificates, Completion
  PERSONAL = 'PERSONAL',                  // Benefits, Emergency Contact
  SEPARATION = 'SEPARATION',              // Exit Interview, Settlement
  OTHER = 'OTHER',
}

enum DocumentType {
  // Identification
  PASSPORT = 'PASSPORT',
  DRIVER_LICENSE = 'DRIVER_LICENSE',
  NATIONAL_ID = 'NATIONAL_ID',
  VISA = 'VISA',
  
  // Employment
  OFFER_LETTER = 'OFFER_LETTER',
  EMPLOYMENT_CONTRACT = 'EMPLOYMENT_CONTRACT',
  PROMOTION_LETTER = 'PROMOTION_LETTER',
  
  // Performance
  ANNUAL_REVIEW = 'ANNUAL_REVIEW',
  PERFORMANCE_APPRAISAL = 'PERFORMANCE_APPRAISAL',
  DEVELOPMENT_PLAN = 'DEVELOPMENT_PLAN',
  
  // Compliance
  I9_VERIFICATION = 'I9_VERIFICATION',
  BACKGROUND_CHECK = 'BACKGROUND_CHECK',
  CERTIFICATION = 'CERTIFICATION',
  
  // And so on...
}

// Database Schema
CREATE TABLE documents (
  id UUID PRIMARY KEY,
  employee_id UUID REFERENCES employees(id),
  company_id UUID REFERENCES companies(id),
  file_name VARCHAR(255),
  file_key VARCHAR(500),  -- S3 key
  file_size BIGINT,
  file_type VARCHAR(50),  -- MIME type
  category VARCHAR(50),   -- IDENTIFICATION, EMPLOYMENT, etc.
  document_type VARCHAR(100),  -- PASSPORT, VISA, etc.
  
  -- Metadata
  description TEXT,
  tags TEXT[],
  expiryDate DATE,
  isExpired BOOLEAN GENERATED ALWAYS AS (expiryDate < NOW()) STORED,
  
  -- Lifecycle
  uploadedBy UUID REFERENCES users(id),
  uploadedAt TIMESTAMP,
  deletedAt TIMESTAMP,  -- Soft delete
  
  -- Versioning
  version INT DEFAULT 1,
  isLatestVersion BOOLEAN DEFAULT true,
  
  -- Encryption & Security
  isEncrypted BOOLEAN DEFAULT true,
  encryptionMethod VARCHAR(50),
  
  -- Compliance
  retentionDate DATE,
  isArchived BOOLEAN DEFAULT false,
  
  INDEX idx_employee_id (employee_id),
  INDEX idx_category (category),
  INDEX idx_document_type (document_type),
  INDEX idx_expiry_date (expiryDate),
  INDEX idx_uploaded_at (uploadedAt),
  INDEX idx_deleted_at (deletedAt)
);

// Display Structure in Frontend

const DocumentBrowser = () => {
  return (
    <div className="document-browser">
      <Sidebar>
        {/* Categories as folders */}
        <Section title="Identification Documents">
          <Item>Passport</Item>
          <Item>Visa</Item>
          <Item>Driver License</Item>
        </Section>
        
        <Section title="Employment Documents">
          <Item>Offer Letter</Item>
          <Item>Employment Contract</Item>
          <Item>Promotion Letters</Item>
        </Section>
        
        <Section title="Performance & Development">
          <Item>Annual Reviews</Item>
          <Item>Development Plans</Item>
        </Section>
        
        <Section title="Compliance">
          <Item>I9 Verification</Item>
          <Item>Background Check</Item>
          <Item>Certifications</Item>
        </Section>
        
        <Section title="Smart Views">
          <Item>Expiring Soon</Item>
          <Item>Recently Uploaded</Item>
          <Item>Requires Attention</Item>
        </Section>
      </Sidebar>
      
      <MainContent>
        {/* Show documents for selected category */}
        <DocumentList 
          documents={selectedDocuments}
          columns={['Name', 'Type', 'Uploaded', 'Expires', 'Actions']}
        />
      </MainContent>
    </div>
  );
};
```

---

## **Document Lifecycle Management**

### **Document States & Transitions**

```
┌─────────────┐
│   UPLOADED  │  Initial state - Document received
└──────┬──────┘
       │
       ↓
┌──────────────────┐
│  PENDING_REVIEW  │  Awaiting approval (optional)
└──────┬──────────┘
       │
       ├─ APPROVED ─→ ACTIVE
       │
       └─ REJECTED ─→ REJECTED (end state)

┌──────────┐
│  ACTIVE  │  Active and accessible
└──────┬───┘
       │
       ├─ EXPIRING_SOON (30 days before expiry)
       ├─ EXPIRED (past expiry date)
       ├─ ARCHIVED (old but retained)
       └─ DELETED (soft delete)

┌──────────────┐
│   SCHEDULED  │  Awaiting future activation
│  FOR DELETE  │  (Retention policy)
└──────────────┘
```

### **Implementation**

```typescript
// src/modules/files/entities/document-lifecycle.entity.ts

enum DocumentState {
  UPLOADED = 'UPLOADED',
  PENDING_REVIEW = 'PENDING_REVIEW',
  APPROVED = 'APPROVED',
  ACTIVE = 'ACTIVE',
  EXPIRING_SOON = 'EXPIRING_SOON',
  EXPIRED = 'EXPIRED',
  ARCHIVED = 'ARCHIVED',
  SCHEDULED_FOR_DELETE = 'SCHEDULED_FOR_DELETE',
  DELETED = 'DELETED',
  REJECTED = 'REJECTED',
}

@Injectable()
export class DocumentLifecycleService {
  constructor(
    private documentsRepository: Repository<Document>,
    private notificationService: NotificationService,
    private auditService: AuditService,
  ) {}

  // Cron job: Run every day at 2 AM
  @Cron('0 2 * * *')
  async updateDocumentStates(): Promise<void> {
    // 1. Mark expiring documents (30 days before expiry)
    const expiringDocuments = await this.documentsRepository.find({
      where: {
        expiryDate: Between(
          addDays(new Date(), 30),
          new Date(),
        ),
        state: DocumentState.ACTIVE,
      },
    });

    for (const doc of expiringDocuments) {
      await this.transitionDocumentState(
        doc.id,
        DocumentState.EXPIRING_SOON,
      );
      
      // Notify employee and manager
      await this.notificationService.notifyDocumentExpiring(doc);
    }

    // 2. Mark expired documents
    const expiredDocuments = await this.documentsRepository.find({
      where: {
        expiryDate: LessThan(new Date()),
        state: Not(In([
          DocumentState.EXPIRED,
          DocumentState.DELETED,
          DocumentState.ARCHIVED,
        ])),
      },
    });

    for (const doc of expiredDocuments) {
      await this.transitionDocumentState(doc.id, DocumentState.EXPIRED);
      await this.notificationService.notifyDocumentExpired(doc);
    }

    // 3. Archive old documents (12 months)
    const oldDocuments = await this.documentsRepository.find({
      where: {
        uploadedAt: LessThan(subMonths(new Date(), 12)),
        state: DocumentState.ACTIVE,
        isArchived: false,
      },
    });

    for (const doc of oldDocuments) {
      await this.archiveDocument(doc.id);
    }

    // 4. Delete scheduled documents
    const scheduledForDelete = await this.documentsRepository.find({
      where: {
        deletedAt: LessThan(new Date()),
        state: DocumentState.SCHEDULED_FOR_DELETE,
      },
    });

    for (const doc of scheduledForDelete) {
      await this.permanentlyDeleteDocument(doc.id);
    }
  }

  async transitionDocumentState(
    documentId: string,
    newState: DocumentState,
  ): Promise<void> {
    const document = await this.documentsRepository.findOne(documentId);
    
    const oldState = document.state;
    document.state = newState;
    document.stateChangedAt = new Date();
    
    await this.documentsRepository.save(document);

    // Audit log
    await this.auditService.log({
      action: 'DOCUMENT_STATE_CHANGED',
      entityType: 'DOCUMENT',
      entityId: documentId,
      changes: { oldState, newState },
    });
  }

  async archiveDocument(documentId: string): Promise<void> {
    const document = await this.documentsRepository.findOne(documentId);
    
    // Move to archive storage (cheaper tier)
    await this.s3Service.copyToArchiveStorage(document.fileKey);
    
    document.isArchived = true;
    document.state = DocumentState.ARCHIVED;
    
    await this.documentsRepository.save(document);
  }

  async deleteDocument(documentId: string, deletedBy: string): Promise<void> {
    const document = await this.documentsRepository.findOne(documentId);
    
    // Schedule for deletion after retention period (90 days)
    document.deletedAt = new Date();
    document.deletedBy = deletedBy;
    document.state = DocumentState.SCHEDULED_FOR_DELETE;
    document.scheduledPermanentDeletionAt = addDays(new Date(), 90);
    
    await this.documentsRepository.save(document);

    // Soft delete from search index
    await this.searchService.softDeleteDocument(documentId);

    // Audit log
    await this.auditService.log({
      action: 'DOCUMENT_SOFT_DELETED',
      entityType: 'DOCUMENT',
      entityId: documentId,
      userId: deletedBy,
      changes: { deletedAt: new Date() },
    });
  }

  async permanentlyDeleteDocument(documentId: string): Promise<void> {
    const document = await this.documentsRepository.findOne(documentId);
    
    // Delete from S3
    await this.s3Service.deleteFile(document.fileKey);
    
    // Delete from database
    await this.documentsRepository.remove(document);

    // Remove from search index
    await this.searchService.deleteDocument(documentId);

    // Audit log
    await this.auditService.log({
      action: 'DOCUMENT_PERMANENTLY_DELETED',
      entityType: 'DOCUMENT',
      entityId: documentId,
    });
  }
}
```

---

## **Storage Architecture**

### **S3 Storage Structure**

```
s3://your-bucket/
├── documents/
│   └── employees/
│       ├── {employee-id-1}/
│       │   ├── IDENTIFICATION/
│       │   │   ├── 1704067200000-passport.pdf
│       │   │   └── 1704153600000-visa.pdf
│       │   ├── EMPLOYMENT/
│       │   │   ├── 1704240000000-offer-letter.pdf
│       │   │   └── 1704326400000-employment-contract.pdf
│       │   ├── PERFORMANCE/
│       │   │   └── 1704412800000-annual-review.pdf
│       │   └── COMPLIANCE/
│       │       └── 1704499200000-certification.pdf
│       │
│       └── {employee-id-2}/
│           └── ... (same structure)
│
├── archive/
│   └── employees/
│       └── {old documents after 12 months}
│
└── temp/
    └── {temporary files, cleared after 24 hours}
```

### **S3 Lifecycle Policies**

```json
{
  "Rules": [
    {
      "Id": "ArchiveOldDocuments",
      "Status": "Enabled",
      "Filter": { "Prefix": "documents/" },
      "Transitions": [
        {
          "Days": 365,
          "StorageClass": "GLACIER"  // Cheaper for long-term
        }
      ]
    },
    {
      "Id": "DeleteScheduledDocuments",
      "Status": "Enabled",
      "Filter": {
        "Tag": { "Key": "scheduled-for-delete", "Value": "true" }
      },
      "Expiration": { "Days": 90 }
    },
    {
      "Id": "CleanupTempFiles",
      "Status": "Enabled",
      "Filter": { "Prefix": "temp/" },
      "Expiration": { "Days": 1 }
    }
  ]
}
```

### **Database Integration**

```typescript
// Abstraction layer for storage operations

interface StorageProvider {
  uploadFile(key: string, buffer: Buffer, options: UploadOptions): Promise<string>;
  downloadFile(key: string): Promise<Buffer>;
  deleteFile(key: string): Promise<void>;
  getPresignedUrl(key: string, expirySeconds: number): Promise<string>;
  copyToArchive(sourceKey: string): Promise<string>;
}

@Injectable()
export class S3Service implements StorageProvider {
  private s3Client: S3Client;

  async uploadFile(
    key: string,
    buffer: Buffer,
    options: UploadOptions,
  ): Promise<string> {
    await this.s3Client.send(
      new PutObjectCommand({
        Bucket: process.env.AWS_S3_BUCKET,
        Key: key,
        Body: buffer,
        ServerSideEncryption: 'AES256',
        Metadata: {
          'uploaded-at': new Date().toISOString(),
          ...options.metadata,
        },
      }),
    );

    return `s3://${process.env.AWS_S3_BUCKET}/${key}`;
  }

  async getPresignedUrl(key: string, expirySeconds: number): Promise<string> {
    return getSignedUrl(
      this.s3Client,
      new GetObjectCommand({
        Bucket: process.env.AWS_S3_BUCKET,
        Key: key,
      }),
      { expiresIn: expirySeconds },
    );
  }
}
```

---

## **Version Control**

### **Document Versioning Strategy**

```typescript
// When a document is updated, create a new version

CREATE TABLE document_versions (
  id UUID PRIMARY KEY,
  document_id UUID REFERENCES documents(id),
  version INT,
  file_key VARCHAR(500),  -- S3 key for this version
  file_size BIGINT,
  uploaded_by UUID REFERENCES users(id),
  uploaded_at TIMESTAMP,
  change_description TEXT,
  is_latest_version BOOLEAN,
  UNIQUE(document_id, version)
);

@Injectable()
export class DocumentVersionService {
  async createNewVersion(
    documentId: string,
    newFile: Express.Multer.File,
    changeDescription: string,
    uploadedBy: string,
  ): Promise<void> {
    // 1. Get current document
    const document = await this.documentsRepository.findOne(documentId);

    // 2. Mark old version as not latest
    const oldVersion = await this.versionsRepository.findOne({
      where: { documentId, isLatestVersion: true },
    });
    oldVersion.isLatestVersion = false;
    await this.versionsRepository.save(oldVersion);

    // 3. Upload new file to S3
    const newS3Key = `${document.fileKey.substring(0, document.fileKey.lastIndexOf('/'))}/v${document.version + 1}-${newFile.originalname}`;
    await this.s3Service.uploadFile(newS3Key, newFile.buffer);

    // 4. Create new version record
    const newVersion = await this.versionsRepository.create({
      documentId,
      version: document.version + 1,
      fileKey: newS3Key,
      fileSize: newFile.size,
      uploadedBy,
      uploadedAt: new Date(),
      changeDescription,
      isLatestVersion: true,
    });

    // 5. Update main document
    document.version = newVersion.version;
    document.fileKey = newS3Key;
    document.fileSize = newFile.size;
    document.uploadedAt = new Date();
    await this.documentsRepository.save(document);

    // 6. Audit log
    await this.auditService.log({
      action: 'DOCUMENT_VERSIONED',
      entityType: 'DOCUMENT',
      entityId: documentId,
      userId: uploadedBy,
      changes: {
        newVersion: newVersion.version,
        changeDescription,
      },
    });
  }

  async restoreVersion(documentId: string, versionNumber: int): Promise<void> {
    // Restore an older version by creating a new version
    const oldVersion = await this.versionsRepository.findOne({
      where: { documentId, version: versionNumber },
    });

    // Copy old file to new key
    const restoredKey = await this.s3Service.copyObject(oldVersion.fileKey);

    // Create new version with restored content
    await this.createVersionRecord({
      documentId,
      fileKey: restoredKey,
      changeDescription: `Restored from version ${versionNumber}`,
    });
  }

  async getVersionHistory(documentId: string): Promise<DocumentVersion[]> {
    return this.versionsRepository.find({
      where: { documentId },
      order: { version: 'DESC' },
    });
  }
}
```

---

## **Access Control & Permissions**

### **Role-Based Document Access**

```typescript
enum DocumentPermission {
  VIEW = 'VIEW',
  DOWNLOAD = 'DOWNLOAD',
  EDIT = 'EDIT',
  DELETE = 'DELETE',
  SHARE = 'SHARE',
  APPROVE = 'APPROVE',
}

// Default permissions by role
const RoleDocumentPermissions = {
  EMPLOYEE: {
    // Can access own documents
    canViewOwnDocuments: true,
    canDownloadOwnDocuments: true,
    canUploadToOwnProfile: true,
    canDeleteOwnDocuments: false,  // Must go through HR
  },
  
  MANAGER: {
    // Can access team documents
    canViewTeamDocuments: true,
    canDownloadTeamDocuments: true,
    canApproveDocumentUploads: true,
    canRequestDocuments: true,
    canViewTeamExpiredDocuments: true,
  },
  
  HR_ADMIN: {
    // Can access all documents for company
    canViewAllDocuments: true,
    canDownloadAllDocuments: true,
    canApproveDocumentUploads: true,
    canDeleteDocuments: true,
    canManageRetentionPolicies: true,
    canExportDocuments: true,
    canViewAuditLogs: true,
  },
  
  SYSTEM_ADMIN: {
    // Full access to everything
    canPerformAllActions: true,
  },
};

// Fine-grained permissions table
CREATE TABLE document_permissions (
  id UUID PRIMARY KEY,
  document_id UUID REFERENCES documents(id),
  user_id UUID REFERENCES users(id),
  permission_type VARCHAR(50),  -- VIEW, DOWNLOAD, EDIT, DELETE, SHARE
  granted_by UUID REFERENCES users(id),
  granted_at TIMESTAMP,
  expires_at TIMESTAMP,  -- Optional: temporary access
  UNIQUE(document_id, user_id, permission_type)
);

@Injectable()
export class DocumentAccessService {
  async canUserAccessDocument(
    userId: string,
    documentId: string,
    permission: DocumentPermission,
  ): Promise<boolean> {
    // 1. Get user's role
    const user = await this.usersRepository.findOne(userId);
    const employee = await this.employeesRepository.findOne({
      where: { userId },
    });

    // 2. Get document
    const document = await this.documentsRepository.findOne(documentId);

    // 3. Check explicit permissions
    const explicitPermission = await this.permissionsRepository.findOne({
      where: {
        documentId,
        userId,
        permissionType: permission,
        expiresAt: IsNull() || MoreThan(new Date()),  // Not expired
      },
    });

    if (explicitPermission) return true;

    // 4. Check role-based access
    if (this.hasRolePermission(user.role, permission)) {
      // Employee can only access own documents
      if (user.role === 'EMPLOYEE') {
        return document.employeeId === employee.id;
      }
      
      // Manager can access team documents
      if (user.role === 'MANAGER') {
        const isTeamMember = await this.isTeamMember(
          employee.id,
          document.employeeId,
        );
        return isTeamMember;
      }
      
      // HR & Admin can access all documents in company
      if (['HR_ADMIN', 'SYSTEM_ADMIN'].includes(user.role)) {
        return document.companyId === employee.companyId ||
               user.role === 'SYSTEM_ADMIN';
      }
    }

    return false;
  }

  private hasRolePermission(
    role: string,
    permission: DocumentPermission,
  ): boolean {
    return RoleDocumentPermissions[role]?.[
      `can${this.capitalize(permission)}`
    ] ?? false;
  }
}
```

---

## **Document Retention & Compliance**

### **Retention Policy Management**

```typescript
// Document retention requirements vary by type

enum RetentionDuration {
  PERMANENT = -1,          // Never delete
  SEVEN_YEARS = 2555,      // 7 years (employment records)
  FIVE_YEARS = 1825,       // 5 years (tax, payroll)
  THREE_YEARS = 1095,      // 3 years (general HR)
  ONE_YEAR = 365,          // 1 year (communications)
}

const RetentionPolicies = {
  PASSPORT: { duration: RetentionDuration.PERMANENT, description: 'Life of employment' },
  VISA: { duration: RetentionDuration.SEVEN_YEARS, description: '7 years' },
  EMPLOYMENT_CONTRACT: { duration: RetentionDuration.SEVEN_YEARS, description: '7 years' },
  OFFER_LETTER: { duration: RetentionDuration.FIVE_YEARS, description: '5 years' },
  ANNUAL_REVIEW: { duration: RetentionDuration.SEVEN_YEARS, description: '7 years' },
  I9_VERIFICATION: { duration: RetentionDuration.THREE_YEARS, description: '3 years after termination' },
  BACKGROUND_CHECK: { duration: RetentionDuration.SEVEN_YEARS, description: '7 years' },
  CERTIFICATION: { duration: RetentionDuration.PERMANENT, description: 'While employed' },
  TAX_FORMS: { duration: RetentionDuration.SEVEN_YEARS, description: '7 years' },
};

CREATE TABLE retention_policies (
  id UUID PRIMARY KEY,
  company_id UUID REFERENCES companies(id),
  document_type VARCHAR(100),
  retention_days INT,
  auto_delete BOOLEAN DEFAULT false,
  notification_days_before INT DEFAULT 30,
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

@Injectable()
export class RetentionPolicyService {
  async getRetentionDateForDocument(
    document: Document,
    companyId: string,
  ): Promise<Date> {
    // 1. Check company-specific policy
    const policy = await this.retentionPoliciesRepository.findOne({
      where: { companyId, documentType: document.documentType },
    });

    if (policy) {
      return addDays(document.uploadedAt, policy.retentionDays);
    }

    // 2. Use default policy
    const defaultPolicy = RetentionPolicies[document.documentType];
    if (defaultPolicy) {
      return addDays(document.uploadedAt, defaultPolicy.duration);
    }

    // 3. Default: keep for 3 years
    return addYears(document.uploadedAt, 3);
  }

  @Cron('0 0 * * *')
  async notifyDocumentsApproachingRetention(): Promise<void> {
    const policies = await this.retentionPoliciesRepository.find();

    for (const policy of policies) {
      const notificationDate = subDays(
        new Date(),
        policy.notificationDaysBeforeInt || 30,
      );

      const documents = await this.documentsRepository.find({
        where: {
          companyId: policy.companyId,
          documentType: policy.documentType,
          retentionDate: Between(notificationDate, new Date()),
          state: Not(In([DocumentState.DELETED, DocumentState.ARCHIVED])),
        },
      });

      for (const document of documents) {
        // Notify HR and employee
        await this.notificationService.notifyRetentionApproaching(document);
      }
    }
  }

  @Cron('0 3 * * *')
  async autoDeleteExpiredDocuments(): Promise<void> {
    const policies = await this.retentionPoliciesRepository.find({
      where: { autoDelete: true },
    });

    for (const policy of policies) {
      const documents = await this.documentsRepository.find({
        where: {
          companyId: policy.companyId,
          documentType: policy.documentType,
          retentionDate: LessThan(new Date()),
        },
      });

      for (const document of documents) {
        await this.documentLifecycleService.deleteDocument(document.id, 'SYSTEM');
      }
    }
  }
}
```

### **Compliance Reporting**

```typescript
@Injectable()
export class ComplianceReportingService {
  async generateRetentionReport(
    companyId: string,
  ): Promise<RetentionComplianceReport> {
    const documents = await this.documentsRepository.find({
      where: { companyId, state: Not(In([DocumentState.DELETED])) },
    });

    const report = {
      totalDocuments: documents.length,
      documentsByStatus: {
        active: documents.filter(d => d.state === DocumentState.ACTIVE).length,
        expiring: documents.filter(d => d.state === DocumentState.EXPIRING_SOON).length,
        expired: documents.filter(d => d.state === DocumentState.EXPIRED).length,
        archived: documents.filter(d => d.state === DocumentState.ARCHIVED).length,
      },
      documentsByType: groupBy(documents, 'documentType'),
      retentionCompliance: this.calculateRetentionCompliance(documents),
      expiredDocuments: documents.filter(d => d.isExpired),
      scheduleForDeletion: documents.filter(
        d => d.state === DocumentState.SCHEDULED_FOR_DELETE,
      ),
    };

    return report;
  }

  async generateAuditTrail(
    companyId: string,
    startDate: Date,
    endDate: Date,
  ): Promise<AuditEvent[]> {
    return this.auditService.find({
      where: {
        companyId,
        createdAt: Between(startDate, endDate),
        entityType: 'DOCUMENT',
      },
      order: { createdAt: 'DESC' },
    });
  }
}
```

---

## **Search & Retrieval**

### **Hybrid Search Strategy**

```typescript
// Combine full-text search with semantic search

@Injectable()
export class DocumentSearchService {
  constructor(
    private db: Repository<Document>,
    private vectorDb: VectorService,  // pgvector
    private elasticsearch: ElasticsearchService,  // Optional
  ) {}

  async search(
    query: string,
    filters: SearchFilters,
  ): Promise<SearchResults> {
    // 1. Full-text search (fast, keyword-based)
    const ftResults = await this.fullTextSearch(query, filters);

    // 2. Semantic search (AI-powered, understanding-based)
    const semanticResults = await this.semanticSearch(query, filters);

    // 3. Combine and rank results
    const combinedResults = this.mergeResults(ftResults, semanticResults);

    return {
      total: combinedResults.length,
      results: combinedResults.slice(0, 20),  // Paginate
      facets: this.extractFacets(combinedResults),
      suggestedQueries: await this.generateSuggestions(query),
    };
  }

  private async fullTextSearch(
    query: string,
    filters: SearchFilters,
  ): Promise<Document[]> {
    return this.db
      .createQueryBuilder('document')
      .where(
        `document.file_name @@ plainto_tsquery('english', :query) OR
         document.description @@ plainto_tsquery('english', :query)`,
        { query },
      )
      .andWhere(this.buildFilterClause(filters))
      .orderBy('ts_rank(document.search_vector, query)', 'DESC')
      .getMany();
  }

  private async semanticSearch(
    query: string,
    filters: SearchFilters,
  ): Promise<Document[]> {
    // 1. Generate embedding for query using OpenAI
    const queryEmbedding = await this.generateEmbedding(query);

    // 2. Find similar documents in pgvector
    return this.vectorDb.query(
      `SELECT document FROM document_embeddings
       WHERE document_id IN (SELECT id FROM documents WHERE ...)
       ORDER BY embedding <-> $1
       LIMIT 20`,
      [queryEmbedding],
    );
  }

  private mergeResults(
    ftResults: Document[],
    semanticResults: Document[],
  ): Document[] {
    // Score results: 0.7 for full-text, 0.3 for semantic
    // Combine and deduplicate
    const scores = new Map<string, number>();

    for (const doc of ftResults) {
      scores.set(doc.id, (scores.get(doc.id) || 0) + 0.7);
    }

    for (const doc of semanticResults) {
      scores.set(doc.id, (scores.get(doc.id) || 0) + 0.3);
    }

    return Array.from(scores.entries())
      .sort(([, scoreA], [, scoreB]) => scoreB - scoreA)
      .map(([docId]) => docId);
  }
}

// Frontend search component
const DocumentSearch = () => {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [filters, setFilters] = useState({
    category: [],
    documentType: [],
    dateRange: { from: null, to: null },
    expiryStatus: ['ALL'],
  });

  const handleSearch = async (q: string) => {
    const results = await fetch('/api/documents/search', {
      method: 'POST',
      body: JSON.stringify({ query: q, filters }),
    }).then(r => r.json());

    setResults(results.results);
  };

  return (
    <div className="document-search">
      <SearchBar
        placeholder="Search documents... (e.g., 'John's passport' or 'expired certifications')"
        onSearch={handleSearch}
        suggestions={results.suggestedQueries}
      />

      <Filters value={filters} onChange={setFilters}>
        <FilterGroup label="Category">
          {Object.values(DocumentCategory).map(cat => (
            <Checkbox key={cat} value={cat} label={cat} />
          ))}
        </FilterGroup>

        <FilterGroup label="Status">
          <Checkbox value="ACTIVE" label="Active" />
          <Checkbox value="EXPIRING_SOON" label="Expiring Soon" />
          <Checkbox value="EXPIRED" label="Expired" />
          <Checkbox value="ARCHIVED" label="Archived" />
        </FilterGroup>

        <FilterGroup label="Date Range">
          <DateRangePicker />
        </FilterGroup>
      </Filters>

      <ResultsList results={results} />
    </div>
  );
};
```

---

## **Implementation Roadmap**

### **Phase 1: Basic Document Management (Weeks 1-4)**

```
Week 1-2: Document Upload & Storage
├─ S3 integration for file storage
├─ Document metadata database
├─ Presigned URL generation for uploads
├─ Basic file validation (size, type)
└─ Simple document listing

Week 3-4: Organization & Retrieval
├─ Document categorization
├─ Full-text search (PostgreSQL FTS)
├─ Filter by date, category, employee
└─ Frontend document browser

Deliverable:
✓ Upload, list, download documents
✓ Basic categorization
✓ Full-text search
```

### **Phase 2: Access Control & Versioning (Weeks 5-8)**

```
Week 5-6: Access Control
├─ Role-based permissions
├─ Employee visibility rules
├─ Manager team access
├─ HR full access
└─ Permission audit logging

Week 7-8: Document Versioning
├─ Version history tracking
├─ Rollback capability
├─ Change descriptions
└─ Version comparison

Deliverable:
✓ Role-based document access
✓ Version control
✓ Audit trails
```

### **Phase 3: Lifecycle & Compliance (Weeks 9-12)**

```
Week 9-10: Lifecycle Management
├─ Document state transitions
├─ Expiry tracking
├─ Automatic notifications
├─ Archival workflows
└─ Soft deletion with recovery

Week 11-12: Compliance Features
├─ Retention policy management
├─ Auto-deletion workflows
├─ Compliance reporting
├─ Audit trail exports
└─ Legal hold capabilities

Deliverable:
✓ Complete document lifecycle
✓ Compliance ready
✓ Retention policies
```

### **Phase 4: Advanced Features (Weeks 13+)**

```
Week 13-16: AI-Powered Search
├─ pgvector integration
├─ Semantic search implementation
├─ Query embedding generation
├─ Hybrid search (FT + semantic)
└─ Search result ranking

Week 17-20: Advanced Analytics
├─ Document statistics
├─ Usage patterns
├─ Compliance dashboards
├─ Export capabilities
└─ Custom reporting

Deliverable:
✓ AI-powered search
✓ Advanced analytics
✓ Enterprise-grade features
```

---

## **Best Practices for Document Management**

### **1. Storage Strategy**

```typescript
// ✅ DO: Use hierarchical S3 structure
documents/employees/{employee-id}/{category}/{year}/{month}/{timestamp}-{name}

// ❌ DON'T: Flat structure with long names
documents/emp123_passport_2026_01_14_143021_john_doe_scan.pdf

// ✅ DO: Enable versioning and encryption
S3 bucket versioning: ENABLED
Server-side encryption: AES-256
```

### **2. Metadata Management**

```typescript
// ✅ DO: Store rich metadata
interface DocumentMetadata {
  documentType: string;        // Specific type
  category: string;             // Broad category
  expiryDate?: Date;            // When it expires
  uploadedBy: string;           // Who uploaded
  approvedBy?: string;          // Who approved
  tags: string[];               // Searchable tags
  description: string;          // Human-readable
  retentionDate: Date;          // When to delete
}

// ❌ DON'T: Store minimal metadata
```

### **3. Access Control**

```typescript
// ✅ DO: Granular permissions
- Employee can access own documents
- Manager can access team documents
- HR can access company documents
- Admin can access everything

// ❌ DON'T: Simple all-or-nothing
```

### **4. Retention & Compliance**

```typescript
// ✅ DO: Automated retention
- Auto-expire documents
- Send notifications before deletion
- Maintain audit trails
- Support legal holds

// ❌ DON'T: Manual deletion
```

### **5. Audit & Compliance**

```typescript
// ✅ DO: Log everything
- Who accessed what document
- When it was accessed
- What actions were taken
- Any permission changes

// ❌ DON'T: Limited logging
```

---

## **Cost Estimation**

### **Monthly Document Management Costs**

```
S3 Storage:
├─ 10K employees × 50 documents × 500KB = 250GB
├─ Storage cost: $250/month × 0.023 = $6/month
├─ Data transfer: $50/month
└─ Subtotal: ~$56/month

Archival (after 1 year):
├─ Glacier: $4/month instead of $6
└─ Saves: $2/month per 250GB

PostgreSQL (Database):
├─ AWS RDS: 250GB = $100-200/month
└─ With pgvector: Same cost

Total: ~$150-250/month for full document management
```

---

## **Security Considerations**

### **Encryption**

```typescript
// ✅ At Rest
- S3 Server-Side Encryption: AES-256
- Database encryption: TDE or similar

// ✅ In Transit
- TLS 1.3 for all connections
- Signed URLs with expiration

// ✅ Field-Level (Optional)
- Encrypt sensitive document fields
- PII masking in logs
```

### **Access Control**

```typescript
// ✅ Authentication
- Multi-factor authentication (MFA)
- OAuth 2.0 with SuccessFactors

// ✅ Authorization
- Role-based access control (RBAC)
- Fine-grained permissions
- Principle of least privilege

// ✅ Audit
- Log all document access
- Monitor suspicious activity
- Alert on policy violations
```

---

## **Summary**

Document Management in ePFile is a **comprehensive system** that goes far beyond simple file storage. It includes:

1. **Structured Organization** - Documents linked to employees with rich metadata
2. **Version Control** - Track changes and maintain history
3. **Access Control** - Role-based permissions with audit trails
4. **Lifecycle Management** - States, expiry, archival, deletion
5. **Compliance** - Retention policies, audit logging, reporting
6. **Search & Discovery** - Full-text and semantic search
7. **Security** - Encryption, authentication, authorization

This guide provides the foundation for implementing enterprise-grade document management in your ePFile system.
