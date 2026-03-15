# Building Azure Pipelines from Scratch

## Table of Contents
1. [Pipeline Basics](#pipeline-basics)
2. [YAML vs Classic Pipelines](#yaml-vs-classic-pipelines)
3. [Creating Your First Pipeline](#creating-your-first-pipeline)
4. [Pipeline Structure](#pipeline-structure)
5. [Triggers](#triggers)
6. [Jobs and Stages](#jobs-and-stages)
7. [Tasks](#tasks)
8. [Variables](#variables)
9. [Templates](#templates)
10. [Artifacts](#artifacts)
11. [Common Pipeline Patterns](#common-pipeline-patterns)

## Pipeline Basics

### 🗺️ Pipeline Anatomy Memory Map

```
┌─────────────────────────────────────────────────────────────┐
│                    AZURE PIPELINE STRUCTURE                  │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │   TRIGGERS    │ (When to run)
                    │  - CI/PR      │
                    │  - Scheduled  │
                    └───────────────┘
                            │
                            ▼
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │ STAGE 1 │        │ STAGE 2 │        │ STAGE 3 │
   │ (Build) │   →    │ (Test)  │   →    │ (Deploy)│
   └─────────┘        └─────────┘        └─────────┘
        │                   │                   │
   ┌────┴────┐         ┌────┴────┐         ┌────┴────┐
   │         │         │         │         │         │
   ▼         ▼         ▼         ▼         ▼         ▼
┌──────┐ ┌──────┐  ┌──────┐ ┌──────┐  ┌──────┐ ┌──────┐
│ JOB1 │ │ JOB2 │  │ JOB1 │ │ JOB2 │  │ JOB1 │ │ JOB2 │
└──────┘ └──────┘  └──────┘ └──────┘  └──────┘ └──────┘
   │         │         │         │         │         │
   ▼         ▼         ▼         ▼         ▼         ▼
┌──────┐ ┌──────┐  ┌──────┐ ┌──────┐  ┌──────┐ ┌──────┐
│STEP1 │ │STEP1 │  │STEP1 │ │STEP1 │  │STEP1 │ │STEP1 │
│STEP2 │ │STEP2 │  │STEP2 │ │STEP2 │  │STEP2 │ │STEP2 │
│STEP3 │ │STEP3 │  │STEP3 │ │STEP3 │  │STEP3 │ │STEP3 │
└──────┘ └──────┘  └──────┘ └──────┘  └──────┘ └──────┘
                            │
                            ▼
                    ┌───────────────┐
                    │   ARTIFACTS   │ (Outputs)
                    └───────────────┘
```

### What is a Pipeline?

A pipeline is an automated process that builds, tests, and deploys your code. It consists of:

- **Triggers**: When the pipeline runs
- **Stages**: Major divisions (Build, Test, Deploy)
- **Jobs**: Units of work within a stage
- **Steps**: Individual tasks within a job

### Pipeline Types

**Build Pipeline (CI):**
- Compiles code
- Runs unit tests
- Creates artifacts
- Validates code quality

**Release Pipeline (CD):**
- Deploys artifacts
- Runs integration tests
- Promotes across environments
- Manages approvals

**Multi-Stage Pipeline:**
- Combines CI and CD in single YAML file
- End-to-end automation
- Better visibility and control

## YAML vs Classic Pipelines

### YAML Pipelines (Recommended)

**Advantages:**
- Version controlled with code
- Supports code review via PR
- Reusable templates
- Multi-stage support
- Better for complex workflows

**File location:** `azure-pipelines.yml` in repository root

### Classic Pipelines

**Advantages:**
- Visual designer (GUI)
- Easier for beginners
- Good for simple scenarios

**Disadvantages:**
- Not version controlled
- Harder to replicate
- Limited to single-stage builds

**Recommendation:** Use YAML for all new pipelines

## Creating Your First Pipeline

### 🗺️ Pipeline Creation Journey

```
START
  │
  ▼
┌─────────────────────────────────────┐
│ 1. NAVIGATE TO PIPELINES            │
│    Pipelines → New Pipeline         │
└─────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────┐
│ 2. SELECT REPOSITORY SOURCE         │
│    - Azure Repos Git                │
│    - GitHub                         │
│    - Bitbucket                      │
└─────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────┐
│ 3. CHOOSE REPOSITORY                │
│    Select your code repository      │
└─────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────┐
│ 4. CONFIGURE PIPELINE               │
│    - Starter pipeline               │
│    - Existing YAML                  │
│    - Language template              │
└─────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────┐
│ 5. REVIEW & CUSTOMIZE YAML          │
│    Edit azure-pipelines.yml         │
└─────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────┐
│ 6. SAVE AND RUN                     │
│    Commit YAML to repository        │
└─────────────────────────────────────┘
  │
  ▼
PIPELINE RUNNING!
```

### Method 1: Using Azure DevOps UI

1. Navigate to **Pipelines** → **Pipelines**
2. Click **New Pipeline** or **Create Pipeline**
3. Select repository location:
   - Azure Repos Git
   - GitHub
   - Bitbucket Cloud
   - Other Git
4. Select your repository
5. Choose configuration:
   - **Starter pipeline**: Basic template
   - **Existing YAML**: Use existing file
   - **Language-specific**: .NET, Node.js, Python, etc.
6. Review and customize YAML
7. Click **Save and run**

### Method 2: Manual YAML File

1. Create `azure-pipelines.yml` in repository root
2. Add pipeline configuration
3. Commit and push
4. Azure DevOps auto-detects and prompts to create pipeline

### Minimal Pipeline Example

```yaml
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

steps:
- script: echo Hello, world!
  displayName: 'Run a one-line script'

- script: |
    echo Add other tasks to build, test, and deploy your project.
    echo See https://aka.ms/yaml
  displayName: 'Run a multi-line script'
```

## Pipeline Structure

### Complete Structure Hierarchy

```yaml
# Pipeline-level settings
name: 'Pipeline Name'
trigger: [...]
pr: [...]
schedules: [...]
resources: [...]
variables: [...]
pool: [...]

# Stages (optional, defaults to single stage)
stages:
- stage: StageName
  displayName: 'Stage Display Name'
  dependsOn: [...]
  condition: [...]
  variables: [...]
  
  # Jobs
  jobs:
  - job: JobName
    displayName: 'Job Display Name'
    pool: [...]
    dependsOn: [...]
    condition: [...]
    variables: [...]
    
    # Steps
    steps:
    - task: TaskName@Version
      inputs:
        parameter: value
    - script: |
        echo "Inline script"
```

### Simplified Structure (Single Job)

```yaml
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

variables:
  buildConfiguration: 'Release'

steps:
- task: DotNetCoreCLI@2
  inputs:
    command: 'build'
    configuration: $(buildConfiguration)
```

## Triggers

### 🗺️ Trigger Types Memory Map

```
┌─────────────────────────────────────────────────────────────┐
│                    PIPELINE TRIGGERS                         │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  CI TRIGGER   │   │  PR TRIGGER   │   │   SCHEDULED   │
│  (Push Code)  │   │ (Pull Request)│   │   (Cron Job)  │
└───────────────┘   └───────────────┘   └───────────────┘
│ - main        │   │ - main        │   │ Daily/Weekly  │
│ - develop     │   │ - develop     │   │ Nightly Build │
│ - feature/*   │   │ Validation    │   │ Always run    │
└───────────────┘   └───────────────┘   └───────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            ▼
                    ┌───────────────┐
                    │ PIPELINE RUNS │
                    └───────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │  BUILD  │   →    │  TEST   │   →    │ DEPLOY  │
   └─────────┘        └─────────┘        └─────────┘
```

### Branch Triggers (CI)

**Simple:**
```yaml
trigger:
- main
- develop
```

**Advanced:**
```yaml
trigger:
  branches:
    include:
    - main
    - releases/*
    exclude:
    - releases/old*
  paths:
    include:
    - src/*
    exclude:
    - docs/*
    - README.md
```

**Disable:**
```yaml
trigger: none
```

### Pull Request Triggers

```yaml
pr:
  branches:
    include:
    - main
    - develop
  paths:
    exclude:
    - docs/*
```

### Scheduled Triggers

```yaml
schedules:
- cron: "0 0 * * *"
  displayName: Daily midnight build
  branches:
    include:
    - main
  always: true  # Run even if no code changes
```

**Cron syntax:**
- `0 0 * * *` - Daily at midnight
- `0 12 * * 0` - Weekly on Sunday at noon
- `0 */6 * * *` - Every 6 hours
- `0 0 * * 1-5` - Weekdays at midnight

### Pipeline Resource Triggers

Trigger when another pipeline completes:

```yaml
resources:
  pipelines:
  - pipeline: upstream-build
    source: 'ProjectName/PipelineName'
    trigger:
      branches:
      - main
```

## Jobs and Stages

### 🗺️ Job Dependencies Memory Map

```
PARALLEL EXECUTION:
┌─────────┐
│  BUILD  │
└─────────┘
     │
     ├──────────────┬──────────────┐
     ▼              ▼              ▼
┌─────────┐    ┌─────────┐    ┌─────────┐
│ TEST A  │    │ TEST B  │    │ TEST C  │
└─────────┘    └─────────┘    └─────────┘
     │              │              │
     └──────────────┴──────────────┘
                    ▼
              ┌─────────┐
              │ DEPLOY  │
              └─────────┘

SEQUENTIAL EXECUTION:
┌─────────┐
│  BUILD  │
└─────────┘
     │
     ▼
┌─────────┐
│  TEST   │
└─────────┘
     │
     ▼
┌─────────┐
│ DEPLOY  │
└─────────┘

CONDITIONAL EXECUTION:
┌─────────┐
│  BUILD  │
└─────────┘
     │
     ├──────────────┬──────────────┐
     ▼              ▼              ▼
┌─────────┐    ┌─────────┐    ┌─────────┐
│DEPLOY   │    │DEPLOY   │    │DEPLOY   │
│  DEV    │    │STAGING  │    │  PROD   │
│(develop)│    │ (main)  │    │ (main)  │
└─────────┘    └─────────┘    └─────────┘
```

### Single Job (Implicit)

```yaml
pool:
  vmImage: 'ubuntu-latest'

steps:
- script: echo Single job pipeline
```

### Multiple Jobs

```yaml
jobs:
- job: BuildJob
  displayName: 'Build Application'
  pool:
    vmImage: 'ubuntu-latest'
  steps:
  - script: echo Building...

- job: TestJob
  displayName: 'Run Tests'
  pool:
    vmImage: 'ubuntu-latest'
  steps:
  - script: echo Testing...
```

### Job Dependencies

**Sequential:**
```yaml
jobs:
- job: Build
  steps:
  - script: echo Building

- job: Test
  dependsOn: Build
  steps:
  - script: echo Testing

- job: Deploy
  dependsOn: Test
  steps:
  - script: echo Deploying
```

**Parallel with fan-in:**
```yaml
jobs:
- job: Build
  steps:
  - script: echo Building

- job: TestA
  dependsOn: Build
  steps:
  - script: echo Test A

- job: TestB
  dependsOn: Build
  steps:
  - script: echo Test B

- job: Deploy
  dependsOn:
  - TestA
  - TestB
  steps:
  - script: echo Deploying
```

### Stages

```yaml
stages:
- stage: Build
  displayName: 'Build Stage'
  jobs:
  - job: BuildJob
    steps:
    - script: echo Building

- stage: Test
  displayName: 'Test Stage'
  dependsOn: Build
  jobs:
  - job: UnitTests
    steps:
    - script: echo Unit testing
  - job: IntegrationTests
    steps:
    - script: echo Integration testing

- stage: Deploy
  displayName: 'Deploy Stage'
  dependsOn: Test
  jobs:
  - deployment: DeployWeb
    environment: 'production'
    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo Deploying
```

### Conditions

```yaml
jobs:
- job: Build
  steps:
  - script: echo Building

- job: DeployDev
  dependsOn: Build
  condition: eq(variables['Build.SourceBranch'], 'refs/heads/develop')
  steps:
  - script: echo Deploy to Dev

- job: DeployProd
  dependsOn: Build
  condition: eq(variables['Build.SourceBranch'], 'refs/heads/main')
  steps:
  - script: echo Deploy to Production
```

**Common conditions:**
- `succeeded()` - Previous job succeeded (default)
- `failed()` - Previous job failed
- `always()` - Run regardless of previous result
- `eq(variables['var'], 'value')` - Variable equals value
- `and(condition1, condition2)` - Both conditions true
- `or(condition1, condition2)` - Either condition true

## Tasks

### Script Tasks

**Bash (Linux/macOS):**
```yaml
- bash: |
    echo "Running bash script"
    ls -la
  displayName: 'Bash Script'
```

**PowerShell (Windows):**
```yaml
- powershell: |
    Write-Host "Running PowerShell"
    Get-ChildItem
  displayName: 'PowerShell Script'
```

**Cross-platform script:**
```yaml
- script: |
    echo "Works on any platform"
  displayName: 'Generic Script'
```

### Built-in Tasks

**Checkout:**
```yaml
- checkout: self
  clean: true
  fetchDepth: 1
  persistCredentials: true
```

**Download artifacts:**
```yaml
- download: current
  artifact: 'drop'
```

**Publish artifacts:**
```yaml
- publish: $(Build.ArtifactStagingDirectory)
  artifact: 'drop'
```

### Common Tasks

**.NET:**
```yaml
- task: UseDotNet@2
  inputs:
    version: '8.x'

- task: DotNetCoreCLI@2
  inputs:
    command: 'restore'
    projects: '**/*.csproj'

- task: DotNetCoreCLI@2
  inputs:
    command: 'build'
    projects: '**/*.csproj'
    configuration: 'Release'

- task: DotNetCoreCLI@2
  inputs:
    command: 'test'
    projects: '**/*Tests.csproj'
    arguments: '--configuration Release --collect:"XPlat Code Coverage"'

- task: DotNetCoreCLI@2
  inputs:
    command: 'publish'
    publishWebProjects: true
    arguments: '--configuration Release --output $(Build.ArtifactStagingDirectory)'
```

**Node.js:**
```yaml
- task: NodeTool@0
  inputs:
    versionSpec: '18.x'

- task: Npm@1
  inputs:
    command: 'install'

- task: Npm@1
  inputs:
    command: 'custom'
    customCommand: 'run build'

- task: Npm@1
  inputs:
    command: 'custom'
    customCommand: 'run test'
```

**Python:**
```yaml
- task: UsePythonVersion@0
  inputs:
    versionSpec: '3.11'

- script: |
    python -m pip install --upgrade pip
    pip install -r requirements.txt
  displayName: 'Install dependencies'

- script: |
    pip install pytest pytest-cov
    pytest tests --junitxml=junit/test-results.xml --cov=. --cov-report=xml
  displayName: 'Run tests'
```

**Docker:**
```yaml
- task: Docker@2
  inputs:
    command: 'build'
    Dockerfile: '**/Dockerfile'
    tags: '$(Build.BuildId)'

- task: Docker@2
  inputs:
    command: 'push'
    containerRegistry: 'myDockerRegistry'
    repository: 'myapp'
    tags: '$(Build.BuildId)'
```

## Variables

### 🗺️ Variables Scope Memory Map

```
┌─────────────────────────────────────────────────────────────┐
│                    VARIABLE HIERARCHY                        │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│   PIPELINE    │   │  VARIABLE     │   │  KEY VAULT    │
│   VARIABLES   │   │   GROUPS      │   │   SECRETS     │
└───────────────┘   └───────────────┘   └───────────────┘
│ Defined in    │   │ Shared across │   │ Azure KV      │
│ YAML file     │   │ pipelines     │   │ Integration   │
│ Pipeline-scope│   │ Reusable      │   │ Secure        │
└───────────────┘   └───────────────┘   └───────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            ▼
                    ┌───────────────┐
                    │  STAGE SCOPE  │
                    └───────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │   JOB SCOPE   │
                    └───────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  STEP SCOPE   │
                    └───────────────┘

PREDEFINED VARIABLES (System):
- Build.BuildId
- Build.SourceBranch
- Agent.OS
- System.DefaultWorkingDirectory
```

### Pipeline Variables

```yaml
variables:
  buildConfiguration: 'Release'
  vmImage: 'ubuntu-latest'
  majorVersion: 1
  minorVersion: 0

steps:
- script: echo Building $(buildConfiguration)
- script: echo Version $(majorVersion).$(minorVersion).$(Build.BuildId)
```

### Variable Groups

```yaml
variables:
- group: 'shared-variables'
- group: 'production-secrets'
- name: 'localVariable'
  value: 'localValue'

steps:
- script: echo $(variableFromGroup)
```

**Creating Variable Groups:**
1. **Pipelines** → **Library**
2. Click **+ Variable group**
3. Add variables
4. Optionally link to Azure Key Vault

### Runtime Variables

```yaml
steps:
- bash: |
    echo "##vso[task.setvariable variable=myVar]myValue"
  displayName: 'Set variable'

- bash: |
    echo "Value is $(myVar)"
  displayName: 'Use variable'
```

**Set output variable for other jobs:**
```yaml
jobs:
- job: A
  steps:
  - bash: |
      echo "##vso[task.setvariable variable=myVar;isOutput=true]myValue"
    name: setVar

- job: B
  dependsOn: A
  variables:
    varFromA: $[ dependencies.A.outputs['setVar.myVar'] ]
  steps:
  - bash: echo $(varFromA)
```

### Predefined Variables

Common built-in variables:
- `$(Build.BuildId)` - Unique build number
- `$(Build.BuildNumber)` - Build number format
- `$(Build.SourceBranch)` - Branch being built
- `$(Build.SourceVersion)` - Commit SHA
- `$(Build.Repository.Name)` - Repository name
- `$(Agent.OS)` - OS of agent (Linux, Windows, Darwin)
- `$(System.DefaultWorkingDirectory)` - Source code directory
- `$(Build.ArtifactStagingDirectory)` - Artifact staging location

## Templates

### 🗺️ Template Reusability Map

```
┌─────────────────────────────────────────────────────────────┐
│                    TEMPLATE HIERARCHY                        │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│ STEP TEMPLATE │   │ JOB TEMPLATE  │   │STAGE TEMPLATE │
└───────────────┘   └───────────────┘   └───────────────┘
│ build-steps   │   │ test-job      │   │ deploy-stage  │
│ test-steps    │   │ build-job     │   │ qa-stage      │
└───────────────┘   └───────────────┘   └───────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            ▼
              ┌─────────────────────────┐
              │   MAIN PIPELINE YAML    │
              │   (Consumes Templates)  │
              └─────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
   Pipeline A          Pipeline B          Pipeline C
   (Reuses)            (Reuses)            (Reuses)

BENEFITS:
✓ DRY (Don't Repeat Yourself)
✓ Centralized updates
✓ Consistent patterns
✓ Parameterized configurations
```

### Step Template

**File: `templates/build-steps.yml`**
```yaml
parameters:
- name: buildConfiguration
  type: string
  default: 'Release'

steps:
- task: DotNetCoreCLI@2
  inputs:
    command: 'restore'

- task: DotNetCoreCLI@2
  inputs:
    command: 'build'
    configuration: ${{ parameters.buildConfiguration }}
```

**Usage:**
```yaml
steps:
- template: templates/build-steps.yml
  parameters:
    buildConfiguration: 'Release'
```

### Job Template

**File: `templates/test-job.yml`**
```yaml
parameters:
- name: vmImage
  type: string
  default: 'ubuntu-latest'

jobs:
- job: Test
  pool:
    vmImage: ${{ parameters.vmImage }}
  steps:
  - task: DotNetCoreCLI@2
    inputs:
      command: 'test'
```

**Usage:**
```yaml
jobs:
- template: templates/test-job.yml
  parameters:
    vmImage: 'windows-latest'
```

### Stage Template

**File: `templates/deploy-stage.yml`**
```yaml
parameters:
- name: environment
  type: string
- name: serviceConnection
  type: string

stages:
- stage: Deploy_${{ parameters.environment }}
  jobs:
  - deployment: Deploy
    environment: ${{ parameters.environment }}
    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo Deploying to ${{ parameters.environment }}
```

**Usage:**
```yaml
stages:
- template: templates/deploy-stage.yml
  parameters:
    environment: 'production'
    serviceConnection: 'azure-prod'
```

## Artifacts

### 🗺️ Artifacts Lifecycle Map

```
┌─────────────────────────────────────────────────────────────┐
│                    ARTIFACTS FLOW                            │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  BUILD STAGE  │
                    │  (Compile)    │
                    └───────────────┘
                            │
                            ▼
              ┌─────────────────────────┐
              │   PUBLISH ARTIFACTS     │
              │   (Upload to Pipeline)  │
              └─────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│   BUILD       │   │   TEST        │   │   COVERAGE    │
│   ARTIFACT    │   │   RESULTS     │   │   REPORTS     │
└───────────────┘   └───────────────┘   └───────────────┘
│ app.zip       │   │ test.xml      │   │ coverage.xml  │
│ binaries      │   │ junit.xml     │   │ cobertura.xml │
└───────────────┘   └───────────────┘   └───────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            ▼
              ┌─────────────────────────┐
              │   DOWNLOAD ARTIFACTS    │
              │   (In Deploy Stage)     │
              └─────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │ DEPLOY  │        │ DEPLOY  │        │ DEPLOY  │
   │   DEV   │        │STAGING  │        │  PROD   │
   └─────────┘        └─────────┘        └─────────┘
```

### Publishing Build Artifacts

**Publish folder:**
```yaml
- task: PublishBuildArtifacts@1
  inputs:
    pathToPublish: '$(Build.ArtifactStagingDirectory)'
    artifactName: 'drop'
    publishLocation: 'Container'
```

**Publish pipeline artifact (faster):**
```yaml
- publish: $(Build.ArtifactStagingDirectory)
  artifact: drop
  displayName: 'Publish Artifact'
```

### Downloading Artifacts

**In same pipeline:**
```yaml
- download: current
  artifact: drop

- script: ls $(Pipeline.Workspace)/drop
```

**From another pipeline:**
```yaml
resources:
  pipelines:
  - pipeline: upstream
    source: 'ProjectName/BuildPipeline'

steps:
- download: upstream
  artifact: drop
```

### Publishing Test Results

```yaml
- task: PublishTestResults@2
  inputs:
    testResultsFormat: 'JUnit'
    testResultsFiles: '**/test-results.xml'
    mergeTestResults: true
    failTaskOnFailedTests: true
```

### Publishing Code Coverage

```yaml
- task: PublishCodeCoverageResults@1
  inputs:
    codeCoverageTool: 'Cobertura'
    summaryFileLocation: '$(System.DefaultWorkingDirectory)/**/coverage.xml'
```

## Common Pipeline Patterns

### .NET Core Web App

```yaml
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

variables:
  buildConfiguration: 'Release'

steps:
- task: UseDotNet@2
  displayName: 'Use .NET 8'
  inputs:
    version: '8.x'

- task: DotNetCoreCLI@2
  displayName: 'Restore packages'
  inputs:
    command: 'restore'
    projects: '**/*.csproj'

- task: DotNetCoreCLI@2
  displayName: 'Build solution'
  inputs:
    command: 'build'
    projects: '**/*.csproj'
    arguments: '--configuration $(buildConfiguration) --no-restore'

- task: DotNetCoreCLI@2
  displayName: 'Run tests'
  inputs:
    command: 'test'
    projects: '**/*Tests.csproj'
    arguments: '--configuration $(buildConfiguration) --no-build --collect:"XPlat Code Coverage"'

- task: DotNetCoreCLI@2
  displayName: 'Publish application'
  inputs:
    command: 'publish'
    publishWebProjects: true
    arguments: '--configuration $(buildConfiguration) --output $(Build.ArtifactStagingDirectory)'
    zipAfterPublish: true

- task: PublishBuildArtifacts@1
  displayName: 'Publish artifacts'
  inputs:
    pathToPublish: '$(Build.ArtifactStagingDirectory)'
    artifactName: 'webapp'
```

### Node.js React App

```yaml
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

variables:
  nodeVersion: '18.x'

steps:
- task: NodeTool@0
  displayName: 'Install Node.js'
  inputs:
    versionSpec: $(nodeVersion)

- script: |
    npm ci
  displayName: 'Install dependencies'

- script: |
    npm run lint
  displayName: 'Run linter'

- script: |
    npm run test -- --coverage --watchAll=false
  displayName: 'Run tests'

- task: PublishTestResults@2
  condition: succeededOrFailed()
  inputs:
    testResultsFormat: 'JUnit'
    testResultsFiles: 'junit.xml'

- task: PublishCodeCoverageResults@1
  inputs:
    codeCoverageTool: 'Cobertura'
    summaryFileLocation: '$(System.DefaultWorkingDirectory)/coverage/cobertura-coverage.xml'

- script: |
    npm run build
  displayName: 'Build application'
  env:
    CI: true

- task: CopyFiles@2
  displayName: 'Copy build files'
  inputs:
    sourceFolder: 'build'
    contents: '**'
    targetFolder: '$(Build.ArtifactStagingDirectory)'

- publish: $(Build.ArtifactStagingDirectory)
  artifact: 'react-app'
  displayName: 'Publish artifact'
```

### Python Application

```yaml
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

variables:
  pythonVersion: '3.11'

steps:
- task: UsePythonVersion@0
  displayName: 'Use Python $(pythonVersion)'
  inputs:
    versionSpec: $(pythonVersion)

- script: |
    python -m pip install --upgrade pip
    pip install -r requirements.txt
  displayName: 'Install dependencies'

- script: |
    pip install flake8
    flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
  displayName: 'Run linter'

- script: |
    pip install pytest pytest-cov pytest-azurepipelines
    pytest tests --junitxml=junit/test-results.xml --cov=. --cov-report=xml --cov-report=html
  displayName: 'Run tests'

- task: PublishTestResults@2
  condition: succeededOrFailed()
  inputs:
    testResultsFiles: '**/test-results.xml'
    testRunTitle: 'Python $(pythonVersion)'

- task: PublishCodeCoverageResults@1
  inputs:
    codeCoverageTool: 'Cobertura'
    summaryFileLocation: '$(System.DefaultWorkingDirectory)/coverage.xml'

- task: ArchiveFiles@2
  displayName: 'Archive application'
  inputs:
    rootFolderOrFile: '$(System.DefaultWorkingDirectory)'
    includeRootFolder: false
    archiveType: 'zip'
    archiveFile: '$(Build.ArtifactStagingDirectory)/$(Build.BuildId).zip'

- publish: $(Build.ArtifactStagingDirectory)/$(Build.BuildId).zip
  artifact: 'python-app'
```

### Docker Build and Push

```yaml
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

variables:
  dockerRegistryServiceConnection: 'myDockerRegistry'
  imageRepository: 'myapp'
  containerRegistry: 'myregistry.azurecr.io'
  dockerfilePath: '$(Build.SourcesDirectory)/Dockerfile'
  tag: '$(Build.BuildId)'

steps:
- task: Docker@2
  displayName: 'Build Docker image'
  inputs:
    command: 'build'
    repository: $(imageRepository)
    dockerfile: $(dockerfilePath)
    containerRegistry: $(dockerRegistryServiceConnection)
    tags: |
      $(tag)
      latest

- task: Docker@2
  displayName: 'Push Docker image'
  inputs:
    command: 'push'
    repository: $(imageRepository)
    containerRegistry: $(dockerRegistryServiceConnection)
    tags: |
      $(tag)
      latest

- script: |
    echo "Image: $(containerRegistry)/$(imageRepository):$(tag)"
  displayName: 'Display image name'
```

### Multi-Stage CI/CD

```yaml
trigger:
- main

variables:
  buildConfiguration: 'Release'

stages:
- stage: Build
  displayName: 'Build and Test'
  jobs:
  - job: Build
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: DotNetCoreCLI@2
      inputs:
        command: 'build'
        configuration: $(buildConfiguration)
    
    - task: DotNetCoreCLI@2
      inputs:
        command: 'test'
        configuration: $(buildConfiguration)
    
    - task: DotNetCoreCLI@2
      inputs:
        command: 'publish'
        publishWebProjects: true
        arguments: '--configuration $(buildConfiguration) --output $(Build.ArtifactStagingDirectory)'
    
    - publish: $(Build.ArtifactStagingDirectory)
      artifact: drop

- stage: DeployDev
  displayName: 'Deploy to Dev'
  dependsOn: Build
  condition: succeeded()
  jobs:
  - deployment: DeployWeb
    environment: 'development'
    pool:
      vmImage: 'ubuntu-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - download: current
            artifact: drop
          - script: echo Deploying to Dev

- stage: DeployProd
  displayName: 'Deploy to Production'
  dependsOn: DeployDev
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - deployment: DeployWeb
    environment: 'production'
    pool:
      vmImage: 'ubuntu-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - download: current
            artifact: drop
          - script: echo Deploying to Production
```

---

## Next Steps

- [Deploying with Azure Pipelines](./azure-pipeline-deployment.md)
- [Advanced Pipeline Techniques](./advanced-pipeline-techniques.md)
- [Pipeline Security Best Practices](./pipeline-security.md)
