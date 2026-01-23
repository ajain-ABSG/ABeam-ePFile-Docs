````markdown
# Contributing to ePFile

Thank you for your interest in contributing to ePFile! This document provides guidelines and instructions for contributing to this project.

## Code of Conduct

### Our Pledge

We are committed to providing a welcoming and inspiring community for all. Please read and abide by our [Code of Conduct](CODE_OF_CONDUCT.md).

**In short:**
- Be respectful and inclusive
- Welcome diverse perspectives
- Assume good intent
- Report harmful behavior

---

## Getting Started

### Prerequisites

- Node.js 18.x or higher
- npm 9.x or higher
- Git 2.30+
- Docker (for local development)
- PostgreSQL client tools (psql)

### Development Setup

```bash
# Clone the repository
git clone https://github.com/yourusername/ep-file.git
cd ep-file

# Install dependencies
npm install

# Setup environment variables
cp .env.example .env.local

# Start development environment
docker-compose up -d

# Run database migrations
npm run db:migrate

# Start development servers
npm run dev
```

See [DEVELOPMENT_SETUP.md](./docs/DEVELOPMENT_SETUP.md) for detailed setup instructions.

### Technology Stack Reference

Before contributing, familiarize yourself with:
- **Frontend:** [Next.js vs React Guide](./NEXTJS_VS_REACT.md) - Understand why we use Next.js
- **Backend:** [Architecture Guide](./ARCHITECTURE.md) - NestJS patterns and structure
- **Deployment:** [Multi-Cloud Guide](./MULTI_CLOUD_DEPLOYMENT.md) - How we deploy

---

## How to Contribute

### 1. Report Bugs

**Before submitting a bug report:**
- Check the issue tracker to avoid duplicates
- Check the documentation
- Collect debugging information

**Submit a bug report by:**
1. Going to [Issues](https://github.com/yourusername/ep-file/issues)
2. Click "New Issue"
3. Select "Bug Report"
4. Fill out the template with:
   - Clear title and description
   - Steps to reproduce
   - Expected vs. actual behavior
   - Environment details (OS, Node version, etc.)
   - Screenshots or logs if applicable

### 2. Suggest Enhancements

**Before suggesting an enhancement:**
- Check if it's already suggested or planned
- Check the roadmap in [ROADMAP.md](./docs/ROADMAP.md)

**Submit an enhancement by:**
1. Going to [Issues](https://github.com/yourusername/ep-file/issues)
2. Click "New Issue"
3. Select "Feature Request"
4. Describe:
   - Current behavior / problem
   - Desired behavior / solution
   - Why this would be useful
   - Alternatives you've considered

### 3. Submit Code Changes

**Branch from the right base:**
- New features: branch from `develop`
- Bugfixes: branch from `develop`
- Hotfixes: branch from `main` (and merge back to develop)

**Create a branch:**
```bash
git checkout develop
git pull origin develop
git checkout -b feature/your-feature-name
# or
git checkout -b bugfix/your-bug-fix
```

**Make changes and commit:**
```bash
# Make your changes...

# Commit with semantic commit messages
git add .
git commit -m "🎯 feat: Add new feature description

Detailed description of the changes made.

Fixes #123  (if fixing an issue)
Related to #456  (if related to another issue)"
```

**Commit Message Format:**

```
[EMOJI] [TYPE]: [SUBJECT]

[OPTIONAL BODY]

[OPTIONAL FOOTER]
```

**Types:**
- 🎯 `feat:` - A new feature
- 🐛 `fix:` - A bug fix
- 📚 `docs:` - Documentation only
- 🧪 `test:` - Adding or updating tests
- 🏃 `perf:` - Performance improvement
- 🔧 `refactor:` - Code refactoring without feature changes
- 🧹 `chore:` - Build, dependencies, tooling
- 🔒 `security:` - Security fix

**Examples:**
```
🎯 feat: Add file sharing functionality

Users can now share files with other team members with configurable
permissions (view, comment, edit). Permissions are managed through
a new Share dialog accessible from the file context menu.

Implements #542
```

```
🐛 fix: Correct JWT token refresh timing

Previously tokens were refreshed only on API call. Now tokens are
refreshed proactively when within 5 minutes of expiration, preventing
unexpected 401 errors during user sessions.

Fixes #687
```

### 4. Submit a Pull Request

**Before submitting:**
- Ensure all tests pass: `npm test`
- Run linting: `npm run lint`
- Rebase your branch on latest develop
- Write meaningful commit messages

**Create the PR:**
1. Push your branch: `git push -u origin your-branch-name`
2. Go to [Pull Requests](https://github.com/yourusername/ep-file/pulls)
3. Click "New Pull Request"
4. Set:
   - Base: `develop` (or `main` for hotfixes)
   - Compare: your branch
5. Fill out the PR template:
   - **Title**: Concise description
   - **Description**: What, why, how
   - **Type**: Feature, bugfix, refactor, etc.
   - **Testing**: How was this tested
   - **Checklist**: Self-review items

**PR Template Example:**
```markdown
## Description
Brief description of the changes made.

## Related Issues
Fixes #123
Related to #456

## Type of Change
- [x] New feature
- [ ] Bug fix
- [ ] Breaking change
- [ ] Documentation update

## How Has This Been Tested?
Describe the testing approach:
- Unit tests added/updated
- Manual testing steps
- Coverage metrics

## Checklist
- [x] Code follows style guidelines
- [x] Self-review completed
- [x] Comments added for complex code
- [x] Documentation updated
- [x] No new warnings generated
- [x] Tests pass locally
- [x] Changes generate no new issues
```

---

## Code Style Guide

### JavaScript/TypeScript

**Formatting:**
- Use Prettier for automatic formatting
- 2-space indentation
- Semicolons required
- Single quotes for strings

```typescript
// ✅ Good
const getUserFiles = async (userId: string): Promise<File[]> => {
  const files = await db.query('SELECT * FROM files WHERE user_id = $1', [userId]);
  return files.map(f => new File(f));
};

// ❌ Bad
const getUserFiles = async (userId) => {
  let files = await db.query("SELECT * FROM files WHERE user_id = $1", [userId])
  return files.map(f => new File(f))
}
```

**Naming Conventions:**
```typescript
// Variables and functions: camelCase
const userName = 'John Doe';
const getUserById = (id) => {};

// Classes: PascalCase
class UserService {}

// Constants: UPPER_SNAKE_CASE
const MAX_FILE_SIZE = 10485760;

// Interfaces: PascalCase with I prefix
interface IUser {
  id: string;
  name: string;
}
```

**Type Safety:**
```typescript
// ✅ Always provide types
interface FileUploadParams {
  file: File;
  folderId: string;
  metadata?: Record<string, string>;
}

const uploadFile = async (params: FileUploadParams): Promise<UploadedFile> => {
  // Implementation
};

// ❌ Avoid any
const uploadFile = async (params: any): Promise<any> => {};
```

### Testing

**Unit Tests:**
```typescript
describe('UserService', () => {
  describe('getUserById', () => {
    it('should return user when found', async () => {
      const userId = '123';
      const mockUser = { id: userId, name: 'John' };
      
      jest.spyOn(db, 'query').mockResolvedValue([mockUser]);
      
      const result = await service.getUserById(userId);
      
      expect(result).toEqual(mockUser);
      expect(db.query).toHaveBeenCalledWith(
        'SELECT * FROM users WHERE id = $1',
        [userId]
      );
    });
  });
});
```

**Test Coverage:**
- Minimum 80% coverage required
- All public methods must have tests
- Edge cases and error paths must be tested

### Documentation

**Code Comments:**
```typescript
// ✅ Good: Explains why, not what (code shows what)
// Limit file size to prevent memory issues in Lambda functions
const MAX_FILE_SIZE = 10485760; // 10MB

// ❌ Bad: Redundant, explains what code already shows
// Set max file size to 10485760
const MAX_FILE_SIZE = 10485760;
```

**Function Documentation:**
```typescript
/**
 * Uploads a file to S3 and records metadata in database.
 * 
 * @param file - The file object to upload
 * @param userId - The ID of the user uploading the file
 * @param folderId - The destination folder ID
 * @returns Promise resolving to the created file record
 * @throws {ValidationError} If file exceeds size limit
 * @throws {S3Error} If S3 upload fails
 * 
 * @example
 * const file = await uploadFile(fileObj, 'user123', 'folder456');
 */
const uploadFile = async (
  file: File,
  userId: string,
  folderId: string
): Promise<FileRecord> => {
  // Implementation
};
```

---

## Testing Requirements

### Running Tests

```bash
# Run all tests
npm test

# Run specific test file
npm test src/modules/auth/__tests__/auth.service.spec.ts

# Run with coverage
npm run test:coverage

# Run in watch mode
npm test -- --watch

# Run tests for specific module
npm test src/modules/files
```

### Test Structure

```
src/
├── modules/
│   └── auth/
│       ├── auth.service.ts
│       ├── auth.controller.ts
│       └── __tests__/
│           ├── auth.service.spec.ts
│           └── auth.controller.spec.ts
```

### Test Requirements for PRs

- ✅ All existing tests must pass
- ✅ New features must have tests
- ✅ Coverage must not decrease
- ✅ Coverage target: >80%

---

## Linting and Formatting

### Run Linting

```bash
# Check for linting errors
npm run lint

# Fix automatically fixable errors
npm run lint:fix

# Check formatting
npm run format:check

# Fix formatting
npm run format
```

### Pre-commit Hooks

The project uses Husky and lint-staged to automatically run linting and formatting on staged files:

```bash
# Automatically runs on commit
git commit -m "Your message"

# Checks:
# - ESLint
# - Prettier
# - TypeScript compilation
# - Tests (if modified)
```

---

## Database Changes

### Adding Migrations

```bash
# Generate new migration
npm run typeorm migration:generate -- src/migrations/AddUserTable

# Review generated file
# src/migrations/{timestamp}-AddUserTable.ts

# Run migrations
npm run db:migrate

# Revert last migration
npm run db:revert
```

### Migration Template

```typescript
import { MigrationInterface, QueryRunner, Table } from 'typeorm';

export class AddUserTable1234567890000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.createTable(
      new Table({
        name: 'users',
        columns: [
          {
            name: 'id',
            type: 'uuid',
            isPrimary: true,
            generationStrategy: 'uuid',
            default: 'uuid_generate_v4()',
          },
          {
            name: 'email',
            type: 'varchar',
            isUnique: true,
          },
          // ... more columns
        ],
      })
    );
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.dropTable('users');
  }
}
```

---

## Deployment

### Local Testing Before Deployment

Before submitting code:

1. Run unit tests:
   ```bash
   npm test
   ```

2. Run linting:
   ```bash
   npm run lint
   ```

3. Build locally:
   ```bash
   npm run build
   ```

### Production Deployment

Only from `main` branch:

1. Create PR from `develop` to `main`
2. Get 2 code reviews
3. Manual testing by QA team
4. Merge to `main`
5. Manual deployment to production environment
6. Post-deployment verification

---

## Questions?

- 📖 Check the [documentation](./docs/)
- 💬 Join our discussions
- 🐛 Search existing issues
- 📧 Open a new discussion/issue

---

## Recognition

Contributors are recognized in:
- [CONTRIBUTORS.md](./CONTRIBUTORS.md)
- GitHub Contributors page
- Release notes

---

**Happy contributing! 🚀**

````
