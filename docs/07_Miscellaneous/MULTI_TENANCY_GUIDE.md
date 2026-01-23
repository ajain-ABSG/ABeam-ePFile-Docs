# Multi-Tenancy in Non-SAP Systems

**Complete Guide to Building SaaS Applications with Tenant Isolation**  
**Date:** January 21, 2026

---

## **Table of Contents**

1. [Multi-Tenancy Overview](#overview)
2. [Architecture Approaches](#approaches)
3. [Data Isolation Strategies](#isolation)
4. [Implementation Patterns](#patterns)
5. [Database Design](#database-design)
6. [API Design for Multi-Tenancy](#api-design)
7. [Authentication & Authorization](#auth)
8. [Performance Optimization](#performance)
9. [Cost & Scalability](#cost-scalability)
10. [Security Considerations](#security)
11. [Code Examples](#code-examples)

---

## **Multi-Tenancy Overview**

### **What is Multi-Tenancy?**

Multi-tenancy is an architecture where a **single application instance serves multiple independent customers (tenants)** with completely isolated data and configurations.

```
Single-Tenant vs Multi-Tenant:

Single-Tenant (Traditional):
  ├─ Company A: Separate server + database
  ├─ Company B: Separate server + database
  ├─ Company C: Separate server + database
  └─ Cost: High (3x infrastructure)

Multi-Tenant (SaaS):
  ├─ Shared servers
  ├─ Shared database (with isolation)
  ├─ Company A, B, C: Share infrastructure
  └─ Cost: Low (shared, scaled efficiently)
```

### **Why Multi-Tenancy Matters**

```
Cost Efficiency:
  ├─ Share infrastructure costs across customers
  ├─ Resource utilization: 80%+ vs 20% (single-tenant)
  ├─ Scale economies: Add customers, not servers
  └─ Example: $5K/month shared vs $15K/month single-tenant

Easier Maintenance:
  ├─ One application to maintain
  ├─ One database to patch
  ├─ One version for all customers
  └─ Faster feature rollouts (no per-customer deployments)

Operational Efficiency:
  ├─ One DevOps team manages all
  ├─ Monitoring & alerting unified
  ├─ Scaling automatic
  └─ No customer-specific configurations
```

### **Multi-Tenancy Trade-offs**

```
Advantages ✅:
  ├─ Lower cost per tenant ($10-100/month)
  ├─ Faster scaling (add customers instantly)
  ├─ Easier updates (roll out once for all)
  ├─ Better resource utilization
  └─ SaaS business model enablement

Disadvantages ❌:
  ├─ Complex data isolation
  ├─ More complex queries (tenant filtering)
  ├─ Risk: One tenant affects others (noisy neighbor)
  ├─ Harder debugging (mixed logs)
  ├─ Regulatory challenges (data residency)
  └─ More sophisticated security needed
```

---

## **Architecture Approaches**

### **Approach 1: Shared Database, Separate Schema (Recommended)**

```yaml
Architecture:
  Database:       PostgreSQL (single instance)
  Schemas:        One per tenant
  Tables:         Isolated per schema
  Cost:           Low
  Complexity:     Medium
  Isolation:      High
  Performance:    Excellent
  
Example:
  ├─ company_a.employees
  ├─ company_a.documents
  ├─ company_b.employees
  ├─ company_b.documents
  └─ etc.

Pros:
  ✅ Strong logical isolation (schema-level)
  ✅ Easy to backup/restore per tenant
  ✅ Good performance (less contention)
  ✅ Simple to implement
  ✅ Cost: Single database instance
  ✅ Security: Schema-level separation

Cons:
  ❌ Schema creation overhead per tenant
  ❌ Slightly more queries (schema prefix)
  ❌ Database scaling: All tenants together
  ❌ Can't easily move tenant to different database
```

**Cost Breakdown:**
```
Infrastructure:
  ├─ PostgreSQL RDS: $100-200/month (all tenants)
  ├─ Application servers: $200-400/month
  └─ Total: $300-600/month for unlimited tenants

Per-Tenant Cost:
  ├─ 10 tenants: $30-60/tenant/month
  ├─ 100 tenants: $3-6/tenant/month
  ├─ 1000 tenants: $0.30-0.60/tenant/month
  └─ Scales with usage, not per-tenant
```

### **Approach 2: Shared Database, Row-Level Isolation (Most Common)**

```yaml
Architecture:
  Database:       PostgreSQL (single instance)
  Schemas:        Shared (all tenants in same schema)
  Tables:         Shared (tenant_id column for filtering)
  Cost:           Very Low
  Complexity:     High
  Isolation:      Medium (relies on code discipline)
  Performance:    Good (but more contention)

Example:
  ├─ employees (tenant_id, name, ...)
  ├─ documents (tenant_id, file_name, ...)
  └─ All tables have tenant_id column

Pros:
  ✅ Lowest cost (single database, single schema)
  ✅ Easiest to scale (no per-tenant overhead)
  ✅ Simplest deployment
  ✅ Easiest to move tenants
  ✅ Best for startups
  ✅ Per-tenant cost: Nearly free

Cons:
  ❌ Row-level security (code responsibility)
  ❌ Risk: Forgetting tenant_id filter = data leak
  ❌ Complex queries (always filter by tenant_id)
  ❌ Row-level locking contention
  ❌ Harder to backup/restore per tenant
  ❌ Slower queries (more rows in tables)
```

**Cost Breakdown:**
```
Infrastructure:
  ├─ PostgreSQL RDS: $100-200/month (all tenants)
  ├─ Application servers: $200-400/month
  └─ Total: $300-600/month for unlimited tenants

Per-Tenant Cost:
  ├─ 10 tenants: $30-60/tenant/month
  ├─ 100 tenants: $3-6/tenant/month
  ├─ 1000 tenants: $0.30-0.60/tenant/month
  └─ Best cost of all approaches
```

### **Approach 3: Separate Database Per Tenant**

```yaml
Architecture:
  Database:       PostgreSQL (one per tenant)
  Schemas:        Standard (single schema per DB)
  Tables:         Standard (no tenant_id needed)
  Cost:           High
  Complexity:     Medium
  Isolation:      Excellent
  Performance:    Excellent (no contention)

Example:
  ├─ Database: company_a_db (employees, documents, ...)
  ├─ Database: company_b_db (employees, documents, ...)
  └─ Connection pooling to route to correct DB

Pros:
  ✅ Perfect isolation (separate databases)
  ✅ Best performance (zero contention)
  ✅ Easy to backup/restore per tenant
  ✅ Can scale database per tenant
  ✅ Easy to move tenant to different host
  ✅ Simple queries (no tenant_id filtering)
  ✅ Regulatory: Easy to meet data residency

Cons:
  ❌ High cost (multiple database instances)
  ❌ Complex connection management
  ❌ Each tenant needs separate migration
  ❌ Monitoring complexity (many databases)
  ❌ Only for premium customers
  ❌ Database creation per tenant overhead
```

**Cost Breakdown:**
```
Infrastructure per Tenant:
  ├─ PostgreSQL RDS: $50-100/month per instance
  ├─ Shared application servers: $0.50-2/tenant
  └─ Total: $50-102/tenant/month

For 10 tenants:
  ├─ 10 × $75 = $750/month
  ├─ Plus app servers: $200/month
  └─ Total: $950/month ($95/tenant)

For 100 tenants:
  ├─ 100 × $75 = $7,500/month
  ├─ Plus app servers: $300/month
  └─ Total: $7,800/month ($78/tenant)

Viable only for enterprise customers paying $500+/month
```

### **Approach 4: Hybrid (Shared + Separate Tiers)**

```yaml
Architecture:
  Tier 1 (Starter):    Row-level isolation (shared DB)
  Tier 2 (Professional): Schema-level isolation (separate schema)
  Tier 3 (Enterprise):   Dedicated database per tenant
  Cost:                 Scales with tier
  Complexity:           High
  Isolation:            Varies by tier

Example:
  ├─ 80% on shared row-level (cost: $10/month)
  ├─ 15% on schemas (cost: $50/month)
  ├─ 5% on dedicated DB (cost: $100+/month)
  └─ All use same application

Pros:
  ✅ Cost-optimal (everyone pays what they use)
  ✅ Scalable (from startup to enterprise)
  ✅ Flexibility (upgrade as they grow)
  ✅ Performance matches tier
  ✅ SaaS-friendly (tiered pricing)

Cons:
  ❌ Most complex to implement
  ❌ Multiple isolation levels
  ❌ Tenant migrations (tier changes)
  ❌ Complex operational procedures
```

**Cost Breakdown:**
```
Starter Plan (Row-level):
  ├─ Cost to user: $10/month
  ├─ Cost to business: $0.50-1/month
  └─ Gross margin: 90%+

Professional Plan (Schema-level):
  ├─ Cost to user: $50/month
  ├─ Cost to business: $5-10/month
  └─ Gross margin: 80-90%

Enterprise Plan (Dedicated DB):
  ├─ Cost to user: $500+/month
  ├─ Cost to business: $100-200/month
  └─ Gross margin: 60-80%

Weighted average (60% starter, 30% pro, 10% enterprise):
  └─ Average margin: 85%
```

### **Comparison Table**

| Aspect | Row-Level | Schema | Dedicated DB | Hybrid |
|--------|-----------|--------|--------------|--------|
| **Cost/Tenant** | $0.30-0.60 | $3-6 | $50-102 | Varies |
| **Isolation** | Medium | High | Excellent | Varies |
| **Complexity** | High | Medium | Medium | Very High |
| **Performance** | Good | Excellent | Excellent | Good-Excellent |
| **Best For** | Startups | Growth | Enterprise | SaaS with tiers |
| **Scale** | 1000s | 100s | 10s | All |
| **Setup Time** | 1 week | 2 weeks | 3 weeks | 4+ weeks |

**Recommendation for ePFile:**
```
Phase 1 (MVP): Row-level isolation
  └─ Simple, cheap, fast to build

Phase 2 (Growth): Schema-level isolation
  └─ Better performance, easier to manage

Phase 3 (Enterprise): Hybrid (offer both)
  └─ Starter + Professional + Enterprise plans
```

---

## **Data Isolation Strategies**

### **Row-Level Isolation: Complete Implementation**

```typescript
// Database Schema: All tables include tenant_id

CREATE TABLE companies (
  id UUID PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  created_at TIMESTAMP
);

CREATE TABLE employees (
  id UUID PRIMARY KEY,
  company_id UUID NOT NULL REFERENCES companies(id),
  name VARCHAR(255),
  email VARCHAR(255),
  created_at TIMESTAMP,
  
  -- IMPORTANT: Index on company_id for query performance
  INDEX idx_company_id (company_id)
);

CREATE TABLE documents (
  id UUID PRIMARY KEY,
  company_id UUID NOT NULL REFERENCES companies(id),
  employee_id UUID NOT NULL REFERENCES employees(id),
  file_name VARCHAR(255),
  file_content BYTEA,
  created_at TIMESTAMP,
  
  INDEX idx_company_id (company_id),
  INDEX idx_employee_id (employee_id)
);

// Backend: src/middleware/tenant.middleware.ts
@Injectable()
export class TenantMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    // Extract tenant from:
    // 1. Subdomain: company-a.app.com → company-a
    // 2. JWT token: { sub, tenant_id }
    // 3. Header: X-Tenant-ID: company-a
    
    const tenantId = this.extractTenantId(req);
    
    if (!tenantId) {
      throw new UnauthorizedException('No tenant provided');
    }
    
    // Attach to request context
    req.user.tenantId = tenantId;
    next();
  }
  
  private extractTenantId(req: Request): string {
    // Try JWT first (preferred)
    if (req.user?.tenantId) {
      return req.user.tenantId;
    }
    
    // Try subdomain
    const host = req.get('host');
    const subdomain = host.split('.')[0];
    if (subdomain && subdomain !== 'app') {
      return subdomain;
    }
    
    // Try header
    return req.get('X-Tenant-ID');
  }
}

// Service: src/services/employees.service.ts
@Injectable()
export class EmployeesService {
  constructor(private prisma: PrismaService) {}
  
  // CRITICAL: Always filter by tenant_id
  async getEmployees(tenantId: string): Promise<Employee[]> {
    return this.prisma.employees.findMany({
      where: {
        company_id: tenantId,  // ← REQUIRED FILTER
      },
    });
  }
  
  async createEmployee(
    tenantId: string,
    data: CreateEmployeeDto,
  ): Promise<Employee> {
    return this.prisma.employees.create({
      data: {
        company_id: tenantId,  // ← REQUIRED
        name: data.name,
        email: data.email,
      },
    });
  }
  
  async updateEmployee(
    tenantId: string,
    employeeId: string,
    data: UpdateEmployeeDto,
  ): Promise<Employee> {
    // CRITICAL: Verify employee belongs to tenant
    const employee = await this.prisma.employees.findUnique({
      where: { id: employeeId },
    });
    
    if (employee.company_id !== tenantId) {
      throw new ForbiddenException('Employee not found');
    }
    
    return this.prisma.employees.update({
      where: { id: employeeId },
      data,
    });
  }
}

// Controller: src/controllers/employees.controller.ts
@Controller('employees')
export class EmployeesController {
  constructor(private employeesService: EmployeesService) {}
  
  @Get()
  async getEmployees(@Request() req: any): Promise<Employee[]> {
    // Middleware already attached tenantId
    return this.employeesService.getEmployees(req.user.tenantId);
  }
  
  @Post()
  async createEmployee(
    @Request() req: any,
    @Body() body: CreateEmployeeDto,
  ): Promise<Employee> {
    return this.employeesService.createEmployee(req.user.tenantId, body);
  }
}
```

### **Schema-Level Isolation**

```typescript
// When tenant signs up, create dedicated schema

async onTenantSignup(companyName: string, companyId: string) {
  const tenantSchema = `company_${companyId}`;
  
  // Create schema for this tenant
  await this.db.raw(`CREATE SCHEMA IF NOT EXISTS "${tenantSchema}"`);
  
  // Create tables in tenant's schema
  await this.db.schema.withSchema(tenantSchema).createTable('employees', (t) => {
    t.uuid('id').primary();
    t.string('name');
    t.string('email');
    t.timestamps();
  });
  
  await this.db.schema.withSchema(tenantSchema).createTable('documents', (t) => {
    t.uuid('id').primary();
    t.uuid('employee_id').references('employees.id');
    t.string('file_name');
    t.timestamps();
  });
  
  // Store tenant → schema mapping
  await this.db('public.tenant_mappings').insert({
    company_id: companyId,
    schema_name: tenantSchema,
  });
}

// When querying, use correct schema

async getEmployees(tenantId: string): Promise<Employee[]> {
  // 1. Get tenant's schema
  const mapping = await this.db('public.tenant_mappings')
    .where({ company_id: tenantId })
    .first();
  
  if (!mapping) {
    throw new Error('Tenant not found');
  }
  
  // 2. Query from tenant's schema
  return this.db
    .withSchema(mapping.schema_name)
    .select('*')
    .from('employees');
}
```

### **Separate Database Isolation**

```typescript
// When tenant signs up, create dedicated database

async onTenantSignup(companyName: string, companyId: string) {
  const dbName = `company_${companyId}`;
  
  // Create database
  await this.adminDb.raw(`CREATE DATABASE "${dbName}"`);
  
  // Initialize schema in new database
  const newDbConnection = createConnection({
    host: process.env.DB_HOST,
    port: process.env.DB_PORT,
    username: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: dbName,
    entities: [Employee, Document], // Your entities
    synchronize: true, // Runs migrations
  });
  
  // Store tenant → database mapping
  await this.db('public.tenant_databases').insert({
    company_id: companyId,
    database_name: dbName,
    connection_string: `postgresql://${user}:${pass}@${host}:${port}/${dbName}`,
  });
}

// When querying, connect to tenant's database

async getEmployees(tenantId: string): Promise<Employee[]> {
  // 1. Get tenant's database
  const mapping = await this.db('public.tenant_databases')
    .where({ company_id: tenantId })
    .first();
  
  if (!mapping) {
    throw new Error('Tenant not found');
  }
  
  // 2. Get or create connection to tenant's database
  let connection = this.connectionPool.get(tenantId);
  if (!connection) {
    connection = createConnection({
      name: `tenant_${tenantId}`,
      url: mapping.connection_string,
    });
    this.connectionPool.set(tenantId, connection);
  }
  
  // 3. Query from tenant's database
  return connection.getRepository(Employee).find();
}
```

---

## **Implementation Patterns**

### **Pattern 1: Tenant Context in Middleware**

```typescript
// src/common/decorators/tenant.decorator.ts
import { createParamDecorator, ExecutionContext } from '@nestjs/common';

export const CurrentTenant = createParamDecorator(
  (data: unknown, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest();
    return request.user.tenantId;
  },
);

// Usage in controller
@Get('employees')
async getEmployees(@CurrentTenant() tenantId: string) {
  return this.employeesService.getEmployees(tenantId);
}
```

### **Pattern 2: Automatic Tenant Filtering**

```typescript
// src/common/interceptors/tenant.interceptor.ts
@Injectable()
export class TenantInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();
    const tenantId = request.user?.tenantId;
    
    if (!tenantId) {
      throw new UnauthorizedException('No tenant ID');
    }
    
    // Attach to request context for use in services
    request.tenantId = tenantId;
    
    return next.handle();
  }
}

// In main.ts
app.useGlobalInterceptors(new TenantInterceptor());
```

### **Pattern 3: Multi-Tenant Query Scope**

```typescript
// src/database/scopes/tenant.scope.ts
import { Prisma } from '@prisma/client';

export function tenantScope(tenantId: string) {
  return {
    where: { company_id: tenantId },
  };
}

// Usage
const employees = await this.prisma.employees.findMany(
  tenantScope(tenantId)
);
```

### **Pattern 4: Tenant Data Access Layer**

```typescript
// src/services/tenant-data.service.ts
@Injectable()
export class TenantDataService {
  constructor(
    private prisma: PrismaService,
    @Inject(REQUEST) private request: Request,
  ) {}
  
  // Automatically includes tenant context
  async query<T>(query: (tenantId: string) => Promise<T>): Promise<T> {
    const tenantId = this.request.user.tenantId;
    return query(tenantId);
  }
}

// Usage
async getEmployees(): Promise<Employee[]> {
  return this.tenantData.query(
    (tenantId) => this.employees.findMany({ tenantId }),
  );
}
```

---

## **Database Design**

### **Optimal Schema for Row-Level Isolation**

```sql
-- Public schema (shared across all tenants)
CREATE SCHEMA public;

-- Company/Tenant table
CREATE TABLE companies (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(100) UNIQUE NOT NULL,  -- For subdomain routing
  plan VARCHAR(50),  -- STARTER, PROFESSIONAL, ENTERPRISE
  status VARCHAR(50),  -- ACTIVE, SUSPENDED, DELETED
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- All business tables include company_id
CREATE TABLE employees (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  email VARCHAR(255) NOT NULL,
  name VARCHAR(255),
  status VARCHAR(50),
  
  -- Composite unique constraint within tenant
  UNIQUE(company_id, email),
  
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  
  INDEX idx_company_id (company_id),
  INDEX idx_email (email)
);

CREATE TABLE documents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  employee_id UUID NOT NULL REFERENCES employees(id),
  file_name VARCHAR(255),
  file_key VARCHAR(500),
  file_size BIGINT,
  category VARCHAR(50),
  
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  deleted_at TIMESTAMP,
  
  INDEX idx_company_id (company_id),
  INDEX idx_employee_id (employee_id),
  INDEX idx_created_at (created_at)
);

-- Audit log (shared table, per-company data)
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  user_id UUID NOT NULL REFERENCES employees(id),
  action VARCHAR(50),
  entity_type VARCHAR(50),
  entity_id UUID,
  changes JSONB,
  ip_address INET,
  created_at TIMESTAMP DEFAULT NOW(),
  
  INDEX idx_company_id (company_id),
  INDEX idx_created_at (created_at)
);

-- Usage statistics (shared table, per-company metrics)
CREATE TABLE usage_metrics (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  document_count INT DEFAULT 0,
  storage_used_bytes BIGINT DEFAULT 0,
  active_users INT DEFAULT 0,
  api_calls INT DEFAULT 0,
  recorded_at TIMESTAMP DEFAULT NOW(),
  
  INDEX idx_company_id (company_id),
  INDEX idx_recorded_at (recorded_at)
);
```

### **Row-Level Security with PostgreSQL RLS**

```sql
-- Enable Row-Level Security
ALTER TABLE employees ENABLE ROW LEVEL SECURITY;
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;

-- Create RLS policy for employees
CREATE POLICY employees_isolation ON employees
  USING (company_id = current_setting('app.current_company_id')::uuid);

-- Create RLS policy for documents
CREATE POLICY documents_isolation ON documents
  USING (company_id = current_setting('app.current_company_id')::uuid);

-- Set tenant context before queries
SET app.current_company_id = 'company-id-here';
```

---

## **API Design for Multi-Tenancy**

### **Tenant Identification Methods**

```
Method 1: Subdomain
  URL: company-a.app.com/api/employees
  Extract: company-a from subdomain
  Pros: Clean URLs, multi-tenant aware
  Cons: DNS setup required

Method 2: Path Prefix
  URL: app.com/company-a/api/employees
  Extract: company-a from path
  Pros: Simple, no DNS needed
  Cons: Verbose URLs

Method 3: JWT Token
  Header: Authorization: Bearer {jwt}
  JWT contains: { sub: user_id, tenant_id: company-id }
  Extract: tenant_id from token
  Pros: Secure, stateless
  Cons: Requires token management

Method 4: Custom Header
  Header: X-Tenant-ID: company-a
  Extract: company-a from header
  Pros: Simple, API-friendly
  Cons: Manual, easy to forget

Recommended: Method 3 (JWT) for APIs
```

### **API Endpoint Design**

```typescript
// ❌ BAD: Tenant ID required in every request body
POST /api/employees
{
  "tenant_id": "company-a",
  "name": "John Doe"
}

// ✅ GOOD: Tenant ID extracted from context
POST /api/employees
{
  "name": "John Doe"
}
// Tenant ID from JWT token: { sub, tenant_id }

// ✅ GOOD: Tenant ID in subdomain
POST company-a.app.com/api/employees
{
  "name": "John Doe"
}

// ✅ GOOD: Tenant ID in header
POST /api/employees
Header: X-Tenant-ID: company-a
{
  "name": "John Doe"
}
```

### **Endpoint Examples**

```typescript
// Frontend code - no need to specify tenant
const response = await fetch('/api/employees', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${jwt}`, // JWT contains tenant_id
  },
  body: JSON.stringify({
    name: 'John Doe',
    email: 'john@company-a.com',
  }),
});

// Backend automatically uses tenant from JWT
// Service knows which tenant's database to use
```

---

## **Authentication & Authorization**

### **JWT Token Structure**

```typescript
// When user logs in, create JWT with tenant info
interface JWTPayload {
  sub: string;  // User ID
  email: string;
  tenant_id: string;  // Company ID
  role: 'EMPLOYEE' | 'MANAGER' | 'ADMIN';
  iat: number;
  exp: number;
}

// Example token
{
  "sub": "user_123",
  "email": "john@company-a.com",
  "tenant_id": "company_a_id",
  "role": "ADMIN",
  "iat": 1704067200,
  "exp": 1704153600
}
```

### **Multi-Tenant Authentication Flow**

```typescript
// src/auth/auth.service.ts
@Injectable()
export class AuthService {
  constructor(
    private jwtService: JwtService,
    private prisma: PrismaService,
  ) {}
  
  async login(email: string, password: string): Promise<LoginResponse> {
    // 1. Find user
    const user = await this.prisma.employees.findUnique({
      where: { email },
      include: { company: true },
    });
    
    if (!user || !await bcrypt.compare(password, user.password)) {
      throw new UnauthorizedException('Invalid credentials');
    }
    
    // 2. Create JWT with tenant info
    const payload: JWTPayload = {
      sub: user.id,
      email: user.email,
      tenant_id: user.company_id,  // ← IMPORTANT
      role: user.role,
    };
    
    const token = this.jwtService.sign(payload);
    
    return {
      access_token: token,
      user: {
        id: user.id,
        email: user.email,
        tenant_id: user.company_id,
        tenant_name: user.company.name,
      },
    };
  }
  
  async validateToken(token: string): Promise<JWTPayload> {
    const payload = this.jwtService.verify(token);
    
    // Optionally verify tenant still exists and is active
    const company = await this.prisma.companies.findUnique({
      where: { id: payload.tenant_id },
    });
    
    if (!company || company.status !== 'ACTIVE') {
      throw new UnauthorizedException('Tenant no longer active');
    }
    
    return payload;
  }
}

// src/auth/jwt.strategy.ts
@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(private configService: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: configService.get('JWT_SECRET'),
    });
  }
  
  async validate(payload: JWTPayload): Promise<any> {
    // payload already contains tenant_id
    return {
      userId: payload.sub,
      email: payload.email,
      tenantId: payload.tenant_id,  // Available to all controllers
      role: payload.role,
    };
  }
}
```

### **Cross-Tenant Access Prevention**

```typescript
// src/guards/tenant.guard.ts
@Injectable()
export class TenantGuard implements CanActivate {
  constructor(private reflector: Reflector) {}
  
  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    const tenantId = request.user?.tenantId;
    
    if (!tenantId) {
      throw new UnauthorizedException('No tenant in token');
    }
    
    // For path-based: verify matches
    const pathTenant = request.params.tenantId;
    if (pathTenant && pathTenant !== tenantId) {
      throw new ForbiddenException('Cannot access other tenant');
    }
    
    return true;
  }
}

// Usage
@UseGuards(AuthGuard('jwt'), TenantGuard)
@Get('companies/:tenantId/employees')
async getEmployees(
  @Param('tenantId') tenantId: string,
  @Request() req: any,
) {
  // Guard ensures req.user.tenantId === tenantId
  return this.employeesService.getEmployees(tenantId);
}
```

---

## **Performance Optimization**

### **Query Optimization for Row-Level Isolation**

```typescript
// ❌ SLOW: Missing index
SELECT * FROM employees WHERE company_id = $1;
-- Must scan entire table

// ✅ FAST: With index
CREATE INDEX idx_employees_company_id ON employees(company_id);
SELECT * FROM employees WHERE company_id = $1;
-- Uses index, very fast

// ❌ SLOW: Complex filter without optimization
SELECT * FROM employees 
WHERE company_id = $1 AND status = 'ACTIVE' AND created_at > $2;
-- Multiple conditions, might choose wrong index

// ✅ FAST: Composite index
CREATE INDEX idx_employees_company_status_created 
ON employees(company_id, status, created_at);
SELECT * FROM employees 
WHERE company_id = $1 AND status = 'ACTIVE' AND created_at > $2;
-- Uses composite index, very fast
```

### **Connection Pooling for Multi-Tenant**

```typescript
// src/database/database.module.ts
import { Pool } from 'pg';

@Module({
  providers: [
    {
      provide: 'DATABASE_POOL',
      useFactory: () => {
        return new Pool({
          max: 100,  // Max 100 connections
          min: 10,   // Keep 10 idle connections
          idleTimeoutMillis: 30000,
          connectionTimeoutMillis: 2000,
          host: process.env.DB_HOST,
          port: parseInt(process.env.DB_PORT),
          user: process.env.DB_USER,
          password: process.env.DB_PASSWORD,
          database: process.env.DB_NAME,
        });
      },
    },
  ],
  exports: ['DATABASE_POOL'],
})
export class DatabaseModule {}
```

### **Caching per Tenant**

```typescript
// src/cache/tenant-cache.service.ts
@Injectable()
export class TenantCacheService {
  constructor(private redis: RedisService) {}
  
  private getCacheKey(tenantId: string, key: string): string {
    return `tenant:${tenantId}:${key}`;
  }
  
  async get<T>(tenantId: string, key: string): Promise<T | null> {
    const cacheKey = this.getCacheKey(tenantId, key);
    const cached = await this.redis.get(cacheKey);
    return cached ? JSON.parse(cached) : null;
  }
  
  async set<T>(
    tenantId: string,
    key: string,
    value: T,
    ttl: number = 3600,
  ): Promise<void> {
    const cacheKey = this.getCacheKey(tenantId, key);
    await this.redis.setex(cacheKey, ttl, JSON.stringify(value));
  }
  
  async invalidate(tenantId: string, key: string): Promise<void> {
    const cacheKey = this.getCacheKey(tenantId, key);
    await this.redis.del(cacheKey);
  }
}

// Usage
async getEmployees(tenantId: string): Promise<Employee[]> {
  // Try cache first
  const cached = await this.cache.get(tenantId, 'employees');
  if (cached) return cached;
  
  // Query database
  const employees = await this.prisma.employees.findMany({
    where: { company_id: tenantId },
  });
  
  // Store in cache (1 hour TTL)
  await this.cache.set(tenantId, 'employees', employees, 3600);
  
  return employees;
}
```

### **Monitoring Multi-Tenant Performance**

```typescript
// src/monitoring/tenant-metrics.ts
@Injectable()
export class TenantMetricsService {
  constructor(private prometheus: PrometheusService) {}
  
  // Track queries per tenant
  trackQuery(tenantId: string, duration: number) {
    this.prometheus.histogram(
      'sql_query_duration_ms',
      { tenant_id: tenantId },
      duration,
    );
  }
  
  // Track API calls per tenant
  trackApiCall(tenantId: string, endpoint: string, statusCode: number) {
    this.prometheus.counter(
      'api_calls_total',
      { tenant_id: tenantId, endpoint, status: statusCode },
    );
  }
  
  // Track storage per tenant
  async trackStorage(tenantId: string) {
    const storage = await this.getStorageUsage(tenantId);
    this.prometheus.gauge(
      'tenant_storage_bytes',
      { tenant_id: tenantId },
      storage,
    );
  }
}
```

---

## **Cost & Scalability**

### **Cost Analysis: Row-Level Isolation**

```
Fixed Costs (per month):
  ├─ PostgreSQL RDS: $100-200 (all tenants)
  ├─ Application servers: $200-400
  ├─ Redis cache: $50-100
  ├─ Monitoring: $50-100
  └─ Total Fixed: $400-800

Variable Costs (per tenant):
  ├─ Storage (S3): $0.02 per GB
  ├─ API calls: Negligible
  ├─ Bandwidth: Negligible
  └─ Total Variable: < $1/tenant/month

Pricing Models:
  ├─ 10 tenants: ($600 fixed / 10) + $1 variable = $61/tenant/month
  ├─ 100 tenants: ($600 fixed / 100) + $1 variable = $7/tenant/month
  ├─ 1000 tenants: ($600 fixed / 1000) + $1 variable = $1.60/tenant/month
  └─ 10,000 tenants: Might need larger database, ~$0.10/tenant/month

Pricing Recommendation:
  ├─ Starter: $10/month (20x margin)
  ├─ Professional: $50/month (8x margin)
  └─ Enterprise: $500+/month (300x margin)
```

### **Scaling Strategies**

```
Small Scale (10-100 tenants):
  └─ Single database (row-level isolation)
     Cost: $600/month
     Per-tenant: $6-60/month
     Complexity: Low

Medium Scale (100-1000 tenants):
  └─ Single database (row-level isolation)
     Cost: $1000/month (larger RDS instance)
     Per-tenant: $1-10/month
     Complexity: Medium (monitoring, optimization)

Large Scale (1000+ tenants):
  ├─ Option 1: Sharding (split into multiple databases)
  │  Cost: $5,000+/month (10 databases × $500)
  │  Per-tenant: $0.50-5/month
  │  Complexity: High (shard management)
  │
  └─ Option 2: Schema isolation (one DB, multiple schemas)
     Cost: $2,000/month (larger database)
     Per-tenant: $2-20/month
     Complexity: Medium (schema management)

Enterprise Scale (10,000+ tenants):
  ├─ Dedicated databases for premium customers
  ├─ Row-level isolation for starter customers
  ├─ Tiered infrastructure costs
  ├─ Cost: Varies ($10,000+/month)
  ├─ Per-tenant: $0.10-1000/month (depends on tier)
  └─ Complexity: Very High
```

### **Horizontal Scaling**

```
Application Servers:
  ├─ 1 server: $100/month (handles 1000 req/sec)
  ├─ 2 servers: $200/month (2000 req/sec)
  ├─ 10 servers: $1000/month (10,000 req/sec)
  └─ Auto-scaling: Add servers as load increases

Database:
  ├─ Small: $100-200/month (10-100 GB)
  ├─ Medium: $300-500/month (100-500 GB)
  ├─ Large: $1000+/month (500 GB - 5 TB)
  └─ Sharding: Add shards as data grows

Caching (Redis):
  ├─ Small: $50/month (cache hit rate 80%)
  ├─ Medium: $100-200/month
  └─ Large: $500+/month
```

---

## **Security Considerations**

### **Data Isolation Risks**

```
Risk 1: Forgot tenant_id filter (CRITICAL)
  ├─ Query: SELECT * FROM employees;  ← Missing WHERE company_id = ?
  ├─ Impact: Return all tenants' data
  ├─ Severity: Critical data breach
  ├─ Prevention:
  │   ├─ Code review (check all queries)
  │   ├─ ORM decorators (auto-inject tenant_id)
  │   ├─ Row-Level Security (PG RLS)
  │   └─ Integration tests (verify isolation)
  └─ Testing: SELECT * FROM employees; -- Queries must error

Risk 2: Cross-tenant token
  ├─ JWT with wrong tenant_id
  ├─ Impact: Access another tenant's data
  ├─ Severity: High
  ├─ Prevention:
  │   ├─ Verify tenant_id matches
  │   ├─ Validate tenant in guard
  │   └─ Sign JWT with secret
  └─ Testing: Try token from company A on company B endpoint

Risk 3: SQL Injection (tenant_id)
  ├─ Inject in tenant_id field
  ├─ Impact: Bypass isolation
  ├─ Severity: Critical
  ├─ Prevention:
  │   ├─ Use parameterized queries
  │   ├─ ORM (Prisma, TypeORM)
  │   └─ Never string concatenation
  └─ Testing: Try SQL injection in tenant ID

Risk 4: Privilege escalation
  ├─ Change JWT role to admin
  ├─ Impact: Admin access to tenant
  ├─ Severity: Critical
  ├─ Prevention:
  │   ├─ Sign JWT with secret (can't modify)
  │   ├─ Verify signature on every request
  │   └─ Store roles server-side
  └─ Testing: Modify JWT role, verify rejected

Risk 5: Timing attacks
  ├─ Query response time different per tenant
  ├─ Impact: Infer data existence
  ├─ Severity: Low
  ├─ Prevention:
  │   ├─ Constant-time comparisons
  │   ├─ Cache evenly
  │   └─ Rate limiting
  └─ Testing: Monitor query times

Risk 6: Backup/Export data
  ├─ Admin exports all data
  ├─ Impact: Data leak
  ├─ Severity: High
  ├─ Prevention:
  │   ├─ Encrypt backups
  │   ├─ Limit export scope
  │   ├─ Audit export actions
  │   └─ Automatic purge old backups
  └─ Testing: Verify exports are tenant-scoped
```

### **Secure Multi-Tenant Checklist**

```
Authentication:
  ☑ JWT signed with secret
  ☑ Token includes tenant_id
  ☑ Token verified on every request
  ☑ Token expiration enforced
  ☑ Refresh tokens rotate

Authorization:
  ☑ Guard checks tenant_id matches
  ☑ Role-based access control (RBAC)
  ☑ Explicit deny (not implicit allow)
  ☑ Audit log authorization checks

Data Access:
  ☑ Every query filters by tenant_id
  ☑ ORM used (no raw SQL)
  ☑ Parameterized queries
  ☑ Row-Level Security enabled (PostgreSQL)
  ☑ Integration tests verify isolation

API Security:
  ☑ Rate limiting per tenant
  ☑ Request validation (schema)
  ☑ CORS configured
  ☑ HTTPS only (TLS 1.3)
  ☑ API key rotation

Monitoring:
  ☑ Audit log all data access
  ☑ Alert on unusual queries
  ☑ Alert on failed auth
  ☑ Monitor for noisy neighbors
  ☑ Regular security audits

Infrastructure:
  ☑ Database backups encrypted
  ☑ Backups isolated per tenant
  ☑ Secrets encrypted (not in code)
  ☑ Network isolation
  ☑ VPC per environment
```

---

## **Code Examples**

### **Complete Multi-Tenant Setup (Row-Level)**

```typescript
// 1. Database Module
// src/database/database.module.ts

import { Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class DatabaseModule {}

// 2. Prisma Service with Tenant Awareness
// src/database/prisma.service.ts

import { Injectable, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  async onModuleInit() {
    await this.$connect();
  }
}

// 3. Tenant Middleware
// src/common/middleware/tenant.middleware.ts

import { Injectable, NestMiddleware, UnauthorizedException } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';
import * as jwt from 'jsonwebtoken';

interface JWTPayload {
  sub: string;
  email: string;
  tenant_id: string;
  role: string;
}

@Injectable()
export class TenantMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    const authHeader = req.get('Authorization');
    
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      throw new UnauthorizedException('No token provided');
    }
    
    const token = authHeader.substring(7);
    
    try {
      const decoded = jwt.verify(token, process.env.JWT_SECRET) as JWTPayload;
      
      req.user = {
        userId: decoded.sub,
        email: decoded.email,
        tenantId: decoded.tenant_id,
        role: decoded.role,
      };
      
      next();
    } catch (error) {
      throw new UnauthorizedException('Invalid token');
    }
  }
}

// 4. Tenant Decorator
// src/common/decorators/tenant.decorator.ts

import { createParamDecorator, ExecutionContext } from '@nestjs/common';

export const CurrentTenant = createParamDecorator(
  (data: unknown, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest();
    return request.user?.tenantId;
  },
);

// 5. Service with Tenant Isolation
// src/employees/employees.service.ts

import { Injectable } from '@nestjs/common';
import { PrismaService } from '@/database/prisma.service';
import { CreateEmployeeDto } from './dto/create-employee.dto';

@Injectable()
export class EmployeesService {
  constructor(private prisma: PrismaService) {}
  
  async getEmployees(tenantId: string) {
    return this.prisma.employees.findMany({
      where: { company_id: tenantId },
      select: {
        id: true,
        name: true,
        email: true,
        createdAt: true,
      },
    });
  }
  
  async createEmployee(tenantId: string, dto: CreateEmployeeDto) {
    return this.prisma.employees.create({
      data: {
        company_id: tenantId,
        name: dto.name,
        email: dto.email,
      },
    });
  }
}

// 6. Controller
// src/employees/employees.controller.ts

import { Controller, Get, Post, Body } from '@nestjs/common';
import { EmployeesService } from './employees.service';
import { CurrentTenant } from '@/common/decorators/tenant.decorator';
import { CreateEmployeeDto } from './dto/create-employee.dto';

@Controller('employees')
export class EmployeesController {
  constructor(private employeesService: EmployeesService) {}
  
  @Get()
  async getEmployees(@CurrentTenant() tenantId: string) {
    return this.employeesService.getEmployees(tenantId);
  }
  
  @Post()
  async createEmployee(
    @CurrentTenant() tenantId: string,
    @Body() dto: CreateEmployeeDto,
  ) {
    return this.employeesService.createEmployee(tenantId, dto);
  }
}

// 7. App Module
// src/app.module.ts

import { Module, NestModule, MiddlewareConsumer } from '@nestjs/common';
import { DatabaseModule } from '@/database/database.module';
import { EmployeesModule } from '@/employees/employees.module';
import { TenantMiddleware } from '@/common/middleware/tenant.middleware';

@Module({
  imports: [DatabaseModule, EmployeesModule],
})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer.apply(TenantMiddleware).forRoutes('*');
  }
}
```

---

## **Summary & Recommendations**

### **Quick Comparison**

| Approach | Cost/Tenant | Isolation | Complexity | Best For |
|----------|-------------|-----------|-----------|----------|
| **Row-Level** | $0.30-0.60 | Medium | High code discipline | Startups, SMBs (100s of tenants) |
| **Schema-Level** | $3-6 | High | Medium | Growing companies (10s-100s) |
| **Dedicated DB** | $50-100 | Excellent | Medium ops | Enterprise customers |
| **Hybrid** | Varies | Varies | Very High | SaaS with tiers |

### **Recommendations by Stage**

```
MVP (0-10 tenants):
  └─ Row-level isolation
     Why: Simple, fast to build, cheap
     Cost: < $1/tenant/month

Growth (10-100 tenants):
  └─ Row-level isolation
     Why: Proven, scalable, known costs
     Cost: $1-10/tenant/month

Scale (100-1000 tenants):
  ├─ Stay with row-level isolation
  │  Or upgrade to schema-level for premium customers
  ├─ Cost: $0.50-5/tenant/month
  └─ Implement monitoring & optimization

Enterprise (1000+ tenants):
  ├─ Hybrid approach
  ├─ Row-level for starter tier
  ├─ Schema-level for professional tier
  ├─ Dedicated databases for enterprise tier
  └─ Cost: Varies, but profitable
```

### **Implementation Roadmap**

```
Week 1-2: Set up row-level isolation
  ├─ Add company_id to all tables
  ├─ Create middleware for tenant extraction
  ├─ Add @CurrentTenant decorator

Week 3-4: Implement authentication
  ├─ JWT with tenant_id
  ├─ Token validation
  ├─ Tenant guard

Week 5-6: Refactor services
  ├─ Update all queries to filter by tenant
  ├─ Add integration tests
  ├─ Verify isolation

Week 7-8: Add monitoring & security
  ├─ Audit logging
  ├─ Performance monitoring
  ├─ Security checklist
```

**Key Takeaway:** Start with row-level isolation, scale to schema-level or dedicated databases as needed. Most SaaS companies never need more than row-level isolation with proper optimization.
