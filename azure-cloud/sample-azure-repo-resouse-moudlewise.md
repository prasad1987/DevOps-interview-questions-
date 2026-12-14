## Two-Repo Terraform Architecture

---

## Repo 1: Central Modules Repo (`org/terraform-az-modules`)

**Purpose:** Single source of truth for all reusable Terraform modules. No state, no deployment.

```
terraform-az-modules/
│
├── .github/
│   └── workflows/
│       ├── lint.yml                 # fmt + tflint on every PR
│       ├── validate.yml             # terraform validate on every PR
│       ├── test.yml                 # terratest (creates real resources in throwaway RG)
│       └── release.yml              # on tag → publish to registry
│
├── .gitignore
├── .tflint.hcl
├── CHANGELOG.md
├── LICENSE
├── Makefile
├── README.md
│
├── modules/                         # ── Atomic, single-purpose modules ──
│   │
│   ├── vm/
│   │   ├── versions.tf
│   │   ├── variables.tf
│   │   ├── main.tf
│   │   └── outputs.tf
│   │
│   ├── storage/
│   │   ├── versions.tf
│   │   ├── variables.tf
│   │   ├── main.tf
│   │   ├── containers.tf
│   │   ├── network.tf
│   │   └── outputs.tf
│   │
│   ├── networking/
│   │   ├── versions.tf
│   │   ├── variables.tf
│   │   ├── main.tf
│   │   ├── subnets.tf
│   │   ├── nsgs.tf
│   │   ├── route-tables.tf
│   │   └── outputs.tf
│   │
│   ├── hub-spoke/
│   │   ├── versions.tf
│   │   ├── variables.tf
│   │   ├── main.tf
│   │   ├── peerings.tf
│   │   ├── firewall.tf
│   │   └── outputs.tf
│   │
│   ├── aks/
│   │   ├── versions.tf
│   │   ├── variables.tf
│   │   ├── main.tf
│   │   ├── nodepools.tf
│   │   └── outputs.tf
│   │
│   ├── key-vault/
│   │   ├── versions.tf
│   │   ├── variables.tf
│   │   ├── main.tf
│   │   └── outputs.tf
│   │
│   ├── log-analytics/
│   │   ├── versions.tf
│   │   ├── variables.tf
│   │   ├── main.tf
│   │   └── outputs.tf
│   │
│   └── private-endpoint/
│       ├── versions.tf
│       ├── variables.tf
│       ├── main.tf
│       └── outputs.tf
│
├── patterns/                        # ── Composite modules (call multiple modules/) ──
│   │
│   ├── three-tier/
│   │   ├── versions.tf
│   │   ├── variables.tf
│   │   ├── main.tf                  # calls ../modules/networking + ../modules/vm + ../modules/storage
│   │   └── outputs.tf
│   │
│   ├── hub-spoke-network/
│   │   ├── versions.tf
│   │   ├── variables.tf
│   │   ├── main.tf                  # calls ../modules/hub-spoke + ../modules/networking
│   │   └── outputs.tf
│   │
│   └── aks-production/
│       ├── versions.tf
│       ├── variables.tf
│       ├── main.tf                  # calls ../modules/aks + ../modules/networking + ../modules/key-vault
│       └── outputs.tf
│
├── examples/                        # ── One per module (for docs + CI testing) ──
│   ├── vm/
│   │   ├── main.tf
│   │   └── variables.tf
│   ├── storage/
│   │   ├── main.tf
│   │   └── variables.tf
│   ├── hub-spoke/
│   │   ├── main.tf
│   │   └── variables.tf
│   └── three-tier/
│       ├── main.tf
│       └── variables.tf
│
├── tests/                           # ── Terratest (Go) ──
│   ├── vm_test.go
│   ├── storage_test.go
│   ├── hub_spoke_test.go
│   └── helpers.go
│
└── Makefile
```

### Key Files

**`Makefile`**
```makefile
MODULES := $(wildcard modules/*/ examples/*/)

.PHONY: fmt lint validate test

fmt:
	terraform fmt -recursive -diff

lint:
	tflint --recursive --config .tflint.hcl

validate:
	@for dir in $(MODULES); do \
		echo "Validating $$dir"; \
		cd $$dir && terraform init -backend=false -input=false && terraform validate && cd ../..; \
	done

test:
	go test -v ./tests/ -timeout 30m -parallel=2
```

**`modules/vm/versions.tf`** (template for every module)
```hcl
terraform {
  required_version = ">= 1.7.0, < 2.0.0"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}
```

**`.github/workflows/release.yml`**
```yaml
name: Release
on:
  push:
    tags: ["v*"]

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.15.0"
      - name: Publish to HCP Registry
        env:
          HCP_TOKEN: ${{ secrets.HCP_TOKEN }}
        run: |
          for dir in modules/*/; do
            name=$(basename $dir)
            terraform module push "org/az-modules/${name}/azurerm" "$dir"
          done
```

### Versioning (Git Tags)

| Tag | When |
|-----|------|
| `v1.0.0` | Initial release |
| `v1.1.0` | New optional variable added |
| `v1.1.1` | Bug fix |
| `v2.0.0` | Breaking change (removed/renamed variable or output) |

---

## Repo 2: Project-Specific Deployment Repo (`org/infra-prod`)

**Purpose:** Owns state, defines environments, calls modules from Repo 1, deploys resources.

```
infra-prod/
│
├── .github/
│   └── workflows/
│       ├── plan-dev.yml             # PR on dev/ → terraform plan
│       ├── plan-prod.yml            # PR on prod/ → terraform plan
│       ├── apply-dev.yml            # merge to main → auto-apply dev
│       └── apply-prod.yml           # manual approval → apply prod
│
├── .gitignore
├── README.md
│
├── versions.tf                      # Terraform + provider constraints
├── providers.tf                     # Provider config (features block)
│
├── environments/
│   │
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   │
│   ├── staging/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   │
│   └── production/
│       ├── main.tf
│       ├── variables.tf
│       ├── terraform.tfvars
│       └── backend.tf
│
└── (NO modules/ directory)
```

### Key Files

**`versions.tf`**
```hcl
terraform {
  required_version = ">= 1.7.0, < 2.0.0"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}
```

**`providers.tf`**
```hcl
provider "azurerm" {
  features {
    resource_group {
      prevent_deletion_if_contains_resources = false
    }
  }
}
```

**`environments/production/main.tf`**
```hcl
# ─── Resource Group ─────────────────────────────────────────────────
resource "azurerm_resource_group" "prod" {
  name     = "rg-${var.project}-prod"
  location = var.location
  tags     = var.common_tags
}

# ─── Networking (from central repo) ────────────────────────────────
module "networking" {
  source = "git@github.com:org/terraform-az-modules//modules/networking?ref=v1.4.0"

  resource_group_name = azurerm_resource_group.prod.name
  location            = var.location
  vnet_name           = "vnet-${var.project}-prod"
  address_space       = ["10.0.0.0/16"]
  subnets = {
    web = { name = "web-subnet", cidr = "10.0.1.0/24" }
    app = { name = "app-subnet", cidr = "10.0.2.0/24" }
    db  = { name = "db-subnet",  cidr = "10.0.3.0/24" }
  }
}

# ─── Storage (from central repo) ───────────────────────────────────
module "storage" {
  source = "git@github.com:org/terraform-az-modules//modules/storage?ref=v1.4.0"

  storage_account_name     = "st${var.project}prod"
  resource_group_name      = azurerm_resource_group.prod.name
  location                 = var.location
  account_replication_type = "RAGRS"
  blob_containers          = { web = "private", api = "private", logs = "private" }
  allowed_subnet_ids       = [module.networking.subnet_ids["app"]]
}

# ─── VMs (from central repo) ───────────────────────────────────────
module "vm" {
  source = "git@github.com:org/terraform-az-modules//modules/vm?ref=v1.4.0"

  count = var.vm_count

  vm_name             = "vm-${var.project}-prod-${count.index + 1}"
  resource_group_name = azurerm_resource_group.prod.name
  location            = var.location
  vm_size             = var.vm_size
  admin_username      = "azureadmin"
  admin_password      = var.admin_password
  subnet_id           = module.networking.subnet_ids["app"]
  public_ip_enabled   = false
}

# ─── Key Vault (from central repo) ─────────────────────────────────
module "key_vault" {
  source = "git@github.com:org/terraform-az-modules//modules/key-vault?ref=v1.4.0"

  name                = "kv-${var.project}-prod"
  resource_group_name = azurerm_resource_group.prod.name
  location            = var.location
  tenant_id           = var.tenant_id
  sku_name            = "premium"
}
```

**`environments/production/variables.tf`**
```hcl
variable "project" {
  type    = string
  default = "acme"
}

variable "location" {
  type    = string
  default = "centralindia"
}

variable "vm_size" {
  type    = string
  default = "Standard_B2s"
}

variable "vm_count" {
  type    = number
  default = 2
}

variable "admin_password" {
  type      = string
  sensitive = true
}

variable "tenant_id" {
  type = string
}

variable "common_tags" {
  type = map(string)
  default = {
    project    = "acme"
    environment = "production"
    managed_by = "terraform"
  }
}
```

**`environments/production/terraform.tfvars`**
```hcl
tenant_id      = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
admin_password = "S3cure-Pass!2026"
```

**`environments/production/backend.tf`**
```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "sttfstate"
    container_name       = "tfstate"
    key                  = "acme-production.tfstate"
  }
}
```

**`.github/workflows/apply-prod.yml`**
```yaml
name: Apply Production
on:
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [production]

jobs:
  apply:
    runs-on: ubuntu-latest
    environment: production          # ← requires manual approval
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.15.0"
      - uses: azure/login@v2
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}
      - name: Apply
        working-directory: environments/production
        run: |
          terraform init
          terraform apply -auto-approve
```

---

## How They Connect

```
┌─────────────────────────────────────────────────────────────────────┐
│  REPO: org/terraform-az-modules                                     │
│                                                                     │
│  modules/vm/        modules/storage/    modules/networking/        │
│  modules/aks/       modules/key-vault/  modules/hub-spoke/         │
│  patterns/three-tier/  patterns/aks-production/                    │
│  examples/  tests/  Makefile  CI (lint+validate+test)              │
│                                                                     │
│  Tags: v1.0.0 → v1.1.0 → v1.2.0 → v1.3.0 → v1.4.0                │
│  NO STATE. NO DEPLOYMENT. Pure code.                                │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
         source = "git@github.com:org/terraform-az-modules//modules/vm?ref=v1.4.0"
                                 │
              ┌──────────────────┼──────────────────┐
              ▼                  ▼                  ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│  REPO:           │  │  REPO:           │  │  REPO:           │
│  infra-acme      │  │  infra-bank      │  │  infra-retail    │
│                  │  │                  │  │                  │
│  environments/   │  │  environments/   │  │  environments/   │
│    dev/          │  │    dev/          │  │    dev/          │
│    staging/      │  │    staging/      │  │    staging/      │
│    production/   │  │    production/   │  │    production/   │
│                  │  │                  │  │                  │
│  OWN STATE       │  │  OWN STATE       │  │  OWN STATE       │
│  CI: plan+apply  │  │  CI: plan+apply  │  │  CI: plan+apply  │
└──────────────────┘  └──────────────────┘  └──────────────────┘
```

---

## Division of Responsibilities

| Concern | Modules Repo | Deployment Repo |
|---------|:---:|:---:|
| Defines **what** to build (resources) | ✅ | |
| Defines **where & how much** (env values) | | ✅ |
| Owns **state** | | ✅ |
| Runs **terraform apply** | | ✅ |
| Runs **CI lint/test** | ✅ | ✅ (plan only) |
| **Versioning** (semver tags) | ✅ | Pins tag in `source` |
| **Backend config** | ❌ | ✅ |
| **Secrets / tfvars** | ❌ | ✅ |
| **Policy gates** (OPA/Conftest) | ✅ (module-level) | ✅ (plan-level) |

---

## Local Development Override

When a developer is working on a module change and wants to test it in a deployment repo without bumping the tag:

```hcl
# environments/dev/main.tf (LOCAL ONLY — gitignored via *.local.tf)
module "vm" {
  source = "../../../terraform-az-modules/modules/vm"   # local path
  # ... same variables
}
```

Add to `.gitignore`:
```
*.local.tf
```

This way `main.tf` in git always points to the tagged central repo, but locally you can swap to a path.

