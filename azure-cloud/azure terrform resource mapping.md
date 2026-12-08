## Azure Service → Terraform Resource Name Mapping

### Compute

| Azure Service | Terraform Resource Name |
|---|---|
| Resource Group | `azurerm_resource_group` |
| Linux Virtual Machine | `azurerm_linux_virtual_machine` |
| Windows Virtual Machine | `azurerm_windows_virtual_machine` |
| VM Scale Set | `azurerm_virtual_machine_scale_set` |
| Orchestrated VM Scale Set | `azurerm_orchestrated_virtual_machine_scale_set` |
| Managed Disk | `azurerm_managed_disk` |
| Disk Encryption Set | `azurerm_disk_encryption_set` |
| Availability Set | `azurerm_availability_set` |
| Proximity Placement Group | `azurerm_proximity_placement_group` |
| Shared Image Gallery | `azurerm_shared_image_gallery` |
| Shared Image | `azurerm_shared_image` |

### Containers

| Azure Service | Terraform Resource Name |
|---|---|
| AKS Cluster | `azurerm_kubernetes_cluster` |
| AKS Node Pool | `azurerm_kubernetes_cluster_node_pool` |
| Container Registry (ACR) | `azurerm_container_registry` |
| Container Instance (ACI) | `azurerm_container_group` |

### Networking

| Azure Service | Terraform Resource Name |
|---|---|
| Virtual Network | `azurerm_virtual_network` |
| Subnet | `azurerm_subnet` |
| Network Security Group | `azurerm_network_security_group` |
| NSG Rule (inline) | `security_rule` block inside NSG |
| Network Interface (NIC) | `azurerm_network_interface` |
| Public IP Address | `azurerm_public_ip` |
| Load Balancer (L4) | `azurerm_lb` |
| Application Gateway (L7) | `azurerm_application_gateway` |
| Front Door | `azurerm_frontdoor` |
| Front Door (v2) | `azurerm_cdn_frontdoor_profile` |
| NAT Gateway | `azurerm_nat_gateway` |
| VNet Peering | `azurerm_virtual_network_peering` |
| Azure Firewall | `azurerm_firewall` |
| Route Table | `azurerm_route_table` |
| Route | `azurerm_route` |
| Private DNS Zone | `azurerm_private_dns_zone` |
| Private DNS A Record | `azurerm_private_dns_a_record` |
| Private DNS CNAME Record | `azurerm_private_dns_cname_record` |
| Bastion Host | `azurerm_bastion_host` |
| Traffic Manager Profile | `azurerm_traffic_manager_profile` |
| CDN Profile | `azurerm_cdn_profile` |
| CDN Endpoint | `azurerm_cdn_endpoint` |
| Private Endpoint | `azurerm_private_endpoint` |
| Private DNS Zone Group | `azurerm_private_dns_zone_link` |

### Storage

| Azure Service | Terraform Resource Name |
|---|---|
| Storage Account | `azurerm_storage_account` |
| Storage Container (Blob) | `azurerm_storage_container` |
| Storage Blob | `azurerm_storage_blob` |
| Storage Share (Files) | `azurerm_storage_share` |
| Storage Queue | `azurerm_storage_queue` |
| Storage Table | `azurerm_storage_table` |
| Storage Account Key | `azurerm_storage_account_key` |
| Storage Account Network Rules | `azurerm_storage_account_network_rules` |

### Databases

| Azure Service | Terraform Resource Name |
|---|---|
| SQL Server | `azurerm_mssql_server` |
| SQL Database | `azurerm_mssql_database` |
| MySQL Server (Flexible) | `azurerm_mysql_server` |
| MySQL Database | `azurerm_mysql_database` |
| PostgreSQL Server (Flexible) | `azurerm_postgresql_server` |
| PostgreSQL Database | `azurerm_postgresql_database` |
| Cosmos DB Account | `azurerm_cosmosdb_account` |
| Cosmos DB SQL Database | `azurerm_cosmosdb_sql_database` |
| Cosmos DB Mongo Database | `azurerm_cosmosdb_mongo_database` |
| Cosmos DB Table | `azurerm_cosmosdb_table` |
| Cosmos DB Container | `azurerm_cosmosdb_container` |
| Synapse Workspace | `azurerm_synapse_workspace` |
| Synapse SQL Pool | `azurerm_synapse_sql_pool` |
| Data Explorer Cluster | `azurerm_data_explorer_cluster` |
| Data Explorer Database | `azurerm_data_explorer_database` |
| Cache for Redis | `azurerm_redis_cache` |
| Cache for Redis (Enterprise) | `azurerm_redis_enterprise_cluster` |

### Web & App Service

| Azure Service | Terraform Resource Name |
|---|---|
| App Service Plan | `azurerm_service_plan` |
| Linux Web App | `azurerm_linux_web_app` |
| Windows Web App | `azurerm_windows_web_app` |
| Linux Function App | `azurerm_linux_function_app` |
| Windows Function App | `azurerm_windows_function_app` |
| Static Web App | `azurerm_static_web_app` |
| App Service (legacy, deprecated) | `azurerm_app_service` |
| Function App (legacy, deprecated) | `azurerm_function_app` |

### Messaging & Integration

| Azure Service | Terraform Resource Name |
|---|---|
| Event Hubs Namespace | `azurerm_eventhub_namespace` |
| Event Hub | `azurerm_eventhub` |
| Event Hubs Consumer Group | `azurerm_eventhub_consumer_group` |
| Service Bus Namespace | `azurerm_servicebus_namespace` |
| Service Bus Queue | `azurerm_servicebus_queue` |
| Service Bus Topic | `azurerm_servicebus_topic` |
| Service Bus Subscription | `azurerm_servicebus_subscription` |
| Logic App (Standard) | `azurerm_logic_app_workflow` |
| API Management Service | `azurerm_api_management` |
| API Management API | `azurerm_api_management_api` |
| API Management Product | `azurerm_api_management_product` |

### Security & Identity

| Azure Service | Terraform Resource Name |
|---|---|
| Key Vault | `azurerm_key_vault` |
| Key Vault Secret | `azurerm_key_vault_secret` |
| Key Vault Key | `azurerm_key_vault_key` |
| Key Vault Certificate | `azurerm_key_vault_certificate` |
| User Assigned Identity | `azurerm_user_assigned_identity` |
| Role Assignment (Resource) | `azurerm_role_assignment` |
| Role Assignment (Subscription) | `azurerm_role_assignment` |
| Policy Definition | `azurerm_policy_definition` |
| Policy Set Definition | `azurerm_policy_set_definition` |
| Policy Assignment (Resource) | `azurerm_resource_policy_assignment` |
| Policy Assignment (Subscription) | `azurerm_subscription_policy_assignment` |
| Policy Assignment (MG) | `azurerm_management_group_policy_assignment` |
| Resource Lock | `azurerm_management_lock` |
| Sentinel Workspace | `azurerm_sentinel_workspace` |
| Sentinel Log Analytics Onboarding | `azurerm_sentinel_log_analytics_onboarding` |
| Sentinel Data Connector | `azurerm_sentinel_data_connector` |

### Monitoring & Logging

| Azure Service | Terraform Resource Name |
|---|---|
| Log Analytics Workspace | `azurerm_log_analytics_workspace` |
| Application Insights | `azurerm_application_insights` |
| Log Analytics Data Export Rule | `azurerm_log_analytics_data_export_rule` |
| Monitor Action Group | `azurerm_monitor_action_group` |
| Monitor Metric Alert | `azurerm_monitor_metric_alert` |
| Monitor Log Alert | `azurerm_monitor_log_profile` |
| Monitor Diagnostic Setting (Resource) | `azurerm_monitor_diagnostic_setting` |
| Monitor Diagnostic Setting (RG) | `azurerm_resource_group_diagnostic_setting` |
| Monitor Diagnostic Setting (Subscription) | `azurerm_subscription_diagnostic_setting` |
| Monitor Scheduled Query | `azurerm_monitor_scheduled_query` |
| Monitor Activity Log Alert | `azurerm_monitor_activity_log_alert` |

### DevOps & CI/CD

| Azure Service | Terraform Resource Name |
|---|---|
| DevOps Project (via API) | *(not native — use `azapi_resource`)* |
| Container App | `azurerm_container_app` |
| Container App Job | `azurerm_container_app_job` |

### AI & Machine Learning

| Azure Service | Terraform Resource Name |
|---|---|
| AI Hub | `azurerm_ai_hub` |
| AI Project | `azurerm_ai_project` |
| Machine Learning Compute (GPU) | `azurerm_machine_learning_compute` |
| Cognitive Account | `azurerm_cognitive_account` |
| Cognitive Service | `azurerm_cognitive_service` |
| Speech Service | `azurerm_cognitive_service` (kind = Speech) |
| Vision Service | `azurerm_cognitive_service` (kind = ComputerVision) |
| Language Service | `azurerm_cognitive_service` (kind = Language) |

### IoT

| Azure Service | Terraform Resource Name |
|---|---|
| IoT Hub | `azurerm_iothub` |
| IoT Central App | `azurerm_iotcentral_app` |

### Data & Analytics

| Azure Service | Terraform Resource Name |
|---|---|
| Data Factory | `azurerm_data_factory` |
| Data Lake Storage Gen2 (HDFS) | `azurerm_data_lake_store` |
| Databricks Workspace | `azurerm_databricks_workspace` |
| Databricks Virtual Network Peering | `azurerm_databricks_virtual_network_peering` |
| Stream Analytics Job | `azurerm_stream_analytics_job` |
| Stream Analytics Output | `azurerm_stream_analytics_output` |
| Kusto Cluster | `azurerm_kusto_cluster` |
| Kusto Database | `azurerm_kusto_database` |

### Governance & Management

| Azure Service | Terraform Resource Name |
|---|---|
| Management Group | `azurerm_management_group` |
| Subscription | *(managed via `azurerm` provider config, not a resource)* |
| Resource Provider Registration | `azurerm_resource_provider_registration` |
| Role Definition (Custom) | `azurerm_role_definition` |
| Management Group Policy Assignment | `azurerm_management_group_policy_assignment` |
| Blueprint | `azurerm_blueprint` |
| Blueprint Assignment | `azurerm_blueprint_assignment` |

### Deprecated / Legacy Resources (→ Replacement)

| Deprecated Resource | Replacement |
|---|---|
| `azurerm_app_service` | `azurerm_linux_web_app` / `azurerm_windows_web_app` |
| `azurerm_app_service_slot` | `azurerm_linux_web_app_slot` / `azurerm_windows_web_app_slot` |
| `azurerm_function_app` | `azurerm_linux_function_app` / `azurerm_windows_function_app` |
| `azurerm_function_app_slot` | `azurerm_linux_function_app_slot` / `azurerm_windows_function_app_slot` |
| `azurerm_app_service_plan` | `azurerm_service_plan` |
| `azurerm_mysql_flexible_server` | `azurerm_mysql_server` (Flexible is now default) |
| `azurerm_postgresql_flexible_server` | `azurerm_postgresql_server` (Flexible is now default) |

---

> **Tip:** The full, always-current list is available at [registry.terraform.io/providers/hashicorp/azurerm/latest/docs](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs) → **Resources** tab. The `azurerm` prefix is the provider name; everything after it is the resource type.

