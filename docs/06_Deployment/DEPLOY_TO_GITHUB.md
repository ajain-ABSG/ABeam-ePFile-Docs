````markdown
# Step-by-Step GitHub Deployment Guide

Complete guide to deploy the ePFile System to GitHub.

---

## 📋 Prerequisites Checklist

- [ ] Git installed: `git --version` should show version 2.30+
- [ ] GitHub account created
- [ ] GitHub CLI installed (optional but recommended)
- [ ] AWS account (for deployment)
- [ ] Docker installed (for local testing)
- [ ] Node.js 18+ installed

---

## 🚀 Step 1: Create GitHub Repository

### Via GitHub Web Interface (Easiest)

1. Go to https://github.com/new
2. Fill in repository details:
   - **Repository name**: `ep-file`
   - **Description**: `Cloud-based document management platform with SuccessFactors integration`
   - **Visibility**: Select `Public` (or `Private` if preferred)
   - **Initialize this repository with**: Leave unchecked (we have files)
3. Click **Create repository**
4. Copy the repository URL (e.g., `https://github.com/yourusername/ep-file.git`)

### Via GitHub CLI

```bash
# Install GitHub CLI first: https://cli.github.com/

# Create repository
gh repo create ep-file \
  --public \
  --description "Cloud-based document management platform with SuccessFactors integration" \
  --source=. \
  --remote=origin \
  --push
```

---

## 📤 Step 2: Initialize and Push Local Repository

### Open Terminal/PowerShell

```powershell
# Navigate to project directory
cd "c:\Users\basingh\OneDrive - ABeam Consulting Ltd\Documents\Personal\01_Projects\ePFile"
```

### Initialize Git Repository

```bash
# Check if git is already initialized
git status

# If not initialized, initialize git
git init

# Configure git (if first time)
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### Add and Commit Files

```bash
# View what will be added (should respect .gitignore)
git status

# Add all files
git add .

# Create initial commit
git commit -m "🎯 Initial commit: ePFile System - Document Management Platform

- Complete project structure setup
- Backend (NestJS) with modules
- Frontend (Next.js) scaffold
- Docker Compose configuration
- GitHub Actions CI/CD pipelines
- Comprehensive documentation
- Contributing guidelines"

# Verify commit
git log --oneline -1
```

### Connect to GitHub

```bash
# Add GitHub as remote (replace yourusername with your GitHub username)
git remote add origin https://github.com/yourusername/ep-file.git

# Verify remote is added
git remote -v

# Should output:
# origin  https://github.com/yourusername/ep-file.git (fetch)
# origin  https://github.com/yourusername/ep-file.git (push)
```

### Rename Branch (if needed)

```bash
# Check current branch
git branch -a

# If on 'master', rename to 'main'
git branch -M main

# Verify
git branch
```

### Push to GitHub

```bash
# First time push with upstream
git push -u origin main

# After first push, just use
git push
```

**Expected output:**
```
Counting objects: 150, done.
Delta compression using up to 8 threads
Compressing objects: 100% (140/140), done.
Writing objects: 100% (150/150), 2.50 MiB | 1.25 MiB/s, done.
Total 150 (delta 25), reused 0 (delta 0)
To https://github.com/yourusername/ep-file.git
 * [new branch]      main -> main
Branch 'main' set to track remote branch 'main' from 'origin'.
```

---

## 🔐 Step 3: Configure GitHub Secrets

### Via GitHub Web Interface

1. Go to your repository
2. Navigate to **Settings** → **Secrets and variables** → **Actions**

### Create Required Secrets

#### AWS Credentials

Create `AWS_ACCOUNT_ID`:
- **Value**: Your 12-digit AWS account ID
- **Example**: `123456789012`

Create `AWS_ACCESS_KEY_ID`:
- Go to AWS console → IAM → Users → Your User
- Create programmatic access key
- Copy Access Key ID

Create `AWS_SECRET_ACCESS_KEY`:
- From same location, copy Secret Access Key

#### Optional: Docker Credentials

Create `DOCKER_HUB_USERNAME`:
- Your Docker Hub username

Create `DOCKER_HUB_PASSWORD`:
- Generate personal access token from Docker Hub
- Settings → Security → New Access Token

#### Optional: Monitoring Credentials

Create `CODECOV_TOKEN`:
- From codecov.io after connecting repository

Create `SLACK_WEBHOOK_URL`:
- From Slack workspace for deployment notifications

### Create Secrets via GitHub CLI

```bash
# Set AWS Account ID
gh secret set AWS_ACCOUNT_ID --body "123456789012"

# Set AWS credentials
gh secret set AWS_ACCESS_KEY_ID --body "AKIA..."
gh secret set AWS_SECRET_ACCESS_KEY --body "..."

# Verify secrets
gh secret list
```

---

## 🛡️ Step 4: Setup Branch Protection

### Via GitHub Web Interface

1. Go to **Settings** → **Branches**
2. Click **Add rule** under "Branch protection rules"
3. Create rule for `main` branch:

   **Basic settings:**
   - Pattern name: `main`
   - ✅ Require a pull request before merging
   - ✅ Require approvals (set to 2)
   - ✅ Dismiss stale pull request approvals when new commits are pushed
   - ✅ Require approval of the most recent reviewers

   **Status checks:**
   - ✅ Require status checks to pass before merging
   - ✅ Require branches to be up to date before merging
   
   **Select required status checks:**
   - `quality-checks / Code Quality & Linting`
   - `unit-tests / Unit Tests`
   - `security-scan / Security Scan`
   - `build / Build Docker Images`

4. Click **Create**

### Create Rule for `develop` Branch

Repeat above but with:
- Pattern name: `develop`
- Require approvals: 1 (less strict)

---

## 🔄 Step 5: Verify GitHub Actions Workflows

### Check Workflow Files

1. Go to **Actions** tab in repository
2. Should see workflows:
   - ✅ CI/CD Pipeline
   - ✅ Code Coverage Report
   - ✅ Code Review Automation

### Monitor First Workflow Run

```bash
# List recent workflow runs
gh run list --branch main

# View latest run details
gh run view <run-number>

# View logs
gh run view <run-number> --log
```

**Expected workflow steps:**
1. Checkout code
2. Setup Node.js
3. Install dependencies
4. Linting & formatting checks
5. Run tests
6. Security scan
7. Build Docker images
8. Push to registry

---

## 📊 Step 6: Setup GitHub Pages (Optional)

For hosting API documentation:

1. Go to **Settings** → **Pages**
2. Set **Source** to **GitHub Actions**
3. A workflow will automatically publish documentation to:
   - `https://yourusername.github.io/ep-file`

---

## 🚀 Step 7: Create First Release

### Create Release Tag

```bash
# Create annotated tag
git tag -a v1.0.0 -m "Release version 1.0.0: Initial release

## Features
- Multi-tenant document management
- SuccessFactors integration
- PostgreSQL with Redis caching
- Elasticsearch full-text search
- AWS S3 file storage
- Docker containerization"

# Verify tag
git show v1.0.0

# Push tag to GitHub
git push origin v1.0.0
```

### GitHub Actions Creates Release Automatically

After pushing the tag, GitHub Actions will:
1. Run complete CI/CD pipeline
2. Build Docker images
3. Create GitHub Release automatically
4. Upload release artifacts

View release at: `https://github.com/yourusername/ep-file/releases`

---

## 🌿 Step 8: Create Feature Branch Workflow

### For New Features

```bash
# Create feature branch from develop
git checkout develop
git pull origin develop
git checkout -b feature/user-authentication

# Make your changes
# ... edit files ...

# Commit changes
git add .
git commit -m "🎯 Add user authentication with NextAuth

- Implement JWT-based auth
- Add SSO with SuccessFactors
- Create auth guards
- Add tests for auth service"

# Push to GitHub
git push -u origin feature/user-authentication
```

### Create Pull Request

```bash
# Using GitHub CLI
gh pr create \
  --title "Add user authentication with NextAuth" \
  --body "

## Description
Implements user authentication using NextAuth with SuccessFactors SSO integration.

## Changes
- JWT token management
- OAuth 2.0 flow
- Auth guards and decorators
- Unit tests

## Checklist
- [x] Tests pass
- [x] Docs updated
- [x] No breaking changes
" \
  --base develop

# Or via web: Create PR from your branch to develop
```

---

## ✅ Step 9: Code Review and Merge

### Request Review

1. Go to pull request
2. Request reviewers (top right)
3. Wait for reviews and CI/CD to complete

### GitHub Actions Will:
1. Run tests on your changes
2. Check code quality
3. Scan for security issues
4. Build Docker images
5. Report results on PR

### Merge to Develop

Once approved:
```bash
# Merge via GitHub CLI
gh pr merge <pr-number> --merge

# Or via web interface: Click "Merge pull request"
```

### Merge to Main (Production)

When ready for release:
1. Create PR from `develop` to `main`
2. Get 2 approvals minimum
3. Merge using GitHub interface
4. Create tag/release

---

## 📈 Step 10: Monitor Deployments

### View Workflow Runs

```bash
# List all runs
gh run list

# View specific branch
gh run list --branch main

# View run details
gh run view <run-id>

# View logs
gh run view <run-id> --log
```

### View Deployment Status

```bash
# Check all deployments
gh api repos/{owner}/{repo}/deployments

# Monitor specific environment
gh api repos/{owner}/{repo}/deployments --jq '.[] | select(.environment == "production")'
```

### View Recent Commits

```bash
# View commit log
git log --oneline -10

# View with graph
git log --graph --oneline --all
```

---

## 🔧 Troubleshooting

### Push Rejected

**Problem**: `fatal: unable to access repository`

**Solution:**
```bash
# Verify remote URL
git remote -v

# Update remote if needed
git remote set-url origin https://github.com/yourusername/ep-file.git

# Try push again
git push -u origin main
```

### Workflow Not Running

**Problem**: Workflow file doesn't trigger

**Solution:**
```bash
# Validate workflow syntax
gh workflow validate .github/workflows/ci-cd.yml

# Check branch name - must match workflow trigger
git branch

# Commit must be to tracked branch
git push origin main
```

### Tests Failing in Workflow

**Problem**: Tests pass locally but fail in GitHub Actions

**Solutions:**
1. Check environment variables in secrets
2. Verify database is running in service container
3. Check timezone differences
4. Review detailed logs: `gh run view <run-id> --log`

### Docker Image Build Failing

**Problem**: `docker build` fails in workflow

**Solution:**
```bash
# Test build locally first
docker build -t epfile-backend:test ./backend

# Check Dockerfile syntax
docker build --progress=plain ./backend

# View detailed build logs
```

---

## 📚 Common Commands Reference

### Git Commands

```bash
# Clone repository
git clone https://github.com/yourusername/ep-file.git

# Create branch
git checkout -b feature/name

# Check status
git status

# Stage changes
git add .

# Commit
git commit -m "message"

# Push
git push origin branch-name

# Pull latest
git pull origin main

# View history
git log --oneline
git log --graph --all --decorate
```

### GitHub CLI Commands

```bash
# View PRs
gh pr list

# View specific PR
gh pr view <pr-number>

# Create PR
gh pr create --title "Title" --body "Description"

# Merge PR
gh pr merge <pr-number>

# View issues
gh issue list

# View releases
gh release list

# Create release
gh release create v1.0.0 --notes "Release notes"
```

---

## 📝 Best Practices

### Commit Messages
```bash
# Format: emoji + type + message
git commit -m "🎯 feat: Add user authentication
 
More detailed description here
explaining what and why."

# Common emojis:
# 🎯 feat:     New feature
# 🐛 fix:      Bug fix
# 📚 docs:     Documentation
# 🧪 test:     Add tests
# 🏃 perf:     Performance improvement
# 🔒 security: Security fix
```

### Branch Naming
```bash
feature/user-auth      # New feature
bugfix/file-upload     # Bug fix
hotfix/critical-issue  # Production hotfix
refactor/auth-service  # Code refactoring
docs/api-guide         # Documentation
```

### Pull Request Template
Use description format:
- What: What changes were made
- Why: Why these changes are necessary
- How: How the changes work
- Testing: How to test the changes
- Checklist: Self-review items

---

## ✨ Success!

Your ePFile System repository is now on GitHub! 🎉

### Next Steps:
1. ✅ Repository created and pushed
2. ✅ Secrets configured
3. ✅ Branch protection enabled
4. ✅ GitHub Actions running
5. 📅 Monitor first workflow run
6. 📅 Create issues and milestones
7. 📅 Invite team members
8. 📅 Setup monitoring/alerts
9. 📅 Deploy to staging
10. 📅 Deploy to production

---

**Created**: January 20, 2026
**Last Updated**: January 20, 2026
**Status**: Ready for Production ✅

````
