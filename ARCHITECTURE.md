# Perekine Build System Architecture

## Overview

The Perekine build system is a distributed, event-driven CI/CD pipeline that orchestrates builds across three specialized repositories using GitHub Actions.

## Repository Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                     Perekine Build System                        │
└─────────────────────────────────────────────────────────────────┘
                                │
                ┌───────────────┼───────────────┐
                │               │               │
        ┌───────▼──────┐ ┌──────▼──────┐ ┌─────▼────────┐
        │   Service    │ │   Builder   │ │    Config    │
        │              │ │             │ │              │
        │ Source Code  │ │ Build Logic │ │ Settings     │
        │ Application  │ │ Workflows   │ │ Parameters   │
        └──────────────┘ └─────────────┘ └──────────────┘
```

### 1. perekine-service

**Purpose**: Contains the application source code

**Responsibilities**:
- Host application source code
- Trigger builds on code changes
- Send build requests via repository dispatch

**Key Files**:
- `.github/workflows/trigger-build.yml` - Triggers builder on push/PR

**Triggers**:
- Push to `main` or `develop` branches
- Pull requests to `main`

### 2. perekine-builder

**Purpose**: Orchestrates the build and deployment process

**Responsibilities**:
- Listen for build triggers from service repo
- Checkout service code at specific commits
- Read configuration from config repo
- Execute build process
- Manage artifacts
- Report build status

**Key Files**:
- `.github/workflows/build.yml` - Main build orchestration workflow

**Capabilities**:
- Multi-repository checkout
- Configurable build steps
- Artifact management
- Manual workflow dispatch for testing

### 3. perekine-config

**Purpose**: Centralized configuration management

**Responsibilities**:
- Store build configurations
- Manage environment-specific settings
- Version control for build parameters

**Key Files**:
- `build-config.yml` - Main build configuration
- `environments/*.yml` - Environment-specific configs

## Workflow Sequence

```
┌──────────────┐
│  Developer   │
│  Pushes Code │
└──────┬───────┘
       │
       ▼
┌──────────────────────────────────────────┐
│ 1. perekine-service                      │
│    - Code pushed to main/develop         │
│    - Workflow triggered                  │
│    - Extract commit info                 │
└──────┬───────────────────────────────────┘
       │
       │ repository_dispatch event
       │ (includes: commit SHA, branch, author, message)
       │
       ▼
┌──────────────────────────────────────────┐
│ 2. perekine-builder                      │
│    - Receives dispatch event             │
│    - Displays build info                 │
└──────┬───────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────┐
│ 3. Multi-repo Checkout                   │
│    ├─ builder (this repo)                │
│    ├─ service (at specific commit)       │
│    └─ config (latest)                    │
└──────┬───────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────┐
│ 4. Read Configuration                    │
│    - Load build-config.yml               │
│    - Load environment configs            │
└──────┬───────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────┐
│ 5. Execute Build Process                 │
│    - Run build commands                  │
│    - Execute tests                       │
│    - Create artifacts                    │
└──────┬───────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────┐
│ 6. Upload Artifacts & Report Status      │
│    - Store build artifacts               │
│    - Report success/failure              │
└──────────────────────────────────────────┘
```

## Event Flow

### Trigger Event (perekine-service → perekine-builder)

```json
{
  "service_repo": "owner/perekine-service",
  "commit_sha": "abc123...",
  "branch": "main",
  "ref": "refs/heads/main",
  "author": "username",
  "commit_message": "Add new feature",
  "triggered_at": "2025-10-04T12:00:00Z"
}
```

## GitHub Actions Integration

### Required Secrets

#### perekine-service
- `BUILD_TRIGGER_TOKEN`: Personal Access Token with `repo` scope
  - Used to trigger workflows in perekine-builder
  - Must have access to perekine-builder repository

#### perekine-builder
- `GITHUB_TOKEN`: Automatically provided by GitHub Actions
  - Used to checkout perekine-service and perekine-config

### Permissions

The workflows require the following permissions:
- **Read** access to perekine-service
- **Write** access to perekine-builder (for workflow runs)
- **Read** access to perekine-config

## Configuration Management

### Build Configuration Schema

```yaml
build:
  tool: string          # Build tool (docker, gradle, npm, etc.)
  timeout: number       # Timeout in minutes
  env: object          # Environment variables
  steps: array         # Build steps to execute

deployment:
  enabled: boolean
  targets: array       # Deployment targets

notifications:
  slack: object
  email: object

artifacts:
  retention_days: number
  include: array
  name_pattern: string

quality:
  linting: object
  testing: object
  security: object
```

### Environment Configuration

Separate configuration files for each environment:
- `environments/development.yml`
- `environments/staging.yml`
- `environments/production.yml`

## Key Features

### 1. **Separation of Concerns**
- Service code isolated from build logic
- Configuration externalized
- Build logic reusable

### 2. **Traceability**
- Every build tied to specific commit
- Full audit trail of what was built
- Author and message tracked

### 3. **Flexibility**
- Manual workflow dispatch for testing
- Environment-specific configurations
- Customizable build steps

### 4. **Security**
- Token-based authentication
- Minimal permission requirements
- Secrets management via GitHub

## Testing the System

### Manual Trigger

1. Go to perekine-builder repository
2. Navigate to Actions → Build Service
3. Click "Run workflow"
4. Enter parameters:
   - Service repository: `owner/perekine-service`
   - Commit SHA: `main` or specific commit
5. Click "Run workflow"

### Automated Trigger

1. Push code to perekine-service
2. Watch Actions tab in both repos
3. Verify workflow execution

## Extension Points

The system can be extended with:

1. **Additional Repositories**
   - Add more service repos that trigger the same builder
   
2. **Custom Build Steps**
   - Modify the build workflow in perekine-builder
   
3. **Deployment Integration**
   - Add deployment steps after successful builds
   
4. **Notifications**
   - Add Slack/email notifications on build status
   
5. **Advanced Testing**
   - Integration tests
   - E2E tests
   - Performance tests

## Setup Instructions

### 1. Create GitHub Personal Access Token

1. Go to GitHub Settings → Developer settings → Personal access tokens
2. Generate new token (classic)
3. Select `repo` scope
4. Copy the token

### 2. Add Secret to perekine-service

1. Go to perekine-service repository
2. Settings → Secrets and variables → Actions
3. Click "New repository secret"
4. Name: `BUILD_TRIGGER_TOKEN`
5. Value: Paste the PAT
6. Click "Add secret"

### 3. Verify Permissions

Ensure the PAT owner has access to:
- perekine-service (read)
- perekine-builder (write workflows)
- perekine-config (read)

### 4. Test the System

1. Make a small change in perekine-service
2. Commit and push to main
3. Watch Actions in both repositories
4. Verify successful build completion

## Troubleshooting

### Build not triggered
- Check `BUILD_TRIGGER_TOKEN` is set correctly
- Verify PAT has `repo` scope
- Check workflow file syntax

### Cannot checkout repositories
- Verify `GITHUB_TOKEN` permissions
- Check repository visibility settings
- Ensure workflows are enabled

### Configuration not found
- Verify perekine-config structure
- Check file paths in workflow
- Ensure config files are committed

## Future Enhancements

1. **Multi-environment deployments**
2. **Rollback capabilities**
3. **Blue-green deployments**
4. **Canary releases**
5. **Build caching**
6. **Parallel builds**
7. **Build matrix for multiple platforms**

