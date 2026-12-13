how can we Azure Virtual Machine using module



# Terraform Modules for Azure Virtual Machine

## Directory Structure

```
project/
├── modules/
│   └── vm/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   └── prod/
│       ├── main.tf
│       ├── variables.tf
│       └── terraform.tfvars
└── versions.tf
```

---

## 1. Module Definition (`modules/vm/`)

### `modules/vm/variables.tf`

```hcl
variable "prefix" {
  description = "Resource name prefix"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
}

variable "resource_group_name" {
  description = "Existing resource group name"
  type        = string
}

variable "vm_size" {
  description = "VM SKU"
  type        = string
  default     = "Standard_B2ms"
}

variable "admin_username" {
  description = "SSH admin user"
  type        = string
  default     = "azureuser"
}

variable "ssh_public_key" {
  description = "Path to SSH public key"
  type        = string
  default     = "~/.ssh/id_rsa.pub"
}

variable "allowed_ip_cidr" {
  description = "CIDR for SSH access"
  type        = string
  default     = "0.0.0.0/0"
}

variable "vm_image" {
  description = "Marketplace image reference"
  type = object({
    publisher = string
    offer     = string
    sku       = string
    version   = string
  })
  default = {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts"
    version   = "latest"
  }
}

variable "address_space" {
  description = "VNet CIDR"
  type        = string
  default     = "10.0.0.0/16"
}

variable "subnet_prefix" {
  description = "Subnet CIDR"
  type        = string
  default     = "10.0.1.0/24"
}

variable "tags" {
  description = "Common tags"
  type        = map(string)
  default     = {}
}
```

### `modules/vm/main.tf`

```hcl
# ─── VNet ──────────────────────────────────────────────────────────
resource "azurerm_virtual_network" "vnet" {
  name                = "${var.prefix}-vnet"
  location            = var.location
  resource_group_name = var.resource_group_name
  address_space       = [var.address_space]
  tags                = var.tags
}

# ─── Subnet ────────────────────────────────────────────────────────
resource "azurerm_subnet" "subnet" {
  name                 = "${var.prefix}-subnet"
  resource_group_name  = var.resource_group_name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = [var.subnet_prefix]
}

# ─── NSG ───────────────────────────────────────────────────────────
resource "azurerm_network_security_group" "nsg" {
  name                = "${var.prefix}-nsg"
  location            = var.location
  resource_group_name = var.resource_group_name
  tags                = var.tags

  security_rule {
    name                     = "Allow-SSH"
    priority                 = 1001
    direction                = "Inbound"
    access                   = "Allow"
    protocol                 = "Tcp"
    source_port_range        = "*"
    destination_port_range   = "22"
    source_address_prefix    = var.allowed_ip_cidr
    destination_address_prefix = "*"
  }

  security_rule {
    name                     = "Allow-HTTP"
    priority                 = 1002
    direction                = "Inbound"
    access                   = "Allow"
    protocol                 = "Tcp"
    source_port_range        = "*"
    destination_port_range   = "80"
    source_address_prefix    = "*"
    destination_address_prefix = "*"
  }

  security_rule {
    name                     = "Allow-HTTPS"
    priority                 = 1003
    direction                = "Inbound"
    access                   = "Allow"
    protocol                 = "Tcp"
    source_port_range        = "*"
    destination_port_range   = "443"
    source_address_prefix    = "*"
    destination_address_prefix = "*"
  }
}

# ─── Public IP ─────────────────────────────────────────────────────
resource "azurerm_public_ip" "pip" {
  name                = "${var.prefix}-pip"
  location            = var.location
  resource_group_name = var.resource_group_name
  allocation_method   = "Static"
  sku_tier            = "Standard"
  tags                = var.tags
}

# ─── NIC ───────────────────────────────────────────────────────────
resource "azurerm_network_interface" "nic" {
  name                = "${var.prefix}-nic"
  location            = var.location
  resource_group_name = var.resource_group_name
  tags                = var.tags

  ip_configuration {
    name                          = "ipconfig1"
    subnet_id                     = azurerm_subnet.subnet.id
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = azurerm_public_ip.pip.id
  }

  network_security_group_id = azurerm_network_security_group.nsg.id
}

# ─── VM ────────────────────────────────────────────────────────────
resource "azurerm_linux_virtual_machine" "vm" {
  name                            = "${var.prefix}-vm"
  location                        = var.location
  resource_group_name             = var.resource_group_name
  size                            = var.vm_size
  admin_username                  = var.admin_username
  network_interface_ids           = [azurerm_network_interface.nic.id]
  disable_password_authentication = true
  tags                            = var.tags

  admin_ssh_key {
    username   = var.admin_username
    public_key = file(var.ssh_public_key)
  }

  os_disk {
    name                 = "${var.prefix}-osdisk"
    caching              = "ReadWrite"
    storage_account_type = "Premium_LRS"
  }

  source_image_reference {
    publisher = var.vm_image.publisher
    offer     = var.vm_image.offer
    sku       = var.vm_image.sku
    version   = var.vm_image.version
  }
}
```

### `modules/vm/outputs.tf`

```hcl
output "vm_public_ip" {
  description = "Public IP of the VM"
  value       = azurerm_public_ip.pip.ip_address
}

output "vm_private_ip" {
  description = "Private IP of the VM"
  value       = azurerm_network_interface.nic.ip_configuration[0].private_ip_address
}

output "vm_name" {
  description = "VM name"
  value       = azurerm_linux_virtual_machine.vm.name
}

output "ssh_command" {
  description = "SSH connection string"
  value       = "ssh ${var.admin_username}@${azurerm_public_ip.pip.ip_address}"
}
```

---

## 2. Caller / Root Module (`environments/dev/`)

### `environments/dev/main.tf`

```hcl
# ─── Resource Group (created once per environment) ─────────────────
resource "azurerm_resource_group" "rg" {
  name     = "dev-vm-rg"
  location = "eastus"
  tags     = local.tags
}

# ─── Call the VM module ────────────────────────────────────────────
module "dev_vm" {
  source              = "../../modules/vm"
  prefix              = "dev-app"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  vm_size             = "Standard_B2ms"
  allowed_ip_cidr     = "49.36.0.0/16"   # your IP
  vm_image = {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts"
    version   = "latest"
  }
  tags = local.tags
}

locals {
  tags = {
    environment = "dev"
    project     = "myapp"
    managed_by  = "terraform"
  }
}
```

### `environments/dev/outputs.tf`

```hcl
output "vm_public_ip" {
  value = module.dev_vm.vm_public_ip
}

output "ssh_command" {
  value = module.dev_vm.ssh_command
}
```

---

## 3. Production Caller (`environments/prod/main.tf`)

```hcl
resource "azurerm_resource_group" "rg" {
  name     = "prod-vm-rg"
  location = "westus2"
  tags     = local.tags
}

module "prod_vm" {
  source              = "../../modules/vm"
  prefix              = "prod-app"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  vm_size             = "Standard_D4s_v5"
  allowed_ip_cidr     = "103.4.0.0/16"
  vm_image = {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts"
    version   = "latest"
  }
  tags = local.tags
}

locals {
  tags = {
    environment = "prod"
    project     = "myapp"
    cost_center = "CC-1234"
    managed_by  = "terraform"
  }
}
```

---

## 4. Deploy

```bash
# Dev
cd environments/dev
terraform init
terraform plan
terraform apply

# Prod
cd ../prod
terraform init
terraform plan
terraform apply
```

**Outputs:**
```
$ terraform output ssh_command
azureuser@20.123.45.67
```

---

## 5. Reusing the Module Multiple Times (count / for_each)

```hcl
# Deploy 2 VMs from the same module
module "app_vms" {
  source              = "../../modules/vm"
  for_each            = toset(["web-1", "web-2"])

  prefix              = "dev-${each.value}"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  vm_size             = "Standard_B2ms"
  allowed_ip_cidr     = "49.36.0.0/16"
  tags                = local.tags
}

output "vm_ips" {
  value = { for k, m in module.app_vms : k => m.vm_public_ip }
}
```

> **Note:** Each `for_each` instance gets its **own** VNet + Subnet + NSG. If you want to **share** one VNet across multiple VMs, split the network into a separate module:

```
modules/
├── network/          # VNet + Subnet + NSG (created once)
│   ├── main.tf
│   ├── variables.tf  # outputs: vnet_id, subnet_id, nsg_id
│   └── outputs.tf
└── vm/               # VM only (takes network IDs as inputs)
    ├── main.tf
    ├── variables.tf  # inputs: subnet_id, nsg_id
    └── outputs.tf
```

### `modules/network/outputs.tf`

```hcl
output "vnet_id" {
  value = azurerm_virtual_network.vnet.id
}

output "subnet_id" {
  value = azurerm_subnet.subnet.id
}

output "nsg_id" {
  value = azurerm_network_security_group.nsg.id
}
```

### `modules/vm/variables.tf` (modified)

```hcl
variable "subnet_id" {
  description = "Existing subnet ID"
  type        = string
}

variable "nsg_id" {
  description = "Existing NSG ID"
  type        = string
}
```

### Caller (shared network, multiple VMs)

```hcl
module "network" {
  source              = "../../modules/network"
  prefix              = "dev"
  location            = "eastus"
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = "10.0.0.0/16"
  subnet_prefix       = "10.0.1.0/24"
  allowed_ip_cidr     = "49.36.0.0/16"
  tags                = local.tags
}

module "web_vms" {
  source              = "../../modules/vm"
  for_each            = toset(["web-1", "web-2"])

  prefix              = "dev-${each.value}"
  location            = "eastus"
  resource_group_name = azurerm_resource_group.rg.name
  subnet_id           = module.network.subnet_id
  nsg_id              = module.network.nsg_id
  vm_size             = "Standard_B2ms"
  tags                = local.tags
}
```

---

## Module Design Principles

| Principle | How Applied |
|---|---|
| **Single responsibility** | `network` module handles VNet/NSG, `vm` module handles compute |
| **Inputs are IDs, not names** | Caller passes `subnet_id`, not subnet name → decoupled |
| **Outputs are the contract** | Downstream modules consume `output` values, never resource names |
| **Tags passed in** | Module doesn't hardcode tags; caller decides per environment |
| **No `count`/`for_each` inside module** | Module creates **one** set of resources; repetition is the caller's job |
| **Version pin** | `required_providers` with `~> 4.0` prevents breaking upgrades |

---

## Publishing to a Registry (Optional)

```hcl
# In your module's versions.tf
module "vm" {
  source  = "github.com/your-org/terraform-azure-vm"
  version = "1.0.0"   # git tag
}
```

Or use the **Terraform Registry** for internal sharing:

```hcl
module "vm" {
  source = "app.terraform.io/your-org/vm/azurerm"
}
```

