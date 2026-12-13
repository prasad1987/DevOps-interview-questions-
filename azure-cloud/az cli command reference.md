# Azure CLI Commands — Complete Reference

## Authentication & Account

```bash
# Login
az login
az login --use-device-code          # For remote/SSH sessions

# Subscription management
az account list -o table             # List all subscriptions
az account show                      # Current subscription details
az account set --subscription "MySub"  # Switch active subscription
az account set --subscription "sub-id-here"

# Set defaults (skip repeating -g and -l)
az configure --defaults location=eastus group=myRG
```

---

## Resource Groups

```bash
az group create --name myRG --location eastus
az group list -o table
az group show --name myRG
az group delete --name myRG --yes --no-wait
az group update --name myRG --tags Environment=Prod Owner=TeamA
az group list --query "[].{Name:name, Location:location}" -o table
```

---

## Virtual Machines

```bash
# Create
az vm create -g myRG --name myVM --image Ubuntu2204 \
  --size Standard_B2s --admin-username azureuser --generate-ssh-keys

# Lifecycle
az vm start    -g myRG --name myVM
az vm stop     -g myRG --name myVM        # OS shuts down, still billed
az vm deallocate -g myRG --name myVM      # Stops billing ✅
az vm restart  -g myRG --name myVM
az vm delete   -g myRG --name myVM --yes

# Inspect
az vm list -g myRG -o table
az vm show   -g myRG --name myVM
az vm resize -g myRG --name myVM --size Standard_DS2_v2

# Network / Disk
az vm open-port -g myRG --name myVM --port 80 --protocol tcp
az vm disk show -g myRG --name myVM --name myVM_osdisk
```

---

## Virtual Machine Scale Sets

```bash
az vmss create -g myRG --name myVMSS --image Ubuntu2204 \
  --instance-count 3 --admin-username azureuser --generate-ssh-keys
az vmss scale -g myRG --name myVMSS --new-capacity 5
az vmss list-instances -g myRG --name myVMSS -o table
```

---

## App Service (Web Apps)

```bash
# Create plan + web app
az appservice plan create -g myRG --name myPlan --sku F1 --is-linux
az webapp create -g myRG --name myapp --plan myPlan --runtime "NODE|20-lts"

# Deploy
az webapp up -g myRG --name myapp --html
az webapp deployment source config -g myRG --name myapp \
  --local-git true

# Slots (staging)
az webapp deployment slot create -g myRG --name myapp --slot staging
az webapp deployment slot swap -g myRG --name myapp \
  --slot staging --target-slot production
```

---

## Networking

```bash
# VNet
az network vnet create -g myRG --name myVNet \
  --address-prefix 10.0.0.0/16 --subnet-name default --subnet-prefix 10.0.0.0/24
az network vnet subnet create -g myRG --vnet-name myVNet \
  --name backend --address-prefix 10.0.1.0/24

# VNet Peering
az network vnet peering create -g myRG --name peer1to2 \
  --vnet-name vnet1 --remote-vnet vnet2 --allow-vnet-access
az network vnet peering update -g myRG --name peer1to2 --propagate-routing true

# NSG
az network nsg create -g myRG --name myNSG
az network nsg rule create -g myRG --nsg-name myNSG --name allow-ssh \
  --priority 100 --direction Inbound --access Allow \
  --protocol Tcp --destination-port-range 22 --source-address-prefixes *

# Load Balancer
az network lb create -g myRG --name myLB --sku Standard
az network lb address-pool create -g myRG --lb-name myLB --name backendPool
az network lb rule create -g myRG --lb-name myLB --name httpRule \
  --frontend-ip-name myLB --backend-pool-name backendPool \
  --protocol tcp --backend-port 80 --frontend-port 80

# Public IP
az network public-ip create -g myRG --name myPublicIP --sku Standard

# Private Endpoint
az network private-endpoint create -g myRG --name myPE \
  --vnet myVNet --subnet default \
  --private-connection-resource-id /subscriptions/.../storageAccounts/mystorage \
  --group-id blob

# DNS
az network dns zone create -g myRG --name contoso.com
az network dns record-set a add-record -g myRG --zone-name contoso.com \
  --record-set-name www --ipv4-address 1.2.3.4

# Bastion
az network bastion create -g myRG --name myBastion \
  --vnet-name myVNet --subnet-name AzureBastionSubnet
```

---

## Storage

```bash
# Storage Account
az storage account create -g myRG --name mystorageacct \
  --location eastus --sku Standard_LRS
az storage account list -g myRG -o table
az storage account show-connection-string -n mystorageacct

# Blob
az storage container create -n mycontainer --account-name mystorageacct
az storage blob upload --container-name mycontainer \
  --file ./data.txt --name data.txt --account-name mystorageacct
az storage blob list --container-name mycontainer \
  --account-name mystorageacct -o table

# Azure Files
az storage share create -n myshare --account-name mystorageacct
az storage file upload --share-name myshare \
  --source ./file.txt --account-name mystorageacct

# SAS Token
az storage account generate-sas --account-name mystorageacct \
  --permissions rwdlacup --expiry 2027-01-01 \
  --resource-types sco --services bfqt
```

---

## Databases

```bash
# Azure SQL
az sql server create -g myRG --name mysqlserver \
  --location eastus --admin-user admin --admin-password P@ssw0rd!
az sql db create -g myRG --server mysqlserver --name mydb \
  --edition GeneralPurpose --service-objective S0

# Cosmos DB
az cosmosdb create -g myRG --name mycosmos --kind MongoDB
az cosmosdb sql database create -g myRG --account mycosmos --name myDB
az cosmosdb sql container create -g myRG --account mycosmos \
  --db-name myDB --name myContainer --partition-key /tenantId

# PostgreSQL
az postgres flexible-server create -g myRG --name mypg \
  --admin-user admin --admin-password P@ssw0rd! --tier General Purpose
az postgres flexible-server db create -g myRG --server mypg --name mydb
```

---

## Security & Identity

```bash
# Key Vault
az keyvault create -g myRG --name myvault --location eastus
az keyvault secret set --vault-name myvault --name mysecret --value "s3cret"
az keyvault secret show --vault-name myvault --name mysecret
az keyvault set-policy --vault-name myvault \
  --object-id USER_OBJECT_ID --secret-permissions get list set

# RBAC
az role assignment create --assignee USER_ID \
  --role "Contributor" --scope /subscriptions/SUB_ID
az role assignment list --assignee USER_ID -o table
az role definition list --name "Contributor"

# Resource Locks
az lock create -g myRG --name no-delete --lock-type CanNotDelete
az lock list -g myRG -o table

# Policy
az policy assignment create --name require-tag \
  --policy "b160bb8c-8613-46ff-82c3-095f3f5d8b5f" \
  --scope /subscriptions/SUB_ID
az policy assignment list -o table

# Entra ID
az ad user create --display-name "John Doe" \
  --user-principal-name john@contoso.com --password "P@ssw0rd!"
az ad user list -o table
az ad group create --display-name "Admins" --mail-nickname "admins"
```

---

## Containers & Kubernetes

```bash
# Container Registry
az acr create -g myRG --name myacr --sku Basic
az acr login --name myacr
az acr build --registry myacr --image myapp:v1 .

# Container Instances
az container create -g myRG --name myci \
  --image nginx --ports 80 --dns-name-label myapp

# AKS
az aks create -g myRG --name myAKS --node-count 3 \
  --node-vm-size Standard_D2s_v3 --generate-ssh-keys
az aks get-credentials -g myRG --name myAKS
az aks scale -g myRG --name myAKS --node-count 5
az aks upgrade -g myRG --name myAKS
```

---

## Monitoring & Diagnostics

```bash
# Monitor
az monitor metrics list -g myRG --name myVM --metric "Percentage CPU" \
  --interval P15M
az monitor log-analytics workspace create -g myRG --name myLAW
az monitor log-analytics workspace show -g myRG --name myLAW

# Application Insights
az monitor app-insights resource create -g myRG --name myAppIns \
  --app "web" --kind web
az monitor app-insights resource show -g myRG --name myAppIns

# Activity Log
az monitor activity-log list -g myRG --start-time 2026-12-01T00:00:00Z
```

---

## DevOps & Deployment

```bash
# ARM Template
az deployment group create -g myRG --name myDeploy \
  --template-file main.json --parameters env=prod

# Bicep
az deployment group create -g myRG --name myDeploy \
  --template-file main.bicep

# Terraform (if installed)
terraform init
terraform apply -auto-approve

# Move resources
az resource move --destination-group rg-new \
  --ids /subscriptions/.../resourceGroups/rg-old/providers/...
```

---

## Utility / Debugging

```bash
# Find a command
az find "create vm"
az find "network"

# Output formatting
az group list -o table
az group list -o json
az group list -o tsv
az group list --query "[].{Name:name, Loc:location}" -o table

# Extensions
az extension list-available -o table
az extension add --name containerapp

# Version
az version
az --update
```

---

## Common Interview "Write a Script" Scenario

> *"Deploy a web app end-to-end using `az` CLI"*

```bash
#!/bin/bash
RG="rg-webapp-prod"
LOC="eastus"
APP="mywebapp"

az group create -n $RG -l $LOC
az appservice plan create -g $RG -n ${APP}-plan --sku B1
az webapp create -g $RG -n $APP --plan ${APP}-plan --runtime "PYTHON|312"
az webapp deployment source config -g $RG --name $APP --local-git true
echo "URL: https://$APP.azurewebsites.net"
```

> **Tip:** In interviews, always mention `--output table` or `--query` to show you can filter results, and `--yes --no-wait` for destructive operations.

