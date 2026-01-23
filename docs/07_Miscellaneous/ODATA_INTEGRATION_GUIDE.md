# OData Integration Guide: NestJS & Next.js

## Table of Contents
1. [Introduction](#introduction)
2. [Prerequisites](#prerequisites)
3. [NestJS Backend Setup](#nestjs-backend-setup)
4. [Next.js Frontend Setup](#nextjs-frontend-setup)
5. [OData Query Examples](#odata-query-examples)
6. [Best Practices](#best-practices)
7. [Troubleshooting](#troubleshooting)

---

## Introduction

OData (Open Data Protocol) is a standardized protocol for querying and updating data. It provides a uniform way to expose data through REST APIs with built-in support for:
- **Filtering** - `$filter`
- **Sorting** - `$orderby`
- **Pagination** - `$skip`, `$top`
- **Field Selection** - `$select`
- **Expansion** - `$expand`
- **Metadata** - `$metadata`

This guide covers implementing OData in a NestJS + Next.js architecture.

---

## Prerequisites

### Packages Required

**NestJS Backend:**
```bash
npm install odata-v4-server odata-v4-expression-parser express
npm install @nestjs/common @nestjs/core @nestjs/platform-express
```

**Next.js Frontend:**
```bash
npm install odata-js-client axios
# or
npm install olingo-js axios
```

---

## NestJS Backend Setup

### Step 1: Create an OData Service

Create `src/odata/odata.service.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { ODataHttpRequest, ODataHttpResponse } from 'odata-v4-server';

export interface IDocument {
  id: string;
  title: string;
  description: string;
  createdDate: Date;
  author: string;
  category: string;
  status: 'draft' | 'published' | 'archived';
}

@Injectable()
export class ODataService {
  private documents: IDocument[] = [
    {
      id: '1',
      title: 'Document 1',
      description: 'Sample document',
      createdDate: new Date('2025-01-01'),
      author: 'John Doe',
      category: 'finance',
      status: 'published',
    },
    {
      id: '2',
      title: 'Document 2',
      description: 'Another sample',
      createdDate: new Date('2025-01-15'),
      author: 'Jane Smith',
      category: 'hr',
      status: 'draft',
    },
  ];

  /**
   * Get all documents (with OData query support)
   */
  getDocuments(query: any): IDocument[] {
    let results = [...this.documents];

    // Apply filtering
    if (query.$filter) {
      results = this.applyFilter(results, query.$filter);
    }

    // Apply sorting
    if (query.$orderby) {
      results = this.applySorting(results, query.$orderby);
    }

    // Apply pagination
    const skip = query.$skip || 0;
    const top = query.$top || 10;
    results = results.slice(skip, skip + top);

    // Apply field selection
    if (query.$select) {
      results = this.applySelect(results, query.$select);
    }

    return results;
  }

  private applyFilter(data: IDocument[], filter: string): IDocument[] {
    // Simple filter implementation
    // For production, use odata-v4-expression-parser
    return data.filter((item) => {
      if (filter.includes('status eq')) {
        const status = filter.split("'")[1];
        return item.status === status;
      }
      if (filter.includes('category eq')) {
        const category = filter.split("'")[1];
        return item.category === category;
      }
      return true;
    });
  }

  private applySorting(data: IDocument[], orderby: string): IDocument[] {
    const [field, direction] = orderby.split(' ');
    return data.sort((a, b) => {
      const aVal = a[field];
      const bVal = b[field];
      const comparison = aVal < bVal ? -1 : aVal > bVal ? 1 : 0;
      return direction === 'desc' ? -comparison : comparison;
    });
  }

  private applySelect(data: IDocument[], select: string): any[] {
    const fields = select.split(',').map((f) => f.trim());
    return data.map((item) => {
      const selected = {};
      fields.forEach((field) => {
        selected[field] = item[field];
      });
      return selected;
    });
  }

  /**
   * Get single document by ID
   */
  getDocumentById(id: string): IDocument | undefined {
    return this.documents.find((doc) => doc.id === id);
  }

  /**
   * Create new document
   */
  createDocument(document: Omit<IDocument, 'id'>): IDocument {
    const newDoc: IDocument = {
      id: String(this.documents.length + 1),
      ...document,
    };
    this.documents.push(newDoc);
    return newDoc;
  }

  /**
   * Update document
   */
  updateDocument(id: string, updates: Partial<IDocument>): IDocument | null {
    const doc = this.documents.find((d) => d.id === id);
    if (!doc) return null;
    Object.assign(doc, updates);
    return doc;
  }

  /**
   * Delete document
   */
  deleteDocument(id: string): boolean {
    const index = this.documents.findIndex((d) => d.id === id);
    if (index === -1) return false;
    this.documents.splice(index, 1);
    return true;
  }
}
```

### Step 2: Create OData Controller

Create `src/odata/odata.controller.ts`:

```typescript
import {
  Controller,
  Get,
  Post,
  Put,
  Delete,
  Param,
  Body,
  Query,
  Res,
  HttpStatus,
} from '@nestjs/common';
import { Response } from 'express';
import { ODataService, IDocument } from './odata.service';

@Controller('odata/v4')
export class ODataController {
  constructor(private readonly odataService: ODataService) {}

  /**
   * OData Metadata endpoint
   * GET /odata/v4/$metadata
   */
  @Get('$metadata')
  getMetadata(@Res() res: Response) {
    const metadata = `<?xml version="1.0" encoding="utf-8"?>
    <edmx:Edmx Version="4.0" xmlns:edmx="http://docs.oasis-open.org/odata/ns/edmx">
      <edmx:DataServices>
        <Schema Namespace="ePFile.OData" xmlns="http://docs.oasis-open.org/odata/ns/edm">
          <EntityType Name="Document">
            <Key>
              <PropertyRef Name="id"/>
            </Key>
            <Property Name="id" Type="Edm.String" Nullable="false"/>
            <Property Name="title" Type="Edm.String"/>
            <Property Name="description" Type="Edm.String"/>
            <Property Name="createdDate" Type="Edm.DateTimeOffset"/>
            <Property Name="author" Type="Edm.String"/>
            <Property Name="category" Type="Edm.String"/>
            <Property Name="status" Type="Edm.String"/>
          </EntityType>
          <EntityContainer Name="ePFileService">
            <EntitySet Name="Documents" EntityType="ePFile.OData.Document"/>
          </EntityContainer>
        </Schema>
      </edmx:DataServices>
    </edmx:Edmx>`;

    res.type('application/xml').send(metadata);
  }

  /**
   * Get all documents with OData query support
   * GET /odata/v4/Documents?$filter=status eq 'published'&$orderby=createdDate desc&$top=10&$skip=0
   */
  @Get('Documents')
  getDocuments(
    @Query('$filter') filter?: string,
    @Query('$orderby') orderby?: string,
    @Query('$skip') skip?: number,
    @Query('$top') top?: number,
    @Query('$select') select?: string,
    @Res() res: Response,
  ) {
    const query = { $filter: filter, $orderby: orderby, $skip: skip, $top: top, $select: select };
    const data = this.odataService.getDocuments(query);

    return res.json({
      '@odata.context': "http://localhost:3000/odata/v4/$metadata#Documents",
      value: data,
    });
  }

  /**
   * Get single document
   * GET /odata/v4/Documents('1')
   */
  @Get('Documents/:id')
  getDocumentById(@Param('id') id: string, @Res() res: Response) {
    const document = this.odataService.getDocumentById(id);

    if (!document) {
      return res.status(HttpStatus.NOT_FOUND).json({ error: 'Document not found' });
    }

    return res.json({
      '@odata.context': "http://localhost:3000/odata/v4/$metadata#Documents/$entity",
      ...document,
    });
  }

  /**
   * Create new document
   * POST /odata/v4/Documents
   */
  @Post('Documents')
  createDocument(@Body() body: Omit<IDocument, 'id'>, @Res() res: Response) {
    const newDocument = this.odataService.createDocument(body);
    res.status(HttpStatus.CREATED);
    return res.json({
      '@odata.context': "http://localhost:3000/odata/v4/$metadata#Documents/$entity",
      ...newDocument,
    });
  }

  /**
   * Update document
   * PUT /odata/v4/Documents('1')
   */
  @Put('Documents/:id')
  updateDocument(
    @Param('id') id: string,
    @Body() body: Partial<IDocument>,
    @Res() res: Response,
  ) {
    const updated = this.odataService.updateDocument(id, body);

    if (!updated) {
      return res.status(HttpStatus.NOT_FOUND).json({ error: 'Document not found' });
    }

    return res.json({
      '@odata.context': "http://localhost:3000/odata/v4/$metadata#Documents/$entity",
      ...updated,
    });
  }

  /**
   * Delete document
   * DELETE /odata/v4/Documents('1')
   */
  @Delete('Documents/:id')
  deleteDocument(@Param('id') id: string, @Res() res: Response) {
    const success = this.odataService.deleteDocument(id);

    if (!success) {
      return res.status(HttpStatus.NOT_FOUND).json({ error: 'Document not found' });
    }

    res.status(HttpStatus.NO_CONTENT);
    return res.send();
  }
}
```

### Step 3: Register OData Module

Create `src/odata/odata.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { ODataController } from './odata.controller';
import { ODataService } from './odata.service';

@Module({
  controllers: [ODataController],
  providers: [ODataService],
  exports: [ODataService],
})
export class ODataModule {}
```

### Step 4: Add to App Module

Update `src/app.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { ODataModule } from './odata/odata.module';

@Module({
  imports: [ODataModule],
})
export class AppModule {}
```

---

## Next.js Frontend Setup

### Step 1: Create OData Client Service

Create `lib/odata-client.ts`:

```typescript
import axios, { AxiosInstance } from 'axios';

export interface ODataQuery {
  $filter?: string;
  $orderby?: string;
  $skip?: number;
  $top?: number;
  $select?: string;
  $expand?: string;
}

export class ODataClient {
  private client: AxiosInstance;
  private baseUrl: string;

  constructor(baseUrl: string = 'http://localhost:3000') {
    this.baseUrl = baseUrl;
    this.client = axios.create({
      baseURL: `${baseUrl}/odata/v4`,
      headers: {
        'Content-Type': 'application/json',
        Accept: 'application/json',
      },
    });
  }

  /**
   * Build OData query string
   */
  private buildQueryString(query: ODataQuery): string {
    const params = new URLSearchParams();

    if (query.$filter) params.append('$filter', query.$filter);
    if (query.$orderby) params.append('$orderby', query.$orderby);
    if (query.$skip !== undefined) params.append('$skip', String(query.$skip));
    if (query.$top !== undefined) params.append('$top', String(query.$top));
    if (query.$select) params.append('$select', query.$select);
    if (query.$expand) params.append('$expand', query.$expand);

    return params.toString();
  }

  /**
   * Get all documents
   */
  async getDocuments(query?: ODataQuery) {
    const queryString = query ? `?${this.buildQueryString(query)}` : '';
    const response = await this.client.get(`/Documents${queryString}`);
    return response.data.value || response.data;
  }

  /**
   * Get single document by ID
   */
  async getDocumentById(id: string) {
    const response = await this.client.get(`/Documents('${id}')`);
    return response.data;
  }

  /**
   * Create new document
   */
  async createDocument(data: any) {
    const response = await this.client.post('/Documents', data);
    return response.data;
  }

  /**
   * Update document
   */
  async updateDocument(id: string, data: Partial<any>) {
    const response = await this.client.put(`/Documents('${id}')`, data);
    return response.data;
  }

  /**
   * Delete document
   */
  async deleteDocument(id: string) {
    await this.client.delete(`/Documents('${id}')`);
    return true;
  }

  /**
   * Get metadata
   */
  async getMetadata() {
    const response = await this.client.get('/$metadata', {
      responseType: 'text',
    });
    return response.data;
  }
}

// Export singleton instance
export const odataClient = new ODataClient();
```

### Step 2: Create React Hook for OData

Create `hooks/useOData.ts`:

```typescript
import { useState, useEffect, useCallback } from 'react';
import { ODataClient, ODataQuery } from '@/lib/odata-client';

export interface UseODataOptions {
  query?: ODataQuery;
  skip?: boolean;
}

export function useOData(entityName: string, options: UseODataOptions = {}) {
  const [data, setData] = useState<any[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<Error | null>(null);

  const client = new ODataClient();

  const fetchData = useCallback(async () => {
    if (options.skip) return;

    try {
      setLoading(true);
      setError(null);

      // Dynamically fetch from entity
      const endpoint = entityName === 'Documents' ? 'Documents' : entityName;
      const response = await client.getDocuments(options.query);

      setData(Array.isArray(response) ? response : []);
    } catch (err) {
      setError(err instanceof Error ? err : new Error('Unknown error'));
    } finally {
      setLoading(false);
    }
  }, [entityName, options.query, options.skip]);

  useEffect(() => {
    fetchData();
  }, [fetchData]);

  const refetch = useCallback(() => {
    fetchData();
  }, [fetchData]);

  return { data, loading, error, refetch };
}
```

### Step 3: Create Example Component

Create `components/DocumentList.tsx`:

```typescript
'use client';

import { useState } from 'react';
import { useOData } from '@/hooks/useOData';
import { odataClient } from '@/lib/odata-client';

export default function DocumentList() {
  const [filter, setFilter] = useState('');
  const [orderby, setOrderby] = useState('');

  const { data: documents, loading, error, refetch } = useOData('Documents', {
    query: {
      $filter: filter || undefined,
      $orderby: orderby || undefined,
      $top: 10,
    },
  });

  const handleCreateDocument = async () => {
    try {
      await odataClient.createDocument({
        title: 'New Document',
        description: 'Sample description',
        author: 'Current User',
        category: 'general',
        status: 'draft',
        createdDate: new Date(),
      });
      refetch();
    } catch (err) {
      console.error('Error creating document:', err);
    }
  };

  const handleDeleteDocument = async (id: string) => {
    try {
      await odataClient.deleteDocument(id);
      refetch();
    } catch (err) {
      console.error('Error deleting document:', err);
    }
  };

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return (
    <div className="p-4">
      <h1 className="text-2xl font-bold mb-4">Documents</h1>

      <div className="mb-4 space-y-2">
        <input
          type="text"
          placeholder="Filter (e.g., status eq 'published')"
          value={filter}
          onChange={(e) => setFilter(e.target.value)}
          className="border p-2 w-full"
        />
        <input
          type="text"
          placeholder="Order by (e.g., createdDate desc)"
          value={orderby}
          onChange={(e) => setOrderby(e.target.value)}
          className="border p-2 w-full"
        />
        <button
          onClick={refetch}
          className="bg-blue-500 text-white px-4 py-2 rounded"
        >
          Apply Filters
        </button>
        <button
          onClick={handleCreateDocument}
          className="bg-green-500 text-white px-4 py-2 rounded ml-2"
        >
          Create Document
        </button>
      </div>

      <table className="min-w-full border-collapse border border-gray-300">
        <thead className="bg-gray-100">
          <tr>
            <th className="border border-gray-300 p-2">Title</th>
            <th className="border border-gray-300 p-2">Author</th>
            <th className="border border-gray-300 p-2">Category</th>
            <th className="border border-gray-300 p-2">Status</th>
            <th className="border border-gray-300 p-2">Actions</th>
          </tr>
        </thead>
        <tbody>
          {documents.map((doc) => (
            <tr key={doc.id}>
              <td className="border border-gray-300 p-2">{doc.title}</td>
              <td className="border border-gray-300 p-2">{doc.author}</td>
              <td className="border border-gray-300 p-2">{doc.category}</td>
              <td className="border border-gray-300 p-2">{doc.status}</td>
              <td className="border border-gray-300 p-2">
                <button
                  onClick={() => handleDeleteDocument(doc.id)}
                  className="bg-red-500 text-white px-2 py-1 rounded text-sm"
                >
                  Delete
                </button>
              </td>
            </tr>
          ))}
        </tbody>
      </table>

      <p className="mt-4 text-gray-600">
        Total documents: {documents.length}
      </p>
    </div>
  );
}
```

---

## OData Query Examples

### Basic Queries

#### 1. Get All Documents
```
GET /odata/v4/Documents
```

#### 2. Filter by Status
```
GET /odata/v4/Documents?$filter=status eq 'published'
```

#### 3. Filter by Category
```
GET /odata/v4/Documents?$filter=category eq 'finance'
```

#### 4. Multiple Filters (AND)
```
GET /odata/v4/Documents?$filter=status eq 'published' and category eq 'finance'
```

#### 5. Filter by Date
```
GET /odata/v4/Documents?$filter=createdDate gt 2025-01-01T00:00:00Z
```

### Sorting

#### Sort Ascending
```
GET /odata/v4/Documents?$orderby=createdDate asc
```

#### Sort Descending
```
GET /odata/v4/Documents?$orderby=createdDate desc
```

#### Multiple Sort Fields
```
GET /odata/v4/Documents?$orderby=category asc, createdDate desc
```

### Pagination

#### Skip and Top
```
GET /odata/v4/Documents?$skip=10&$top=20
```

### Field Selection

#### Select Specific Fields
```
GET /odata/v4/Documents?$select=id,title,author
```

### Complex Queries

#### Combined Query
```
GET /odata/v4/Documents?$filter=status eq 'published'&$orderby=createdDate desc&$skip=0&$top=10&$select=id,title,author,createdDate
```

---

## Best Practices

### 1. **Error Handling**
Always handle errors gracefully:
```typescript
try {
  const documents = await odataClient.getDocuments();
} catch (error) {
  console.error('Failed to fetch documents:', error);
  // Show user-friendly error message
}
```

### 2. **Pagination**
Always paginate large result sets:
```typescript
const query = {
  $skip: pageNumber * pageSize,
  $top: pageSize,
};
```

### 3. **Field Selection**
Select only required fields to reduce payload:
```typescript
const query = {
  $select: 'id,title,author',
};
```

### 4. **Caching**
Implement caching for frequently accessed data:
```typescript
import { useMemo } from 'react';

const cachedDocuments = useMemo(
  () => documents,
  [documents]
);
```

### 5. **Type Safety**
Define interfaces for your entities:
```typescript
export interface Document {
  id: string;
  title: string;
  description: string;
  status: 'draft' | 'published' | 'archived';
}
```

### 6. **API Versioning**
Always version your OData API:
```
/odata/v4/Documents  // v4 in the path
```

---

## Troubleshooting

### Issue: CORS Errors

**Solution:** Enable CORS in NestJS:
```typescript
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.enableCors({
    origin: 'http://localhost:3000',
    credentials: true,
  });
  await app.listen(3001);
}

bootstrap();
```

### Issue: Invalid Filter Syntax

**Solution:** Always encode special characters:
```typescript
const filter = encodeURIComponent("status eq 'published'");
```

### Issue: 404 on Entity Endpoints

**Solution:** Ensure controller routes match the OData convention:
```typescript
@Get('Documents')  // Plural for collections
@Get('Documents/:id')  // Singular parameter
```

### Issue: Metadata Not Loading

**Solution:** Verify metadata endpoint returns proper XML:
```typescript
GET /odata/v4/$metadata
Content-Type: application/xml
```

---

## Summary

This guide provides a complete implementation of OData in a NestJS + Next.js stack. Key takeaways:

✅ NestJS exposes OData-compliant REST endpoints  
✅ Next.js consumes data via OData queries  
✅ Support for filtering, sorting, and pagination  
✅ Metadata endpoint describes available entities  
✅ Type-safe with TypeScript interfaces  

For production deployments, consider:
- Advanced filtering with `odata-v4-expression-parser`
- Database integration (ORM)
- Authentication/Authorization
- Rate limiting
- Query optimization

---

## Related Documentation
- [MULTI_TENANCY_GUIDE.md](MULTI_TENANCY_GUIDE.md)
- [DATABASE_ABSTRACTION_PATTERN.md](DATABASE_ABSTRACTION_PATTERN.md)
- [ARCHITECTURE.md](ARCHITECTURE.md)
