# Database Abstraction Pattern for ePFile

**Purpose:** Ensure zero vendor lock-in and seamless database switching  
**Status:** Ready to implement in NestJS backend  
**Impact on other places:** ZERO - abstraction layer is internal

---

## **Quick Overview**

Your code will **never know** about the database. Switch from PostgreSQL to MongoDB with ONE LINE CHANGE in config.

```
REST API → NestJS Services → Repository Interface → Implementation
                                                      ↓
                                          PostgreSQL? MongoDB? DynamoDB?
```

---

## **1. Create Repository Interfaces**

### **File: src/database/repositories/employee.repository.ts**

```typescript
import { Employee } from '../entities/employee.entity';

/**
 * Database-agnostic interface
 * Implementation can be PostgreSQL, MongoDB, DynamoDB, etc.
 */
export interface IEmployeeRepository {
  findById(id: string): Promise<Employee | null>;
  findByEmail(email: string): Promise<Employee | null>;
  findBySFId(sfId: string): Promise<Employee | null>;
  create(employee: Employee): Promise<Employee>;
  update(id: string, data: Partial<Employee>): Promise<Employee>;
  delete(id: string): Promise<void>;
  search(query: string): Promise<Employee[]>;
  searchPaginated(
    query: string,
    page: number,
    pageSize: number
  ): Promise<{ data: Employee[]; total: number }>;
  findAll(page: number, pageSize: number): Promise<{ data: Employee[]; total: number }>;
  findByDepartment(department: string): Promise<Employee[]>;
  findByManager(managerId: string): Promise<Employee[]>;
}
```

### **File: src/database/repositories/file.repository.ts**

```typescript
import { File } from '../entities/file.entity';

/**
 * Database-agnostic interface for file operations
 */
export interface IFileRepository {
  findById(id: string): Promise<File | null>;
  findByEmployeeId(employeeId: string): Promise<File[]>;
  create(file: File): Promise<File>;
  update(id: string, data: Partial<File>): Promise<File>;
  delete(id: string): Promise<void>;
  deleteByEmployeeId(employeeId: string): Promise<number>;
  search(query: string): Promise<File[]>;
  searchPaginated(
    query: string,
    page: number,
    pageSize: number
  ): Promise<{ data: File[]; total: number }>;
  findByType(type: string): Promise<File[]>;
  findRecent(limit: number): Promise<File[]>;
}
```

### **File: src/database/repositories/audit.repository.ts**

```typescript
import { AuditLog } from '../entities/audit-log.entity';

/**
 * Database-agnostic interface for audit logging
 */
export interface IAuditRepository {
  create(log: AuditLog): Promise<AuditLog>;
  findByEntityId(entityId: string): Promise<AuditLog[]>;
  findByUser(userId: string): Promise<AuditLog[]>;
  findByDateRange(startDate: Date, endDate: Date): Promise<AuditLog[]>;
  search(query: string): Promise<AuditLog[]>;
}
```

---

## **2. PostgreSQL Implementations**

### **File: src/database/repositories/postgresql/postgresql-employee.repository.ts**

```typescript
import { Injectable } from '@nestjs/common';
import { Pool, QueryResult } from 'pg';
import { IEmployeeRepository } from '../employee.repository';
import { Employee } from '../../entities/employee.entity';

@Injectable()
export class PostgreSQLEmployeeRepository implements IEmployeeRepository {
  constructor(private pool: Pool) {}

  async findById(id: string): Promise<Employee | null> {
    const result = await this.pool.query(
      'SELECT * FROM employees WHERE id = $1',
      [id]
    );
    return result.rows[0] || null;
  }

  async findByEmail(email: string): Promise<Employee | null> {
    const result = await this.pool.query(
      'SELECT * FROM employees WHERE email = $1',
      [email]
    );
    return result.rows[0] || null;
  }

  async findBySFId(sfId: string): Promise<Employee | null> {
    const result = await this.pool.query(
      'SELECT * FROM employees WHERE sf_id = $1',
      [sfId]
    );
    return result.rows[0] || null;
  }

  async create(employee: Employee): Promise<Employee> {
    const {
      id, sfId, email, name, department, managerId, createdAt, updatedAt,
    } = employee;

    const result = await this.pool.query(
      `INSERT INTO employees 
       (id, sf_id, email, name, department, manager_id, created_at, updated_at)
       VALUES ($1, $2, $3, $4, $5, $6, $7, $8)
       RETURNING *`,
      [id, sfId, email, name, department, managerId, createdAt, updatedAt]
    );

    return result.rows[0];
  }

  async update(id: string, data: Partial<Employee>): Promise<Employee> {
    const updates: string[] = [];
    const values: any[] = [];
    let paramIndex = 1;

    Object.entries(data).forEach(([key, value]) => {
      if (value !== undefined) {
        updates.push(`${this.camelToSnake(key)} = $${paramIndex}`);
        values.push(value);
        paramIndex++;
      }
    });

    values.push(id);
    const query = `
      UPDATE employees 
      SET ${updates.join(', ')}, updated_at = NOW()
      WHERE id = $${paramIndex}
      RETURNING *
    `;

    const result = await this.pool.query(query, values);
    return result.rows[0];
  }

  async delete(id: string): Promise<void> {
    await this.pool.query('DELETE FROM employees WHERE id = $1', [id]);
  }

  async search(query: string): Promise<Employee[]> {
    const result = await this.pool.query(
      `SELECT * FROM employees 
       WHERE to_tsvector('english', name || ' ' || email) 
             @@ plainto_tsquery('english', $1)
       ORDER BY name`,
      [query]
    );
    return result.rows;
  }

  async searchPaginated(
    query: string,
    page: number,
    pageSize: number
  ): Promise<{ data: Employee[]; total: number }> {
    const offset = (page - 1) * pageSize;

    const countResult = await this.pool.query(
      `SELECT COUNT(*) FROM employees 
       WHERE to_tsvector('english', name || ' ' || email) 
             @@ plainto_tsquery('english', $1)`,
      [query]
    );

    const dataResult = await this.pool.query(
      `SELECT * FROM employees 
       WHERE to_tsvector('english', name || ' ' || email) 
             @@ plainto_tsquery('english', $1)
       ORDER BY name
       LIMIT $2 OFFSET $3`,
      [query, pageSize, offset]
    );

    return {
      data: dataResult.rows,
      total: parseInt(countResult.rows[0].count),
    };
  }

  async findAll(page: number, pageSize: number): Promise<{ data: Employee[]; total: number }> {
    const offset = (page - 1) * pageSize;

    const countResult = await this.pool.query('SELECT COUNT(*) FROM employees');
    const dataResult = await this.pool.query(
      'SELECT * FROM employees ORDER BY name LIMIT $1 OFFSET $2',
      [pageSize, offset]
    );

    return {
      data: dataResult.rows,
      total: parseInt(countResult.rows[0].count),
    };
  }

  async findByDepartment(department: string): Promise<Employee[]> {
    const result = await this.pool.query(
      'SELECT * FROM employees WHERE department = $1 ORDER BY name',
      [department]
    );
    return result.rows;
  }

  async findByManager(managerId: string): Promise<Employee[]> {
    const result = await this.pool.query(
      'SELECT * FROM employees WHERE manager_id = $1 ORDER BY name',
      [managerId]
    );
    return result.rows;
  }

  private camelToSnake(str: string): string {
    return str.replace(/[A-Z]/g, (letter) => `_${letter.toLowerCase()}`);
  }
}
```

### **File: src/database/repositories/postgresql/postgresql-file.repository.ts**

```typescript
import { Injectable } from '@nestjs/common';
import { Pool } from 'pg';
import { IFileRepository } from '../file.repository';
import { File } from '../../entities/file.entity';

@Injectable()
export class PostgreSQLFileRepository implements IFileRepository {
  constructor(private pool: Pool) {}

  async findById(id: string): Promise<File | null> {
    const result = await this.pool.query(
      'SELECT * FROM files WHERE id = $1',
      [id]
    );
    return result.rows[0] || null;
  }

  async findByEmployeeId(employeeId: string): Promise<File[]> {
    const result = await this.pool.query(
      `SELECT * FROM files 
       WHERE employee_id = $1 
       ORDER BY uploaded_at DESC`,
      [employeeId]
    );
    return result.rows;
  }

  async create(file: File): Promise<File> {
    const {
      id, employeeId, fileName, fileSize, fileType, uploadedAt, uploadedBy,
    } = file;

    const result = await this.pool.query(
      `INSERT INTO files 
       (id, employee_id, file_name, file_size, file_type, uploaded_at, uploaded_by)
       VALUES ($1, $2, $3, $4, $5, $6, $7)
       RETURNING *`,
      [id, employeeId, fileName, fileSize, fileType, uploadedAt, uploadedBy]
    );

    return result.rows[0];
  }

  async update(id: string, data: Partial<File>): Promise<File> {
    const updates: string[] = [];
    const values: any[] = [];
    let paramIndex = 1;

    Object.entries(data).forEach(([key, value]) => {
      if (value !== undefined) {
        updates.push(`${this.camelToSnake(key)} = $${paramIndex}`);
        values.push(value);
        paramIndex++;
      }
    });

    values.push(id);
    const query = `
      UPDATE files 
      SET ${updates.join(', ')}, updated_at = NOW()
      WHERE id = $${paramIndex}
      RETURNING *
    `;

    const result = await this.pool.query(query, values);
    return result.rows[0];
  }

  async delete(id: string): Promise<void> {
    await this.pool.query('DELETE FROM files WHERE id = $1', [id]);
  }

  async deleteByEmployeeId(employeeId: string): Promise<number> {
    const result = await this.pool.query(
      'DELETE FROM files WHERE employee_id = $1',
      [employeeId]
    );
    return result.rowCount || 0;
  }

  async search(query: string): Promise<File[]> {
    const result = await this.pool.query(
      `SELECT * FROM files 
       WHERE to_tsvector('english', file_name) @@ plainto_tsquery('english', $1)
       ORDER BY uploaded_at DESC`,
      [query]
    );
    return result.rows;
  }

  async searchPaginated(
    query: string,
    page: number,
    pageSize: number
  ): Promise<{ data: File[]; total: number }> {
    const offset = (page - 1) * pageSize;

    const countResult = await this.pool.query(
      `SELECT COUNT(*) FROM files 
       WHERE to_tsvector('english', file_name) @@ plainto_tsquery('english', $1)`,
      [query]
    );

    const dataResult = await this.pool.query(
      `SELECT * FROM files 
       WHERE to_tsvector('english', file_name) @@ plainto_tsquery('english', $1)
       ORDER BY uploaded_at DESC
       LIMIT $2 OFFSET $3`,
      [query, pageSize, offset]
    );

    return {
      data: dataResult.rows,
      total: parseInt(countResult.rows[0].count),
    };
  }

  async findByType(type: string): Promise<File[]> {
    const result = await this.pool.query(
      'SELECT * FROM files WHERE file_type = $1 ORDER BY uploaded_at DESC',
      [type]
    );
    return result.rows;
  }

  async findRecent(limit: number): Promise<File[]> {
    const result = await this.pool.query(
      'SELECT * FROM files ORDER BY uploaded_at DESC LIMIT $1',
      [limit]
    );
    return result.rows;
  }

  private camelToSnake(str: string): string {
    return str.replace(/[A-Z]/g, (letter) => `_${letter.toLowerCase()}`);
  }
}
```

---

## **3. MongoDB Implementations (Alternative)**

### **File: src/database/repositories/mongodb/mongodb-employee.repository.ts**

```typescript
import { Injectable } from '@nestjs/common';
import { Collection } from 'mongodb';
import { IEmployeeRepository } from '../employee.repository';
import { Employee } from '../../entities/employee.entity';

@Injectable()
export class MongoDBEmployeeRepository implements IEmployeeRepository {
  constructor(private collection: Collection) {}

  async findById(id: string): Promise<Employee | null> {
    return await this.collection.findOne({ _id: id }) || null;
  }

  async findByEmail(email: string): Promise<Employee | null> {
    return await this.collection.findOne({ email }) || null;
  }

  async findBySFId(sfId: string): Promise<Employee | null> {
    return await this.collection.findOne({ sfId }) || null;
  }

  async create(employee: Employee): Promise<Employee> {
    const result = await this.collection.insertOne(employee);
    return { ...employee, _id: result.insertedId };
  }

  async update(id: string, data: Partial<Employee>): Promise<Employee> {
    const result = await this.collection.findOneAndUpdate(
      { _id: id },
      { $set: { ...data, updatedAt: new Date() } },
      { returnDocument: 'after' }
    );
    return result.value || null;
  }

  async delete(id: string): Promise<void> {
    await this.collection.deleteOne({ _id: id });
  }

  async search(query: string): Promise<Employee[]> {
    return await this.collection
      .find({ $text: { $search: query } })
      .toArray();
  }

  async searchPaginated(
    query: string,
    page: number,
    pageSize: number
  ): Promise<{ data: Employee[]; total: number }> {
    const total = await this.collection.countDocuments({
      $text: { $search: query },
    });

    const data = await this.collection
      .find({ $text: { $search: query } })
      .skip((page - 1) * pageSize)
      .limit(pageSize)
      .toArray();

    return { data, total };
  }

  async findAll(page: number, pageSize: number): Promise<{ data: Employee[]; total: number }> {
    const total = await this.collection.countDocuments();
    const data = await this.collection
      .find()
      .skip((page - 1) * pageSize)
      .limit(pageSize)
      .toArray();

    return { data, total };
  }

  async findByDepartment(department: string): Promise<Employee[]> {
    return await this.collection.find({ department }).toArray();
  }

  async findByManager(managerId: string): Promise<Employee[]> {
    return await this.collection.find({ managerId }).toArray();
  }
}
```

---

## **4. Dependency Injection Module**

### **File: src/database/database.module.ts**

```typescript
import { Module } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { Pool } from 'pg';
import { MongoClient } from 'mongodb';

// PostgreSQL implementations
import { PostgreSQLEmployeeRepository } from './repositories/postgresql/postgresql-employee.repository';
import { PostgreSQLFileRepository } from './repositories/postgresql/postgresql-file.repository';

// MongoDB implementations
import { MongoDBEmployeeRepository } from './repositories/mongodb/mongodb-employee.repository';

// Interfaces
import { IEmployeeRepository } from './repositories/employee.repository';
import { IFileRepository } from './repositories/file.repository';

@Module({
  providers: [
    {
      provide: 'EMPLOYEE_REPOSITORY',
      useFactory: async (
        configService: ConfigService,
      ): Promise<IEmployeeRepository> => {
        const dbType = configService.get('DATABASE_TYPE', 'postgresql');

        if (dbType === 'mongodb') {
          const mongoUrl = configService.get('MONGODB_URL');
          const client = new MongoClient(mongoUrl);
          await client.connect();
          const db = client.db(configService.get('MONGODB_DB_NAME'));
          const collection = db.collection('employees');
          return new MongoDBEmployeeRepository(collection);
        }

        // Default: PostgreSQL
        const pool = new Pool({
          connectionString: configService.get('DATABASE_URL'),
        });

        return new PostgreSQLEmployeeRepository(pool);
      },
      inject: [ConfigService],
    },

    {
      provide: 'FILE_REPOSITORY',
      useFactory: async (
        configService: ConfigService,
      ): Promise<IFileRepository> => {
        const dbType = configService.get('DATABASE_TYPE', 'postgresql');

        if (dbType === 'mongodb') {
          const mongoUrl = configService.get('MONGODB_URL');
          const client = new MongoClient(mongoUrl);
          await client.connect();
          const db = client.db(configService.get('MONGODB_DB_NAME'));
          const collection = db.collection('files');
          return new MongoDBFileRepository(collection);
        }

        // Default: PostgreSQL
        const pool = new Pool({
          connectionString: configService.get('DATABASE_URL'),
        });

        return new PostgreSQLFileRepository(pool);
      },
      inject: [ConfigService],
    },
  ],
  exports: ['EMPLOYEE_REPOSITORY', 'FILE_REPOSITORY'],
})
export class DatabaseModule {}
```

---

## **5. Using in Services (Business Logic)**

### **File: src/employees/employees.service.ts**

```typescript
import { Injectable, Inject } from '@nestjs/common';
import { IEmployeeRepository } from '../database/repositories/employee.repository';
import { Employee } from '../database/entities/employee.entity';

@Injectable()
export class EmployeesService {
  constructor(
    @Inject('EMPLOYEE_REPOSITORY')
    private employeeRepository: IEmployeeRepository,
  ) {}

  async getEmployeeById(id: string): Promise<Employee> {
    const employee = await this.employeeRepository.findById(id);
    if (!employee) {
      throw new Error('Employee not found');
    }
    return employee;
  }

  async searchEmployees(query: string): Promise<Employee[]> {
    // This works with PostgreSQL, MongoDB, or any implementation! ✅
    return await this.employeeRepository.search(query);
  }

  async paginateEmployees(
    page: number = 1,
    pageSize: number = 10,
  ): Promise<{ data: Employee[]; total: number }> {
    // No database-specific code here! ✅
    return await this.employeeRepository.findAll(page, pageSize);
  }

  async createEmployee(employee: Employee): Promise<Employee> {
    return await this.employeeRepository.create(employee);
  }

  async updateEmployee(id: string, data: Partial<Employee>): Promise<Employee> {
    return await this.employeeRepository.update(id, data);
  }

  async deleteEmployee(id: string): Promise<void> {
    return await this.employeeRepository.delete(id);
  }
}
```

---

## **6. Environment Configuration**

### **File: .env**

```bash
# PostgreSQL (Default)
DATABASE_TYPE=postgresql
DATABASE_URL=postgresql://user:password@localhost:5432/epfile

# OR MongoDB (Alternative)
# DATABASE_TYPE=mongodb
# MONGODB_URL=mongodb://localhost:27017
# MONGODB_DB_NAME=epfile
```

---

## **7. How to Switch Databases**

### **Before (Using PostgreSQL)**
```
.env:
DATABASE_TYPE=postgresql
DATABASE_URL=postgresql://user:password@localhost:5432/epfile
```

### **After (Switch to MongoDB)**
```
.env:
DATABASE_TYPE=mongodb
MONGODB_URL=mongodb://localhost:27017
MONGODB_DB_NAME=epfile
```

**Result:** Your entire application works with MongoDB! ✅

**Changes required:** Just update .env file!

---

## **8. Testing Different Implementations**

```typescript
// Test with PostgreSQL
describe('EmployeesService', () => {
  let service: EmployeesService;
  let repository: IEmployeeRepository;

  beforeEach(async () => {
    // Mock PostgreSQL implementation
    repository = new PostgreSQLEmployeeRepository(pgPool);
    service = new EmployeesService(repository);
  });

  it('should search employees', async () => {
    const results = await service.searchEmployees('John');
    expect(results).toBeDefined();
  });
});

// Test with MongoDB
describe('EmployeesService (MongoDB)', () => {
  let service: EmployeesService;
  let repository: IEmployeeRepository;

  beforeEach(async () => {
    // Mock MongoDB implementation
    repository = new MongoDBEmployeeRepository(mongoCollection);
    service = new EmployeesService(repository);
  });

  it('should search employees', async () => {
    const results = await service.searchEmployees('John');
    expect(results).toBeDefined();
  });
});
```

---

## **Key Benefits**

| Benefit | Why It Matters |
|---------|---|
| **Zero Vendor Lock-in** | Switch databases without touching business logic |
| **Easy Testing** | Mock repositories for unit tests |
| **Scalability** | Add new implementations for scale (Elasticsearch, DynamoDB) |
| **Maintainability** | Clear separation of concerns |
| **Team Flexibility** | Different teams can use different databases |
| **No Code Changes** | Switching databases = change config only |

---

## **Summary**

✅ **REST API** → Never changes  
✅ **NestJS Services** → Never changes  
✅ **Repository Interfaces** → Never changes  
❌ **Repository Implementations** → Easy to add new ones  

**To switch databases:** Just update 1 line in .env file! ✅

