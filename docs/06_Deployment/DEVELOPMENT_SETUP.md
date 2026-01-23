````markdown
# ePFile System - Development Setup Guide

## **Database Architecture: PostgreSQL + Redis**

The ePFile system uses **PostgreSQL** (primary database) and **Redis** (caching layer). Both run in Docker containers for easy local development.

> **Why this stack?** PostgreSQL handles structured data (employees, files, audit logs) with ACID compliance. Redis provides sub-millisecond caching for sessions and real-time notifications. See [DATABASE_STACK_COMPARISON.md](./DATABASE_STACK_COMPARISON.md) for comprehensive analysis and comparisons with alternatives.

---

## **Quick Start**

Get the ePFile system running locally in 15 minutes.

---

## **Prerequisites**

### **Required Software**
- **Node.js** 18+ ([Download](https://nodejs.org/))
- **Docker Desktop** ([Download](https://www.docker.com/products/docker-desktop))
- **Git** ([Download](https://git-scm.com/))
- **VS Code** ([Download](https://code.visualstudio.com/)) - Optional but recommended

### **Verify Installation**
```bash
node --version      # v18.0.0 or higher
npm --version       # 9.0.0 or higher
docker --version    # 20.0.0 or higher
git --version       # 2.30.0 or higher
```

---

## **Project Structure Setup**

### **1. Clone the Repository**

```bash
cd c:\Users\basingh\OneDrive\ -\ ABeam\ Consulting\ Ltd\Documents\Personal\01_Projects
git clone <repository-url> ePFile
cd ePFile
```

### **2. Initialize Project**

```bash
# Create workspace structure
mkdir -p frontend backend shared infrastructure/aws infrastructure/k8s docs

# Initialize npm workspaces
npm init -w ./frontend -y
npm init -w ./backend -y
npm init -w ./shared -y
```

### **3. Install Dependencies**

```bash
# Install root dependencies
npm install

# Install workspace dependencies
npm install --workspace=frontend
npm install --workspace=backend
npm install --workspace=shared
```

---

## **Backend Setup (NestJS)**

### **1. Create Backend Project**

```bash
cd backend

# Install NestJS CLI
npm install -g @nestjs/cli

# Generate NestJS project structure
nest new . --package-manager npm --skip-git
```

### **2. Install Required Packages**

```bash
npm install @nestjs/common @nestjs/core @nestjs/config @nestjs/typeorm @nestjs/jwt @nestjs/passport passport passport-jwt
npm install typeorm pg redis @nestjs/redis
npm install axios dotenv joi
npm install --save-dev @types/node @types/express typescript
```

### **3. Setup Database**

Create `docker-compose.yml` in project root:

```yaml
version: '3.9'

services:
  # PostgreSQL Database
  postgres:
    image: postgres:15-alpine
    container_name: epfile-postgres
    environment:
      POSTGRES_USER: epfile_user
      POSTGRES_PASSWORD: epfile_password_123
      POSTGRES_DB: epfile_db
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U epfile_user"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis Cache
  redis:
    image: redis:7-alpine
    container_name: epfile-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Elasticsearch (Optional - for full-text search)
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.5.0
    container_name: epfile-elasticsearch
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    ports:
      - "9200:9200"
    volumes:
      - elasticsearch_data:/usr/share/elasticsearch/data
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:9200/_cluster/health || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Adminer (Database UI)
  adminer:
    image: adminer:latest
    container_name: epfile-adminer
    ports:
      - "8080:8080"
    depends_on:
      - postgres

volumes:
  postgres_data:
  redis_data:
  elasticsearch_data:
```

### **4. Start Services**

```bash
# Start all services
docker-compose up -d

# Verify services are running
docker-compose ps

# View logs
docker-compose logs -f
```

**Access Points:**
- PostgreSQL: `localhost:5432`
- Redis: `localhost:6379`
- Elasticsearch: `http://localhost:9200`
- Adminer (DB Admin): `http://localhost:8080`

### **5. Create Backend Configuration**

Create `backend/.env`:

```bash
# Server
NODE_ENV=development
PORT=3001
LOG_LEVEL=debug

# Database
DATABASE_URL=postgresql://epfile_user:epfile_password_123@localhost:5432/epfile_db
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USER=epfile_user
DATABASE_PASSWORD=epfile_password_123
DATABASE_NAME=epfile_db

# Redis
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRATION=3600

# SuccessFactors Configuration
SUCCESSFACTORS_URL=https://api.successfactors.com
SF_CLIENT_ID=your_sf_client_id
SF_CLIENT_SECRET=your_sf_client_secret
SF_OAUTH_REDIRECT_URI=http://localhost:3001/api/auth/callback
SF_WEBHOOK_SECRET=your_webhook_secret

# AWS (For S3 file uploads)
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your_aws_key
AWS_SECRET_ACCESS_KEY=your_aws_secret
AWS_S3_BUCKET=epfile-dev-bucket

# Frontend URL
FRONTEND_URL=http://localhost:3000
```

### **6. Create NestJS Main Module**

Create `backend/src/main.ts`:

```typescript
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { ValidationPipe } from '@nestjs/common';
import * as dotenv from 'dotenv';

dotenv.config();

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Enable CORS
  app.enableCors({
    origin: process.env.FRONTEND_URL || 'http://localhost:3000',
    credentials: true,
  });

  // Global validation pipe
  app.useGlobalPipes(new ValidationPipe({ whitelist: true }));

  const port = process.env.PORT || 3001;
  await app.listen(port);
  console.log(`Server running on http://localhost:${port}`);
}

bootstrap();
```

### **7. Start Backend Development Server**

```bash
cd backend
npm run start:dev
```

---

## **Frontend Setup (Next.js)**

### **1. Create Frontend Project**

```bash
cd frontend
npx create-next-app@latest . --typescript --tailwind --eslint

# Or initialize manually
npm init -y
npm install next react react-dom
```

### **2. Install Frontend Dependencies**

```bash
npm install axios next-auth zustand @tanstack/react-query
npm install -D tailwindcss postcss autoprefixer
npm install react-dropzone next-auth
```

### **3. Create Frontend Configuration**

Create `frontend/.env.local`:

```bash
# API Configuration
NEXT_PUBLIC_API_URL=http://localhost:3001/api
API_SECRET=your_super_secret_key_change_in_production

# SuccessFactors OAuth
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your_nextauth_secret_key
NEXT_PUBLIC_SF_CLIENT_ID=your_sf_client_id
```

### **4. Setup NextAuth for SuccessFactors SSO**

Create `frontend/app/api/auth/[...nextauth]/route.ts`:

```typescript
import NextAuth from "next-auth";
import type { NextAuthOptions } from "next-auth";
import CredentialsProvider from "next-auth/providers/credentials";

const authOptions: NextAuthOptions = {
  providers: [
    CredentialsProvider({
      name: "SuccessFactors",
      credentials: {
        email: { label: "Email", type: "email" },
        password: { label: "Password", type: "password" }
      },
      async authorize(credentials) {
        // Call backend SF login endpoint
        const res = await fetch(`${process.env.NEXT_PUBLIC_API_URL}/auth/login`, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(credentials)
        });

        if (res.ok) {
          const user = await res.json();
          return user;
        }
        return null;
      }
    })
  ],
  session: { strategy: "jwt" },
  callbacks: {
    async jwt({ token, user }) {
      if (user) token.user = user;
      return token;
    },
    async session({ session, token }) {
      session.user = token.user;
      return session;
    }
  }
};

const handler = NextAuth(authOptions);
export { handler as GET, handler as POST };
```

### **5. Create Pages Structure**

```bash
# Create app directory structure
mkdir -p app/{auth,dashboard,files,admin}
mkdir -p components/{FileUpload,FileViewer,Navigation}
mkdir -p services
```

### **6. Create Basic Pages**

Create `frontend/app/page.tsx`:

```typescript
'use client';

import { useSession, signIn } from 'next-auth/react';
import { useRouter } from 'next/navigation';
import { useEffect } from 'react';

export default function Home() {
  const { data: session, status } = useSession();
  const router = useRouter();

  useEffect(() => {
    if (status === 'unauthenticated') {
      router.push('/auth/login');
    } else if (status === 'authenticated') {
      router.push('/dashboard');
    }
  }, [status, router]);

  return (
    <div className="flex items-center justify-center min-h-screen">
      <div className="text-center">
        <h1 className="text-4xl font-bold mb-4">ePFile System</h1>
        <p className="text-gray-600 mb-8">Loading...</p>
      </div>
    </div>
  );
}
```

### **7. Start Frontend Development Server**

```bash
cd frontend
npm run dev
```

**Access:** `http://localhost:3000`

---

## **Integrated Development Workflow**

### **Terminal 1: Backend**
```bash
cd backend
npm run start:dev
# Logs: API running on http://localhost:3001
```

### **Terminal 2: Frontend**
```bash
cd frontend
npm run dev
# Logs: App running on http://localhost:3000
```

### **Terminal 3: Database (Optional)**
```bash
# Monitor database logs
docker-compose logs -f postgres
```

---

## **Database Migrations**

### **1. Create Migration**

```bash
cd backend
npm run typeorm migration:create -- src/database/migrations/CreateInitialSchema
```

### **2. Edit Migration File**

The migration file will be created in `src/database/migrations/`. Add your schema:

```typescript
// src/database/migrations/1234567890000-CreateInitialSchema.ts

import { MigrationInterface, QueryRunner, Table } from "typeorm";

export class CreateInitialSchema1234567890000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    // Create tables here
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    // Drop tables here
  }
}
```

### **3. Run Migrations**

```bash
cd backend
npm run typeorm migration:run
```

---

## **Testing**

### **Unit Tests (Jest)**

```bash
# Run tests
cd backend
npm run test

# Run tests in watch mode
npm run test:watch

# Generate coverage report
npm run test:cov
```

### **E2E Tests**

```bash
# Run E2E tests
npm run test:e2e

# Watch mode
npm run test:e2e -- --watch
```

---

## **Code Style & Formatting**

### **Setup ESLint & Prettier**

```bash
npm install --save-dev eslint prettier eslint-config-prettier
```

### **Format Code**

```bash
# Format all files
npm run format

# Check formatting
npm run format:check
```

---

## **Building for Production**

### **Build Backend**

```bash
cd backend
npm run build
```

### **Build Frontend**

```bash
cd frontend
npm run build
```

### **Start Production Server**

```bash
# Backend
cd backend
npm run start

# Frontend
cd frontend
npm run start
```

---

## **Docker Containerization**

### **Backend Dockerfile**

Create `backend/Dockerfile`:

```dockerfile
FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy source code
COPY . .

# Build application
RUN npm run build

# Expose port
EXPOSE 3001

# Start application
CMD ["npm", "run", "start"]
```

### **Frontend Dockerfile**

Create `frontend/Dockerfile`:

```dockerfile
FROM node:18-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM node:18-alpine

WORKDIR /app
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package*.json ./

EXPOSE 3000

CMD ["npm", "run", "start"]
```

### **Build Images**

```bash
docker build -t epfile-backend:latest ./backend
docker build -t epfile-frontend:latest ./frontend
```

---

## **Troubleshooting**

### **Port Already in Use**

```bash
# Kill process on port 3001
lsof -ti:3001 | xargs kill -9

# Or use different port
PORT=3002 npm run start:dev
```

### **Database Connection Error**

```bash
# Check if PostgreSQL is running
docker ps | grep postgres

# Restart containers
docker-compose restart postgres
```

### **Module Not Found**

```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### **Port 5432 Already in Use**

```bash
# Use different port in docker-compose
ports:
  - "5433:5432"  # External:Internal

# Update CONNECTION_STRING accordingly
```

---

## **Next Steps**

1. ✅ Clone repository and install dependencies
2. ✅ Setup database and backend
3. ✅ Setup frontend
4. ✅ Configure SuccessFactors OAuth credentials
5. ✅ Run migrations
6. ✅ Start development servers
7. 📝 Implement core features
8. 🧪 Write tests
9. 🚀 Deploy to staging
10. 🌍 Deploy to production

---

## **Useful Commands**

```bash
# View all running containers
docker-compose ps

# View logs for specific service
docker-compose logs postgres

# Stop all services
docker-compose stop

# Remove all containers and volumes
docker-compose down -v

# Rebuild services
docker-compose up --build

# Access database shell
docker-compose exec postgres psql -U epfile_user -d epfile_db

# Access Redis CLI
docker-compose exec redis redis-cli
```

---

## **VS Code Extensions Recommended**

- Prettier - Code formatter
- ESLint - Code linting
- REST Client - Test APIs
- Docker - Container management
- PostgreSQL - Database management
- Thunder Client - API testing (alternative to Postman)


````
