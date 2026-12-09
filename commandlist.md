## AWS CLI, Kubernetes, Terraform & Helm – Command Reference

---

## 1. AWS CLI

### Authentication & Configuration

```bash
# Configure credentials (interactive)
aws configure
aws configure --profile mycompany

# Verify identity
aws sts get-caller-identity
aws sts get-caller-identity --profile work

# Assume a role
aws sts assume-role --role-arn arn:aws:iam::123456789:role/MyRole --role-session-name session1

# Set region for a single command
aws s3 ls --region us-east-1
```

### S3

```bash
aws s3 ls                                        # List all buckets
aws s3 ls s3://my-bucket/ --recursive            # List objects
aws s3 mb s3://my-bucket                         # Create bucket
aws s3 rb s3://my-bucket --force                 # Delete bucket
aws s3 cp local.txt s3://my-bucket/              # Upload
aws s3 cp s3://my-bucket/file.txt ./             # Download
aws s3 sync ./folder s3://my-bucket/             # Sync folder
aws s3 sync ./folder s3://my-bucket/ --delete    # Sync + delete extras
aws s3 rm s3://my-bucket/file.txt                # Delete object
aws s3 ls s3://my-bucket/ --human-readable       # Human-readable sizes
```

### EC2

```bash
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --query 'Reservations[].Instances[].{ID:InstanceId,Type:InstanceType,IP:PublicIpAddress}' \
  --output table

aws ec2 run-instances --image-id ami-0c55b159cbfafe1f0 --instance-type t3.micro --count 1
aws ec2 start-instances --instance-ids i-0abcd1234
aws ec2 stop-instances --instance-ids i-0abcd1234
aws ec2 terminate-instances --instance-ids i-0abcd1234
aws ec2 describe-vpcs
aws ec2 describe-subnets
aws ec2 describe-security-groups
aws ec2 describe-volumes
```

### IAM

```bash
aws iam list-users --output table
aws iam list-roles
aws iam list-attached-user-policies --user-name alice
aws iam list-groups-for-user --user-name alice
aws iam create-user --user-name newuser
aws iam attach-user-policy --user-name alice --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text | base64 --decode
```

### Lambda

```bash
aws lambda list-functions --query 'Functions[].FunctionName' --output table
aws lambda invoke --function-name my-fn --payload '{"id":"42"}' output.json
aws lambda get-function --function-name my-fn
aws lambda update-function-code --function-name my-fn --zip-file fileb://deploy.zip
```

### CloudWatch / Logs

```bash
aws cloudwatch list-metrics --namespace AWS/EC2
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-0abcd \
  --start-time 2026-12-01T00:00:00Z --end-time 2026-12-09T00:00:00Z \
  --period 300 --statistics Average

aws logs tail /aws/lambda/my-fn --follow
aws logs describe-log-groups
```

### CloudFormation

```bash
aws cloudformation create-stack --stack-name my-stack --template-body file://template.yaml
aws cloudformation describe-stacks --stack-name my-stack
aws cloudformation delete-stack --stack-name my-stack
aws cloudformation deploy --template-file template.yaml --stack-name my-stack
```

### EKS / Containers

```bash
aws eks list-clusters
aws eks describe-cluster --name my-cluster
aws eks update-kubeconfig --name my-cluster
aws ecr get-login-password | docker login --username AWS --password-stdin 123456789.dkr.ecr.us-east-1.amazonaws.com
aws ecr describe-repositories
```

### VPC / Networking

```bash
aws ec2 describe-vpcs
aws ec2 describe-subnets
aws ec2 describe-route-tables
aws ec2 describe-internet-gateways
aws ec2 describe-nat-gateways
aws route53 list-hosted-zones
aws cloudfront list-distributions
```

### Global Flags

| Flag | Purpose |
|---|---|
| `--output json\|table\|text` | Output format |
| `--query 'jmespath'` | Filter response |
| `--region us-east-1` | Override region |
| `--profile work` | Use named profile |
| `--no-cli-pager` | Disable pager |
| `--cli-error-format yaml` | Structured errors |

---

## 2. Kubernetes (kubectl)

### Context & Namespace

```bash
kubectl cluster-info
kubectl config get-contexts
kubectl config use-context prod-eu
kubectl config current-context
kubectl config set-context --current --namespace=billing
kubectl get namespaces
kubectl create namespace my-ns
kubectl delete namespace my-ns
```

### Get / List / Describe

```bash
kubectl get pods
kubectl get pods -A                          # All namespaces
kubectl get pods -o wide                     # With node + IP
kubectl get pods -l app=web                  # By label
kubectl get pods -w                          # Watch live
kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'
kubectl get deployments
kubectl get services
kubectl get ingresses
kubectl get nodes
kubectl get configmaps
kubectl get secrets
kubectl describe pod <pod-name>
kubectl describe node <node-name>
kubectl describe deployment <name>
kubectl get events --sort-by='.lastTimestamp'
```

### Logs & Debug

```bash
kubectl logs <pod>
kubectl logs <pod> -c <container>            # Specific container
kubectl logs <pod> --previous                # Previous (crashed) container
kubectl logs <pod> --tail=100 --timestamps
kubectl logs <pod> --since=15m
kubectl logs deployment/<name> --all-pods
kubectl logs -l app=web --prefix --tail=50
kubectl logs <pod> --all-containers

# Debug
kubectl exec -it <pod> -- /bin/sh
kubectl port-forward <pod> 8080:80
kubectl debug <pod> -it --copy-to=<pod>-debug -- sh
kubectl debug node/<node> -it --image=busybox:1.28
kubectl top pods
kubectl top nodes
```

### Create / Apply / Delete

```bash
kubectl apply -f deployment.yaml
kubectl apply -f ./manifests/                # Directory
kubectl apply -f - < deployment.yaml         # From stdin
kubectl create -f resource.yaml
kubectl delete -f deployment.yaml
kubectl delete pod <pod-name>
kubectl delete deployment <name>
kubectl delete pods -l app=web
kubectl delete namespace my-ns --wait=false
```

### Scale & Update

```bash
kubectl scale deployment/<name> --replicas=5
kubectl set image deployment/<name> <container>=new-image:tag
kubectl set env deployment/<name> KEY=value
kubectl set resources deployment/<name> -c <container> --limits=memory=512Mi
kubectl patch deployment <name> -p '{"spec":{"replicas":3}}'
kubectl label pods <pod> team=payments --overwrite
kubectl annotate deployment/<name> note="v2"
```

### Rollout

```bash
kubectl rollout status deployment/<name>
kubectl rollout history deployment/<name>
kubectl rollout history deployment/<name> --revision=4
kubectl rollout undo deployment/<name>
kubectl rollout undo deployment/<name> --to-revision=3
kubectl rollout restart deployment/<name>
kubectl rollout pause deployment/<name>
kubectl rollout resume deployment/<name>
```

### RBAC & Auth

```bash
kubectl auth can-i get pods
kubectl auth can-i create deployments -n production
kubectl auth can-i --list --as=system:serviceaccount:my-ns:my-sa
kubectl create role pod-reader --verb=get,list,watch --resource=pods -n my-ns
kubectl create rolebinding my-binding --role=pod-reader --user=alice -n my-ns
kubectl create clusterrolebinding my-binding --clusterrole=admin --user=alice
```

### Context & Config

```bash
kubectl config view
kubectl config view --minify
kubectl config use-context <context>
kubectl config set-credentials <user> --token=<token>
```

---

## 3. Terraform

### Core Lifecycle

```bash
terraform init                    # Initialize (download providers/modules)
terraform init -upgrade           # Allow newer provider versions
terraform init -backend-config=prod.hcl
terraform init -reconfigure       # Reinitialize backend

terraform fmt                     # Format .tf files
terraform fmt -recursive          # Include subdirectories
terraform fmt -diff               # Show formatting changes

terraform validate                # Check config syntax (no state access)
terraform validate -json

terraform plan                    # Preview changes
terraform plan -out=tfplan        # Save plan to file
terraform plan -var="env=prod"
terraform plan -var-file="prod.tfvars"
terraform plan -target=azurerm_resource_group.main
terraform plan -destroy           # Preview destruction
terraform plan -refresh-only      # Show drift only

terraform apply                   # Apply (interactive)
terraform apply tfplan            # Apply saved plan (no prompt)
terraform apply -auto-approve     # Skip confirmation (CI)
terraform apply -var="env=prod"
terraform apply -replace=azurerm_resource_group.main

terraform destroy                 # Destroy all
terraform destroy -target=azurerm_resource_group.main
```

### State Management

```bash
terraform state list
terraform state show azurerm_resource_group.main
terraform state rm azurerm_resource_group.main
terraform state mv <src> <dst>
terraform state pull              # Download state as JSON
terraform state push <file>       # Upload state
terraform state replace-provider <old> <new>
terraform force-unlock <LOCK_ID>
```

### Workspace & Modules

```bash
terraform workspace list
terraform workspace new staging
terraform workspace select staging
terraform workspace delete staging

terraform get                     # Install remote modules
terraform get -update             # Update modules
terraform modules                 # Show declared modules
terraform providers               # Show required providers
```

### Other

```bash
terraform output                  # Show output values
terraform output vnet_id          # Show specific output
terraform show                    # Show current state
terraform show tfplan             # Show saved plan
terraform graph                   # Generate dependency graph (Graphviz)
terraform console                 # Interactive expression evaluator
terraform import <addr> <id>      # Import existing resource
terraform login                   # Authenticate with remote backend
terraform version
```

---

## 4. Helm (v4)

### Chart Management

```bash
helm create myapp                 # Scaffold new chart
helm package ./myapp              # Package into .tgz
helm lint ./myapp                 # Validate chart
helm template ./myapp             # Render locally (no cluster)
helm template ./myapp -f values-dev.yaml
helm show all ./myapp             # Inspect chart contents
helm show values ./myapp          # Show default values
helm show readme ./myapp
helm show chart ./myapp
```

### Repository Management

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add myrepo oci://ghcr.io/myorg/charts
helm repo list
helm repo update
helm repo remove bitnami
helm search repo nginx
helm search hub nginx             # Search Artifact Hub
```

### Install & Uninstall

```bash
helm install myapp bitnami/nginx
helm install myapp ./myapp
helm install myapp myapp-1.2.0.tgz
helm install myapp bitnami/nginx -n production
helm install myapp bitnami/nginx -f values-prod.yaml
helm install myapp bitnami/nginx --set replicaCount=3
helm install myapp bitnami/nginx --set-string image.tag="1.25"
helm install myapp bitnami/nginx --version 15.0.0
helm install myapp bitnami/nginx --dry-run --debug
helm install myapp bitnami/nginx --dry-run=server
helm install myapp bitnami/nginx --wait --timeout 5m
helm install myapp bitnami/nginx --create-namespace -n new-ns
helm install myapp oci://ghcr.io/myorg/myapp --version 1.2.0

helm uninstall myapp
helm uninstall myapp -n production
```

### Upgrade & Rollback

```bash
helm upgrade myapp bitnami/nginx
helm upgrade myapp bitnami/nginx -f values-prod.yaml
helm upgrade myapp bitnami/nginx --reuse-values --set replicas=5
helm upgrade --install myapp bitnami/nginx    # Install if new, upgrade if exists
helm upgrade myapp bitnami/nginx --atomic     # (Helm 4: --rollback-on-failure)
helm upgrade myapp bitnami/nginx --force-replace
helm upgrade myapp bitnami/nginx --server-side
helm upgrade myapp bitnami/nginx --history-max 10
helm upgrade myapp bitnami/nginx --cleanup-on-fail

helm rollback myapp 3
helm rollback myapp 3 --cleanup-on-fail
helm rollback myapp 3 --description "fix bug"
```

### Inspect Releases

```bash
helm list
helm list -A                        # All namespaces
helm list -n production
helm list --deployed
helm list --failed
helm list --pending
helm list --date

helm status myapp
helm history myapp
helm get all myapp
helm get values myapp
helm get manifest myapp
helm get notes myapp
helm get hooks myapp
```

### Dependencies

```bash
helm dependency list ./myapp
helm dependency build ./myapp
helm dependency update ./myapp
helm dependency show bitnami/nginx
```

### Registry (OCI)

```bash
helm registry login ghcr.io
helm registry logout ghcr.io
helm push ./myapp-1.0.0.tgz oci://ghcr.io/myorg/
helm pull oci://ghcr.io/myorg/myapp --version 1.0.0
helm pull oci://ghcr.io/myorg/myapp --untar
```

### Helm 4 vs Helm 3 Key Changes

| Helm 3 | Helm 4 |
|---|---|
| `--atomic` | `--rollback-on-failure` |
| `--force` | `--force-replace` |
| Client-side apply (3-way merge) | **Server-side apply** (default for new releases) |
| `helm registry login https://host/path` | `helm registry login host` |
| Go plugins | **WASM plugins** |
| kstatus-based watching | Built-in |

---

### Quick-Reference: Command Order

| Tool | Typical Flow |
|---|---|
| **Terraform** | `init` → `fmt` → `validate` → `plan` → `apply` → `destroy` |
| **Helm** | `repo add` → `lint` → `template` → `install` → `upgrade` → `rollback` → `uninstall` |
| **kubectl** | `get` → `describe` → `logs` → `exec` → `apply` → `rollout status` |
| **AWS CLI** | `sts get-caller-identity` → service-specific `describe` / `create` / `delete` |

