# Azure DevOps Learning Guide

Complete documentation for learning Azure DevOps from scratch, with focus on building and deploying pipelines.

## 📚 Documentation Structure

### 1. [Azure DevOps Fundamentals](./azure-devops-fundamentals.md)
**Start here if you're new to Azure DevOps**

Topics covered:
- What is Azure DevOps and its core services
- Getting started from scratch (creating organizations and projects)
- Repositories and version control
- Work items and Agile boards
- Artifacts and package management
- Test plans
- Key concepts: service connections, agents, variables, environments

### 2. [Building Azure Pipelines](./azure-pipelines-guide.md)
**Learn to create CI/CD pipelines**

Topics covered:
- Pipeline basics and structure
- YAML vs Classic pipelines
- Creating your first pipeline
- Triggers (CI, PR, scheduled)
- Jobs, stages, and dependencies
- Common tasks for .NET, Node.js, Python, Docker
- Variables and variable groups
- Templates for reusability
- Publishing and consuming artifacts
- Complete pipeline examples

### 3. [Deploying with Azure Pipelines](./azure-pipeline-deployment.md)
**Master deployment strategies and practices**

Topics covered:
- Deployment fundamentals
- Deployment jobs and strategies (runOnce, rolling, canary, blue-green)
- Environments and approvals
- Azure App Service deployment
- Azure Kubernetes Service (AKS) deployment
- Virtual machine deployment
- Container registry deployment
- Infrastructure as Code (ARM, Terraform, Bicep)
- Secrets management with Azure Key Vault
- Complete end-to-end deployment examples

## 🚀 Quick Start Path

### For Complete Beginners
1. Read **Azure DevOps Fundamentals** sections:
   - What is Azure DevOps?
   - Getting Started from Scratch
   - Organizations and Projects
   - Repositories

2. Set up your first project:
   - Create an Azure DevOps organization
   - Create a project
   - Initialize a Git repository

3. Move to **Building Azure Pipelines**:
   - Creating Your First Pipeline
   - Pipeline Structure
   - Choose a language-specific example

### For Developers with Git Experience
1. Skim **Azure DevOps Fundamentals** for:
   - Key Concepts
   - Service Connections
   - Agents and Agent Pools

2. Focus on **Building Azure Pipelines**:
   - YAML Pipeline structure
   - Triggers
   - Jobs and Stages
   - Your technology stack examples

3. Practice with **Deploying with Azure Pipelines**:
   - Choose your deployment target
   - Follow complete examples

### For DevOps Engineers
1. Review **Azure DevOps Fundamentals**:
   - Organizations and Projects best practices
   - Environments

2. Deep dive into **Building Azure Pipelines**:
   - Templates
   - Multi-stage pipelines
   - Variables and Variable Groups

3. Master **Deploying with Azure Pipelines**:
   - Deployment strategies
   - Approvals and gates
   - Infrastructure as Code
   - Complete deployment examples

## 🎯 Learning by Technology Stack

### .NET Developers
- **Fundamentals**: Service Connections, Agents
- **Building**: .NET Core Web App example
- **Deployment**: .NET Web App to Azure App Service example

### Node.js/React Developers
- **Fundamentals**: Artifacts (npm packages)
- **Building**: Node.js React App example
- **Deployment**: Node.js App to AKS example

### Python Developers
- **Fundamentals**: Artifacts (Python packages)
- **Building**: Python Application example
- **Deployment**: Azure App Service (Linux) deployment

### DevOps/Infrastructure
- **Fundamentals**: All sections
- **Building**: Docker Build and Push, Multi-Stage CI/CD
- **Deployment**: All deployment strategies, IaC sections

## 📖 Key Concepts Reference

### Pipeline Components
```
Pipeline
├── Trigger (when to run)
├── Variables (configuration)
├── Stages (major phases)
│   └── Jobs (units of work)
│       └── Steps (individual tasks)
└── Artifacts (outputs)
```

### Deployment Flow
```
Code → Build → Test → Package → Deploy Dev → Deploy Staging → Deploy Prod
                                      ↓            ↓              ↓
                                 Auto Deploy  Approval Gate  Approval Gate
```

### Common YAML Structure
```yaml
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

variables:
  buildConfiguration: 'Release'

stages:
- stage: Build
  jobs:
  - job: BuildJob
    steps:
    - task: TaskName@Version
      inputs:
        parameter: value

- stage: Deploy
  jobs:
  - deployment: DeployJob
    environment: 'production'
    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo Deploying
```

## 🔧 Common Tasks Quick Reference

### .NET
```yaml
- task: DotNetCoreCLI@2
  inputs:
    command: 'build|test|publish'
```

### Node.js
```yaml
- task: Npm@1
  inputs:
    command: 'install|custom'
```

### Docker
```yaml
- task: Docker@2
  inputs:
    command: 'build|push|buildAndPush'
```

### Azure Web App
```yaml
- task: AzureWebApp@1
  inputs:
    azureSubscription: 'connection'
    appName: 'webapp-name'
```

### Kubernetes
```yaml
- task: KubernetesManifest@0
  inputs:
    action: 'deploy'
    manifests: 'path/to/manifests'
```

## 💡 Best Practices

### Pipeline Design
- ✅ Use YAML pipelines (version controlled)
- ✅ Implement multi-stage pipelines for CI/CD
- ✅ Use templates for reusability
- ✅ Keep pipelines simple and maintainable
- ✅ Use meaningful names for jobs and stages

### Security
- ✅ Store secrets in Azure Key Vault
- ✅ Use service connections for authentication
- ✅ Never commit secrets to source control
- ✅ Use managed identities when possible
- ✅ Implement approval gates for production

### Deployment
- ✅ Use separate environments (Dev, Staging, Prod)
- ✅ Implement deployment strategies (blue-green, canary)
- ✅ Run automated tests before deployment
- ✅ Monitor deployments and set up alerts
- ✅ Have rollback procedures ready

### Code Quality
- ✅ Run linters and code analysis
- ✅ Enforce code coverage thresholds
- ✅ Use branch policies for main branches
- ✅ Require pull request reviews
- ✅ Link work items to commits

## 🔗 Useful Links

- [Azure DevOps Documentation](https://docs.microsoft.com/azure/devops/)
- [YAML Schema Reference](https://docs.microsoft.com/azure/devops/pipelines/yaml-schema)
- [Pipeline Tasks Reference](https://docs.microsoft.com/azure/devops/pipelines/tasks/)
- [Azure DevOps Services](https://dev.azure.com)

## 📝 Practice Exercises

### Beginner
1. Create an organization and project
2. Initialize a Git repository
3. Create a simple pipeline that echoes "Hello World"
4. Add a build task for your language
5. Publish a build artifact

### Intermediate
1. Create a multi-stage pipeline (Build → Test → Deploy)
2. Implement branch triggers and PR validation
3. Use variable groups
4. Deploy to Azure App Service
5. Set up environment approvals

### Advanced
1. Implement blue-green deployment strategy
2. Create reusable pipeline templates
3. Deploy to Kubernetes with canary strategy
4. Integrate with Azure Key Vault
5. Implement Infrastructure as Code with Terraform

## 🎓 Learning Path Summary

**Week 1: Fundamentals**
- Set up organization and project
- Learn Git basics in Azure Repos
- Understand work items and boards

**Week 2: Basic Pipelines**
- Create first YAML pipeline
- Implement CI for your application
- Publish artifacts

**Week 3: Advanced Pipelines**
- Multi-stage pipelines
- Templates and reusability
- Variables and secrets

**Week 4: Deployment**
- Deploy to cloud services
- Implement approval gates
- Practice deployment strategies

---

**Happy Learning! 🚀**

Start with the fundamentals document and work your way through. Each document builds on the previous one, providing a comprehensive learning path from beginner to advanced Azure DevOps usage.
