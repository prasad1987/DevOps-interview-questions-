## Azure CLI (`az`) Command Reference

### Authentication & Account

| Command | Purpose |
|---------|---------|
| `az login` | Interactive browser sign-in |
| `az login --tenant <tenant-id>` | Sign in to a specific tenant |
| `az login --use-device-code` | Headless / remote / container environments |
| `az login --identity` | Authenticate as VM/container managed identity |
| `az login --service-principal -u <appId> -p <secret> --tenant <tenantId>` | Non-interactive (CI/CD) |
| `az logout` | Sign out |
| `az account show -o table` | Current subscription & tenant |
| `az account list --all -o table` | All subscriptions across tenants |
| `az account set --subscription <name-or-id>` | Switch active subscription |
| `az configure --defaults location=centralindia group=myRG` | Set persistent defaults |

---

### Resource Groups & Resources

| Command | Purpose |
|---------|---------|
| `az group create -n myRG -l centralindia` | Create resource group |
| `az group list -o table` | List all resource groups |
| `az group show -n myRG` | Show details |
| `az group exists -n myRG` | Returns true/false (scripting) |
| `az group delete -n myRG --yes --no-wait` | **Destructive** — deletes everything inside |
| `az resource list -g myRG -o table` | All resources in a group |
| `az resource show -n myResource -g myRG --full` | Show a specific resource |
| `az resource list --tag Environment=Prod -o table` | Filter by tag |
| `az deployment group what-if -g myRG -f main.bicep` | Preview changes before apply |

---

### Compute — Virtual Machines

| Command | Purpose |
|---------|---------|
| `az vm create -g myRG -n myVM --image Ubuntu2204 --size Standard_B2s --admin-username azureuser --generate-ssh-keys` | Create VM |
| `az vm list -g myRG -o table` | List VMs |
| `az vm show -n myVM -g myRG` | Full details |
| `az vm start -n myVM -g myRG` | Start |
| `az vm stop -n myVM -g myRG` | Stop (still billed) |
| `az vm deallocate -n myVM -g myRG` | **Deallocate (stops billing)** |
| `az vm restart -n myVM -g myRG` | Restart |
| `az vm resize -n myVM -g myRG --size Standard_D2s_v5` | Change VM size |
| `az vm delete -n myVM -g myRG --yes` | Delete |
| `az vm run-command invoke -g myRG -n myVM --command-id RunShellScript --scripts "df -h" -o table` | Run command on VM |
| `az ssh vm -g myRG -n myVM` | SSH into VM |
| `az vm extension set -g myRG -n myVM --name CustomScriptForLinux --publisher Microsoft.Azure.Extensions --settings '{"commandToExecute":"..."}'` | Run extension script |

---

### Compute — AKS (Kubernetes)

| Command | Purpose |
|---------|---------|
| `az aks create -g myRG -n myCluster --node-count 3 --node-vm-size Standard_D2s_v5 --enable-managed-identity --network-plugin azure --generate-ssh-keys` | Create cluster |
| `az aks list -o table` | List clusters |
| `az aks show -g myRG -n myCluster` | Details |
| `az aks get-credentials -g myRG -n myCluster` | Configure kubectl |
| `az aks get-credentials -g myRG -n myCluster --admin` | Admin credentials |
| `az aks scale -g myRG -n myCluster --node-count 5` | Scale node pool |
| `az aks upgrade -g myRG -n myCluster --kubernetes-version 1.30` | Upgrade |
| `az aks nodepool add -g myRG -c myCluster -n gpu-pool --node-count 2 --node-vm-size Standard_NC6s_v3` | Add node pool |
| `az aks nodepool delete -g myRG -c myCluster -n gpu-pool` | Remove node pool |
| `az aks update -g myRG -n myCluster --attach-acr myregistry` | Attach ACR |
| `az aks command invoke -g myRG -n myCluster --command "kubectl get pods -A"` | kubectl via CLI (private clusters) |
| `az aks check-kubernetes-version -g myRG -n myCluster` | Check available versions |
| `az aks nodepool update -g myRG -c myCluster -n default --upgrade-channel patch` | Set upgrade channel |

---

### Storage

| Command | Purpose |
|---------|---------|
| `az storage account create -g myRG -n stprod001 --sku Standard_LRS --kind StorageV2 --min-tls-version TLS1_2` | Create account |
| `az storage account list -o table` | List accounts |
| `az storage account show -g myRG -n stprod001` | Details |
| `az storage account keys list -g myRG -n stprod001` | List keys |
| `az storage account keys renew -g myRG -n stprod001 --key-name key1` | Rotate key |
| `az storage container create -n uploads --account-name stprod001 --auth-mode login` | Create container |
| `az storage container list --account-name stprod001 --auth-mode login -o table` | List containers |
| `az storage blob upload -f ./file.txt -c uploads -n file.txt --account-name stprod001 --auth-mode login` | Upload blob |
| `az storage blob download -c uploads -n file.txt -f ./local.txt --account-name stprod001 --auth-mode login` | Download blob |
| `az storage blob list -c uploads --account-name stprod001 --auth-mode login -o table` | List blobs |
| `az storage blob delete -c uploads -n file.txt --account-name stprod001 --auth-mode login` | Delete blob |
| `az storage blob list-versions -c uploads --account-name stprod001 --auth-mode login` | List versions |
| `az storage account network-rule add -g myRG -n stprod001 --ip-address 1.2.3.4` | Allow IP |
| `az storage account update -g myRG -n stprod001 --https-only true --min-tls-version TLS1_2` | Enforce TLS |

---

### Networking

| Command | Purpose |
|---------|---------|
| `az network vnet create -g myRG -n myVNet --address-prefix 10.0.0.0/16 --subnet-name default --subnet-prefix 10.0.0.0/24` | Create VNet |
| `az network vnet subnet create -g myRG --vnet-name myVNet -n backend --address-prefix 10.0.1.0/24` | Add subnet |
| `az network vnet list -o table` | List VNets |
| `az network vnet peering create -g myRG -n peer1 --vnet-name vnet1 --remote-vnet vnet2 --allow-vnet-access` | Peer VNets |
| `az network nsg create -g myRG -n myNSG` | Create NSG |
| `az network nsg rule create -g myRG --nsg-name myNSG -n AllowHTTPS --priority 100 --direction Inbound --access Allow --protocol Tcp --destination-port-ranges 443` | Add NSG rule |
| `az network nsg rule list -g myRG --nsg-name myNSG -o table` | List rules |
| `az network public-ip create -g myRG -n myIP --allocation-method Static` | Create public IP |
| `az network application-gateway create -g myRG -n myAG --sku Standard_v2 --capacity 2` | Create App Gateway |
| `az network front-door create -g myRG -n myFD --backend-pool-name pool1` | Create Front Door |
| `az network dns zone create -g myRG -n example.com` | Create DNS zone |
| `az network dns record-set a create -g myRG -z example.com -n www --record 1.2.3.4` | Add A record |
| `az network private-endpoint create -g myRG -n myPE --vnet-name myVNet --subnet pe-subnet --private-connection-resource-id /subscriptions/.../storageAccounts/stprod001 --group-ids blob` | Create private endpoint |

---

### Identity & RBAC (Entra ID)

| Command | Purpose |
|---------|---------|
| `az ad signed-in-user show` | Current user details |
| `az ad user list --filter "userPrincipalName eq 'user@domain.com'" -o table` | Find user |
| `az ad group list --filter "displayname eq 'DevTeam'" -o table` | Find group |
| `az ad group show --group "DevTeam" --query id -o tsv` | Get group object ID |
| `az ad sp create-for-rbac --name mySP --role Contributor --scope /subscriptions/xxx` | Create service principal |
| `az ad sp list -o table` | List service principals |
| `az ad sp delete --id <appId>` | Delete SP |
| `az role assignment list --assignee <objectId> --all -o table` | All roles for a principal |
| `az role assignment list --scope /subscriptions/xxx -o table` | All assignments at a scope |
| `az role assignment create --assignee <objectId> --role Reader --scope /subscriptions/xxx` | Grant role |
| `az role assignment delete --assignee <objectId> --role Reader --scope /subscriptions/xxx` | Revoke role |
| `az role definition list -o table` | List all role definitions |

---

### Key Vault

| Command | Purpose |
|---------|---------|
| `az keyvault create -g myRG -n kv-prod --location centralindia` | Create vault |
| `az keyvault secret set --vault-name kv-prod --name my-secret --value "password123"` | Set secret |
| `az keyvault secret show --vault-name kv-prod --name my-secret` | Get secret |
| `az keyvault secret list --vault-name kv-prod -o table` | List secrets |
| `az keyvault secret delete --vault-name kv-prod --name my-secret` | Delete secret |
| `az keyvault key create --vault-name kv-prod --name my-key --kty RSA --size 2048` | Create key |
| `az keyvault certificate create --vault-name kv-prod --name my-cert --subject "CN=myapp"` | Create cert |
| `az keyvault set-policy --vault-name kv-prod --object-id <objectId> --secret-permissions get list set` | Set access policy |

---

### Monitoring & Logging

| Command | Purpose |
|---------|---------|
| `az monitor log-analytics workspace create -g myRG -n law-prod` | Create Log Analytics |
| `az monitor log-analytics workspace show -g myRG -n law-prod` | Details |
| `az monitor metrics list -g myRG -n myVM --metric ProcessorPercent --interval P5M -o table` | List metrics |
| `az monitor activity-log list -g myRG -o table` | Activity log (who did what) |
| `az monitor diagnostic-settings create -g myRG -n myVM --name diag --workspace law-prod` | Enable diagnostics |
| `az resourcegraph query -q "Resources | where type =~ 'Microsoft.Compute/virtualMachines' | project name, location, tags"` | Resource Graph query |

---

### Container Registry (ACR)

| Command | Purpose |
|---------|---------|
| `az acr create -g myRG -n myregistry --sku Basic --admin-enabled true` | Create registry |
| `az acr login -n myregistry` | Docker login |
| `az acr repository list -n myregistry -o table` | List repositories |
| `az acr repository delete -n myregistry -r myapp --yes` | Delete repo |
| `az acr build -r myregistry -t myapp:latest .` | Build & push from Dockerfile |

---

### Deployment & Bicep/Terraform

| Command | Purpose |
|---------|---------|
| `az deployment group create -g myRG --template-file main.bicep` | Deploy Bicep |
| `az deployment group what-if -g myRG -f main.bicep` | Preview (what-if) |
| `az deployment group show -g myRG -n <deployment-name>` | Show deployment |
| `az deployment group delete -g myRG -n <deployment-name>` | Undo a deployment |
| `az bicep build -f main.bicep` | Compile Bicep → ARM |
| `az bicep version` | Show Bicep CLI version |

---

### Common Global Flags

| Flag | Purpose |
|------|---------|
| `-o json \| table \| tsv \| yaml \| jsonc` | Output format |
| `--query "<JMESPath>"` | Filter output (e.g., `--query "[].name" -o tsv`) |
| `--verbose` | More detail |
| `--debug` | Full REST calls |
| `--only-show-errors` | Suppress info messages |
| `--no-wait` | Return immediately (long ops) |
| `--yes` | Skip confirmation prompts |
| `--help` | Show all parameters for a command |

---

### Useful Patterns

```bash
# Find any command
az find "storage container"
az find "aks upgrade"

# Get a specific property (scripting)
az storage account show -g myRG -n stprod001 --query primaryEndpoints.blob -o tsv

# Loop over all VMs and check status
az vm list -o tsv --query "[].name" | while read vm; do
  echo "$vm: $(az vm show -n $vm -g myRG --query powerState -o tsv)"
done

# Export resource to Bicep template
az group export -g myRG --template-file main.bicep

# Check CLI version & extensions
az version
az extension list
az extension add --name aks-preview
```

---

### Quick Reference: Command Group → Service

| Group | Service |
|-------|---------|
| `az account` | Subscription/tenant management |
| `az group` / `az resource` | Resource groups & generic resources |
| `az vm` / `az vmss` | Virtual Machines / Scale Sets |
| `az aks` | Azure Kubernetes Service |
| `az acr` | Container Registry |
| `az storage` | Blob, File, Queue, Table |
| `az network` | VNet, NSG, LB, App Gateway, Front Door, DNS |
| `az sql` | Azure SQL Database |
| `az cosmosdb` | Cosmos DB |
| `az keyvault` | Key Vault |
| `az monitor` | Log Analytics, metrics, alerts |
| `az ad` | Entra ID (users, groups, SPs) |
| `az role` | RBAC assignments |
| `az deployment` | ARM/Bicep deployments |
| `az functionapp` | Azure Functions |
| `az webapp` | App Service |
| `az servicebus` | Service Bus |
| `az eventgrid` | Event Grid |
| `az apim` | API Management |
| `az dev` | Azure DevOps (pipelines, repos) |
| `az bicep` | Bicep compiler |

