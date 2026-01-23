````markdown
# GitHub Repository Setup Guide

This guide explains how to set up and deploy the ePFile System to GitHub.

## Prerequisites

- GitHub account
- Git installed locally
- AWS account (for deployment)
- Docker Hub or AWS ECR account

---

## Step 1: Create GitHub Repository

### Option A: Via GitHub Web Interface

1. Go to [GitHub.com](https://github.com/new)
2. Fill in the details:
   - **Repository name**: `ep-file`
   - **Description**: `Cloud-based document management platform with SuccessFactors integration`
   - **Public/Private**: Choose based on your preference
   - **Initialize with README**: No (we have one)
3. Click **Create repository**

### Option B: Via GitHub CLI

```bash
# Install GitHub CLI if not already installed
# https://cli.github.com/

gh repo create ep-file \
  --public \
  --description "Cloud-based document management platform with SuccessFactors integration" \
  --source=. \
  --remote=origin \
  --push
```

---

## Step 2: Initialize Local Git Repository

```bash
# Navigate to your project directory
cd c:\Users\basingh\OneDrive\ -\ ABeam\ Consulting\ Ltd\Documents\Personal\01_Projects\ePFile

# Initialize git
git init

# Add all files
git add .

# Create initial commit
git commit -m "🎯 Initial commit: ePFile System project setup"

# Add remote repository (replace with your username)
git remote add origin https://github.com/yourusername/ep-file.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

---

## Step 3: Configure GitHub Secrets for CI/CD

The CI/CD pipeline requires several secrets to be configured:

### In GitHub: Settings → Secrets and variables → Actions

#### AWS Secrets
```
AWS_ACCOUNT_ID
  - Your AWS account ID (12 digits)
  - Used for ECR authentication

AWS_ACCESS_KEY_ID
  - AWS programmatic access key
  - Create in AWS IAM console

AWS_SECRET_ACCESS_KEY
  - AWS secret for programmatic access
```

#### Docker Secrets (Optional)
```
DOCKER_HUB_USERNAME
  - Your Docker Hub username

DOCKER_HUB_PASSWORD
  - Docker Hub personal access token
```

#### Deployment Secrets
```
SLACK_WEBHOOK_URL
  - For deployment notifications

SENTRY_DSN
  - For error tracking (optional)

CODECOV_TOKEN
  - For coverage reports
```

### Create AWS IAM Role for GitHub Actions

```bash
# Create IAM policy for GitHub Actions
cat > github-actions-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:PutImage",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "eks:UpdateClusterConfig",
        "eks:DescribeCluster"
      ],
      "Resource": "arn:aws:eks:*:ACCOUNT_ID:cluster/*"
    }
  ]
}
EOF

# Create IAM role
aws iam create-role \
  --role-name github-actions-role \
  --assume-role-policy-document '{...}'

# Attach policy
aws iam put-role-policy \
  --role-name github-actions-role \
  --policy-name github-actions-policy \
  --policy-document file://github-actions-policy.json
```

---

## Step 4: Setup Branch Protection Rules

### In GitHub: Settings → Branches → Add branch protection rule

**For `main` branch:**
- [x] Require a pull request before merging
- [x] Require approvals (2)
- [x] Dismiss stale pull request approvals when new commits are pushed
- [x] Require status checks to pass before merging
- [x] Require branches to be up to date before merging
- [x] Include administrators

**Status checks to require:**
- `quality-checks / Code Quality & Linting`
- `unit-tests / Unit Tests`
- `security-scan / Security Scan`
- `build / Build Docker Images`

---

## Step 5: Setup Environment Protection Rules

### In GitHub: Settings → Environments

**Create `staging` environment:**
- Required reviewers: 1
- Deployment branches: `develop`

**Create `production` environment:**
- Required reviewers: 2
- Deployment branches: `main`

---

## Step 6: Setup Dependabot

### In GitHub: Settings → Code security and analysis

Enable:
- [x] Dependabot alerts
- [x] Dependabot security updates
- [x] Secret scanning
- [x] Secret scanning push protection

### Create `.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "monday"
      time: "04:00"
    reviewers:
      - "yourusername"
    allow:
      - dependency-type: "production"
  
  - package-ecosystem: "docker"
    directory: "/backend"
    schedule:
      interval: "weekly"
```

---

## Step 7: Configure Issue Templates

### Create `.github/ISSUE_TEMPLATE/bug_report.md`:

```markdown
---
name: Bug Report
about: Create a report to help us improve
labels: bug
assignees: ''
---

## Describe the bug
A clear and concise description of what the bug is.

## To Reproduce
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error

## Expected behavior
A clear and concise description of what you expected to happen.

## Screenshots
If applicable, add screenshots to help explain your problem.

## Environment
- OS: [e.g. Windows]
- Browser: [e.g. Chrome]
- Version: [e.g. 1.0.0]

## Additional context
Add any other context about the problem here.
```

### Create `.github/ISSUE_TEMPLATE/feature_request.md`:

```markdown
---
name: Feature Request
about: Suggest an idea for this project
labels: enhancement
assignees: ''
---

## Is your feature request related to a problem?
A clear and concise description of what the problem is.

## Describe the solution you'd like
A clear and concise description of what you want to happen.

## Describe alternatives you've considered
A clear and concise description of any alternative solutions or features you've considered.

## Additional context
Add any other context or screenshots about the feature request here.
```

---

## Step 8: Configure Code Owners

### Create `.github/CODEOWNERS`:

```
# Global owners
* @yourusername

# Backend
/backend/ @backend-lead @yourusername

# Frontend  
/frontend/ @frontend-lead @yourusername

# DevOps
/infrastructure/ @devops-lead @yourusername

# Documentation
/docs/ @doc-lead @yourusername
```

---

## Step 9: Setup GitHub Pages (Optional)

For hosting API documentation:

1. Go to **Settings → Pages**
2. Set source to **GitHub Actions**
3. The documentation will be automatically published to `https://yourusername.github.io/ep-file`

---

## Step 10: Verify Workflows

### Check workflow status:

```bash
# View workflow runs
gh run list

# View specific workflow run
gh run view <run-id>

# View workflow logs
gh run view <run-id> --log
```

### Troubleshoot failed workflows:

```bash
# Rerun failed jobs
gh run rerun <run-id>

# View workflow file syntax
gh workflow view ci-cd.yml
```

---

## Step 11: Create Release Strategy

### Semantic Versioning

Releases follow [Semantic Versioning](https://semver.org/):
- **MAJOR.MINOR.PATCH** (e.g., v1.2.3)
- MAJOR: Breaking changes
- MINOR: New features (backward compatible)
- PATCH: Bug fixes

### Automated Releases

Releases are automatically created when pushing tags:

```bash
# Create a version tag
git tag -a v1.0.0 -m "Release version 1.0.0"

# Push the tag
git push origin v1.0.0

# GitHub Actions will automatically create a release
```

---

## Step 12: Setup Notifications

### Slack Integration (Optional)

Add a Slack webhook to `.github/workflows/ci-cd.yml`:

```yaml
- name: Notify Slack on Failure
  if: failure()
  uses: slackapi/slack-github-action@v1
  with:
    payload: |
      {
        "text": "Deployment failed: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
      }
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

---

## Common Commands

```bash
# Clone the repository
git clone https://github.com/yourusername/ep-file.git

# Create a feature branch
git checkout -b feature/my-feature

# Stage changes
git add .

# Commit changes
git commit -m "🎯 Add my feature"

# Push to GitHub
git push origin feature/my-feature

# Create pull request (via GitHub CLI)
gh pr create --title "Add my feature" --body "Description"

# View open PRs
gh pr list

# Merge PR (requires approval)
gh pr merge <pr-number>

# Create a release
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

---

## Next Steps

1. ✅ Create GitHub repository
2. ✅ Push local code
3. ✅ Configure secrets
4. ✅ Setup branch protection
5. ✅ Configure CI/CD
6. ✅ Monitor first workflow run
7. 📅 Create initial issues/milestones
8. 📅 Onboard team members
9. 📅 Setup monitoring & alerts
10. 📅 Launch to production

---

## Troubleshooting

### Workflow not triggering

Check if:
- Branch protection rules are not preventing the workflow
- Secrets are properly configured
- Workflow file syntax is correct: `gh workflow validate`

### Tests failing on GitHub

1. Check logs: `gh run view <run-id> --log`
2. Verify environment variables
3. Check database connection
4. Review code changes

### Deployment stuck

```bash
# Check pod status
kubectl get pods -n production

# View pod logs
kubectl logs <pod-name> -n production

# Rollback deployment
kubectl rollout undo deployment/epfile-backend -n production
```

---

## Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub CLI Documentation](https://cli.github.com/manual)
- [AWS ECR Documentation](https://docs.aws.amazon.com/ecr/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

---

**Created**: January 20, 2026
**Last Updated**: January 20, 2026

````
