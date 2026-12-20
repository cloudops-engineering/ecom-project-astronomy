# Phase 3 — Kubernetes deployment on Amazon EKS using Helm

## 1. Task details

| Field | Details |
| --- | --- |
| Project | E-Commerce DevSecOps — Astronomy Shop |
| Task | Migrate the application to AWS EKS |
| Environment | DEV |
| Assigned role | Cloud DevOps Engineer |
| Status | To Do |
| Jira ticket | Link the assigned EKS ticket |

## 2. Business requirement

The application currently runs on one planned EC2 server with Docker Compose. After completing Phases 1 and 2, move to an AWS-managed Kubernetes control plane to learn declarative deployment, scheduling, self-healing, service discovery, independent workload management, scaling and observability. This is a DEV baseline, not a certified production architecture.

## 3. Architecture

```mermaid
flowchart TD
    GitHub[Reviewed source] --> Jenkins[Build agent / Jenkins]
    Jenkins --> ECR[Private ECR - approved frontend release]
    Chart[Pinned upstream Helm chart and reviewed values] --> Control
    subgraph EKS["AWS EKS cluster"]
      Control[AWS-managed control plane]
      subgraph Namespace["astronomy namespace"]
        Proxy[Frontend proxy ClusterIP]
        Frontend[Frontend workload]
        Backend[Backend workloads]
        Data[Data services]
        Obs[OpenTelemetry and dashboards]
        Proxy --> Frontend --> Backend --> Data
        Frontend --> Obs
        Backend --> Obs
      end
      Control --> Namespace
    end
    ECR --> Frontend
    Admin[Authorized operator] --> Tunnel[kubectl port-forward]
    Tunnel --> Proxy
```

Two managed EC2 worker nodes provide capacity. Kubernetes decides actual pod placement. Phase 3 initially uses a manual Helm release, while Phase 2 already supplies a versioned frontend image; automated EKS delivery and production ingress are separate follow-up tasks.

## 4. Prerequisites and tool verification

- Approved AWS sandbox, budget, quota and provisioning role.
- Phases 1 and 2 acceptance criteria completed.
- Approved source revision and compatible public images/private frontend ECR image.
- AWS CLI v2, kubectl, eksctl and compatible Helm 3 installed on authorized workstation.

```bash
aws --version
kubectl version --client
eksctl version
helm version

# Example when using IAM Identity Center:
aws configure sso --profile cloudops-dev
aws sso login --profile cloudops-dev
export AWS_PROFILE=cloudops-dev
export AWS_REGION=ap-south-1
aws sts get-caller-identity
```

Use approved short-lived credentials, never root credentials or committed access keys. Follow the official tool installation and compatibility guides linked below.

## 5. Cluster configuration and cost

| Parameter | Initial DEV recommendation |
| --- | --- |
| Cluster | astronomy-dev |
| Region | ap-south-1 |
| EKS version | Approved version in standard support |
| Node group | Managed EC2 nodes |
| Instance type | m6i.xlarge or equivalent |
| Desired / minimum / maximum | 2 / 2 / 3 |
| Node root EBS | 40 GiB encrypted gp3 |
| Namespace | astronomy |

Combined nominal capacity is 8 vCPUs and 32 GiB RAM before system allocations. Actual resource needs depend on Helm values, add-ons and workload. EKS control plane, EC2 nodes, storage and networking incur charges. Verify budget, regional capacity and quotas first.

At the application repository root, create:

```bash
mkdir -p infrastructure/eks helm
```

File: `infrastructure/eks/cluster-dev.yaml`

```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: astronomy-dev
  region: ap-south-1
  version: "REPLACE_WITH_SUPPORTED_VERSION"
  tags:
    Project: astronomy-shop
    Environment: dev
vpc:
  clusterEndpoints:
    publicAccess: true
    privateAccess: true
  publicAccessCIDRs:
    - "REPLACE_WITH_APPROVED_PUBLIC_IP/32"
  nat:
    gateway: Disable
managedNodeGroups:
  - name: astronomy-workers
    instanceType: m6i.xlarge
    desiredCapacity: 2
    minSize: 2
    maxSize: 3
    volumeSize: 40
    volumeType: gp3
    volumeEncrypted: true
    privateNetworking: false
    ssh:
      allow: false
addons:
  - name: eks-pod-identity-agent
  - name: aws-ebs-csi-driver
    useDefaultPodIdentityAssociations: true
```

Replace placeholders; verify the selected Kubernetes version and add-on support in the target region. Review the installed eksctl schema and the API endpoint allowlist. Do not use 0.0.0.0/0.

This lab uses public-subnet workers with no SSH or public application services, restricting the API to the operator's approved egress IP and allowing private node-to-control-plane communication. NAT is intentionally disabled for this lab. Production designs generally use private nodes with approved egress and VPC endpoints.

The EBS CSI driver allows dynamic block storage and should receive scoped permissions using Pod Identity. Node min/max settings alone do not install a node autoscaler.

## 6. Create and validate the cluster

After approval:

```bash
eksctl create cluster -f infrastructure/eks/cluster-dev.yaml

aws eks describe-cluster --region ap-south-1 --name astronomy-dev \
  --query 'cluster.status' --output text

aws eks update-kubeconfig --name astronomy-dev --region ap-south-1

kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
```

Expected: ACTIVE cluster and Ready workers, healthy required system pods. eksctl uses CloudFormation; review failed stack events if provisioning fails. Confirm the correct kubeconfig context before every mutating command.

## 7. Verify node IAM and storage

```bash
eksctl get addon --cluster astronomy-dev --region ap-south-1
kubectl get pods -n kube-system
kubectl get storageclass
```

Verify the managed node IAM role can pull ECR images (AWS managed policy `AmazonEC2ContainerRegistryPullOnly` or approved repository-scoped equivalent). For cross-account ECR, also configure the appropriate repository policy.

If required by the selected chart and approved by the team, add an encrypted gp3 StorageClass. File: `infrastructure/eks/storageclass-gp3.yaml`

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Delete
```

```bash
kubectl apply -f infrastructure/eks/storageclass-gp3.yaml
kubectl get storageclass
```

Explicitly set the appropriate chart storage class or, after reviewing existing defaults, set an approved default for this dedicated lab. The Delete reclaim policy is for disposable lab data, not a default recommendation for production.

## 8. Prepare application namespace and Helm chart

```bash
kubectl create namespace astronomy
kubectl get namespaces

helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
helm search repo open-telemetry/opentelemetry-demo --versions
```

Choose a pinned chart version compatible with the actual application's source revision. Check both the chart version and its appVersion; do not assume newest is compatible.

```bash
export CHART_VERSION="REPLACE_WITH_APPROVED_CHART_VERSION"
mkdir -p /tmp/astronomy-chart
helm pull open-telemetry/opentelemetry-demo \
  --version "$CHART_VERSION" --destination /tmp/astronomy-chart
CHART="/tmp/astronomy-chart/opentelemetry-demo-$CHART_VERSION.tgz"
helm show chart "$CHART"
helm show values "$CHART"
sha256sum "$CHART"
```

Record the chart version, source revision and archive hash in Jira.

## 9. Configure Helm values

File: `helm/values-dev.yaml`

```yaml
components:
  frontend-proxy:
    service:
      type: ClusterIP
```

Start with a private ClusterIP service and inspect the chart's actual values. Do not open a public LoadBalancer just to check the demo.

Reuse the immutable frontend image from Phase 2:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
ECR_REPO="$ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/astronomy/frontend"
RELEASE_TAG="REPLACE_WITH_APPROVED_RELEASE_ID"

aws ecr describe-images --region ap-south-1 \
  --repository-name astronomy/frontend --image-ids imageTag="$RELEASE_TAG"
```

For a compatible chart that supports `imageOverride`:

```bash
cat > helm/values-release.yaml <<VALUES
components:
  frontend:
    imageOverride:
      repository: "$ECR_REPO"
      tag: "$RELEASE_TAG"
VALUES
```

Only our frontend image is overridden; remaining components use compatible upstream images. Confirm the actual chart's imageOverride schema. Do not commit real account-specific values into the public repo; keep a placeholder template and provide resolved values via an approved release process.

## 10. Validate and render Kubernetes manifests

```bash
helm lint "$CHART" -f helm/values-dev.yaml -f helm/values-release.yaml

helm template astronomy-shop "$CHART" --namespace astronomy \
  -f helm/values-dev.yaml -f helm/values-release.yaml \
  > /tmp/astronomy-rendered.yaml

grep -F "$ECR_REPO:$RELEASE_TAG" /tmp/astronomy-rendered.yaml
grep -nE 'kind: PersistentVolumeClaim|type: LoadBalancer|type: NodePort' \
  /tmp/astronomy-rendered.yaml || true
```

Review the rendered images, requests/limits, services, storage, and security context. Stop if the ECR image is absent, service exposure is unexpected, or chart dependencies are incompatible. Configure appropriate persistent storage if required.

## 11. Deploy using Helm

```bash
helm install astronomy-shop "$CHART" --namespace astronomy \
  -f helm/values-dev.yaml -f helm/values-release.yaml \
  --wait --timeout 20m
```

Helm installs the selected release; the values define environment-specific choices. Waiting checks supported resource readiness, not every business transaction.

```bash
helm list -n astronomy
kubectl get all -n astronomy
kubectl get pods -n astronomy -o wide
kubectl get deployments -n astronomy
kubectl get services -n astronomy
kubectl get pvc -n astronomy

kubectl get deployments -n astronomy \
  -o custom-columns='NAME:.metadata.name,IMAGES:.spec.template.spec.containers[*].image'

kubectl get events -n astronomy --sort-by=.lastTimestamp
```

Verify the intended ECR frontend image and the status of all required services.

## 12. Browser and functional access

Identify the actual service:

```bash
kubectl get svc -n astronomy
kubectl port-forward -n astronomy svc/frontend-proxy 8080:8080
```

Keep the tunnel running. Open http://localhost:8080/ (in Codespaces, use the private forwarded port). From another terminal:

```bash
curl -fsS -o /dev/null -w 'HTTP status: %{http_code}\n' http://localhost:8080/
```

Test products, cart and checkout with demonstration data, not real payment details.

## 13. Controlled self-healing exercise

On an approved stateless DEV workload only:

```bash
kubectl get pods -n astronomy
kubectl delete pod REPLACE_WITH_FRONTEND_POD_NAME -n astronomy
kubectl get pods -n astronomy -w
```

A Deployment creates a replacement pod to satisfy its desired replica count. A single replica can experience interruption during replacement; this demonstrates recovery, not uninterrupted availability.

## 14. Observability

Depending on the chart configuration, use the frontend proxy tunnel for the private dashboard routes if enabled:

- Web store: http://localhost:8080/
- Grafana: http://localhost:8080/grafana/
- Load generator: http://localhost:8080/loadgen/

Inspect request rates, latency, errors, metrics and distributed traces. Keep management dashboards private. For resource metrics:

```bash
kubectl top nodes
kubectl top pods -n astronomy
```

If the metrics API is absent, install an approved compatible Metrics Server separately. Do not infer that monitoring has failed just because kubectl top is unavailable.

## 15. Troubleshooting scenarios

| Scenario | Investigation |
| --- | --- |
| Pod Pending | `kubectl describe pod POD -n astronomy`, `kubectl describe node NODE`, `kubectl get pvc -n astronomy` — CPU/memory, unbound storage, scheduling, quotas |
| ImagePullBackOff | Describe pod; verify image/tag, ECR permissions, registry access and architecture |
| CrashLoopBackOff | `kubectl logs POD -n astronomy --previous`; inspect dependency/configuration errors and resource limits |
| Helm timeout | `helm status astronomy-shop -n astronomy`; review pods and recent events before retry |
| Service unavailable | `kubectl get svc -n astronomy`, `kubectl get endpointslices -n astronomy`; inspect readiness and selectors |

Record symptoms, diagnostic commands, evidence, root cause and resolution. Do not replace a private image with an arbitrary public one to bypass IAM problems.

## 16. Helm release management

```bash
helm history astronomy-shop -n astronomy
helm get values astronomy-shop -n astronomy
helm status astronomy-shop -n astronomy
```

The upstream OpenTelemetry Demo chart does not support direct upgrades between chart versions. For a chart version change, follow its supported uninstall/reinstall procedure in a disposable environment or validate a deliberate migration strategy. Do not assume Helm rollback reverses stateful changes.

## 17. Future hardening tasks

- Terraform-managed infrastructure and private subnets.
- AWS Load Balancer Controller, ALB Ingress, Route 53 and ACM TLS.
- EKS access entries/RBAC, IAM and Secrets Manager integration.
- Calibrated resource requests/limits, HPA and node autoscaling, disruption budgets, topology constraints.
- Network policies, vulnerability enforcement, backups and recovery.
- Jenkins or GitOps-based EKS release automation, approvals and verified rollback.

These are separate tasks, not features already implemented.

## 18. Acceptance criteria

- [ ] EKS and add-ons healthy; worker nodes Ready; API access restricted.
- [ ] Pinned chart and source/version details documented.
- [ ] Application deployed in astronomy namespace; correct ECR frontend image visible.
- [ ] Required workloads healthy; functional smoke tests passed.
- [ ] Self-healing demonstration and observability validation documented.
- [ ] Costs and cleanup checked; Jira/Confluence evidence reviewed.

## 19. Cleanup

First confirm the correct context and verify that this is the dedicated lab.

```bash
kubectl config current-context
helm uninstall astronomy-shop -n astronomy
kubectl get pvc -n astronomy
kubectl get pv
```

Review data-retention requirements before deleting the namespace or cluster. After approval:

```bash
kubectl delete namespace astronomy
eksctl delete cluster -f infrastructure/eks/cluster-dev.yaml --wait
```

Verify EKS, EC2 nodes, CloudFormation stacks, orphaned EBS/snapshots, load balancers/NAT gateways/public IPv4 if created. Retain ECR releases needed by Phase 2. Do not delete shared resources without approval.

## References

- https://opentelemetry.io/docs/demo/kubernetes-deployment/
- https://opentelemetry.io/docs/platforms/kubernetes/helm/demo/
- https://docs.aws.amazon.com/eks/latest/eksctl/creating-and-managing-clusters.html
- https://docs.aws.amazon.com/eks/latest/eksctl/vpc-cluster-access.html
- https://docs.aws.amazon.com/eks/latest/eksctl/pod-identity-associations.html
- https://docs.aws.amazon.com/eks/latest/userguide/create-node-role.html
- https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html
- https://helm.sh/docs/intro/install/

**Validation status:** This is a proposed runbook; exact image/chart compatibility and live deployment must be verified. No AWS resources were provisioned by writing this document.
