# Azure Portfolio

**Reference implementations of Azure platform patterns: landing zone, AKS, CI/CD pipelines, serverless, observability, cost governance, Zero Trust and Bicep modules.**

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Bicep](https://img.shields.io/badge/Bicep-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Kubernetes](https://img.shields.io/badge/AKS-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

## What it is

A monorepo with eight self-contained reference projects, one folder per topic. Each one has its own README with an architecture diagram, the code and its environments. They show patterns and code structure and are **not deployed environments**: values such as subscription IDs and address ranges are examples.

## Projects

| Folder | Description |
|---|---|
| [`azure-landing-zone-terraform`](azure-landing-zone-terraform/) | Enterprise-scale landing zone: management groups, policy assignments and connectivity |
| [`aks-production-cluster`](aks-production-cluster/) | Production AKS with private API server, Workload Identity and Azure CNI Overlay |
| [`azure-devops-cicd-pipelines`](azure-devops-cicd-pipelines/) | Multi-stage YAML pipelines for GitHub Actions and Azure DevOps with environment approvals and template libraries |
| [`azure-serverless-event-pipeline`](azure-serverless-event-pipeline/) | Event-driven architecture: Event Grid, Functions, Service Bus, Cosmos DB |
| [`azure-observability-stack`](azure-observability-stack/) | Centralised monitoring with Azure Monitor, Log Analytics, Grafana and alert routing |
| [`azure-cost-governance`](azure-cost-governance/) | FinOps tooling: budgets, idle-resource detection and cost reports |
| [`azure-zero-trust-architecture`](azure-zero-trust-architecture/) | Zero Trust reference: Conditional Access, Private Link, NSG flow logs and Defender for Cloud |
| [`azure-bicep-module-library`](azure-bicep-module-library/) | Reusable Bicep modules with versioned registry publishing and validation tests |

## Architecture: hub and spoke topology

```mermaid
graph TD
    MG[Management Groups] --> SUB_HUB[Hub Subscription]
    MG --> SUB_SPOKE1[Spoke Subscription — Production]
    MG --> SUB_SPOKE2[Spoke Subscription — Development]

    SUB_HUB --> HUB_VNET[Hub VNet — 10.0.0.0/16]
    SUB_SPOKE1 --> SPOKE1_VNET[Spoke VNet — 10.1.0.0/16]
    SUB_SPOKE2 --> SPOKE2_VNET[Spoke VNet — 10.2.0.0/16]

    HUB_VNET --> FW[Azure Firewall]
    HUB_VNET --> VPN[VPN Gateway]
    HUB_VNET --> BASTION[Azure Bastion]

    SPOKE1_VNET -- peering --> HUB_VNET
    SPOKE2_VNET -- peering --> HUB_VNET

    FW --> ROUTE[UDR — Default Route]
    ROUTE --> SPOKE1_VNET
    ROUTE --> SPOKE2_VNET

    SPOKE1_VNET --> AKS[AKS Cluster]
    SPOKE1_VNET --> APP[App Services]
    SPOKE2_VNET --> DEV[Dev/Test Workloads]

    style MG fill:#1a1a2e,stroke:#0078D4,color:#ffffff
    style HUB_VNET fill:#16213e,stroke:#0078D4,color:#ffffff
    style SPOKE1_VNET fill:#16213e,stroke:#00bcf2,color:#ffffff
    style SPOKE2_VNET fill:#16213e,stroke:#00bcf2,color:#ffffff
    style FW fill:#4a1942,stroke:#ff4081,color:#ffffff
```

## Tech stack

| Area | Technologies |
|---|---|
| Azure services | AKS, Azure DevOps, Functions, Azure Monitor, Key Vault, Container Registry, Virtual Network, Azure Policy |
| Infrastructure as code | Terraform, Bicep, ARM templates |
| Delivery | GitHub Actions, Azure DevOps Pipelines, Helm |
| Languages and tools | Python, PowerShell, Docker, Git, Linux |

## Current focus

- **Azure landing zones and enterprise-scale architecture**: multi-subscription topologies with policy-driven governance
- **AKS and cloud-native workloads**: hardened clusters with Terraform and Helm, private endpoints and Key Vault integration
- **DevSecOps and Zero Trust on Azure**: identity-centric security, private endpoints, shift-left scanning in CI/CD

## Getting started

```bash
git clone https://github.com/marlonburri03/azure-portfolio.git
cd azure-portfolio/<project>   # pick a folder from the table above
```

Every project documents its own prerequisites, variables and deploy steps in its README.

## Repository structure

```text
azure-landing-zone-terraform/     management groups, policy, hub-spoke connectivity
aks-production-cluster/           terraform, helm and manifests for AKS
azure-devops-cicd-pipelines/      github-actions, azure-devops, examples, scripts
azure-serverless-event-pipeline/  infra and function source
azure-observability-stack/        infra, grafana, kql, workbooks
azure-cost-governance/            infra, policies, scripts
azure-zero-trust-architecture/    infra and docs
azure-bicep-module-library/       modules, tests, environments
```

## License

[MIT](LICENSE)

## Author

Marlon Burri, [github.com/marlonburri03](https://github.com/marlonburri03)
