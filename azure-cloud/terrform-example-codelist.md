## Majorly Used Azure Terraform Resources — Example Usage

---

### Azure Service: Resource Group
**resource name:** `azurerm_resource_group`
**example code:**

```hcl
resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "West Europe"
}
```

---

### Azure Service: Virtual Network
**resource name:** `azurerm_virtual_network`
**example code:**

```hcl
resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "West Europe"
}

resource "azurerm_virtual_network" "example" {
  name                = "example-network"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  address_space       = ["10.0.0.0/16"]
  dns_servers         = ["10.0.0.4", "10.0.0.5"]

  subnet {
    name               = "subnet1"
    address_prefixes   = ["10.0.1.0/24"]
  }

  subnet {
    name               = "subnet2"
    address_prefixes   = ["10.0.2.0/24"]
    security_group_id  = azurerm_network_security_group.example.id
  }

  tags = {
    environment = "Production"
  }
}
```

---

### Azure Service: Subnet
**resource name:** `azurerm_subnet`
**example code:**

```hcl
resource "azurerm_virtual_network" "example" {
  name                = "example-network"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  address_space       = ["10.0.0.0/16"]
}

resource "azurerm_subnet" "example" {
  name                 = "example-subnet"
  resource_group_name  = azurerm_resource_group.example.name
  virtual_network_name = azurerm_virtual_network.example.name
  address_prefixes     = ["10.0.1.0/24"]
}
```

---

### Azure Service: Network Security Group
**resource name:** `azurerm_network_security_group`
**example code:**

```hcl
resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "West Europe"
}

resource "azurerm_network_security_group" "example" {
  name                = "example-nsg"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name

  security_rule {
    name                       = "AllowSSH"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "22"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "AllowHTTP"
    priority                   = 200
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "80"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }
}
```

---

### Azure Service: Storage Account
**resource name:** `azurerm_storage_account`
**example code:**

```hcl
resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "West Europe"
}

resource "azurerm_storage_account" "example" {
  name                     = "examplestorageacc"
  resource_group_name      = azurerm_resource_group.example.name
  location                 = azurerm_resource_group.example.location
  account_tier             = "Standard"
  account_replication_type = "GRS"
  account_kind             = "StorageV2"

  https_traffic_only_enabled = true
  min_tls_version            = "TLS1_2"
  access_tier                = "Hot"

  network_rules {
    default_action = "Deny"
    ip_rules       = ["100.0.0.1"]
  }

  tags = {
    environment = "staging"
  }
}
```

---

### Azure Service: Storage Container
**resource name:** `azurerm_storage_container`
**example code:**

```hcl
resource "azurerm_storage_account" "example" {
  name                     = "examplestorageacc"
  resource_group_name      = azurerm_resource_group.example.name
  location                 = azurerm_resource_group.example.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}

resource "azurerm_storage_container" "example" {
  name                  = "content"
  storage_account_name  = azurerm_storage_account.example.name
  container_access_type = "private"
}
```

---

### Azure Service: Key Vault
**resource name:** `azurerm_key_vault`
**example code:**

```hcl
data "azurerm_client_config" "current" {}

resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "West Europe"
}

resource "azurerm_key_vault" "example" {
  name                = "examplekeyvault"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name

  tenant_id                   = data.azurerm_client_config.current.tenant_id
  sku_name                    = "standard"
  soft_delete_retention_days  = 7
  purge_protection_enabled    = false
  enabled_for_disk_encryption = true

  access_policy {
    tenant_id = data.azurerm_client_config.current.tenant_id
    object_id = data.azurerm_client_config.current.object_id

    key_permissions    = ["Get", "Create", "List"]
    secret_permissions = ["Set", "Get", "Delete", "Purge", "Recover"]
    storage_permissions = ["Get"]
  }
}
```

---

### Azure Service: Key Vault Secret
**resource name:** `azurerm_key_vault_secret`
**example code:**

```hcl
resource "azurerm_key_vault_secret" "example" {
  name         = "secret-sauce"
  value        = "szechuan"
  key_vault_id = azurerm_key_vault.example.id
}
```

---

### Azure Service: Virtual Machine (Linux)
**resource name:** `azurerm_linux_virtual_machine`
**example code:**

```hcl
resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "West Europe"
}

resource "azurerm_virtual_network" "example" {
  name                = "example-network"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  address_space       = ["10.0.0.0/16"]
}

resource "azurerm_subnet" "example" {
  name                 = "example-subnet"
  resource_group_name  = azurerm_resource_group.example.name
  virtual_network_name = azurerm_virtual_network.example.name
  address_prefixes     = ["10.0.1.0/24"]
}

resource "azurerm_network_interface" "example" {
  name                = "example-nic"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_subnet.example.id
    private_ip_address_allocation = "Dynamic"
  }
}

resource "azurerm_linux_virtual_machine" "example" {
  name                            = "example-machine"
  resource_group_name             = azurerm_resource_group.example.name
  location                        = azurerm_resource_group.example.location
  size                            = "Standard_D4_v5"
  admin_username                  = "adminuser"
  network_interface_ids           = [azurerm_network_interface.example.id]

  admin_ssh_key {
    username   = "adminuser"
    public_key = "ssh-rsa AAAAB3NzaC1yc2E..."
  }

  os_disk {
    caching                 = "ReadWrite"
    os_type                 = "Linux"
    sizing_type             = "Standard"
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts"
    version   = "latest"
  }
}
```

---

### Azure Service: AKS (Kubernetes Cluster)
**resource name:** `azurerm_kubernetes_cluster`
**example code:**

```hcl
resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "West Europe"
}

resource "azurerm_kubernetes_cluster" "example" {
  name                = "example-aks1"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  dns_prefix          = "exampleaks1"

  default_node_pool {
    name       = "default"
    node_count = 2
    vm_size    = "Standard_D2_v4"
  }

  identity {
    type = "SystemAssigned"
  }

  tags = {
    Environment = "Production"
  }
}

output "kube_config" {
  value     = azurerm_kubernetes_cluster.example.kube_config_raw
  sensitive = true
}
```

---

### Azure Service: AKS Node Pool
**resource name:** `azurerm_kubernetes_cluster_node_pool`
**example code:**

```hcl
resource "azurerm_kubernetes_cluster_node_pool" "example" {
  name                = "example-pool"
  kubernetes_cluster_id = azurerm_kubernetes_cluster.example.id
  vm_size             = "Standard_D4_v5"
  node_count          = 3
  mode                = "System"
}
```

---

### Azure Service: Container Registry (ACR)
**resource name:** `azurerm_container_registry`
**example code:**

```hcl
resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "West Europe"
}

resource "azurerm_container_registry" "acr" {
  name                = "containerregistry1"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  sku                 = "Premium"
  admin_enabled       = false

  georeplication_locations = ["East US", "West Europe"]

  tags = {
    Environment = "Production"
  }
}

output "login_server" {
  value = azurerm_container_registry.acr.login_server
}
```

---

### Azure Service: App Service Plan
**resource name:** `azurerm_service_plan`
**example code:**

```hcl
resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "West Europe"
}

resource "azurerm_service_plan" "example" {
  name                = "example-asp"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  os_type             = "Linux"
  sku_name            = "P1v3"
}
```

---

### Azure Service: App Service (Web App)
**resource name:** `azurerm_app_service`
**example code:**

```hcl
resource "azurerm_app_service" "example" {
  name                       = "example-webapp"
  location                   = azurerm_resource_group.example.location
  resource_group_name        = azurerm_resource_group.example.name
  app_service_plan_id        = azurerm_service_plan.example.id

  site_config {
    always_on = true
  }

  app_settings = {
    "WEBSITE_NODE_DEFAULT_VERSION" = "v18.0.0"
  }
}
```

---

### Azure Service: Load Balancer
**resource name:** `azurerm_lb`
**example code:**

```hcl
resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "West Europe"
}

resource "azurerm_lb" "example" {
  name                = "example-lb"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name

  sku_name = "Standard"

  frontend_ip_configuration {
    name                 = "PublicIPAddress"
    subnet_id            = azurerm_subnet.example.id
    public_ip_address_id = azurerm_public_ip.example.id
  }

  probe {
    name     = "http"
    protocol = "Http"
    port     = 80
    path     = "/"
  }

  backend_address_pool {
    name = "Backend"
  }
}
```

---

### Azure Service: Public IP Address
**resource name:** `azurerm_public_ip`
**example code:**

```hcl
resource "azurerm_public_ip" "example" {
  name                = "example-public-ip"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  allocation_method   = "Static"
  sku_tier            = "Regional"
  sku_name            = "Standard"
}
```

---

### Azure Service: Network Interface (NIC)
**resource name:** `azurerm_network_interface`
**example code:**

```hcl
resource "azurerm_network_interface" "example" {
  name                = "example-nic"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_subnet.example.id
    private_ip_address_allocation = "Dynamic"
  }

  network_security_group_id = azurerm_network_security_group.example.id
}
```

---

### Azure Service: Log Analytics Workspace
**resource name:** `azurerm_log_analytics_workspace`
**example code:**

```hcl
resource "azurerm_log_analytics_workspace" "example" {
  name                = "example-log-analytics"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  sku                 = "PerGB2018"
  retention_in_days   = 30
}
```

---

### Azure Service: Application Insights
**resource name:** `azurerm_application_insights`
**example code:**

```hcl
resource "azurerm_application_insights" "example" {
  name                = "example-app-insights"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  application_type    = "web"
  workspace_id        = azurerm_log_analytics_workspace.example.id
}
```

---

### Azure Service: SQL Server
**resource name:** `azurerm_mssql_server`
**example code:**

```hcl
resource "azurerm_mssql_server" "example" {
  name                         = "example-mssqlserver"
  location                     = azurerm_resource_group.example.location
  resource_group_name          = azurerm_resource_group.example.name
  administrator_login          = "sqladmin"
  administrator_login_password = "Password1234!"

  minimum_tls_version = "1.2"
  version             = "12.0"
}
```

---

### Azure Service: SQL Database
**resource name:** `azurerm_mssql_database`
**example code:**

```hcl
resource "azurerm_mssql_database" "example" {
  name                        = "example-sqldb"
  location                    = azurerm_resource_group.example.location
  resource_group_name         = azurerm_resource_group.example.name
  server_name                 = azurerm_mssql_server.example.name
  edition                     = "Standard"
  max_size_gb                 = 250
  read_replica_resource_group_name = azurerm_resource_group.example.name
}
```

---

### Azure Service: VNet Peering
**resource name:** `azurerm_virtual_network_peering`
**example code:**

```hcl
resource "azurerm_virtual_network_peering" "example" {
  name                      = "example-peering1"
  resource_group_name       = azurerm_resource_group.example.name
  virtual_network_name      = "vnet1"
  remote_virtual_network_id = azurerm_virtual_network.remote.id

  allow_virtual_network_access = true
  allow_forwarded_traffic      = false
  allow_gateway_transit        = false
  use_remote_gateways          = false
}
```

---

### Azure Service: Azure Bastion
**resource name:** `azurerm_bastion_host`
**example code:**

```hcl
resource "azurerm_bastion_host" "example" {
  name                = "example-bastion"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name

  ip_configuration {
    name                 = "bastion-public-ip"
    subnet_id            = azurerm_subnet.bastion.id
    public_ip_address_id = azurerm_public_ip.bastion.id
  }
}
```

---

### Azure Service: Front Door
**resource name:** `azurerm_frontdoor`
**example code:**

```hcl
resource "azurerm_resource_group" "example" {
  name     = "FrontDoorExampleResourceGroup"
  location = "West Europe"
}

resource "azurerm_frontdoor" "example" {
  name                = "example-FrontDoor"
  resource_group_name = azurerm_resource_group.example.name

  routing_rule {
    name               = "exampleRoutingRule1"
    accepted_protocols = ["Http", "Https"]
    patterns_to_match  = ["/*"]
    frontend_endpoints = ["exampleFrontendEndpoint1"]

    forwarding_configuration {
      forwarding_protocol = "MatchRequest"
      backend_pool_name   = "exampleBackendBing"
    }
  }

  backend_pool_load_balancing {
    name = "exampleLoadBalancingSettings1"
  }

  backend_pool_health_probe {
    name = "exampleHealthProbeSetting1"
  }

  backend_pool {
    name = "exampleBackendBing"

    backend {
      host_header = "www.bing.com"
      address     = "www.bing.com"
      http_port   = 80
      https_port  = 443
    }

    load_balancing_name = "exampleLoadBalancingSettings1"
    health_probe_name   = "exampleHealthProbeSetting1"
  }

  frontend_endpoint {
    name      = "exampleFrontendEndpoint1"
    host_name = "example-FrontDoor.azurefd.net"
  }
}
```

---

### Azure Service: Event Hubs Namespace
**resource name:** `azurerm_eventhub_namespace`
**example code:**

```hcl
resource "azurerm_eventhub_namespace" "example" {
  name                = "example-ehns"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  sku                 = "Standard"
  capacity            = 2
}

resource "azurerm_eventhub" "example" {
  name                = "example-eventhub"
  eventhub_namespace_name = azurerm_eventhub_namespace.example.name
  partition_count     = 4
  message_retention_in_days = 1
}
```

---

### Azure Service: Service Bus Namespace
**resource name:** `azurerm_servicebus_namespace`
**example code:**

```hcl
resource "azurerm_servicebus_namespace" "example" {
  name                = "example-sbns"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  sku                = "Standard"
}

resource "azurerm_servicebus_queue" "example" {
  name         = "example-queue"
  namespace_id = azurerm_servicebus_namespace.example.id
}
```

---

### Azure Service: Private DNS Zone
**resource name:** `azurerm_private_dns_zone`
**example code:**

```hcl
resource "azurerm_private_dns_zone" "example" {
  name                = "example.internal"
  resource_group_name = azurerm_resource_group.example.name
}

resource "azurerm_private_dns_a_record" "example" {
  name                = "www"
  zone_name           = azurerm_private_dns_zone.example.name
  resource_group_name = azurerm_resource_group.example.name
  ttl                 = 300
  records             = ["10.0.1.5"]
}
```

---

### Azure Service: Azure Firewall
**resource name:** `azurerm_firewall`
**example code:**

```hcl
resource "azurerm_firewall" "example" {
  name                = "example-firewall"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  ip_configuration {
    name        = "fg1ipconfig"
    subnet_id   = azurerm_subnet.firewall.id
    public_ip_address_id = azurerm_public_ip.firewall.id
  }
  sku_name = "AZFWAF"
}
```

---

### Azure Service: NAT Gateway
**resource name:** `azurerm_nat_gateway`
**example code:**

```hcl
resource "azurerm_nat_gateway" "example" {
  name                = "example-nat"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name

  network_interface_id = azurerm_network_interface.example.id

  ip_configuration {
    name                          = "natpublicip"
    public_ip_address_id          = azurerm_public_ip.example.id
    subnet_id                     = azurerm_subnet.example.id
    private_ip_address_allocation = "Dynamic"
  }
}
```

---

### Quick Reference Table

| # | Azure Service | Resource Name |
|---|---|---|
| 1 | Resource Group | `azurerm_resource_group` |
| 2 | Virtual Network | `azurerm_virtual_network` |
| 3 | Subnet | `azurerm_subnet` |
| 4 | Network Security Group | `azurerm_network_security_group` |
| 5 | Storage Account | `azurerm_storage_account` |
| 6 | Storage Container | `azurerm_storage_container` |
| 7 | Key Vault | `azurerm_key_vault` |
| 8 | Key Vault Secret | `azurerm_key_vault_secret` |
| 9 | Linux Virtual Machine | `azurerm_linux_virtual_machine` |
| 10 | AKS Cluster | `azurerm_kubernetes_cluster` |
| 11 | AKS Node Pool | `azurerm_kubernetes_cluster_node_pool` |
| 12 | Container Registry | `azurerm_container_registry` |
| 13 | App Service Plan | `azurerm_service_plan` |
| 14 | App Service | `azurerm_app_service` |
| 15 | Load Balancer | `azurerm_lb` |
| 16 | Public IP | `azurerm_public_ip` |
| 17 | Network Interface | `azurerm_network_interface` |
| 18 | Log Analytics | `azurerm_log_analytics_workspace` |
| 19 | Application Insights | `azurerm_application_insights` |
| 20 | SQL Server | `azurerm_mssql_server` |
| 21 | SQL Database | `azurerm_mssql_database` |
| 22 | VNet Peering | `azurerm_virtual_network_peering` |
| 23 | Bastion | `azurerm_bastion_host` |
| 24 | Front Door | `azurerm_frontdoor` |
| 25 | Event Hubs | `azurerm_eventhub_namespace` |
| 26 | Service Bus | `azurerm_servicebus_namespace` |
| 27 | Private DNS | `azurerm_private_dns_zone` |
| 28 | Azure Firewall | `azurerm_firewall` |
| 29 | NAT Gateway | `azurerm_nat_gateway` |

