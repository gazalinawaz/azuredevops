# Azure DevOps Fundamentals

## Table of Contents
1. [What is Azure DevOps?](#what-is-azure-devops)
2. [Core Services](#core-services)
3. [Getting Started from Scratch](#getting-started-from-scratch)
4. [Key Concepts](#key-concepts)
5. [Organizations and Projects](#organizations-and-projects)
6. [Repositories](#repositories)
7. [Work Items and Boards](#work-items-and-boards)
8. [Artifacts](#artifacts)
9. [Test Plans](#test-plans)

## What is Azure DevOps?

Azure DevOps is a comprehensive suite of development tools and services that supports the entire software development lifecycle (SDLC). It provides integrated features for:

- **Version control** (Git repositories)
- **CI/CD pipelines** (Build and Release automation)
- **Agile planning** (Boards, Backlogs, Sprints)
- **Package management** (Artifacts)
- **Testing** (Test Plans)

### Cloud vs Server
- **Azure DevOps Services**: Cloud-hosted SaaS solution
- **Azure DevOps Server**: On-premises installation (formerly TFS)

### 🗺️ Azure DevOps Ecosystem Map

```
┌─────────────────────────────────────────────────────────────────┐
│                     AZURE DEVOPS PLATFORM                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │  BOARDS  │  │  REPOS   │  │ PIPELINES│  │ ARTIFACTS│       │
│  │          │  │          │  │          │  │          │       │
│  │ Plan &   │→ │ Version  │→ │ Build &  │→ │ Package  │       │
│  │ Track    │  │ Control  │  │ Deploy   │  │ Manage   │       │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
│       ↓             ↓             ↓             ↓               │
│  ┌──────────────────────────────────────────────────────┐      │
│  │              TEST PLANS (Quality Assurance)          │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
         ↓                                    ↓
    ORGANIZATION                         PROJECT
    (Company-wide)                    (Team-specific)
```

## Core Services

### 🗺️ Five Core Services Memory Map

```
        ┌─────────────────────────────────────────┐
        │      AZURE DEVOPS SERVICES              │
        └─────────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
   ┌─────────┐      ┌─────────┐     ┌─────────┐
   │ BOARDS  │      │  REPOS  │     │PIPELINES│
   │ (PLAN)  │      │ (CODE)  │     │(BUILD)  │
   └─────────┘      └─────────┘     └─────────┘
   Work Items       Git/TFVC        CI/CD
   Sprints          Branches        Automation
   Kanban           PRs             YAML/Classic
        │                │                │
        └────────────────┼────────────────┘
                         ▼
                ┌────────────────┐
                │   ARTIFACTS    │
                │   (PACKAGES)   │
                └────────────────┘
                NuGet, npm, Maven
                         │
                         ▼
                ┌────────────────┐
                │  TEST PLANS    │
                │   (QUALITY)    │
                └────────────────┘
                Manual/Exploratory
```

### 1. Azure Boards
Agile planning tools including:
- Work items (User Stories, Tasks, Bugs, Epics)
- Kanban boards
- Sprint planning
- Backlogs
- Queries and dashboards

### 2. Azure Repos
Version control repositories:
- **Git**: Distributed version control (recommended)
- **TFVC**: Centralized version control (legacy)

### 3. Azure Pipelines
CI/CD automation:
- Build pipelines (Continuous Integration)
- Release pipelines (Continuous Deployment)
- YAML-based or Classic UI pipelines
- Multi-stage pipelines

### 4. Azure Artifacts
Package management:
- NuGet packages
- npm packages
- Maven packages
- Python packages
- Universal packages

### 5. Azure Test Plans
Manual and exploratory testing:
- Test cases
- Test suites
- Test runs
- Exploratory testing sessions

## Getting Started from Scratch

### 🗺️ Setup Journey Map

```
START
  │
  ▼
┌─────────────────────────────────────┐
│ 1. CREATE ORGANIZATION              │
│    dev.azure.com/{org-name}         │
└─────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────┐
│ 2. CREATE PROJECT                   │
│    - Choose name                    │
│    - Select visibility              │
│    - Pick work item process         │
└─────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────┐
│ 3. INITIALIZE REPOSITORY            │
│    - Clone empty repo               │
│    - Push existing code             │
│    - Import from GitHub             │
└─────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────┐
│ 4. SET UP TEAM & PERMISSIONS        │
│    - Add team members               │
│    - Configure roles                │
└─────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────┐
│ 5. CREATE FIRST PIPELINE            │
│    - Build automation               │
│    - Test automation                │
└─────────────────────────────────────┘
  │
  ▼
READY TO DEVELOP!
```

### Step 1: Create an Azure DevOps Organization

1. Navigate to [dev.azure.com](https://dev.azure.com)
2. Sign in with Microsoft account, GitHub account, or work account
3. Click **Create new organization**
4. Choose organization name (e.g., `mycompany-devops`)
5. Select region for data hosting

**Organization URL format**: `https://dev.azure.com/{organization-name}`

### Step 2: Create a Project

1. Within your organization, click **New Project**
2. Configure project settings:
   - **Project name**: Descriptive name (e.g., `MyWebApp`)
   - **Description**: Optional project description
   - **Visibility**: 
     - **Private**: Only invited users can access
     - **Public**: Anyone can view (requires public project setting)
   - **Version control**: Git (recommended) or TFVC
   - **Work item process**: 
     - **Agile**: User Stories and Tasks
     - **Scrum**: Product Backlog Items and Tasks
     - **CMMI**: Requirements and Tasks
     - **Basic**: Issues and Tasks

3. Click **Create**

### Step 3: Initialize Your Repository

**Option A: Clone empty repository**
```bash
git clone https://dev.azure.com/{organization}/{project}/_git/{repo-name}
cd {repo-name}
# Add your code
git add .
git commit -m "Initial commit"
git push origin main
```

**Option B: Push existing repository**
```bash
cd your-existing-project
git remote add azure https://dev.azure.com/{organization}/{project}/_git/{repo-name}
git push -u azure main
```

**Option C: Import from GitHub/other Git**
1. Go to **Repos** → **Files**
2. Click **Import repository**
3. Enter source Git URL
4. Authenticate if required

### Step 4: Set Up Team and Permissions

1. Navigate to **Project Settings** → **Teams**
2. Add team members
3. Configure permissions:
   - **Readers**: View-only access
   - **Contributors**: Can contribute code and work items
   - **Build Administrators**: Manage pipelines
   - **Project Administrators**: Full project control

## Key Concepts

### 🗺️ Key Concepts Relationship Map

```
┌────────────────────────────────────────────────────────────┐
│                    AZURE DEVOPS CONCEPTS                    │
└────────────────────────────────────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│   SERVICE    │   │    AGENTS    │   │  VARIABLES   │
│ CONNECTIONS  │   │   & POOLS    │   │  & GROUPS    │
└──────────────┘   └──────────────┘   └──────────────┘
│ Azure Sub    │   │ MS-Hosted    │   │ Pipeline Vars│
│ Docker Reg   │   │ Self-Hosted  │   │ Var Groups   │
│ Kubernetes   │   │ Agent Pools  │   │ Key Vault    │
│ GitHub       │   │              │   │ Secrets      │
└──────────────┘   └──────────────┘   └──────────────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           ▼
                   ┌──────────────┐
                   │ ENVIRONMENTS │
                   └──────────────┘
                   │ Development  │
                   │ Staging      │
                   │ Production   │
                   │ + Approvals  │
                   └──────────────┘
```

### Service Connections
Secure connections to external services:
- Azure subscriptions
- Docker registries
- Kubernetes clusters
- GitHub
- npm/NuGet feeds

**Creating a Service Connection:**
1. **Project Settings** → **Service connections**
2. Click **New service connection**
3. Select service type
4. Authenticate and configure
5. Name the connection for pipeline reference

### Agents and Agent Pools

**Agent**: Compute resource that runs pipeline jobs

**Types:**
- **Microsoft-hosted agents**: Pre-configured VMs managed by Microsoft
  - `ubuntu-latest`, `windows-latest`, `macos-latest`
  - Clean environment for each run
  - Limited to 1,800 minutes/month (free tier)
  
- **Self-hosted agents**: Your own machines/VMs
  - Full control over environment
  - Can cache dependencies
  - Unlimited minutes
  - Requires setup and maintenance

**Agent Pools:**
- Collection of agents
- Default pools: `Azure Pipelines`, `Default`
- Custom pools for specific requirements

### Variables and Variable Groups

**Pipeline Variables:**
- Store configuration values
- Can be secret (encrypted)
- Scoped to pipeline or stage

**Variable Groups:**
- Shared variables across pipelines
- Can link to Azure Key Vault
- Useful for environment-specific configs

### Environments

Logical targets for deployment:
- Development, Staging, Production
- Can include approval gates
- Deployment history tracking
- Resource tagging (Kubernetes, VMs)

## Organizations and Projects

### 🗺️ Hierarchy Memory Map

```
┌─────────────────────────────────────────────────────────┐
│              ORGANIZATION HIERARCHY                      │
└─────────────────────────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
   PROJECT 1        PROJECT 2        PROJECT 3
   (WebApp)         (MobileApp)      (Infrastructure)
        │                │                │
   ┌────┴────┐      ┌────┴────┐      ┌────┴────┐
   │         │      │         │      │         │
   ▼         ▼      ▼         ▼      ▼         ▼
 Repos   Pipelines Repos  Pipelines Repos  Pipelines
 Boards  Artifacts Boards Artifacts Boards Artifacts
 Tests             Tests            Tests
```

### Organization Structure

```
Organization (mycompany-devops)
├── Project 1 (WebApp)
│   ├── Repos
│   ├── Pipelines
│   ├── Boards
│   ├── Artifacts
│   └── Test Plans
├── Project 2 (MobileApp)
│   ├── Repos
│   ├── Pipelines
│   └── ...
└── Project 3 (Infrastructure)
```

### Best Practices

1. **One organization per company/department**
2. **Separate projects by product/team**
3. **Use consistent naming conventions**
4. **Set up billing early** (for additional parallel jobs)
5. **Configure organization policies**:
   - Disable alternate authentication credentials
   - Enable Azure Active Directory integration
   - Set third-party application access policies

## Repositories

### 🗺️ Git Workflow Memory Map

```
┌─────────────────────────────────────────────────────────┐
│                  GIT WORKFLOW IN AZURE REPOS             │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
              ┌──────────────────┐
              │   MAIN BRANCH    │ ← Protected with policies
              │   (Production)   │
              └──────────────────┘
                    ▲      ▲
                    │      │
         ┌──────────┘      └──────────┐
         │                            │
    PULL REQUEST              PULL REQUEST
    (Code Review)             (Code Review)
         ▲                            ▲
         │                            │
┌────────────────┐          ┌────────────────┐
│ FEATURE BRANCH │          │ FEATURE BRANCH │
│ feature/login  │          │ feature/payment│
└────────────────┘          └────────────────┘
         ▲                            ▲
         │                            │
    ┌────┴────┐                  ┌────┴────┐
    │ COMMIT  │                  │ COMMIT  │
    │ COMMIT  │                  │ COMMIT  │
    └─────────┘                  └─────────┘
         │                            │
         └────────────┬───────────────┘
                      ▼
              ┌──────────────┐
              │ DEVELOP/MAIN │
              │ (Base Branch)│
              └──────────────┘
```

### Branch Policies

Protect important branches (e.g., `main`, `develop`):

1. Navigate to **Repos** → **Branches**
2. Click **...** on branch → **Branch policies**
3. Configure:
   - **Require minimum number of reviewers**
   - **Check for linked work items**
   - **Check for comment resolution**
   - **Require build validation** (CI pipeline must pass)
   - **Automatically include reviewers**

### Branch Strategy

**GitFlow Example:**
```
main (production)
├── develop (integration)
│   ├── feature/user-authentication
│   ├── feature/payment-integration
│   └── bugfix/login-error
└── hotfix/critical-security-patch
```

**Trunk-Based Development:**
```
main
├── feature/short-lived-branch-1
└── feature/short-lived-branch-2
```

### Pull Requests

Standard workflow:
1. Create feature branch
2. Make changes and commit
3. Push to Azure Repos
4. Create Pull Request
5. Request reviewers
6. Address feedback
7. Pass branch policies
8. Complete (merge) PR

## Work Items and Boards

### 🗺️ Work Item Hierarchy Map

```
┌─────────────────────────────────────────────────────────┐
│              AGILE WORK ITEM HIERARCHY                   │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
                   ┌──────────┐
                   │   EPIC   │ (Months of work)
                   └──────────┘
                         │
        ┌────────────────┼────────────────┐
        ▼                ▼                ▼
   ┌─────────┐      ┌─────────┐      ┌─────────┐
   │ FEATURE │      │ FEATURE │      │ FEATURE │ (Sprints)
   └─────────┘      └─────────┘      └─────────┘
        │                │                │
   ┌────┴────┐      ┌────┴────┐      ┌────┴────┐
   ▼         ▼      ▼         ▼      ▼         ▼
┌──────┐  ┌──────┐┌──────┐ ┌──────┐┌──────┐ ┌──────┐
│STORY │  │STORY ││STORY │ │STORY ││STORY │ │STORY │ (Days)
└──────┘  └──────┘└──────┘ └──────┘└──────┘ └──────┘
   │         │       │        │       │        │
   ▼         ▼       ▼        ▼       ▼        ▼
┌──────┐  ┌──────┐┌──────┐ ┌──────┐┌──────┐ ┌──────┐
│ TASK │  │ TASK ││ TASK │ │ TASK ││ BUG  │ │ TASK │ (Hours)
└──────┘  └──────┘└──────┘ └──────┘└──────┘ └──────┘

KANBAN BOARD FLOW:
┌─────┐  ┌────────┐  ┌────────┐  ┌──────────┐  ┌──────┐
│ NEW │→ │ ACTIVE │→ │IN REVIEW│→ │ RESOLVED │→ │CLOSED│
└─────┘  └────────┘  └────────┘  └──────────┘  └──────┘
```

### Work Item Types

**Agile Process:**
- **Epic**: Large body of work (multiple sprints)
- **Feature**: Deliverable functionality
- **User Story**: User-facing requirement
- **Task**: Work to complete a story
- **Bug**: Defect to fix
- **Issue**: Impediment or risk

### Hierarchy
```
Epic
└── Feature
    └── User Story
        ├── Task
        ├── Task
        └── Bug
```

### Board Columns

Typical Kanban flow:
```
New → Active → Resolved → Closed
```

Or:
```
Backlog → To Do → In Progress → In Review → Done
```

### Linking Work Items to Code

```bash
# Commit message
git commit -m "Implement user login #123"
# Links to work item 123

# Multiple work items
git commit -m "Fix authentication issues #124 #125"
```

In PR description:
```
Fixes #123
Related to #124
```

## Artifacts

### 🗺️ Artifacts Flow Memory Map

```
┌─────────────────────────────────────────────────────────┐
│              ARTIFACTS PACKAGE MANAGEMENT                │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
              ┌──────────────────┐
              │   CREATE FEED    │
              │  (Package Repo)  │
              └──────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
   ┌─────────┐      ┌─────────┐      ┌─────────┐
   │  NuGet  │      │   npm   │      │  Maven  │
   │ (.NET)  │      │ (Node)  │      │ (Java)  │
   └─────────┘      └─────────┘      └─────────┘
        │                │                │
        ▼                ▼                ▼
   ┌─────────────────────────────────────────┐
   │         PIPELINE PUBLISHES              │
   │         (Build Artifacts)               │
   └─────────────────────────────────────────┘
                         │
                         ▼
   ┌─────────────────────────────────────────┐
   │      PROJECTS CONSUME PACKAGES          │
   │      (Dependencies)                     │
   └─────────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        ▼                ▼                ▼
   Project A         Project B        Project C
   (Reuses)          (Reuses)         (Reuses)
```

### Creating a Feed

1. Navigate to **Artifacts**
2. Click **Create Feed**
3. Configure:
   - **Name**: Package feed name
   - **Visibility**: Organization/Project/Public
   - **Upstream sources**: Include public registries

### Publishing Packages

**NuGet Example:**
```yaml
- task: NuGetCommand@2
  inputs:
    command: 'pack'
    packagesToPack: '**/*.csproj'
    
- task: NuGetCommand@2
  inputs:
    command: 'push'
    packagesToPush: '$(Build.ArtifactStagingDirectory)/**/*.nupkg'
    nuGetFeedType: 'internal'
    publishVstsFeed: 'MyFeed'
```

**npm Example:**
```yaml
- task: Npm@1
  inputs:
    command: 'publish'
    publishRegistry: 'useFeed'
    publishFeed: 'MyFeed'
```

### Consuming Packages

Add feed to your project configuration:

**NuGet (nuget.config):**
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="MyFeed" value="https://pkgs.dev.azure.com/{org}/_packaging/{feed}/nuget/v3/index.json" />
  </packageSources>
</configuration>
```

**npm (.npmrc):**
```
registry=https://pkgs.dev.azure.com/{org}/_packaging/{feed}/npm/registry/
```

## Test Plans

### 🗺️ Testing Workflow Memory Map

```
┌─────────────────────────────────────────────────────────┐
│                TEST PLANS WORKFLOW                       │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
              ┌──────────────────┐
              │   TEST PLAN      │
              │   (Sprint 1)     │
              └──────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
   ┌─────────┐      ┌─────────┐      ┌─────────┐
   │ STATIC  │      │REQUIREMENT│     │  QUERY  │
   │  SUITE  │      │   BASED   │     │  BASED  │
   └─────────┘      └─────────┘      └─────────┘
        │                │                │
        └────────────────┼────────────────┘
                         ▼
              ┌──────────────────┐
              │   TEST CASES     │
              │   (Steps)        │
              └──────────────────┘
                         │
                         ▼
              ┌──────────────────┐
              │   RUN TESTS      │
              │   (Execute)      │
              └──────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
   ┌─────────┐      ┌─────────┐      ┌─────────┐
   │  PASS   │      │  FAIL   │      │ BLOCKED │
   └─────────┘      └─────────┘      └─────────┘
                         │
                         ▼
              ┌──────────────────┐
              │   CREATE BUG     │
              │   (Link to Test) │
              └──────────────────┘
```

### Creating Test Plans

1. Navigate to **Test Plans**
2. Click **New Test Plan**
3. Configure:
   - **Name**: Sprint 1 Testing
   - **Area Path**: Project area
   - **Iteration**: Sprint iteration

### Test Suites

**Types:**
- **Static suite**: Manual collection of test cases
- **Requirement-based suite**: Linked to work items
- **Query-based suite**: Dynamic based on query

### Test Cases

Structure:
```
Test Case: User Login
├── Steps:
│   1. Navigate to login page
│   2. Enter username
│   3. Enter password
│   4. Click login button
└── Expected Result: User is logged in successfully
```

### Running Tests

1. Select test case
2. Click **Run for web application**
3. Execute steps
4. Mark as Pass/Fail
5. Attach screenshots/logs if needed
6. Create bugs for failures

---

## Next Steps

- [Building Azure Pipelines](./azure-pipelines-guide.md)
- [Deploying with Azure Pipelines](./azure-pipeline-deployment.md)
- [YAML Pipeline Reference](./yaml-pipeline-reference.md)
