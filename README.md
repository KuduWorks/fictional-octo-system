# 🐙 Fictional Octo System

![Terraform](https://img.shields.io/badge/-Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square)
![AWS](https://img.shields.io/badge/AWS-E47911?style=flat-square)
![GCP](https://img.shields.io/badge/-GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-2EA44F?style=flat-square)

Multi-cloud Terraform infrastructure for **Azure**, **AWS**, and **GCP** — focused on preventive security guardrails, secretless OIDC CI/CD, and FinOps cost controls.

> *"Because manually clicking through three different cloud portals is a form of self-inflicted DevOps torture."*

---

## 🚀 Cloud Modules

| Cloud / Area | Path | What's inside |
| :--- | :--- | :--- |
| 🔵 **Azure** | [`deployments/azure/`](deployments/azure/) | Agent identity & blueprints, app registration, Key Vault, Azure Policies, communication services, reporting |
| 🟠 **AWS** | [`deployments/aws/`](deployments/aws/) | State bootstrap, budgets, SCPs, FinOps Lambda, org-level CloudTrail, GitHub OIDC |
| 🔴 **GCP** | [`deployments/gcp/`](deployments/gcp/) | State bootstrap, Workload Identity, security baselines, cost management |
| 🏗️ **Terraform Root** | [`terraform/`](terraform/) | Shared state backend and VNet examples |

---

## ✨ What It Covers

### 🔐 Security & Compliance
> *"Because math > sticky notes with passwords."*

- **Preventive guardrails:** AWS Service Control Policies (SCPs) and Azure Policies with `Deny` effects.
- **Secretless CI/CD:** GitHub Actions OIDC authentication without long-lived static credentials.
- **Encryption & key management:** S3, EBS, RDS, and DynamoDB encryption baselines plus Azure Key Vault and AWS KMS/Secrets Manager patterns.
- **Region & audit controls:** Geographic restrictions (Stockholm for AWS, configurable for Azure) and organization-level AWS CloudTrail.

### 💰 Cost Management (FinOps)
> *"Keeping your cloud bill from becoming a mortgage payment."*

- **Budget alerting:** Multi-tier AWS and GCP budgets with email and real-time SNS alerts *(before the CFO finds 47 NAT Gateways)*.
- **FinOps automation:** Lambda functions for cost optimization/reporting plus tagging strategies for cost allocation.

### ✅ CI & PowerShell Security Checks
- The **PSScriptAnalyzer** workflow runs on pushes/PRs to `main`, weekly, and manually via **Actions → PSScriptAnalyzer → Run workflow**.
- Uses inline checkout and GitHub API upload steps to comply with organization policies restricting external actions (`contents: read` + `security-events: write`; no deployment credentials needed).
- Enforces `PSAvoidGlobalAliases` and `PSAvoidUsingConvertToSecureStringWithPlainText`, fails on findings, and uploads SARIF reports for code scanning *(fork PRs run analysis but skip SARIF upload)*.

---

## 🎯 Getting Started

### Prerequisites
- **Terraform** `>= 1.3.0`
- **Cloud CLI** for your target platform: Azure CLI, AWS CLI, or `gcloud` CLI
- Appropriate cloud permissions *(and coffee)*

### Quick Start

**Azure**
```bash
az login
cd deployments/azure/key-vault  # or app-registration
terraform init && terraform apply
```

**AWS**
```bash
aws configure  # or aws sso login
cd deployments/aws/terraform-state-bootstrap
terraform init && terraform apply
```

**GCP**
```bash
gcloud auth application-default login
cd deployments/gcp/bootstrap/state-storage
terraform init && terraform apply
```

---

## 🤝 Contributing

1. Read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
2. Create a descriptive feature branch *(not `fix-stuff`)*.
3. Run `terraform fmt` before committing.
4. Open a PR explaining *why*, not just *what*.

---

**License:** MIT · **Security:** [SECURITY.md](SECURITY.md) · **Status:** Work in progress *(works on my machine)*  
*Built with ☕, Terraform, and way too much chatting with MCP servers.*
