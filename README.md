<div align="center">

# 🚀 Feature VM — Azure Terraform Foundation with CI/CD

**Modular Terraform infrastructure (`Resource Group`, `VNet`, `Subnets`, and `Storage Account` with private `tfstate` container) automated via GitHub Actions OIDC CI/CD pipelines.**

<br/>

[![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Azure Provider](https://img.shields.io/badge/azurerm-5.0.0-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://registry.terraform.io/providers/hashicorp/azurerm/latest)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD%20OIDC-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](.github/workflows/)
[![Gitleaks](https://img.shields.io/badge/Gitleaks-v3-A78BFA?style=for-the-badge&logo=githubactions&logoColor=white)](.github/workflows/terraform-ci.yml)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge)](LICENSE)

</div>

---

## 📌 Overview

This repository manages an Azure **`Prod`** foundation stack using modular Terraform (`for_each` map-driven) and automated **GitHub Actions CI/CD** pipelines authenticated to Azure via **OIDC Federated Credentials** (`azure/login@v2`):

- **Continuous Integration (`terraform-ci.yml`)**: Runs on pushes to `feature-vm`, pull requests to `main`, and manual dispatch — executes **Gitleaks**, `terraform fmt`, `init`, `validate`, **TFLint**, `terraform plan`, uploads the plan artifact, and posts/updates the formatted plan as a PR comment.
- **Continuous Delivery (`terraform-cd.yml`)**: Runs on pushes to `main` and manual dispatch — targets the protected `production` GitHub environment with concurrency locking (`terraform-production`), runs `init`, `plan`, displays the plan, executes `apply`, and uploads the applied plan artifact.
- **Code Ownership (`.github/CODEOWNERS`)**: Assigns review ownership (`* @awanishdevops202612`).

---

## 🏗️ Infrastructure & CI/CD Flow

```mermaid
flowchart LR
    RG["module.rgss (rg-test1 / westus)"] --> VN["module.vn (vnet-1 / 10.0.0.0/16)"]
    RG --> STG["module.storage_account (stgawa12345 + tfstate)"]
    VN --> SUB1["frontend-subnet (10.0.0.0/24)"]
    VN --> SUB2["backend-subnet (10.0.1.0/24)"]
```

```mermaid
flowchart LR
    FEAT["Push feature-vm / PR to main"] --> GL["Gitleaks Secret Scan"]
    GL --> VAL["Terraform fmt / init / validate"]
    VAL --> LINT["TFLint Scan"]
    LINT --> PLAN["Terraform Plan + PR Comment"]
    PLAN --> MERGE["Merge to main"]
    MERGE --> CD["CD Apply (production env, OIDC)"]
```

---

## 📁 Folder Structure

```text
feature-vm/
├── .github/
│   ├── CODEOWNERS                       # Default reviewer ownership
│   └── workflows/
│       ├── terraform-ci.yml             # CI: Gitleaks, fmt, validate, TFLint, plan, PR comment
│       └── terraform-cd.yml             # CD: OIDC login, plan, apply (production env)
├── Prod/
│   ├── Child_module/
│   │   ├── resource_group/              # azurerm_resource_group (for_each)
│   │   ├── virtual_network/             # azurerm_virtual_network (for_each)
│   │   ├── subnet/                      # azurerm_subnet (for_each)
│   │   └── Storage_account/             # azurerm_storage_account + azurerm_storage_container
│   └── parent module/
│       ├── main.tf                      # Orchestrates all 4 child modules
│       ├── provider.tf                  # hashicorp/azurerm 5.0.0
│       ├── variable.tf                  # Input variables (rgs, stgacc, vnet, subid)
│       ├── terraform.tfvars             # Current Prod configuration
│       └── .terraform.lock.hcl          # Provider dependency lock file
├── .gitignore
├── LICENSE                              # GNU General Public License v3.0
└── README.md
```

---

## 🧩 Provisioned Resources (`Prod/parent module/terraform.tfvars`)

| Module | Resource | Key Configuration |
| :--- | :--- | :--- |
| `module.rgss` | `rg-test1` | Region: `westus` |
| `module.storage_account` | `stgawa12345` + container `tfstate` | Tier: `Standard`, Replication: `LRS`, Access: `private` |
| `module.vn` | `vnet-1` | Address space: `10.0.0.0/16`, Region: `westus` |
| `module.subnid` | `frontend-subnet` / `backend-subnet` | Prefixes: `10.0.0.0/24`, `10.0.1.0/24` |

---

## 🔐 Required GitHub Secrets (OIDC)

Configure these secrets (and the `production` GitHub Environment) before running CI/CD:

- `AZURE_CLIENT_ID`
- `AZURE_TENANT_ID`
- `AZURE_SUBSCRIPTION_ID`

---

## 🚀 Local Quick Start

```bash
# 1. Authenticate to Azure
az login

# 2. Navigate to the parent module (note the space in folder name)
cd "Prod/parent module"

# 3. Initialize, check formatting, validate, and plan
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -out=tfplan
```

---

## 📝 Important Notes

- **Case sensitivity on Linux CI runners:** `Prod/parent module/main.tf` references `../child_module/...` (lowercase `c`), whereas the directory in Git is `Prod/Child_module/` (uppercase `C`). Align the folder casing or module source paths so `terraform init` succeeds on `ubuntu-latest`.
- **Storage account naming:** Azure Storage Account names must be globally unique across Azure; update `stgawa12345` in `terraform.tfvars` if already taken.
- **Directory name spacing:** Keep `"Prod/parent module"` quoted in shell commands.

---

<div align="center">
  Maintained by <a href="https://github.com/awanishsingh2991"><b>Awanish Kumar Singh</b></a> &nbsp;&bull;&nbsp; DevSecOps Engineer
</div>
