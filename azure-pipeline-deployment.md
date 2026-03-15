# Deploying with Azure Pipelines

## Table of Contents
1. [Deployment Fundamentals](#deployment-fundamentals)
2. [Deployment Jobs](#deployment-jobs)
3. [Environments](#environments)
4. [Deployment Strategies](#deployment-strategies)
5. [Azure App Service Deployment](#azure-app-service-deployment)
6. [Azure Kubernetes Service (AKS)](#azure-kubernetes-service-aks)
7. [Virtual Machine Deployment](#virtual-machine-deployment)
8. [Container Registry Deployment](#container-registry-deployment)
9. [Infrastructure as Code](#infrastructure-as-code)
10. [Approvals and Gates](#approvals-and-gates)
11. [Secrets Management](#secrets-management)
12. [Complete Deployment Examples](#complete-deployment-examples)

## Deployment Fundamentals

### 🗺️ Complete CI/CD Flow Memory Map

```
┌─────────────────────────────────────────────────────────────┐
│                  FULL CI/CD PIPELINE FLOW                    │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  CODE COMMIT  │
                    │  (Developer)  │
                    └───────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  CI TRIGGER   │
                    │  (Automatic)  │
                    └───────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │  BUILD  │   →    │  TEST   │   →    │ PACKAGE │
   └─────────┘        └─────────┘        └─────────┘
   Compile            Unit Tests         Create
   Restore            Integration        Artifacts
                      Code Coverage
        │                   │                   │
        └───────────────────┼───────────────────┘
                            ▼
                    ┌───────────────┐
                    │   ARTIFACTS   │
                    │   (Stored)    │
                    └───────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │ DEPLOY  │        │ DEPLOY  │        │ DEPLOY  │
   │   DEV   │   →    │ STAGING │   →    │  PROD   │
   └─────────┘        └─────────┘        └─────────┘
   Automatic          Manual Approval    Manual Approval
   No Gates           + Smoke Tests      + Full Validation
```

### CI/CD Pipeline Flow

```
Code Commit → Build → Test → Package → Deploy Dev → Deploy Staging → Deploy Production
                                              ↓            ↓              ↓
                                         Auto Deploy  Manual Approval  Manual Approval
```

### Key Concepts

**Continuous Integration (CI):**
- Automated build on code commit
- Run unit tests
- Create deployable artifacts

**Continuous Deployment (CD):**
- Automated deployment to environments
- Progressive deployment (Dev → Staging → Prod)
- Approval gates for production

**Continuous Delivery:**
- Automated deployment to staging
- Manual approval for production

## Deployment Jobs

### 🗺️ Deployment Job Lifecycle Map

```
┌─────────────────────────────────────────────────────────────┐
│              DEPLOYMENT JOB LIFECYCLE HOOKS                  │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │   PREDEPLOY   │
                    │  (Validation) │
                    └───────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │    DEPLOY     │
                    │ (Main Action) │
                    └───────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ ROUTE TRAFFIC │
                    │ (Switch Over) │
                    └───────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │POST ROUTE     │
                    │(Health Check) │
                    └───────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │ SUCCESS │        │ FAILURE │        │ ALWAYS  │
   └─────────┘        └─────────┘        └─────────┘
   Cleanup            Rollback           Notify
   Notify             Alert              Log
```

### Standard Deployment Job

```yaml
jobs:
- deployment: DeployWeb
  displayName: 'Deploy Web Application'
  environment: 'production'
  pool:
    vmImage: 'ubuntu-latest'
  strategy:
    runOnce:
      deploy:
        steps:
        - script: echo Deploying application
```

### Deployment Job Structure

```yaml
- deployment: string          # Deployment job name
  displayName: string         # Human-readable name
  pool: pool                  # Agent pool
  dependsOn: string | [...]   # Job dependencies
  condition: string           # Execution condition
  environment: string | environment
  strategy:                   # Deployment strategy
    runOnce | rolling | canary
  workspace:
    clean: all | resources
```

### Deployment Lifecycle Hooks

```yaml
strategy:
  runOnce:
    preDeploy:
      steps:
      - script: echo Pre-deployment validation
      
    deploy:
      steps:
      - script: echo Deploying application
      
    routeTraffic:
      steps:
      - script: echo Routing traffic
      
    postRouteTraffic:
      steps:
      - script: echo Post-routing tasks
      
    on:
      failure:
        steps:
        - script: echo Deployment failed
      success:
        steps:
        - script: echo Deployment succeeded
```

## Environments

### 🗺️ Environment Strategy Map

```
┌─────────────────────────────────────────────────────────────┐
│                  ENVIRONMENT PROGRESSION                     │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│ DEVELOPMENT   │   │   STAGING     │   │  PRODUCTION   │
└───────────────┘   └───────────────┘   └───────────────┘
│ Auto Deploy   │   │ Manual Approve│   │ Manual Approve│
│ No Approvals  │   │ 1 Approver    │   │ 2+ Approvers  │
│ Fast Feedback │   │ Pre-prod Test │   │ Live Users    │
└───────────────┘   └───────────────┘   └───────────────┘
        │                   │                   │
        ▼                   ▼                   ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │ Feature │        │ Full    │        │ Blue-   │
   │ Testing │        │ Testing │        │ Green   │
   └─────────┘        └─────────┘        └─────────┘

ENVIRONMENT RESOURCES:
├── Kubernetes Clusters
├── Virtual Machines
├── App Services
└── Container Instances

APPROVAL GATES:
├── Manual Approval
├── Business Hours
├── Branch Control
├── Azure Function Validation
└── REST API Checks
```

### Creating Environments

**Via UI:**
1. Navigate to **Pipelines** → **Environments**
2. Click **New environment**
3. Configure:
   - **Name**: development, staging, production
   - **Description**: Environment purpose
   - **Resources**: None, Kubernetes, Virtual machines

**Via YAML (auto-creates):**
```yaml
environment: 'production'
```

### Environment with Resources

**Kubernetes:**
```yaml
environment:
  name: 'production'
  resourceType: Kubernetes
  resourceName: 'my-k8s-cluster'
```

**Virtual Machine:**
```yaml
environment:
  name: 'production'
  resourceType: VirtualMachine
  resourceName: 'web-server-01'
```

### Environment Approvals

1. Go to **Environments** → Select environment
2. Click **⋯** → **Approvals and checks**
3. Add checks:
   - **Approvals**: Require manual approval
   - **Branch control**: Restrict to specific branches
   - **Business hours**: Deploy only during hours
   - **Invoke Azure Function**: Custom validation
   - **Invoke REST API**: External validation

**Approval Configuration:**
```
Approvers: user1@company.com, user2@company.com
Timeout: 30 days
Approvers can approve their own runs: No
Minimum number of approvers: 2
```

## Deployment Strategies

### 🗺️ Deployment Strategies Comparison Map

```
┌─────────────────────────────────────────────────────────────┐
│              DEPLOYMENT STRATEGY PATTERNS                    │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┬──────────────┐
        │                   │                   │              │
        ▼                   ▼                   ▼              ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐ ┌────────┐
│   RUNONCE     │   │   ROLLING     │   │    CANARY     │ │ BLUE-  │
│   (Simple)    │   │ (Incremental) │   │  (Gradual)    │ │ GREEN  │
└───────────────┘   └───────────────┘   └───────────────┘ └────────┘
│               │   │               │   │               │ │        │
│ Deploy All    │   │ Deploy to     │   │ Deploy to     │ │ 2 Envs │
│ At Once       │   │ Subset of VMs │   │ % of Traffic  │ │ Switch │
│               │   │ Incrementally │   │ 10→25→50→100% │ │ Traffic│
└───────────────┘   └───────────────┘   └───────────────┘ └────────┘
        │                   │                   │              │
        ▼                   ▼                   ▼              ▼
   Fast Deploy         Zero Downtime      Risk Mitigation  Instant
   Simple Setup        Multiple Targets   Monitor Metrics  Rollback

USE CASES:
RunOnce:  Single server, dev/test environments
Rolling:  Multiple VMs, zero-downtime required
Canary:   High-risk changes, gradual validation
Blue-Green: Instant rollback capability needed
```

### RunOnce Strategy

Simplest strategy - deploy once:

```yaml
strategy:
  runOnce:
    deploy:
      steps:
      - task: AzureWebApp@1
        inputs:
          azureSubscription: 'Azure-Connection'
          appName: 'mywebapp'
          package: '$(Pipeline.Workspace)/drop/*.zip'
```

### Rolling Strategy

Deploy to subset of targets incrementally:

```yaml
strategy:
  rolling:
    maxParallel: 2  # Deploy to 2 VMs at a time
    preDeploy:
      steps:
      - script: echo Pre-deploy validation
    deploy:
      steps:
      - script: echo Deploying to VM
    postRouteTraffic:
      steps:
      - script: echo Health check
```

**Use case:** Multiple VMs, zero-downtime deployment

### Canary Strategy

Deploy to small percentage, then gradually increase:

```yaml
strategy:
  canary:
    increments: [10, 25, 50, 100]  # Deploy to 10%, 25%, 50%, then 100%
    preDeploy:
      steps:
      - script: echo Pre-deploy
    deploy:
      steps:
      - script: echo Deploying canary
    routeTraffic:
      steps:
      - script: echo Route $(strategy.increment)% traffic
    postRouteTraffic:
      steps:
      - script: echo Monitor metrics
      - script: sleep 300  # Wait 5 minutes
```

**Use case:** High-risk deployments, gradual rollout

### Blue-Green Strategy

Maintain two identical environments, switch traffic:

```yaml
stages:
- stage: DeployGreen
  jobs:
  - deployment: DeployToGreen
    environment: 'production-green'
    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo Deploy to green environment

- stage: SwitchTraffic
  dependsOn: DeployGreen
  jobs:
  - job: ValidateGreen
    steps:
    - script: echo Run smoke tests on green
  
  - deployment: SwapSlots
    dependsOn: ValidateGreen
    environment: 'production'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureAppServiceManage@0
            inputs:
              azureSubscription: 'Azure-Connection'
              action: 'Swap Slots'
              webAppName: 'mywebapp'
              sourceSlot: 'green'
              targetSlot: 'production'
```

## Azure App Service Deployment

### 🗺️ App Service Deployment Flow

```
┌─────────────────────────────────────────────────────────────┐
│           AZURE APP SERVICE DEPLOYMENT FLOW                  │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  BUILD STAGE  │
                    │  (Compile)    │
                    └───────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │   PUBLISH     │
                    │  (Create ZIP) │
                    └───────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │   ARTIFACT    │
                    │   (app.zip)   │
                    └───────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│ DEPLOY TO     │   │ DEPLOY TO     │   │ DEPLOY TO     │
│ STAGING SLOT  │   │ PRODUCTION    │   │ SWAP SLOTS    │
└───────────────┘   └───────────────┘   └───────────────┘
│ Test in slot  │   │ Direct deploy │   │ Blue-Green    │
│ Validate      │   │ Downtime risk │   │ Zero downtime │
│ Swap to prod  │   │ Fast          │   │ Instant back  │
└───────────────┘   └───────────────┘   └───────────────┘

DEPLOYMENT SLOTS WORKFLOW:
Production Slot  ←──── SWAP ────→  Staging Slot
(Live Traffic)                     (New Version)
      │                                  │
      ▼                                  ▼
  Old Version                       New Version
  (Fallback)                        (Validated)
```

### Web App Deployment (Windows)

```yaml
trigger:
- main

variables:
  azureSubscription: 'Azure-Service-Connection'
  webAppName: 'mywebapp-prod'
  buildConfiguration: 'Release'

stages:
- stage: Build
  jobs:
  - job: BuildJob
    pool:
      vmImage: 'windows-latest'
    steps:
    - task: DotNetCoreCLI@2
      inputs:
        command: 'publish'
        publishWebProjects: true
        arguments: '--configuration $(buildConfiguration) --output $(Build.ArtifactStagingDirectory)'
        zipAfterPublish: true
    
    - publish: $(Build.ArtifactStagingDirectory)
      artifact: drop

- stage: Deploy
  dependsOn: Build
  jobs:
  - deployment: DeployWeb
    environment: 'production'
    pool:
      vmImage: 'windows-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebApp@1
            inputs:
              azureSubscription: $(azureSubscription)
              appType: 'webApp'
              appName: $(webAppName)
              package: '$(Pipeline.Workspace)/drop/*.zip'
              deploymentMethod: 'auto'
```

### Web App Deployment (Linux)

```yaml
- task: AzureWebApp@1
  inputs:
    azureSubscription: $(azureSubscription)
    appType: 'webAppLinux'
    appName: $(webAppName)
    package: '$(Pipeline.Workspace)/drop/*.zip'
    runtimeStack: 'NODE|18-lts'
```

### Deployment Slots (Blue-Green)

```yaml
# Deploy to staging slot
- task: AzureWebApp@1
  inputs:
    azureSubscription: $(azureSubscription)
    appName: $(webAppName)
    slotName: 'staging'
    package: '$(Pipeline.Workspace)/drop/*.zip'

# Swap staging to production
- task: AzureAppServiceManage@0
  inputs:
    azureSubscription: $(azureSubscription)
    action: 'Swap Slots'
    webAppName: $(webAppName)
    resourceGroupName: 'myResourceGroup'
    sourceSlot: 'staging'
    targetSlot: 'production'
```

### App Settings Configuration

```yaml
- task: AzureAppServiceSettings@1
  inputs:
    azureSubscription: $(azureSubscription)
    appName: $(webAppName)
    resourceGroupName: 'myResourceGroup'
    appSettings: |
      [
        {
          "name": "ENVIRONMENT",
          "value": "production",
          "slotSetting": false
        },
        {
          "name": "DATABASE_CONNECTION",
          "value": "$(DatabaseConnectionString)",
          "slotSetting": false
        }
      ]
```

## Azure Kubernetes Service (AKS)

### 🗺️ AKS Deployment Architecture Map

```
┌─────────────────────────────────────────────────────────────┐
│              KUBERNETES DEPLOYMENT FLOW                      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ BUILD DOCKER  │
                    │     IMAGE     │
                    └───────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  PUSH TO ACR  │
                    │ (Registry)    │
                    └───────────────┘
                            │
                            ▼
              ┌─────────────────────────┐
              │   KUBERNETES MANIFESTS  │
              │   - deployment.yml      │
              │   - service.yml         │
              │   - ingress.yml         │
              └─────────────────────────┘
                            │
                            ▼
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  DEPLOYMENT   │   │   SERVICE     │   │   INGRESS     │
│  (Pods)       │   │ (Load Bal)    │   │  (Routing)    │
└───────────────┘   └───────────────┘   └───────────────┘
│               │   │               │   │               │
│ Pod 1         │   │ ClusterIP     │   │ External      │
│ Pod 2         │   │ LoadBalancer  │   │ Access        │
│ Pod 3         │   │ NodePort      │   │ SSL/TLS       │
└───────────────┘   └───────────────┘   └───────────────┘

NAMESPACE STRUCTURE:
AKS Cluster
├── development (namespace)
│   ├── Deployments
│   ├── Services
│   └── ConfigMaps
├── staging (namespace)
└── production (namespace)
```

### Prerequisites

1. Create Kubernetes service connection
2. Create environment with Kubernetes resource
3. Prepare Kubernetes manifests

### Basic AKS Deployment

```yaml
trigger:
- main

variables:
  dockerRegistryServiceConnection: 'myACR'
  imageRepository: 'myapp'
  containerRegistry: 'myregistry.azurecr.io'
  tag: '$(Build.BuildId)'
  kubernetesServiceConnection: 'aks-connection'
  namespace: 'production'

stages:
- stage: Build
  jobs:
  - job: BuildAndPush
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: Docker@2
      displayName: 'Build and push image'
      inputs:
        command: 'buildAndPush'
        repository: $(imageRepository)
        dockerfile: '$(Build.SourcesDirectory)/Dockerfile'
        containerRegistry: $(dockerRegistryServiceConnection)
        tags: |
          $(tag)
          latest

- stage: Deploy
  dependsOn: Build
  jobs:
  - deployment: DeployToAKS
    environment: 'production.production'
    pool:
      vmImage: 'ubuntu-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: KubernetesManifest@0
            displayName: 'Deploy to Kubernetes'
            inputs:
              action: 'deploy'
              kubernetesServiceConnection: $(kubernetesServiceConnection)
              namespace: $(namespace)
              manifests: |
                $(Pipeline.Workspace)/manifests/deployment.yml
                $(Pipeline.Workspace)/manifests/service.yml
              containers: '$(containerRegistry)/$(imageRepository):$(tag)'
```

### Kubernetes Manifest Example

**deployment.yml:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: myregistry.azurecr.io/myapp:latest
        ports:
        - containerPort: 80
        env:
        - name: ENVIRONMENT
          value: "production"
        resources:
          requests:
            memory: "128Mi"
            cpu: "250m"
          limits:
            memory: "256Mi"
            cpu: "500m"
```

**service.yml:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
  namespace: production
spec:
  type: LoadBalancer
  selector:
    app: myapp
  ports:
  - port: 80
    targetPort: 80
```

### Helm Deployment

```yaml
- task: HelmDeploy@0
  inputs:
    connectionType: 'Kubernetes Service Connection'
    kubernetesServiceConnection: $(kubernetesServiceConnection)
    namespace: $(namespace)
    command: 'upgrade'
    chartType: 'FilePath'
    chartPath: '$(Pipeline.Workspace)/helm/myapp'
    releaseName: 'myapp'
    overrideValues: |
      image.repository=$(containerRegistry)/$(imageRepository)
      image.tag=$(tag)
      replicaCount=3
```

### Kubectl Commands

```yaml
- task: Kubernetes@1
  inputs:
    connectionType: 'Kubernetes Service Connection'
    kubernetesServiceEndpoint: $(kubernetesServiceConnection)
    namespace: $(namespace)
    command: 'apply'
    arguments: '-f $(Pipeline.Workspace)/manifests/'

- task: Kubernetes@1
  displayName: 'Rollout status'
  inputs:
    connectionType: 'Kubernetes Service Connection'
    kubernetesServiceEndpoint: $(kubernetesServiceConnection)
    namespace: $(namespace)
    command: 'rollout'
    arguments: 'status deployment/myapp'
```

## Virtual Machine Deployment

### Setting Up VM Environment

1. Create environment: **Pipelines** → **Environments** → **New environment**
2. Add resource: **Add resource** → **Virtual machines**
3. Select OS: Windows or Linux
4. Copy registration script
5. Run script on target VMs

### VM Deployment Pipeline

```yaml
trigger:
- main

stages:
- stage: Build
  jobs:
  - job: BuildApp
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - script: |
        npm install
        npm run build
      displayName: 'Build application'
    
    - task: ArchiveFiles@2
      inputs:
        rootFolderOrFile: 'dist'
        includeRootFolder: false
        archiveType: 'zip'
        archiveFile: '$(Build.ArtifactStagingDirectory)/app.zip'
    
    - publish: $(Build.ArtifactStagingDirectory)/app.zip
      artifact: drop

- stage: DeployToVMs
  dependsOn: Build
  jobs:
  - deployment: VMDeploy
    displayName: 'Deploy to VMs'
    environment:
      name: 'production'
      resourceType: VirtualMachine
      tags: 'web'  # Deploy only to VMs with 'web' tag
    strategy:
      rolling:
        maxParallel: 2
        deploy:
          steps:
          - task: ExtractFiles@1
            inputs:
              archiveFilePatterns: '$(Pipeline.Workspace)/drop/app.zip'
              destinationFolder: '/var/www/myapp'
          
          - script: |
              sudo systemctl restart myapp
            displayName: 'Restart application service'
```

### IIS Deployment (Windows VM)

```yaml
- deployment: IISDeploy
  environment:
    name: 'production'
    resourceType: VirtualMachine
  strategy:
    runOnce:
      deploy:
        steps:
        - task: IISWebAppManagementOnMachineGroup@0
          inputs:
            IISDeploymentType: 'IISWebsite'
            ActionIISWebsite: 'CreateOrUpdateWebsite'
            WebsiteName: 'MyWebsite'
            WebsitePhysicalPath: 'C:\inetpub\wwwroot\myapp'
            AddBinding: true
            Bindings: |
              {
                "bindings": [
                  {
                    "protocol": "http",
                    "ipAddress": "*",
                    "port": "80",
                    "hostname": ""
                  }
                ]
              }
        
        - task: IISWebAppDeploymentOnMachineGroup@0
          inputs:
            WebSiteName: 'MyWebsite'
            Package: '$(Pipeline.Workspace)/drop/*.zip'
```

## Container Registry Deployment

### Azure Container Registry (ACR)

```yaml
variables:
  dockerRegistryServiceConnection: 'myACRConnection'
  imageRepository: 'myapp'
  containerRegistry: 'myregistry.azurecr.io'
  dockerfilePath: '$(Build.SourcesDirectory)/Dockerfile'
  tag: '$(Build.BuildId)'

steps:
- task: Docker@2
  displayName: 'Build and push image to ACR'
  inputs:
    command: 'buildAndPush'
    repository: $(imageRepository)
    dockerfile: $(dockerfilePath)
    containerRegistry: $(dockerRegistryServiceConnection)
    tags: |
      $(tag)
      latest
```

### Docker Hub

```yaml
- task: Docker@2
  inputs:
    containerRegistry: 'dockerHubConnection'
    repository: 'myusername/myapp'
    command: 'buildAndPush'
    Dockerfile: '**/Dockerfile'
    tags: |
      $(Build.BuildId)
      latest
```

### Multi-stage Docker Build

```yaml
- task: Docker@2
  displayName: 'Build Docker image'
  inputs:
    command: 'build'
    Dockerfile: '**/Dockerfile'
    tags: |
      $(containerRegistry)/$(imageRepository):$(tag)
    arguments: '--build-arg BUILD_CONFIGURATION=Release'

- task: Docker@2
  displayName: 'Push Docker image'
  inputs:
    command: 'push'
    containerRegistry: $(dockerRegistryServiceConnection)
    repository: $(imageRepository)
    tags: $(tag)
```

## Infrastructure as Code

### ARM Template Deployment

```yaml
- task: AzureResourceManagerTemplateDeployment@3
  inputs:
    deploymentScope: 'Resource Group'
    azureResourceManagerConnection: 'Azure-Connection'
    subscriptionId: '$(subscriptionId)'
    action: 'Create Or Update Resource Group'
    resourceGroupName: 'myResourceGroup'
    location: 'East US'
    templateLocation: 'Linked artifact'
    csmFile: '$(Pipeline.Workspace)/arm-templates/azuredeploy.json'
    csmParametersFile: '$(Pipeline.Workspace)/arm-templates/azuredeploy.parameters.json'
    overrideParameters: '-webAppName $(webAppName) -environment production'
    deploymentMode: 'Incremental'
```

### Terraform Deployment

```yaml
stages:
- stage: TerraformPlan
  jobs:
  - job: Plan
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: TerraformInstaller@0
      inputs:
        terraformVersion: 'latest'
    
    - task: TerraformTaskV2@2
      displayName: 'Terraform Init'
      inputs:
        provider: 'azurerm'
        command: 'init'
        backendServiceArm: 'Azure-Connection'
        backendAzureRmResourceGroupName: 'terraform-state-rg'
        backendAzureRmStorageAccountName: 'tfstate'
        backendAzureRmContainerName: 'tfstate'
        backendAzureRmKey: 'terraform.tfstate'
    
    - task: TerraformTaskV2@2
      displayName: 'Terraform Plan'
      inputs:
        provider: 'azurerm'
        command: 'plan'
        environmentServiceNameAzureRM: 'Azure-Connection'
        commandOptions: '-out=tfplan'
    
    - publish: $(System.DefaultWorkingDirectory)/tfplan
      artifact: tfplan

- stage: TerraformApply
  dependsOn: TerraformPlan
  jobs:
  - deployment: Apply
    environment: 'production'
    pool:
      vmImage: 'ubuntu-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: TerraformInstaller@0
            inputs:
              terraformVersion: 'latest'
          
          - download: current
            artifact: tfplan
          
          - task: TerraformTaskV2@2
            displayName: 'Terraform Apply'
            inputs:
              provider: 'azurerm'
              command: 'apply'
              environmentServiceNameAzureRM: 'Azure-Connection'
              commandOptions: '$(Pipeline.Workspace)/tfplan/tfplan'
```

### Bicep Deployment

```yaml
- task: AzureCLI@2
  displayName: 'Deploy Bicep template'
  inputs:
    azureSubscription: 'Azure-Connection'
    scriptType: 'bash'
    scriptLocation: 'inlineScript'
    inlineScript: |
      az deployment group create \
        --resource-group myResourceGroup \
        --template-file $(Pipeline.Workspace)/bicep/main.bicep \
        --parameters environment=production \
        --parameters webAppName=$(webAppName)
```

## Approvals and Gates

### 🗺️ Approval Gates Flow Map

```
┌─────────────────────────────────────────────────────────────┐
│                  APPROVAL GATES WORKFLOW                     │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ DEPLOYMENT    │
                    │   TRIGGERED   │
                    └───────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│    MANUAL     │   │   BUSINESS    │   │    BRANCH     │
│   APPROVAL    │   │     HOURS     │   │   CONTROL     │
└───────────────┘   └───────────────┘   └───────────────┘
│ Wait for      │   │ Check time    │   │ Verify branch │
│ Approver(s)   │   │ M-F 9am-5pm   │   │ is main/prod  │
└───────────────┘   └───────────────┘   └───────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            ▼
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│ AZURE         │   │  REST API     │   │  QUERY WORK   │
│ FUNCTION      │   │  VALIDATION   │   │     ITEMS     │
└───────────────┘   └───────────────┘   └───────────────┘
│ Custom logic  │   │ External      │   │ No active     │
│ Health checks │   │ validation    │   │ bugs          │
└───────────────┘   └───────────────┘   └───────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            ▼
                    ┌───────────────┐
                    │  ALL GATES    │
                    │    PASSED     │
                    └───────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  DEPLOYMENT   │
                    │   PROCEEDS    │
                    └───────────────┘
```

### Manual Approval

```yaml
- stage: DeployProduction
  jobs:
  - deployment: DeployWeb
    environment: 'production'  # Environment has approval configured
    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo Deploying to production
```

**Configure in Environment:**
1. **Environments** → **production** → **Approvals and checks**
2. Add **Approvals**
3. Configure approvers and timeout

### Invoke Azure Function Gate

```yaml
# In Environment → Approvals and checks
# Add "Invoke Azure Function"
# Configure:
# - Function URL
# - Method: POST
# - Headers
# - Body
# - Success criteria
```

**Example Function Response:**
```json
{
  "status": "success",
  "message": "All health checks passed"
}
```

### Query Work Items Gate

Ensure no active bugs before deployment:

```yaml
# In Environment → Approvals and checks
# Add "Query Work Items"
# Configure query to check for active bugs
```

### Business Hours Gate

```yaml
# In Environment → Approvals and checks
# Add "Business hours"
# Configure:
# - Time zone
# - Start time: 09:00
# - End time: 17:00
# - Days: Monday-Friday
```

## Secrets Management

### 🗺️ Secrets Management Flow Map

```
┌─────────────────────────────────────────────────────────────┐
│              SECRETS MANAGEMENT ARCHITECTURE                 │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  AZURE KEY    │
                    │    VAULT      │
                    └───────────────┘
                    │ Secrets       │
                    │ Certificates  │
                    │ Keys          │
                    └───────────────┘
                            │
                            ▼
              ┌─────────────────────────┐
              │   SERVICE CONNECTION    │
              │   (Authenticated)       │
              └─────────────────────────┘
                            │
                            ▼
              ┌─────────────────────────┐
              │    VARIABLE GROUP       │
              │  (Linked to Key Vault)  │
              └─────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  PIPELINE 1   │   │  PIPELINE 2   │   │  PIPELINE 3   │
└───────────────┘   └───────────────┘   └───────────────┘
│ Uses secrets  │   │ Uses secrets  │   │ Uses secrets  │
│ Securely      │   │ Securely      │   │ Securely      │
└───────────────┘   └───────────────┘   └───────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            ▼
                    ┌───────────────┐
                    │  DEPLOYMENT   │
                    │ (Secrets used)│
                    └───────────────┘

SECURITY LAYERS:
1. Azure AD Authentication
2. Key Vault Access Policies
3. Service Principal Permissions
4. Pipeline Variable Masking
5. Audit Logging
```

### Azure Key Vault Integration

**Create Variable Group with Key Vault:**
1. **Pipelines** → **Library** → **+ Variable group**
2. Name: `production-secrets`
3. Enable **Link secrets from an Azure key vault**
4. Select Azure subscription and Key Vault
5. Authorize and add secrets

**Use in Pipeline:**
```yaml
variables:
- group: production-secrets

steps:
- task: AzureWebApp@1
  inputs:
    azureSubscription: 'Azure-Connection'
    appName: $(webAppName)
    package: '$(Pipeline.Workspace)/drop/*.zip'
  env:
    DATABASE_PASSWORD: $(DatabasePassword)  # From Key Vault
    API_KEY: $(ApiKey)  # From Key Vault
```

### Pipeline Secret Variables

```yaml
variables:
- name: secretValue
  value: 'my-secret'
  # Mark as secret in UI or use variable groups
```

**Access in script:**
```yaml
- script: |
    echo "##vso[task.setvariable variable=mySecret;issecret=true]$(secretValue)"
  displayName: 'Set secret variable'
```

### Service Connection Secrets

Service connections automatically handle authentication:
- Azure subscriptions (Service Principal)
- Docker registries
- Kubernetes clusters
- GitHub/Bitbucket

## Complete Deployment Examples

### .NET Web App to Azure App Service

```yaml
trigger:
- main

variables:
  azureSubscription: 'Azure-Production'
  webAppName: 'mywebapp-prod'
  resourceGroup: 'myapp-rg'
  buildConfiguration: 'Release'

stages:
- stage: Build
  displayName: 'Build Application'
  jobs:
  - job: BuildJob
    displayName: 'Build and Test'
    pool:
      vmImage: 'windows-latest'
    steps:
    - task: UseDotNet@2
      displayName: 'Use .NET 8'
      inputs:
        version: '8.x'
    
    - task: DotNetCoreCLI@2
      displayName: 'Restore NuGet packages'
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
      displayName: 'Run unit tests'
      inputs:
        command: 'test'
        projects: '**/*Tests.csproj'
        arguments: '--configuration $(buildConfiguration) --no-build --collect:"XPlat Code Coverage"'
    
    - task: PublishCodeCoverageResults@1
      displayName: 'Publish code coverage'
      inputs:
        codeCoverageTool: 'Cobertura'
        summaryFileLocation: '$(Agent.TempDirectory)/**/coverage.cobertura.xml'
    
    - task: DotNetCoreCLI@2
      displayName: 'Publish application'
      inputs:
        command: 'publish'
        publishWebProjects: true
        arguments: '--configuration $(buildConfiguration) --output $(Build.ArtifactStagingDirectory) --no-build'
        zipAfterPublish: true
    
    - publish: $(Build.ArtifactStagingDirectory)
      artifact: webapp
      displayName: 'Publish artifact'

- stage: DeployDev
  displayName: 'Deploy to Development'
  dependsOn: Build
  condition: succeeded()
  jobs:
  - deployment: DeployDevJob
    displayName: 'Deploy to Dev Environment'
    environment: 'development'
    pool:
      vmImage: 'windows-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebApp@1
            displayName: 'Deploy to Azure Web App'
            inputs:
              azureSubscription: $(azureSubscription)
              appType: 'webApp'
              appName: 'mywebapp-dev'
              package: '$(Pipeline.Workspace)/webapp/*.zip'
              deploymentMethod: 'auto'

- stage: DeployStaging
  displayName: 'Deploy to Staging'
  dependsOn: DeployDev
  condition: succeeded()
  jobs:
  - deployment: DeployStagingJob
    displayName: 'Deploy to Staging Environment'
    environment: 'staging'
    pool:
      vmImage: 'windows-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebApp@1
            displayName: 'Deploy to staging slot'
            inputs:
              azureSubscription: $(azureSubscription)
              appType: 'webApp'
              appName: $(webAppName)
              slotName: 'staging'
              package: '$(Pipeline.Workspace)/webapp/*.zip'
          
          - task: AzureAppServiceManage@0
            displayName: 'Start staging slot'
            inputs:
              azureSubscription: $(azureSubscription)
              action: 'Start Azure App Service'
              webAppName: $(webAppName)
              specifySlotOrASE: true
              resourceGroupName: $(resourceGroup)
              slot: 'staging'

- stage: DeployProduction
  displayName: 'Deploy to Production'
  dependsOn: DeployStaging
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - deployment: DeployProdJob
    displayName: 'Deploy to Production Environment'
    environment: 'production'
    pool:
      vmImage: 'windows-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureAppServiceManage@0
            displayName: 'Swap staging to production'
            inputs:
              azureSubscription: $(azureSubscription)
              action: 'Swap Slots'
              webAppName: $(webAppName)
              resourceGroupName: $(resourceGroup)
              sourceSlot: 'staging'
              targetSlot: 'production'
          
          - task: AzureAppServiceManage@0
            displayName: 'Stop staging slot'
            inputs:
              azureSubscription: $(azureSubscription)
              action: 'Stop Azure App Service'
              webAppName: $(webAppName)
              specifySlotOrASE: true
              resourceGroupName: $(resourceGroup)
              slot: 'staging'
```

### Node.js App to AKS

```yaml
trigger:
- main

variables:
  dockerRegistryServiceConnection: 'myACR'
  imageRepository: 'nodeapp'
  containerRegistry: 'myregistry.azurecr.io'
  dockerfilePath: '$(Build.SourcesDirectory)/Dockerfile'
  tag: '$(Build.BuildId)'
  kubernetesServiceConnection: 'aks-prod'

stages:
- stage: Build
  displayName: 'Build and Push Docker Image'
  jobs:
  - job: BuildJob
    displayName: 'Build'
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: NodeTool@0
      displayName: 'Install Node.js'
      inputs:
        versionSpec: '18.x'
    
    - script: |
        npm ci
        npm run test
        npm run build
      displayName: 'Install, test, and build'
    
    - task: Docker@2
      displayName: 'Build and push Docker image'
      inputs:
        command: 'buildAndPush'
        repository: $(imageRepository)
        dockerfile: $(dockerfilePath)
        containerRegistry: $(dockerRegistryServiceConnection)
        tags: |
          $(tag)
          latest
    
    - task: PublishPipelineArtifact@1
      displayName: 'Publish Kubernetes manifests'
      inputs:
        targetPath: '$(Build.SourcesDirectory)/k8s'
        artifact: 'manifests'

- stage: DeployDev
  displayName: 'Deploy to Dev AKS'
  dependsOn: Build
  jobs:
  - deployment: DeployDevJob
    displayName: 'Deploy to Dev'
    environment: 'aks-dev.default'
    pool:
      vmImage: 'ubuntu-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: KubernetesManifest@0
            displayName: 'Create imagePullSecret'
            inputs:
              action: 'createSecret'
              kubernetesServiceConnection: 'aks-dev'
              namespace: 'default'
              secretType: 'dockerRegistry'
              secretName: 'acr-secret'
              dockerRegistryEndpoint: $(dockerRegistryServiceConnection)
          
          - task: KubernetesManifest@0
            displayName: 'Deploy to Kubernetes'
            inputs:
              action: 'deploy'
              kubernetesServiceConnection: 'aks-dev'
              namespace: 'default'
              manifests: |
                $(Pipeline.Workspace)/manifests/deployment.yml
                $(Pipeline.Workspace)/manifests/service.yml
              containers: '$(containerRegistry)/$(imageRepository):$(tag)'

- stage: DeployProd
  displayName: 'Deploy to Production AKS'
  dependsOn: DeployDev
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - deployment: DeployProdJob
    displayName: 'Deploy to Production'
    environment: 'aks-prod.production'
    pool:
      vmImage: 'ubuntu-latest'
    strategy:
      canary:
        increments: [25, 50, 100]
        preDeploy:
          steps:
          - script: echo Pre-deployment validation
        deploy:
          steps:
          - task: KubernetesManifest@0
            displayName: 'Create imagePullSecret'
            inputs:
              action: 'createSecret'
              kubernetesServiceConnection: $(kubernetesServiceConnection)
              namespace: 'production'
              secretType: 'dockerRegistry'
              secretName: 'acr-secret'
              dockerRegistryEndpoint: $(dockerRegistryServiceConnection)
          
          - task: KubernetesManifest@0
            displayName: 'Deploy canary'
            inputs:
              action: 'deploy'
              kubernetesServiceConnection: $(kubernetesServiceConnection)
              namespace: 'production'
              strategy: 'canary'
              percentage: $(strategy.increment)
              manifests: |
                $(Pipeline.Workspace)/manifests/deployment.yml
                $(Pipeline.Workspace)/manifests/service.yml
              containers: '$(containerRegistry)/$(imageRepository):$(tag)'
        postRouteTraffic:
          steps:
          - script: |
              echo "Monitoring canary deployment at $(strategy.increment)%"
              sleep 60
            displayName: 'Monitor deployment'
```

---

## Best Practices

### 1. Environment Strategy
- Use separate environments for Dev, Staging, Production
- Configure approvals for production deployments
- Use deployment slots for zero-downtime deployments

### 2. Security
- Store secrets in Azure Key Vault
- Use service connections for authentication
- Never commit secrets to source control
- Use managed identities when possible

### 3. Deployment Validation
- Run smoke tests after deployment
- Implement health checks
- Monitor application metrics
- Have rollback procedures ready

### 4. Pipeline Organization
- Use multi-stage pipelines for CI/CD
- Separate build and deployment stages
- Use templates for reusability
- Keep pipelines in source control (YAML)

### 5. Artifact Management
- Version your artifacts
- Use semantic versioning
- Keep artifacts for rollback capability
- Clean up old artifacts regularly

### 6. Monitoring
- Enable Application Insights
- Set up alerts for failures
- Track deployment frequency
- Monitor deployment duration

---

## Troubleshooting

### Common Issues

**Deployment fails with 403 Forbidden:**
- Check service connection permissions
- Verify Azure subscription access
- Ensure service principal has contributor role

**Artifact not found:**
- Verify artifact name matches
- Check if build stage succeeded
- Ensure artifact was published

**Timeout during deployment:**
- Increase timeout in deployment job
- Check network connectivity
- Verify target service is responsive

**Slot swap fails:**
- Ensure both slots are running
- Check slot configuration compatibility
- Verify no active deployments

---

## Next Steps

- [Advanced Pipeline Techniques](./advanced-pipeline-techniques.md)
- [Pipeline Security Best Practices](./pipeline-security.md)
- [Monitoring and Observability](./monitoring-pipelines.md)
