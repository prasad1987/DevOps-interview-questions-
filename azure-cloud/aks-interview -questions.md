# **Azure Kubernetes Service (AKS) – Interview Questions and Answers**

Below is a comprehensive, interview-oriented AKS preparation guide designed for **Senior Azure DevOps Engineer, Lead DevOps Engineer, Cloud Architect, and SRE roles**.

The answers focus on:

- AKS architecture and cluster design.
- Kubernetes administration and troubleshooting.
- AKS networking and security.
- Terraform-based AKS deployment.
- Helm and application deployment.
- Monitoring, logging, and autoscaling.
- High availability and disaster recovery.
- Real-time production scenarios.

I have included practical examples and commands so you can explain both the concepts and your hands-on experience during interviews.

# **1. AKS Architecture and Fundamentals**

[Kubernetes Alternatives for Container Orchestration | Wiz](https://images.openai.com/static-rsc-4/M6skERhob_-v-cA8gmPS1rIwECvVXA3xgAtj6D5QaKsjlNzKcXeJd_MnFj6p0sBkBSax9vaBJpDRpabvINHlMYvhqG1p2ij7hKQslVwd0Sc_VrQrv0lT1tJwYkyE3au6U6FuZlWYigCIQoNm4TT3mjUukLAkAVRV4jrrG0aAcQU?purpose=inline)

[AKS — Azure Kubernetes Service Overview | by Anoop L | Medium](https://images.openai.com/static-rsc-4/2DLFVBlT1W6gPf8ePUI_9Ei5QNySD7U6lYssKmF-6latJ5Zp_AfskgAYZK3mz0lftHQEVM5qmnqaK-jOnVc3hAdYueM1SVqbWtH-Yc5h-x0IA33hfFZo9GPqCWvpG33q8iFvAZ1RnUOpFojbp1rlCl6TZHpe3vfjE8ydbRcMdCI?purpose=inline)

[Architettura avanzata dei microservizi del servizio Azure Kubernetes - Azure Architecture Center | Microsoft Learn](https://images.openai.com/static-rsc-4/tHMCzNtf5YKNUXoJXE6lSbcA6gDMcpATPD2EIuLSapRUFvljI8hQQAtGoN62rzDMiogC5Rneq9FbqiGdoSsvt2zzByQ6BwRTkm0DuYD0TzpHQFkw1DWQM3Z8tEHhifT9KoJk5T51H8ndiJU_GEAAnfBMid7Ls866Sz3crzSPHKU?purpose=inline)

8

### **Q1. What is AKS? Explain its architecture.**

**Answer:**

Azure Kubernetes Service (AKS) is Microsoft's managed Kubernetes service used to deploy, manage, and scale containerized applications.

Microsoft manages the Kubernetes control plane, while we manage the worker nodes, workloads, networking configuration, security, and application deployment.

**Main AKS components:**

| Component          | Explanation                                                   |
| ------------------ | ------------------------------------------------------------- |
| API Server         | Entry point for Kubernetes cluster communication              |
| etcd               | Stores Kubernetes cluster state                               |
| Scheduler          | Assigns Pods to worker nodes                                  |
| Controller Manager | Maintains the desired cluster state                           |
| Worker Nodes       | Run application workloads                                     |
| kubelet            | Communicates between node and control plane                   |
| kube-proxy         | Implements Service networking, depending on network dataplane |
| Container Runtime  | Runs containers, typically containerd                         |
| CoreDNS            | Provides DNS resolution inside the cluster                    |

**How AKS works:**

1. Developer pushes code to Git.
2. CI pipeline builds the Docker image.
3. Image is pushed to Azure Container Registry (ACR).
4. CD pipeline deploys the application to AKS using Helm or Kubernetes manifests.
5. Kubernetes scheduler assigns Pods to available worker nodes.
6. Services and Ingress expose the application.
7. Azure Monitor and Prometheus monitor cluster health.

### **Q2. What is the difference between AKS and self-managed Kubernetes?**

| Feature          | AKS                          | Self-managed Kubernetes      |
| ---------------- | ---------------------------- | ---------------------------- |
| Control plane    | Microsoft managed            | Customer managed             |
| etcd management  | Microsoft managed            | Customer managed             |
| Worker nodes     | Customer manages             | Customer manages             |
| Cluster upgrades | Managed upgrade capabilities | Customer responsible         |
| Integration      | Native Azure integration     | Requires configuration       |
| Maintenance      | Reduced operational overhead | Higher operational overhead  |
| Scalability      | Azure integrations           | Manual or custom integration |

**Interview point:** I prefer AKS for enterprise workloads because it reduces control-plane operational overhead and integrates with Azure networking, identity, monitoring, security, and ACR.

### **Q3. What is the difference between System and User Node Pools?**

| System Node Pool                                | User Node Pool                                    |
| ----------------------------------------------- | ------------------------------------------------- |
| Runs critical Kubernetes system Pods            | Runs application workloads                        |
| Hosts CoreDNS and other system components       | Hosts business microservices                      |
| Must have Linux nodes                           | Can use supported Linux or Windows configurations |
| Should have sufficient capacity for system Pods | Scaled based on application demand                |

Example:

```
az aks nodepool add \
  --resource-group rg-prod \
  --cluster-name aks-prod \
  --name userpool \
  --mode User \
  --node-count 3 \
  --node-vm-size Standard_D4s_v5
```

**Best practice:** Keep system and application workloads separated, use multiple node pools for different workload requirements, and configure appropriate scaling.

### **Q4. What is the difference between Pod, Deployment, ReplicaSet, and StatefulSet?**

| Resource    | Purpose                                                       |
| ----------- | ------------------------------------------------------------- |
| Pod         | Smallest deployable Kubernetes unit                           |
| Deployment  | Manages stateless application releases                        |
| ReplicaSet  | Maintains the required number of Pod replicas                 |
| StatefulSet | Manages stateful workloads with stable identities and storage |
| DaemonSet   | Runs a Pod on each eligible node                              |
| Job         | Runs a task until completion                                  |
| CronJob     | Runs scheduled tasks                                          |

### **Q5. What happens when a worker node goes down?**

**Answer:**

1. Kubernetes detects node health issues through node status and heartbeat mechanisms.
2. Node becomes NotReady.
3. Kubernetes applies node-health taints.
4. Pods may be evicted after configured toleration periods.
5. Deployment/ReplicaSet controllers create replacement Pods.
6. Scheduler places replacement Pods on healthy nodes if resources are available.

**Important:** Recovery depends on available capacity, PodDisruptionBudgets, storage constraints, topology rules, and workload configuration. Stateful workloads may require additional recovery steps.

# **2. AKS Networking – Important Interview Questions**

[Plan Pod Networking for Azure Kubernetes Service (AKS) Workloads - Azure Kubernetes Service | Microsoft Learn](https://images.openai.com/static-rsc-4/6qwfYTPUtZdmBd9yoPx3ueeC4f4tpPLWVGYlk3yyapAfVNY2Ihdk6b-eYFFDuQp3mX4HYDNEbU43jwLpmbGMcfFlcOw-7saHIXom1ZRFKQRyVmEnYZvzEgYS4ZVQXpl6-SzfdzTvKs8UldQ_gTmrkmA9IE6CHgw-Lm9r0tWucIw?purpose=inline)

[TLS end to end with Azure Kubernetes services and an application gateway - Microsoft Q&A](https://images.openai.com/static-rsc-4/pUE9ojVTeCaiPEXDFfzhYNBk4gP1CZskl5ycHvN3zRaYJ9DGGksPbTvwleJPYFn7gbXmmYkyOVBAArLjybHtYKta6C80olGBBIR5fSBU5Rj4wS3sSepPoWgQPlY-TRTcmXU5YKvIC-XgynLzPt1BeQT6Nq7dgVD2HTgZglveYIk?purpose=inline)

[Plan Pod Networking for Azure Kubernetes Service (AKS) Workloads - Azure Kubernetes Service | Azure Docs](https://images.openai.com/static-rsc-4/i-WCS3h4UOVZzNNQa5uGxOItaGuyNiw87_JBQ1ZiB1yz1-VO4DnoJKWQmero9IT2EEIaa9ARLxKnARCYTTIXygfnEMYQE1Qglanx5hyOgymE-ijGdL24RhgFmoj1tx9mS0XDjYXuiIMbJFzZpyjXU4VGS6YMd5YFI_mpETdsdW8?purpose=inline)

11

### **Q6. Explain AKS networking architecture.**

AKS networking allows communication between:

- Pods.
- Nodes.
- Services.
- External applications.
- On-premises networks.
- Other Azure services.

Major networking components:

| Component      | Explanation                                                    |
| -------------- | -------------------------------------------------------------- |
| Azure CNI      | Assigns network addresses to Pods or uses overlay networking   |
| kubenet        | Legacy networking model with node-based addressing and routing |
| ClusterIP      | Internal service exposure                                      |
| NodePort       | Exposes service on a node port                                 |
| LoadBalancer   | Exposes service through an Azure Load Balancer                 |
| Ingress        | HTTP/HTTPS routing into cluster workloads                      |
| Network Policy | Controls Pod-to-Pod network communication                      |
| CoreDNS        | Internal DNS resolution                                        |

### **Q7. What is the difference between Azure CNI and kubenet?**

| Feature             | Azure CNI                                                 | kubenet                                  |
| ------------------- | --------------------------------------------------------- | ---------------------------------------- |
| Pod IP              | Azure VNet-integrated IP or overlay IP, depending on mode | Separate Pod address space               |
| Routing             | Native Azure networking or overlay                        | Route-table-based routing                |
| Network integration | Strong VNet integration                                   | More limited                             |
| IP planning         | Important for Pod subnet or overlay design                | Node subnet plus Pod CIDR                |
| Use case            | Enterprise and advanced networking requirements           | Legacy or simpler network configurations |

**Interview point:** For new AKS deployments, I would evaluate Azure CNI Overlay where direct Pod IP connectivity to the VNet is not required. For workloads requiring VNet-routable Pod IPs, I would evaluate Azure CNI Pod Subnet.

### **Q8. What is the difference between ClusterIP, NodePort, and LoadBalancer?**

| Service      | Explanation                         | Use case                                  |
| ------------ | ----------------------------------- | ----------------------------------------- |
| ClusterIP    | Internal cluster IP                 | Internal microservices                    |
| NodePort     | Exposes service on each node's port | Testing or specific external integrations |
| LoadBalancer | Provisions Azure Load Balancer      | External TCP/UDP traffic                  |

Example:

```
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  type: LoadBalancer
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 8080
```

### **Q9. What is Ingress in AKS?**

Ingress manages external HTTP/HTTPS traffic routing to internal Kubernetes Services.

Example architecture:

```
Internet
   |
Azure DNS
   |
Ingress Controller
   |
Kubernetes Service
   |
Frontend Pods
   |
Backend Service
   |
Backend Pods
```

Common options include:

- NGINX Ingress Controller.
- Application Gateway for Containers.
- Azure Application Gateway using supported integration approaches.

**Important:** The community ingress-nginx project was retired in March 2026. For new deployments, select a supported ingress solution and check Microsoft's current AKS migration guidance rather than building new production architecture around the retired controller.

### **Q10. What is the difference between Application Gateway and Azure Load Balancer?**

| Azure Load Balancer          | Application Gateway     |
| ---------------------------- | ----------------------- |
| Layer 4                      | Layer 7                 |
| TCP/UDP                      | HTTP/HTTPS              |
| IP/port-based routing        | Host/path-based routing |
| Network traffic distribution | Web application routing |
| No WAF                       | Supports WAF            |

### **Q11. What is a Private AKS Cluster?**

A private AKS cluster uses a private API server endpoint instead of exposing the Kubernetes API server publicly.

Benefits:

- Reduced public attack surface.
- Private connectivity to Kubernetes API.
- Better enterprise network isolation.
- Integration with Azure Private DNS and private networking.

**Scenario:** If an organization requires Kubernetes API access only from its corporate network, I would deploy private AKS and provide connectivity through VPN, ExpressRoute, or a secured jump host.

# **3. AKS Security – Lead-Level Questions**

### **Q12. How do you secure an AKS cluster?**

**Answer:**

I follow a defense-in-depth approach.

| Security Area      | Implementation                                    |
| ------------------ | ------------------------------------------------- |
| Identity           | Microsoft Entra ID integration                    |
| RBAC               | Kubernetes RBAC and Azure RBAC                    |
| Secrets            | Azure Key Vault                                   |
| Network            | Private AKS, Network Policies                     |
| Container Security | Image scanning and trusted images                 |
| Pod Security       | Pod Security Standards and restricted permissions |
| Access             | Least privilege                                   |
| Registry           | Private Azure Container Registry                  |
| Monitoring         | Microsoft Defender for Containers                 |
| Compliance         | Azure Policy                                      |
| Encryption         | Encryption at rest and TLS in transit             |

### **Q13. How do you integrate Azure Key Vault with AKS?**

Use the Secrets Store CSI Driver with the Azure Key Vault provider.

Architecture:

```
Azure Key Vault
      |
      |
Managed Identity / Workload Identity
      |
      |
Secrets Store CSI Driver
      |
      |
AKS Pod
      |
Application
```

Steps:

1. Create Azure Key Vault.
2. Enable AKS Workload Identity.
3. Create a Kubernetes ServiceAccount.
4. Configure federated identity credentials.
5. Grant the identity appropriate Key Vault permissions.
6. Deploy SecretProviderClass.
7. Mount secrets into the application Pod.

Example SecretProviderClass:

```
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: azure-secrets
spec:
  provider: azure
  parameters:
    keyvaultName: my-keyvault
    tenantId: "<tenant-id>"
    clientID: "<managed-identity-client-id>"
    objects: |
      array:
        - |
          objectName: db-password
          objectType: secret
```

**Interview point:** Prefer Workload Identity over storing service principal credentials in Kubernetes Secrets.

### **Q14. What is the difference between Azure RBAC and Kubernetes RBAC?**

| Azure RBAC                                    | Kubernetes RBAC                               |
| --------------------------------------------- | --------------------------------------------- |
| Controls access to Azure resources            | Controls access to Kubernetes API resources   |
| Managed through Azure                         | Managed through Kubernetes roles and bindings |
| Scope: subscription, resource group, resource | Scope: cluster or namespace                   |
| Example: AKS cluster access                   | Example: Pod create/delete permissions        |

### **Q15. What is Pod Security Context?**

Pod Security Context defines security settings for containers and Pods.

Example:

```
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  seccompProfile:
    type: RuntimeDefault
  allowPrivilegeEscalation: false
```

Other security controls include dropping Linux capabilities, using read-only root filesystems, and enforcing Pod Security Standards.

### **Q16. How do you implement network isolation between microservices?**

Use Kubernetes Network Policies.

Example:

```
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-policy
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

This restricts ingress to backend Pods from frontend Pods, subject to a network-policy-capable dataplane.

# **4. AKS Workload Management and Kubernetes**

### **Q17. What are Liveness, Readiness, and Startup Probes?**

These probes help Kubernetes determine application health.

| Probe     | Purpose                                          | Example                                    |
| --------- | ------------------------------------------------ | ------------------------------------------ |
| Liveness  | Checks whether the application is alive          | Restart unhealthy container                |
| Readiness | Checks whether application can receive traffic   | Remove Pod from Service endpoints          |
| Startup   | Checks whether application has completed startup | Delays other probes until startup succeeds |

Example:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: backend
          image: myacr.azurecr.io/backend:v1
          ports:
            - containerPort: 8080
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
            periodSeconds: 5
          startupProbe:
            httpGet:
              path: /health
              port: 8080
            failureThreshold: 30
            periodSeconds: 10
```

**Scenario:** Your application takes 3 minutes to start. What will you do?

Answer: Configure a startup probe with an appropriate failure threshold and period. This prevents liveness checks from restarting the application before it has finished initializing.

### **Q18. What are Requests and Limits in Kubernetes?**

| Parameter      | Explanation                                              |
| -------------- | -------------------------------------------------------- |
| CPU Request    | Minimum CPU resource used for scheduling decisions       |
| CPU Limit      | Maximum CPU usage enforced by the container runtime      |
| Memory Request | Memory resource considered during scheduling             |
| Memory Limit   | Memory usage limit; exceeding it can result in OOMKilled |

Example:

```
resources:
  requests:
    cpu: "250m"
    memory: "256Mi"
  limits:
    cpu: "1000m"
    memory: "1Gi"
```

**Interview point:**

- Requests help Kubernetes schedule Pods.
- CPU limits can cause throttling.
- Memory limits can cause OOMKilled containers.
- Resource settings should be based on actual workload utilization.

### **Q19. What is Horizontal Pod Autoscaler (HPA)?**

HPA automatically increases or decreases the number of Pod replicas based on metrics.

Example:

```
kubectl autoscale deployment backend \
  --cpu-percent=70 \
  --min=2 \
  --max=10
```

HPA can use CPU, memory, and custom or external metrics through supported metrics APIs.

Example:

- Normal traffic: 2 Pods.
- Increased traffic: 5 Pods.
- Peak traffic: 10 Pods.
- Traffic decreases: Pods scale down.

### **Q20. Explain Cluster Autoscaler and HPA.**

This is a very important interview question.

| HPA                       | Cluster Autoscaler                               |
| ------------------------- | ------------------------------------------------ |
| Scales Pods               | Scales worker nodes                              |
| Application-level scaling | Infrastructure-level scaling                     |
| Based on workload metrics | Based on unschedulable Pods and node utilization |
| Changes replica count     | Adds or removes nodes                            |

**Example:**

Suppose an application requires 15 Pods, but the existing AKS nodes have capacity for only 10 Pods.

1. HPA increases replicas to 15.
2. Five Pods remain Pending because of insufficient capacity.
3. Cluster Autoscaler identifies unschedulable Pods.
4. It adds worker nodes.
5. Scheduler places Pending Pods on new nodes.

### **Q21. What is KEDA in AKS?**

KEDA stands for Kubernetes Event-Driven Autoscaling.

It scales workloads based on external events and metrics.

Examples:

- Azure Service Bus queue length.
- Azure Storage Queue messages.
- Kafka consumer lag.
- Prometheus metrics.

**Scenario:** Your microservice consumes messages from Azure Service Bus. During peak hours, queue messages increase significantly.

I would integrate KEDA with AKS to scale the consumer deployment based on queue length instead of relying only on CPU utilization.

### **Q22. What are Taints, Tolerations, and Node Affinity?**

| Concept       | Explanation                                                     |
| ------------- | --------------------------------------------------------------- |
| Taint         | Prevents Pods from scheduling on a node unless they tolerate it |
| Toleration    | Allows a Pod to schedule on a tainted node                      |
| Node Affinity | Attracts or requires Pods to run on nodes with specific labels  |

Example taint:

```
kubectl taint nodes node1 workload=database:NoSchedule
```

Example toleration:

```
spec:
  tolerations:
    - key: "workload"
      operator: "Equal"
      value: "database"
      effect: "NoSchedule"
```

**Real-world use case:**

Separate workloads into different node pools:

- Production workloads.
- Monitoring workloads.
- GPU workloads.
- Memory-intensive workloads.

Use node affinity and taints/tolerations to control workload placement.

### **Q23. Explain rolling deployment in AKS.**

Rolling deployment gradually replaces old Pods with new Pods without requiring application downtime.

Example:

```
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

Explanation:

- `maxSurge: 1`: One additional Pod can be created during deployment.
- `maxUnavailable: 0`: Existing available Pods are not intentionally taken offline during the rollout.

Useful commands:

```
kubectl rollout status deployment/backend

kubectl rollout history deployment/backend

kubectl rollout undo deployment/backend
```

**Interview point:** For production deployments, I combine rolling updates with readiness probes, PodDisruptionBudgets, appropriate replica counts, and application-level backward compatibility.

### **Q24. What is a PodDisruptionBudget (PDB)?**

PDB ensures a minimum number of application Pods remain available during voluntary disruptions, such as node drains.

Example:

```
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: backend-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: backend
```

If an application has three replicas, at least two should remain available during voluntary disruptions.

**Important:** PDBs do not prevent involuntary failures, and they do not guarantee application availability if replicas are distributed poorly.

# **5. AKS Monitoring, Logging and Troubleshooting**

[Azure Kubernetes Service (AKS) with Prometheus and Grafana | by Jonathan | Medium](https://images.openai.com/static-rsc-4/YhLHuWl2mSDgyvKddSZuyH4dmiPA_HlWYBRzIwJUV-jrgjwhvoetHAOcwzG7zWO75EOOggvncHGHBx8lit-AAJ_XFO04N6xjaBe5TvkInDKf1PEd_xL1DcUFt00tY0C5RKPcJZ9EyeOrn2n0RQup9aRP8BLybRdQf0IuugEQLEE?purpose=inline)

[Container insights for AKS - KodeKloud](https://images.openai.com/static-rsc-4/yBR5qB5ZvmPIsUS3GCy2gKvP2eWVWmd_X7ENlLkNTu73RrVEdSXqcaG1RWFHPVFbZMkpFC45ultoiWydd-jVM5REGvE_0IwflY7b60kx64koEff0dA3AOEmVEuCDS2Ur-W1CYD_aiyj5zFVbJet6L036X8u4SFFcQA25KvjslQQ?purpose=inline)

[Kubernetes / Views / Nodes | Grafana Labs](https://images.openai.com/static-rsc-4/pu6749sI3oTqMMWZvYorOOcvjbT6y__K4XB_G1f29Y7Ws9UDur8A943fLqHyWKoX4F9dydxhuN9qFm0dJuePz7EcFcFHft0-2ivJXcdoD18CYDJJsxUoc2oHBbwIswMBMachB4yE-HVqfLqqI2Qz9jKkeS9kSdnKzY6RjaClPQ0?purpose=inline)

10

### **Q25. How do you monitor AKS?**

I generally implement monitoring at four levels.

| Monitoring Layer | Tools                                | Parameters                          |
| ---------------- | ------------------------------------ | ----------------------------------- |
| Infrastructure   | Azure Monitor                        | CPU, memory, node status            |
| Kubernetes       | Prometheus                           | Pod health, API metrics             |
| Visualization    | Grafana                              | Dashboards and alerts               |
| Logging          | Container Insights / Log Analytics   | Container logs and events           |
| Application      | Application Insights / OpenTelemetry | Request latency, errors, traces     |
| Security         | Defender for Cloud                   | Vulnerability and security findings |

**AKS monitoring architecture:**

```
                AKS Cluster
                    |
       +------------+------------+
       |            |            |
     Nodes         Pods       Kubernetes
       |            |           Events
       +------------+------------+
                    |
              Azure Monitor
                    |
          +---------+---------+
          |                   |
      Prometheus         Log Analytics
          |                   |
        Grafana          Container Logs
          |
      Dashboards
          |
      Alert Rules
```

### **Q26. What is Azure Monitor for Containers?**

Container Insights is an Azure Monitor capability that collects Kubernetes cluster performance and diagnostic data.

It helps monitor:

- Node CPU and memory.
- Pod CPU and memory.
- Container logs.
- Kubernetes events.
- Node and Pod health.

### **Q27. How do you integrate Prometheus and Grafana with AKS?**

**Answer:**

I use Azure Monitor managed service for Prometheus and Azure Managed Grafana.

Implementation steps:

1. Enable managed Prometheus metrics collection.
2. Configure the AKS monitoring add-on.
3. Create or connect Azure Managed Grafana.
4. Configure the Prometheus data source.
5. Import Kubernetes dashboards.
6. Configure alerts for CPU, memory, Pod restarts, and node availability.

Example enabling monitoring:

```
az aks update \
  --resource-group rg-prod \
  --name aks-prod \
  --enable-azure-monitor-metrics
```

### **Q28. A Pod is in CrashLoopBackOff. How will you troubleshoot?**

**Answer:**

I follow a systematic troubleshooting approach.

Step 1: Check Pod status.

```
kubectl get pods -n production
```

Step 2: Describe Pod.

```
kubectl describe pod backend-xxx -n production
```

Step 3: Check application logs.

```
kubectl logs backend-xxx -n production
```

Step 4: Check previous container logs.

```
kubectl logs backend-xxx -n production --previous
```

Step 5: Check events.

```
kubectl get events -n production --sort-by=.lastTimestamp
```

Possible root causes:

- Application startup failure.
- Incorrect environment variables.
- Missing ConfigMap or Secret.
- Database connectivity issues.
- Incorrect container command.
- Liveness probe failures.
- Memory limit exceeded.

**Interview answer:** I would identify the actual failure from events and previous container logs before changing resource limits or restarting Pods.

### **Q29. A Pod is stuck in Pending state. What will you check?**

```
kubectl get pods -o wide -n production

kubectl describe pod backend-xxx -n production

kubectl get nodes

kubectl describe nodes
```

Possible reasons:

1. Insufficient CPU or memory.
2. Node selector mismatch.
3. Taints and tolerations mismatch.
4. PVC not bound.
5. Node pool has reached its scaling limit.
6. Resource quota exceeded.
7. Pod topology constraints cannot be satisfied.

### **Q30. A Pod is Running but the application is not accessible. How will you troubleshoot?**

I follow the traffic path:

```
Client
  |
Load Balancer / Ingress
  |
Ingress Controller
  |
Kubernetes Service
  |
Service Endpoints
  |
Pod
  |
Application Port
```

Commands:

```
kubectl get svc -n production

kubectl get ingress -n production

kubectl get endpoints backend-service -n production

kubectl get pods -o wide -n production

kubectl describe svc backend-service -n production

kubectl logs backend-xxx -n production
```

I verify:

- Service selector matches Pod labels.
- Service targetPort matches the container port.
- Pod readiness probe succeeds.
- Network Policy allows traffic.
- Ingress routing and DNS are correct.
- TLS certificate is valid.
- Application listens on the expected interface and port.

### **Q31. How do you troubleshoot ImagePullBackOff?**

Possible reasons:

- Incorrect image name or tag.
- ACR authentication issue.
- Missing image.
- Network connectivity issue.
- Missing image pull credentials.

Commands:

```
kubectl describe pod backend-xxx

az aks check-acr \
  --resource-group rg-prod \
  --name aks-prod \
  --acr myacr.azurecr.io
```

For an AKS cluster using managed identity, verify that the cluster's kubelet identity has the required `AcrPull` permission or the appropriate registry access role.

### **Q32. How do you troubleshoot high CPU and memory usage in AKS?**

My approach:

1. Identify affected nodes and Pods.
2. Check resource utilization.
3. Check application logs.
4. Review CPU throttling and memory limits.
5. Inspect traffic patterns.
6. Check memory leaks or application inefficiencies.
7. Review HPA configuration.
8. Scale workloads or node pools if justified.

Commands:

```
kubectl top nodes

kubectl top pods -A

kubectl describe pod backend-xxx

kubectl get hpa -A
```

I also review historical metrics in Grafana and Azure Monitor to distinguish temporary spikes from sustained resource consumption.

# **6. AKS Upgrades, High Availability and Disaster Recovery**

### **Q33. How do you upgrade an AKS cluster?**

AKS upgrades generally involve two areas:

1. Kubernetes control-plane version.
2. Worker node-pool version.

**My production upgrade strategy:**

1. Check Kubernetes version compatibility.
2. Review deprecated APIs.
3. Validate application compatibility.
4. Upgrade non-production first.
5. Configure maintenance windows.
6. Verify sufficient node capacity.
7. Check PodDisruptionBudgets.
8. Upgrade the control plane.
9. Upgrade node pools using an appropriate surge strategy.
10. Validate application health after upgrade.

Commands:

```
az aks get-upgrades \
  --resource-group rg-prod \
  --name aks-prod
```

Upgrade cluster:

```
az aks upgrade \
  --resource-group rg-prod \
  --name aks-prod \
  --kubernetes-version <supported-version>
```

Check node pools:

```
az aks nodepool list \
  --resource-group rg-prod \
  --cluster-name aks-prod \
  -o table
```

**Lead-level point:** I would use staged upgrades, release gates, pre-upgrade validation, and rollback/recovery planning. Kubernetes upgrades are not simply application deployments; a control-plane downgrade is generally not supported, so recovery needs careful planning.

### **Q34. How do you achieve high availability in AKS?**

I implement HA at multiple layers.

| Layer         | HA Implementation                                |
| ------------- | ------------------------------------------------ |
| Control Plane | AKS-managed highly available control plane       |
| Worker Nodes  | Multiple nodes across availability zones         |
| Application   | Multiple Pod replicas                            |
| Scheduling    | Pod anti-affinity and topology spread            |
| Traffic       | Azure Load Balancer / supported Ingress          |
| Storage       | Appropriate zone-redundant or replicated storage |
| Database      | Azure SQL HA / other suitable database HA        |
| Monitoring    | Alerts and health checks                         |

Example topology spread:

```
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app: backend
```

This distributes matching Pods across availability zones, provided the cluster has eligible nodes in those zones.

### **Q35. How do you implement AKS disaster recovery?**

**Answer:**

For mission-critical applications, I would consider a multi-region AKS architecture.

[Mission-critical architecture on Azure - Azure Architecture Center | Microsoft Learn](https://images.openai.com/static-rsc-4/IQ-gkUY7nbI_AfNNK2Q4ICacIzzplWZTIiQ5Hy719Ui5NYCiV_GwrEURB2k5zG-dc_7K_baRXamzXqu8p2KqYqFptlBjq6dr4CyzL1c0V43VTYkN3lGYOL6G5ep6IgD5z-SdYOXl1HqrpPJYNxyUyqVAoUjlPY9myR9OKxGy8Gk?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-sg/azure/architecture/reference-architectures/containers/aks-mission-critical/mission-critical-intro?utm_source=chatgpt.com)

Example:

```
                 Users
                   |
              Azure Front Door
                   |
          +--------+--------+
          |                 |
     Primary Region     DR Region
          |                 |
       AKS-01             AKS-02
          |                 |
       ACR Images       ACR Images
          |                 |
       Database <----> Database
          |                 |
      Monitoring        Monitoring
```

Important components:

- Separate AKS clusters in primary and DR regions.
- Replicated container images and configuration.
- Database replication.
- Persistent volume backup and recovery.
- DNS or Front Door traffic failover.
- Infrastructure provisioning through Terraform.
- Tested recovery procedures.

**RPO and RTO:**

- RPO: Maximum acceptable data loss measured in time.
- RTO: Maximum acceptable service recovery time.

Example: If RPO is 15 minutes and RTO is 1 hour, the DR architecture must support those targets through appropriate database replication, infrastructure readiness, and tested failover procedures.

### **Q36. How do you perform backup and restore for AKS?**

I consider two categories:

**1. Kubernetes resources**

- Deployments.
- Services.
- ConfigMaps.
- Secrets.
- RBAC.
- Persistent volume claims and related metadata.

**2. Persistent data**

- Persistent volume contents.
- Database backups.
- Application-specific data.

Azure Backup for AKS can provide backup and restore capabilities for supported cluster resources and persistent volumes.

I would validate the backup configuration, supported storage scenarios, recovery location, retention, and actual restore procedures.

**Important:** A Kubernetes manifest backup alone does not back up application data stored on persistent volumes or external databases.

# **7. AKS with Terraform – Infrastructure as Code**

This section is particularly important for Lead DevOps and Cloud Architect interviews.

### **Q37. How do you create an AKS cluster using Terraform?**

A typical Terraform implementation includes:

1. Resource Group.
2. Virtual Network.
3. Subnets.
4. Azure Container Registry.
5. AKS Cluster.
6. Node Pools.
7. Managed Identity.
8. Log Analytics.
9. Azure Monitor integration.

Example Terraform configuration:

```

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = "rg-aks-prod"
  location = "Central India"
}

resource "azurerm_virtual_network" "vnet" {
  name                = "aks-vnet"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}

resource "azurerm_subnet" "aks" {
  name                 = "aks-subnet"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}

resource "azurerm_kubernetes_cluster" "aks" {
  name                = "aks-prod"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  dns_prefix          = "aks-prod"

  default_node_pool {
    name           = "system"
    node_count     = 2
    vm_size        = "Standard_D4s_v5"
    vnet_subnet_id = azurerm_subnet.aks.id
  }

  identity {
    type = "SystemAssigned"
  }

  network_profile {
    network_plugin    = "azure"
    network_plugin_mode = "overlay"
    load_balancer_sku = "standard"
  }

  tags = {
    Environment = "Production"
    ManagedBy   = "Terraform"
  }
}

output "aks_name" {
  value = azurerm_kubernetes_cluster.aks.name
}

```

Illustrative configuration. Validate provider version, subnet sizing, identity permissions, monitoring, and network settings against your target environment before deployment.

### **Q38. How do you create multiple node pools using Terraform?**

Use `azurerm_kubernetes_cluster_node_pool`.

```

resource "azurerm_kubernetes_cluster_node_pool" "user" {
  name                  = "userpool"
  kubernetes_cluster_id = azurerm_kubernetes_cluster.aks.id

  vm_size              = "Standard_D4s_v5"
  mode                 = "User"
  auto_scaling_enabled = true

  min_count = 2
  max_count = 10

  node_labels = {
    workload = "application"
  }

  tags = {
    Environment = "Production"
  }
}

```

**Interview explanation:**

I use multiple node pools to isolate different workload types, such as system services, general microservices, memory-intensive applications, and GPU-based workloads.

### **Q39. How do you manage AKS using Terraform modules?**

Recommended repository structure:

```
azure-aks-platform/
│
├── modules/
│   ├── networking/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── aks/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── acr/
│   ├── monitoring/
│   └── keyvault/
│
├── environments/
│   ├── dev/
│   ├── staging/
│   └── production/
│
└── README.md
```

Example module invocation:

```
module "aks" {
  source = "../../modules/aks"

  cluster_name  = "aks-prod"
  location      = "Central India"
  resource_group = "rg-prod"

  node_count = 3
  vm_size    = "Standard_D4s_v5"
}
```

**Lead-level explanation:**

I maintain reusable Terraform modules and separate environment configurations. I use remote state in Azure Storage, state locking, version-controlled module releases, and CI/CD approvals for production infrastructure changes.

### **Q40. How do you manage Terraform state for AKS?**

I use Azure Storage Account as a remote backend.

```
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "stterraformprod"
    container_name       = "tfstate"
    key                  = "aks/production.tfstate"
  }
}
```

Important practices:

- Enable storage versioning and appropriate recovery protection.
- Restrict access using Microsoft Entra ID and least privilege.
- Use state locking.
- Separate state files by environment or platform boundary.
- Avoid committing state files to Git.
- Protect state because it can contain sensitive values.

### **Q41. How do you deploy applications to AKS using Terraform?**

There are two common approaches:

**Approach 1:** Terraform provisions AKS infrastructure, while Jenkins or Azure DevOps deploys applications using Helm.

**Approach 2:** Terraform uses the Helm provider or Kubernetes provider to manage selected Kubernetes resources.

My preferred enterprise approach is to separate infrastructure provisioning from application deployment. This reduces coupling between cluster lifecycle management and frequent application releases.

# **8. Helm and AKS Deployment**

### **Q42. What is Helm?**

Helm is a Kubernetes package manager. It helps package, configure, version, and deploy Kubernetes applications.

Important Helm concepts:

| Concept     | Explanation                             |
| ----------- | --------------------------------------- |
| Chart       | Package containing Kubernetes templates |
| Release     | Installed instance of a chart           |
| values.yaml | Default configuration                   |
| Templates   | Kubernetes manifest templates           |
| Chart.yaml  | Chart metadata                          |
| Repository  | Stores Helm charts                      |

### **Q43. How do you deploy an application using Helm?**

```
helm create backend
```

Update `values.yaml`:

```
replicaCount: 3

image:
  repository: myacr.azurecr.io/backend
  tag: v1

service:
  type: ClusterIP
  port: 80

resources:
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    cpu: 1000m
    memory: 1Gi
```

Deploy:

```
helm install backend ./backend \
  --namespace production \
  --create-namespace
```

Upgrade:

```
helm upgrade backend ./backend \
  -n production \
  --set image.tag=v2
```

Rollback:

```
helm rollback backend 1 -n production
```

### **Q44. How do you maintain separate configurations for Dev, QA, and Production?**

Use environment-specific values files.

```
backend-chart/
├── Chart.yaml
├── values.yaml
├── values-dev.yaml
├── values-qa.yaml
├── values-prod.yaml
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    └── ingress.yaml
```

Deploy production:

```
helm upgrade --install backend ./backend-chart \
  -n production \
  -f values-prod.yaml
```

This allows the same chart to be reused across environments with different replicas, resources, image versions, and environment variables.

# **9. CI/CD Pipeline with AKS**

### **Q45. Explain an end-to-end CI/CD pipeline for AKS.**

[Canalización de CI/CD de microservicios en Kubernetes con Azure DevOps y Helm - Azure Architecture Center | Microsoft Learn](https://images.openai.com/static-rsc-4/Oe8wzipd2eaDHqZvvAUcycDByv910QrAEIQ9zXq5A12eqHG2FJ2-TI3ouu22KS6filh7xJBk9htA02FYduTq4s9f--TmkQbQrJGUok0gCF4hzxME8anJ2nWCb5G42KiuKBxsXPxoJnPGZy8dIsau0xWaupN_cx6EdxbxI6bOq2w?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/es-es/azure/architecture/microservices/ci-cd-kubernetes?utm_source=chatgpt.com)

**Interview answer:**

I design CI/CD pipelines with separate build, security validation, and deployment stages.

```
Developer
    |
    v
Git Repository
    |
    v
CI Pipeline
    |
    +--> Unit Tests
    |
    +--> Code Quality / SAST
    |
    +--> Docker Build
    |
    +--> Image Vulnerability Scan
    |
    v
Azure Container Registry
    |
    v
CD Pipeline
    |
    +--> Helm Validation
    |
    +--> Deploy to DEV
    |
    +--> Integration Tests
    |
    +--> Approval
    |
    +--> Deploy to QA
    |
    +--> Production Approval
    |
    v
Deploy to AKS
    |
    v
Health Checks and Monitoring
```

**Important security practices:**

- Use workload identity or managed identity where supported.
- Avoid storing passwords in pipeline variables.
- Scan container images.
- Use immutable image tags or digests.
- Apply RBAC to deployment identities.
- Use environment approvals.
- Maintain deployment audit trails.

### **Q46. How do you connect Azure DevOps or Jenkins to AKS?**

I use an appropriately scoped deployment identity.

Typical steps:

1. Create or configure a Microsoft Entra workload identity or managed identity.
2. Grant the identity required AKS access.
3. Configure the pipeline authentication.
4. Obtain cluster credentials or use the appropriate AKS deployment integration.
5. Deploy using Helm or kubectl.
6. Verify rollout status.

Example:

```
az aks get-credentials \
  --resource-group rg-prod \
  --name aks-prod

kubectl get nodes

helm upgrade --install backend ./helm-chart \
  -n production \
  --create-namespace
```

For production, I avoid granting broad cluster-admin access to the CI/CD service identity.

### **Q47. How do you implement blue-green deployment in AKS?**

Blue-green deployment maintains two application environments:

- Blue: Current production version.
- Green: New version.

Process:

1. Blue serves production traffic.
2. Deploy new version to Green.
3. Validate Green through testing.
4. Switch Service or Ingress routing to Green.
5. Monitor the application.
6. Switch back to Blue if problems occur.

**Benefit:** Fast traffic switching and easier application rollback, provided the application and data changes are backward compatible.

### **Q48. What is Canary deployment?**

Canary deployment gradually releases a new version to a small percentage of users.

Example:

- 90% traffic to v1.
- 10% traffic to v2.
- Monitor error rates and latency.
- Increase v2 traffic progressively.
- Roll back if the new version causes issues.

Canary deployments can be implemented using a suitable ingress controller, service mesh, or progressive delivery platform.

# **10. Real-Time AKS Scenario-Based Interview Questions**

These questions are especially important for Lead DevOps Engineer and Cloud Infrastructure Lead interviews.

### **Q49. Your AKS application is experiencing downtime during deployment. How will you fix it?**

**Answer:**

I would investigate the deployment strategy and application availability configuration.

My approach:

1. Check the number of application replicas.
2. Verify readiness and liveness probes.
3. Configure rolling updates with `maxUnavailable: 0`.
4. Configure PodDisruptionBudget.
5. Use topology spread constraints or Pod anti-affinity.
6. Verify sufficient node capacity.
7. Ensure the application supports graceful shutdown.
8. Validate deployment through health checks.

I would also consider blue-green or canary deployment for critical applications.

### **Q50. Your AKS cluster is running out of IP addresses. How will you resolve it?**

**Answer:**

First, I would identify the networking model being used.

For Azure CNI, I would check:

- Node subnet availability.
- Pod subnet availability, if using Azure CNI Pod Subnet.
- Pod CIDR sizing for Overlay.
- Maximum Pods per node.
- Current node pool scaling requirements.

Possible solutions:

1. Expand or redesign the subnet address allocation where possible.
2. Use Azure CNI Overlay if direct VNet Pod IP connectivity is unnecessary.
3. Use a dedicated Pod subnet with Azure CNI Pod Subnet where appropriate.
4. Review maximum Pods per node.
5. Plan sufficient address capacity for future scaling.

**Important:** IP planning should be done before deploying AKS, especially in enterprise hub-and-spoke architectures.

### **Q51. Your AKS application cannot connect to Azure SQL Database. How will you troubleshoot?**

**Answer:**

I would troubleshoot layer by layer.

| Layer            | Validation                                            |
| ---------------- | ----------------------------------------------------- |
| DNS              | Verify database hostname resolution                   |
| Network          | Verify VNet integration and routing                   |
| Firewall         | Check database firewall rules                         |
| Private Endpoint | Verify private DNS resolution                         |
| Identity         | Check managed identity permissions                    |
| Authentication   | Validate database credentials or Entra authentication |
| Application      | Check connection strings and logs                     |
| Kubernetes       | Check Network Policies and Pod connectivity           |

Useful commands:

```
kubectl exec -it backend-pod -- sh

nslookup mydb.database.windows.net

nc -zv mydb.database.windows.net 1433
```

I would also verify that the application is using the correct private endpoint hostname and that DNS resolves to the expected private IP.

### **Q52. How do you handle a production AKS node failure?**

**Answer:**

1\. Identify the affected node.

```
kubectl get nodes
```

2\. Check node conditions.

```
kubectl describe node <node-name>
```

3\. Check affected Pods.

```
kubectl get pods -A -o wide
```

4. Check whether replicas are available on healthy nodes.
5. Review node pool health and autoscaler events.
6. If necessary, cordon and drain the node when it is safe to do so.
7. Replace or repair the unhealthy node.
8. Verify application health and traffic.

For critical applications, I ensure workloads are spread across availability zones and have enough spare capacity.

### **Q53. How do you design a production AKS platform for 10–12 development teams?**

**Answer:**

I would design a standardized enterprise AKS platform with centralized governance and controlled team-level access.

[Architettura avanzata dei microservizi del servizio Azure Kubernetes - Azure Architecture Center | Microsoft Learn](https://images.openai.com/static-rsc-4/tHMCzNtf5YKNUXoJXE6lSbcA6gDMcpATPD2EIuLSapRUFvljI8hQQAtGoN62rzDMiogC5Rneq9FbqiGdoSsvt2zzByQ6BwRTkm0DuYD0TzpHQFkw1DWQM3Z8tEHhifT9KoJk5T51H8ndiJU_GEAAnfBMid7Ls866Sz3crzSPHKU?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/it-it/azure/architecture/reference-architectures/containers/aks-microservices/aks-microservices-advanced?utm_source=chatgpt.com)

My architecture would include:

| Area           | Proposed Implementation                  |
| -------------- | ---------------------------------------- |
| Landing Zone   | Azure Landing Zone architecture          |
| Networking     | Hub and Spoke                            |
| Kubernetes     | AKS cluster with separate node pools     |
| Team Isolation | Namespace-based isolation                |
| Access         | Microsoft Entra ID and Kubernetes RBAC   |
| Security       | Azure Policy and Defender for Containers |
| Secrets        | Azure Key Vault                          |
| Registry       | Azure Container Registry                 |
| IaC            | Terraform modules                        |
| CI/CD          | Jenkins or Azure DevOps                  |
| Deployment     | Helm                                     |
| Monitoring     | Azure Monitor, Prometheus, Grafana       |
| Logging        | Log Analytics                            |
| Autoscaling    | HPA, KEDA, Cluster Autoscaler            |

**How would I manage multiple teams?**

- Create separate namespaces for teams or applications.
- Apply ResourceQuotas and LimitRanges.
- Configure team-specific RBAC.
- Implement Network Policies.
- Standardize Helm charts.
- Maintain reusable CI/CD templates.
- Use centralized monitoring and alerting.
- Apply governance through Azure Policy.

**Lead-level point:** I would evaluate whether teams should share a cluster or use separate clusters based on security boundaries, regulatory requirements, workload criticality, blast radius, and operational cost. Namespace separation alone is not a complete security boundary.

### **Q54. How would you reduce AKS infrastructure costs?**

**Answer:**

I would approach cost optimization in several areas.

| Area            | Optimization                                          |
| --------------- | ----------------------------------------------------- |
| Compute         | Right-size VM SKUs                                    |
| Node Pools      | Separate workload types                               |
| Autoscaling     | Enable Cluster Autoscaler                             |
| Pods            | Configure HPA and KEDA                                |
| Requests/Limits | Remove excessive resource allocation                  |
| Storage         | Right-size persistent volumes                         |
| Logging         | Optimize retention and ingestion                      |
| Non-production  | Schedule shutdown where suitable                      |
| Capacity        | Consider Spot node pools for fault-tolerant workloads |
| Architecture    | Avoid unnecessary overprovisioning                    |

I would monitor cost using Azure Cost Management and correlate infrastructure costs with teams and workloads using tags and Kubernetes allocation data.

### **Q55. How would you migrate an application from Azure VMs to AKS?**

**Answer:**

I would follow a phased migration approach.

1. Assess existing application architecture.
2. Identify application dependencies.
3. Containerize the application using Docker.
4. Create Dockerfiles and Kubernetes manifests.
5. Push images to ACR.
6. Create AKS infrastructure using Terraform.
7. Configure networking, identity, and secrets.
8. Deploy applications using Helm.
9. Configure monitoring and logging.
10. Perform performance and security testing.
11. Run pilot workloads.
12. Gradually shift production traffic.

I would not migrate every application immediately. I would prioritize stateless microservices first and separately assess databases, stateful applications, and applications with OS-level dependencies.

# **11. Important AKS Commands for Practical Interviews**

Keep this command reference handy for hands-on interview rounds.

| Requirement             | Command                                                                  |
| ----------------------- | ------------------------------------------------------------------------ |
| Get cluster credentials | `az aks get-credentials -g rg-prod -n aks-prod`                          |
| List nodes              | `kubectl get nodes -o wide`                                              |
| List Pods               | `kubectl get pods -A`                                                    |
| Describe Pod            | `kubectl describe pod POD_NAME`                                          |
| View logs               | `kubectl logs POD_NAME`                                                  |
| Previous logs           | `kubectl logs POD_NAME --previous`                                       |
| Execute into Pod        | `kubectl exec -it POD_NAME -- sh`                                        |
| Check Services          | `kubectl get svc -A`                                                     |
| Check Ingress           | `kubectl get ingress -A`                                                 |
| Check namespaces        | `kubectl get ns`                                                         |
| Check deployments       | `kubectl get deployments -A`                                             |
| Check HPA               | `kubectl get hpa -A`                                                     |
| Check resource usage    | `kubectl top nodes`                                                      |
| Check Pod usage         | `kubectl top pods -A`                                                    |
| Scale deployment        | `kubectl scale deployment backend --replicas=5`                          |
| Update image            | `kubectl set image deployment/backend backend=acr.azurecr.io/backend:v2` |
| Rollback deployment     | `kubectl rollout undo deployment/backend`                                |
| Check events            | `kubectl get events -A --sort-by=.lastTimestamp`                         |
| Port forward            | `kubectl port-forward svc/backend 8080:80`                               |
| Drain node              | `kubectl drain NODE_NAME --ignore-daemonsets`                            |
| Cordon node             | `kubectl cordon NODE_NAME`                                               |
| Uncordon node           | `kubectl uncordon NODE_NAME`                                             |

# **12. AKS Interview Revision Priority**

For a Lead DevOps / Azure Cloud Architect interview, I recommend the following preparation order.

**Priority 1 – Must prepare**

Very important

- AKS architecture and components.
- Azure CNI, kubenet, and Overlay networking.
- Node pools and autoscaling.
- Ingress, Services, and Load Balancers.
- RBAC, Managed Identity, Workload Identity.
- Key Vault integration.
- Pod troubleshooting.
- HPA, Cluster Autoscaler, and KEDA.

**Priority 2 – Lead-level preparation**

High importance

- AKS HA and multi-region DR.
- AKS upgrades.
- Terraform AKS modules.
- Helm deployments.
- Azure Monitor, Prometheus, and Grafana.
- Network Policies.
- Production incident management.
- CI/CD architecture.

**Priority 3 – Advanced topics**

Additional expertise

- Service mesh (Istio).
- GitOps using Argo CD.
- KEDA event-driven scaling.
- Policy as Code.
- Container supply-chain security.
- Progressive delivery.
- Multi-cluster management.
- FinOps and capacity optimization.

## **13. Practical Hands-on Exercises**

I would strongly recommend completing these exercises rather than preparing only theoretical answers.

| No. | Practical exercise                | Expected outcome               |
| --- | --------------------------------- | ------------------------------ |
| 1   | Create AKS using Terraform        | Infrastructure provisioning    |
| 2   | Create system and user node pools | Workload isolation             |
| 3   | Push Docker image to ACR          | Registry integration           |
| 4   | Deploy Nginx using Helm           | Application deployment         |
| 5   | Configure Ingress and TLS         | External application access    |
| 6   | Integrate Key Vault               | Secure secrets                 |
| 7   | Configure HPA                     | Pod autoscaling                |
| 8   | Configure Cluster Autoscaler      | Node autoscaling               |
| 9   | Configure Prometheus and Grafana  | Monitoring                     |
| 10  | Configure Network Policies        | Network isolation              |
| 11  | Perform rolling upgrade           | Zero/minimal downtime strategy |
| 12  | Configure backup and restore      | Disaster recovery              |

## **14. Suggested AKS Production Architecture**

[Reference Architecture for Highly Available Multi-Region Azure Kubernetes Service (AKS) | Microsoft Community Hub](https://images.openai.com/static-rsc-4/JzvNACEQU1-nrJRtq7gzmLFgCwNqchcP6pixht2GXTa9D52XwvCEYBW2rWGsGgqTr4EgH0fH5Z_0bZTlxBTp83Ha7yQSSDo5WuECjGwEEMFCYSljAjkPCNlbJfvoCefR3shZjTDbVLxau9N7Q92FeupOpMh9E_KG1SQreL-5zeA?purpose=inline)

[techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/azurearchitectureblog/reference-architecture-for-highly-available-multi-region-azure-kubernetes-servic/4490479/replies/4492948?utm_source=chatgpt.com)

For an enterprise microservices platform, I would explain the architecture as follows:

1. **Traffic management:** Azure Front Door provides global entry and routing.
2. **Network security:** Hub-and-spoke networking with Azure Firewall and private connectivity.
3. **Application entry:** Supported ingress solution routes traffic to AKS Services.
4. **Compute:** AKS cluster distributed across availability zones.
5. **Workload isolation:** Separate system and user node pools.
6. **Container registry:** ACR stores container images.
7. **Secrets:** Key Vault with Workload Identity.
8. **Infrastructure automation:** Terraform.
9. **Application deployment:** Jenkins/Azure DevOps with Helm.
10. **Monitoring:** Azure Monitor, Prometheus, Grafana, and Log Analytics.
11. **Security:** Defender for Cloud, Azure Policy, RBAC, and Network Policies.
12. **DR:** Secondary regional AKS cluster with replicated application and data dependencies.

## **My recommendation for your interview preparation**

Since you are targeting Lead DevOps / Cloud Infrastructure roles, don't restrict your preparation to Kubernetes definitions.

Prepare to explain three things for every major AKS topic:

- **What:** Explain the Kubernetes/Azure concept.
- **How:** Explain its practical implementation using Terraform, YAML, Helm, or Azure CLI.
- **Why:** Explain the production problem it solves, the trade-offs, and how you troubleshoot failures.

The most important exercise would be to build a complete **3-tier AKS architecture using Terraform + ACR + Helm + Key Vault + Azure Monitor**, and then prepare to explain its HA, security, scaling, and DR design.

That single hands-on project can cover a substantial portion of a Lead Azure DevOps / AKS interview.
