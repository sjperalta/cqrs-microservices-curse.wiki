
```yaml
trigger:
  branches:
    include:
      - main

pr: none

pool:
  vmImage: 'ubuntu-latest'

variables:
  - group: my-azure-credentials  # Azure Service Connection credentials

stages:
  - stage: Build
    displayName: 'Build microservice'
    jobs:
      - job: Build
        displayName: 'Build and push Docker image'
        steps:
          - task: Docker@2
            displayName: 'Build and push image'
            inputs:
              command: buildAndPush
              containerRegistry: 'my-container-registry'  # Replace with your Azure Container Registry
              repository: 'my-image-repository'  # Replace with your Docker image repository
              dockerfile: '**/Dockerfile'
              tags: '$(Build.BuildId)'

  - stage: Deploy
    displayName: 'Deploy microservice'
    jobs:
      - deployment: Deploy
        displayName: 'Deploy to Kubernetes'
        environment: 'my-environment'  # Define your deployment environment
        strategy:
          runOnce:
            deploy:
              steps:
                - task: KubernetesManifest@0
                  displayName: 'Deploy to Kubernetes cluster'
                  inputs:
                    connectionType: 'Azure Resource Manager'
                    azureSubscriptionEndpoint: 'my-azure-subscription'  # Replace with your Azure subscription endpoint
                    azureResourceGroup: 'my-resource-group'  # Replace with your Azure resource group
                    kubernetesCluster: 'my-kubernetes-cluster'  # Replace with your Kubernetes cluster name
                    command: 'apply'
                    arguments: '-f kubernetes-manifests/'
```

In this example:

- The pipeline is triggered whenever changes are pushed to the `main` branch.
- The pipeline uses an Azure Service Connection defined in an Azure DevOps project.
- The pipeline has two stages: `Build` and `Deploy`.
- In the `Build` stage, the microservice Docker image is built and pushed to an Azure Container Registry.
- In the `Deploy` stage, the microservice is deployed to a Kubernetes cluster using Kubernetes manifests.
- Make sure to replace the placeholders (`my-azure-credentials`, `my-container-registry`, `my-image-repository`, `my-environment`, `my-azure-subscription`, `my-resource-group`, `my-kubernetes-cluster`) with your actual values.

Note: This example assumes you have a Dockerfile for building your microservice image and Kubernetes manifests (`*.yaml` files) for deploying to your cluster. You may need to adjust the paths and file names according to your project structure.

Remember to configure your Azure DevOps project, Azure Service Connection, Azure Container Registry, and Kubernetes cluster before using this pipeline YAML file.