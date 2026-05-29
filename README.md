# CloudBees Unify CI/CD Workflows

Complete CI/CD pipeline configuration for the 2-tier to-do application using CloudBees Unify.

## Overview

This repository contains:
- **Build workflows** for backend and frontend
- **Integration test workflow** with Robot Framework
- **Release orchestration** (Dev → QA → Prod)
- **Feature management** setup
- **Smart Tests** configuration

## Workflows

### 1. Backend Build (`backend-build.yaml`)

**Triggered on**: Push to main/develop, Pull requests

**Jobs**:
1. **Test**: Run pytest unit tests with coverage
2. **Smart Tests**: Intelligent test subsetting with AI
3. **Security Scan**: SAST, SCA, Secret scanning
4. **Build**: Docker build and push to registry

**Features**:
- ✅ Unit test execution (pytest)
- ✅ Code coverage reporting
- ✅ Smart Tests integration (50-80% time savings)
- ✅ SAST scan (static analysis)
- ✅ SCA scan (dependency vulnerabilities)
- ✅ Secret scanning
- ✅ Docker image build and push
- ✅ Evidence generation

**Duration**: ~5-8 minutes (with Smart Tests subsetting)

---

### 2. Frontend Build (`frontend-build.yaml`)

**Triggered on**: Push to main/develop, Pull requests

**Jobs**:
1. **Test**: Validate Jinja2 templates and Python syntax
2. **Security Scan**: SAST, SCA, Secret scanning
3. **Build**: Docker build and push to registry

**Features**:
- ✅ Template validation
- ✅ CSS/JS linting
- ✅ Security scanning (SAST, SCA, Secrets)
- ✅ Docker image build and push
- ✅ Evidence generation

**Duration**: ~3-5 minutes

---

### 3. Integration Tests (`integration-tests.yaml`)

**Triggered on**: Workflow call (reusable workflow)

**Jobs**:
1. **Robot Tests**: Run Robot Framework API tests

**Features**:
- ✅ PostgreSQL container setup
- ✅ Backend container startup
- ✅ Health check verification
- ✅ Robot Framework test execution (14 tests)
- ✅ Test result publishing

**Duration**: ~3-4 minutes

---

### 4. Release Orchestration (`release-orchestration.yaml`)

**Triggered on**: Push to main

**Jobs**:
1. **Deploy Dev**: Automatic deployment to dev environment
2. **Deploy QA**: Manual approval required → Deploy to QA → Smoke tests
3. **Deploy Prod**: Manual approval + evidence → Deploy to Prod → Smoke tests

**Features**:
- ✅ Multi-environment deployment (Dev, QA, Prod)
- ✅ Approval gates (QA, Production)
- ✅ Evidence collection and validation
- ✅ Health checks after deployment
- ✅ Smoke test execution
- ✅ Slack notifications
- ✅ Rollout status verification

**Flow**:
```
Push to main
    ↓
Deploy Dev (auto)
    ↓
[QA Approval Gate]
    ↓
Deploy QA
    ↓
Smoke Tests
    ↓
[Prod Approval Gate + Evidence]
    ↓
Deploy Production
    ↓
Smoke Tests
    ↓
Slack Notification
```

**Duration**: Dev (2-3 min), QA (5-10 min), Prod (5-10 min)

---

### 5. Feature Management (`feature-management.yaml`)

**Triggered on**: Manual dispatch

**Jobs**:
1. **Configure Feature Flags**: Set up Cask feature flags

**Features**:
- ✅ Create `due-date-feature` flag
- ✅ Create `dark-mode` flag
- ✅ Configure Cask credentials
- ✅ Update frontend ConfigMap
- ✅ Restart frontend deployment

**Feature Flags**:
- `due-date-feature`: Toggle due date field visibility
- `dark-mode`: Toggle dark theme

---

## Smart Tests Configuration

**File**: `smart-tests-config.yaml`

### Modes

1. **Observation Mode** (First 5-10 commits)
   - Records test-to-code relationships
   - Builds AI knowledge base
   - Runs all tests

2. **Subsetting Mode** (After observation)
   - AI-powered test selection
   - Runs only affected tests
   - 50-80% time savings

### Configuration

```yaml
mode: subsetting
test-command: pytest tests/
confidence: 0.9
language: python
framework: pytest
```

### Benefits

- **50-80% faster CI/CD**: Only runs relevant tests
- **Same confidence**: AI predicts with 90%+ accuracy
- **Automatic learning**: Improves over time
- **DORA metrics**: Improves deployment frequency

---

## Complete CI/CD Flow

### On Pull Request:
```
1. Backend Build Workflow
   ├─ Run unit tests (pytest)
   ├─ Smart Tests subsetting
   ├─ Security scanning (SAST, SCA, Secrets)
   └─ Build Docker image (no push)

2. Frontend Build Workflow
   ├─ Validate templates
   ├─ Security scanning
   └─ Build Docker image (no push)
```

### On Push to Main:
```
1. Backend Build + Frontend Build (parallel)
   ├─ Tests
   ├─ Security scans
   ├─ Docker build and push
   └─ Evidence generation

2. Release Orchestration
   ├─ Deploy to Dev (auto)
   │  ├─ Update deployments
   │  ├─ Health checks
   │  └─ Evidence collection
   │
   ├─ [QA Approval Gate]
   │
   ├─ Deploy to QA
   │  ├─ Update deployments
   │  ├─ Smoke tests
   │  └─ Evidence collection
   │
   ├─ [Production Approval Gate + Evidence]
   │
   └─ Deploy to Production
      ├─ Update deployments
      ├─ Health checks
      ├─ Smoke tests
      ├─ Evidence collection
      └─ Slack notification
```

---

## DORA Metrics

CloudBees Unify automatically tracks:

1. **Deployment Frequency**: How often deployments happen
2. **Lead Time for Changes**: Time from commit to production
3. **Mean Time to Recovery (MTTR)**: Time to recover from failures
4. **Change Failure Rate**: Percentage of deployments causing failures

**Dashboard**: Available in CloudBees Unify Analytics

---

## Secrets Required

Configure these secrets in CloudBees Unify:

| Secret | Description |
|--------|-------------|
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub password/token |
| `KUBECONFIG` | Kubernetes cluster config |
| `CASK_API_KEY` | Feature Management API key |
| `SLACK_WEBHOOK` | Slack webhook for notifications |

---

## Usage

### Create CloudBees Unify Components

```bash
# In CloudBees Unify UI:
1. Go to organization
2. Click "Add Component"
3. For backend:
   - Name: todo-backend
   - Repository: github.com/tdesai2705/unify-ref-todo-backend
   - Workflow: .cloudbees/workflows/backend-build.yaml
4. For frontend:
   - Name: todo-frontend
   - Repository: github.com/tdesai2705/unify-ref-todo-frontend
   - Workflow: .cloudbees/workflows/frontend-build.yaml
```

### Trigger Manual Deployment

```bash
# In CloudBees Unify UI:
1. Go to Workflows
2. Select "Release Orchestration"
3. Click "Run Workflow"
4. Approve at QA gate
5. Approve at Prod gate
```

### Enable Feature Flags

```bash
# In CloudBees Unify UI:
1. Go to Workflows
2. Select "Feature Management Setup"
3. Click "Run Workflow"
4. Choose environment (dev/qa/prod)
5. Go to Cask dashboard to toggle flags
```

---

## Best Practices

1. **Smart Tests Observation**: Run 5-10 commits in observation mode before enabling subsetting
2. **Approval Gates**: Always require approval for QA and Production
3. **Evidence Collection**: Require evidence for production deployments
4. **Smoke Tests**: Run smoke tests after each deployment
5. **Rollback Plan**: Keep previous images tagged for quick rollback
6. **Security Scans**: Never skip security scanning
7. **Health Checks**: Always verify health after deployment

---

## Troubleshooting

### Smart Tests Not Working
```bash
# Check mode
cat smart-tests-config.yaml | grep mode

# Ensure observation period complete
# Need 5-10 commits in observation mode first
```

### Deployment Failing
```bash
# Check kubectl config
kubectl get pods -n dev-todo-app

# Verify secrets
kubectl get secrets -n dev-todo-app

# Check deployment logs
kubectl logs deployment/backend -n dev-todo-app
```

### Feature Flags Not Updating
```bash
# Verify Cask API key
echo $CASK_API_KEY

# Check ConfigMap
kubectl get configmap frontend-config -n dev-todo-app -o yaml

# Restart frontend
kubectl rollout restart deployment/frontend -n dev-todo-app
```

---

## CloudBees Unify Features Demonstrated

✅ **CI/CD Workflows**: Automated build, test, deploy
✅ **Smart Tests**: AI-powered test subsetting
✅ **Security Scanning**: SAST, SCA, Secrets
✅ **Release Orchestration**: Multi-environment deployment
✅ **Approval Gates**: Manual approval required for QA/Prod
✅ **Evidence Collection**: Deployment artifacts and compliance
✅ **Feature Management**: Feature flag integration (Cask)
✅ **DORA Metrics**: Automated tracking and reporting
✅ **Multi-Environment**: Dev, QA, Production
✅ **Notifications**: Slack integration

---

Part of CloudBees Unify Reference Architecture project.

**Team**: Tejas Desai (2-tier), Dinesh Narlakanti (3-tier), Anudeep Nalla (Infrastructure)
**Lead**: Xhesi Galanxhi
