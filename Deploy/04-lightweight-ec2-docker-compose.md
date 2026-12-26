# Astronomy Shop — Lightweight AWS EC2 Deployment

> CloudOps Engineering | E-Commerce DevSecOps Project | Phase 1 — Development environment

## 1. Project objective

The team previously deployed the Astronomy Shop (OpenTelemetry Demo) locally using Docker Compose. The next task is to deploy the same application on AWS EC2 with a smaller resource footprint, validate the shopping flow, and provide controlled browser access.

We will use the official **core / minimal without observability** mode. We will not replace the application, modify its business logic, or deploy the full observability stack in this phase.

| Item | Details |
| --- | --- |
| Project | E-Commerce DevSecOps — Astronomy Shop |
| Source repository | [CloudOps Engineering / ecom-project-astronomy](https://github.com/cloudops-engineering/ecom-project-astronomy) |
| Upstream project | [OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo) |
| Deployment branch | `develop` (approved commit) |
| Environment | DEV |
| Deployment method | Docker Compose — core mode |
| Cloud provider | AWS |
| Region | Mumbai (`ap-south-1`) |
| Application port | TCP 8080 |
| Browser access | AWS Systems Manager Session Manager port forwarding |
| Jira reference | Existing AWS deployment ticket; record its actual key before starting |
| Previous task | ECD-13 — local Docker Compose deployment |

**Status:** This is an implementation runbook, not evidence of a completed AWS deployment. Actual EC2 performance, image availability, functional tests and acceptance must be verified by the team.

## 2. Why use a lightweight deployment?

The full OpenTelemetry Demo contains the shopping services, Kafka-related services and several observability backends. Running everything together on a small instance can cause high CPU usage, memory pressure, slow startup or container restarts.

The official project supports several deployment modes:

| Mode | Compose files / command | What is deployed |
| --- | --- | --- |
| Full | `make start` | Store, additional services and observability |
| Minimal | `make start-minimal` | Store and observability, without Kafka and its dependent services |
| No observability | `make start-no-o11y` | Store and additional services, without observability backends |
| **Minimal without observability** | **`compose.yaml` only** | **Core store and its required dependencies — selected for this lab** |

The official Docker deployment guide lists 6 GB of RAM for the application, approximately 3 GB for minimal mode, and 14 GB of disk space. These are application estimates, not guarantees of total host requirements. The core-only mode has no separate official guaranteed minimum RAM specification in that guide.

This repository's `compose.yaml` was checked against a matching upstream revision. It defines 20 core containers, including services needed by the storefront. The OpenTelemetry Collector and the load-generator service are still included. We disable automatic load generation, not the service itself, because the frontend proxy depends on it.

### Components that remain in the core deployment

- Frontend and Envoy frontend proxy
- Product catalog, cart, checkout, payment, shipping, currency, email, ads, quote and recommendation
- Image provider
- PostgreSQL (astronomy-db) and Valkey (cart storage)
- Flagd, flagd UI, telemetry documentation, OpenTelemetry Collector and load generator

### Components excluded from this phase

- Kafka, accounting and fraud detection
- Grafana, Prometheus, Jaeger, OpenSearch and the OpAMP server
- Optional profiling, AI agent and additional integrations

Telemetry instrumentation remains in the application. There are no bundled observability backends to view the telemetry in this deployment mode.

## 3. Architecture

```mermaid
flowchart LR
    U["Engineer browser<br/>localhost:8080"] --> T["Authenticated SSM tunnel"]
    subgraph AWS["AWS — ap-south-1"]
        SSM["Systems Manager"]
        subgraph VPC["cloudops-dev-vpc — 10.20.0.0/16"]
            subgraph SUB["Public subnet — 10.20.1.0/24"]
                subgraph EC2["EC2 — Ubuntu 24.04"]
                    A["SSM Agent"]
                    P["Frontend proxy — 8080"]
                    F["Frontend"]
                    B["Core shopping services"]
                    D[("PostgreSQL / Valkey")]
                    C["OpenTelemetry Collector"]
                    A --> P
                    P --> F
                    F --> B
                    B --> D
                    B -. telemetry .-> C
                end
            end
            IGW["Internet Gateway"]
        end
        SSM <--> A
    end
    T --> SSM
    A -. outbound HTTPS .-> IGW
    IGW -. outbound .-> R["GitHub / container registry / AWS endpoints"]
```

**This is a single-host DEV lab.** It is not a highly available production architecture. The public IPv4 address and Internet Gateway provide outbound connectivity; the security group allows no inbound traffic. Users access the app through SSM rather than exposing service ports to the internet.

## 4. EC2 sizing

| Instance type | vCPU | RAM | Suitability |
| --- | ---: | ---: | --- |
| t3.micro | 2 | 1 GiB | Not recommended |
| t3.small | 2 | 2 GiB | Insufficient for a dependable full core store |
| t3.medium | 2 | 4 GiB | Experimental low-cost trial only |
| **t3.large** | **2** | **8 GiB** | **Suggested starting point for this core-mode lab** |
| t3.xlarge | 4 | 16 GiB | More CPU and memory headroom |

The T3 family has burstable CPU performance. Monitor CPU credits and any surplus credit charges; use a non-burstable instance if the workload needs sustained CPU. Instance availability varies by Region and Availability Zone.

**Suggested lab configuration**

- Ubuntu Server 24.04 LTS, x86_64.
- 8 GiB RAM preferred (4 GiB trial only).
- 40 GiB encrypted gp3 EBS root volume.
- One shared training instance, with individually authenticated student identities.
- No NAT Gateway or load balancer for this phase.
- Create a budget alert and obtain cost approval. A budget alert is not a hard spending limit.
- Stop or terminate lab resources when they are no longer required.

## 5. Provision AWS networking (only if not already available)

Reuse the existing approved DEV network if it was created during the last session. Do not create duplicate resources.

### Step 5.1 — Create a VPC

In the AWS Console, select Mumbai. Open **VPC → Your VPCs → Create VPC**.

| Configuration | Value |
| --- | --- |
| Resources to create | VPC only |
| Name | cloudops-dev-vpc |
| IPv4 CIDR | 10.20.0.0/16 |
| IPv6 | None |
| Tenancy | Default |

After creating the VPC, verify DNS resolution and DNS hostnames are enabled in its settings. Default tenancy uses shared AWS hardware with logical tenant isolation.

### Step 5.2 — Create a subnet

Open **VPC → Subnets → Create subnet**.

| Configuration | Value |
| --- | --- |
| VPC | cloudops-dev-vpc |
| Subnet name | cloudops-public-subnet-01 |
| Availability Zone | ap-south-1a, if available |
| IPv4 CIDR | 10.20.1.0/24 |

### Step 5.3 — Create an Internet Gateway

1. Open **VPC → Internet gateways → Create internet gateway**.
2. Name it `cloudops-dev-igw`.
3. Select **Actions → Attach to VPC**.
4. Select `cloudops-dev-vpc`.

### Step 5.4 — Create and associate a route table

Open **VPC → Route tables → Create route table**.

- Name: `cloudops-public-rt`
- VPC: `cloudops-dev-vpc`

Select the route table, edit routes and add:

| Destination | Target |
| --- | --- |
| 10.20.0.0/16 | local (automatically created) |
| 0.0.0.0/0 | cloudops-dev-igw |

Under **Subnet associations → Edit subnet associations**, select `cloudops-public-subnet-01` and save.

### Step 5.5 — Create a security group

Open **EC2 → Security Groups → Create security group**.

| Configuration | Value |
| --- | --- |
| Name | astronomy-dev-sg |
| VPC | cloudops-dev-vpc |
| Inbound rules | None |
| Outbound rules | Default allow all for this controlled DEV lab |

No inbound SSH (22), HTTP (80) or application port (8080) is required with SSM. Tighten outbound permissions in a production design after identifying necessary endpoints and registry access.

## 6. IAM and EC2 instance

### Step 6.1 — Create an EC2 service role

A trainer or authorized AWS administrator should:

1. Open **IAM → Roles → Create role**.
2. Choose **AWS service → EC2**.
3. Attach the AWS-managed policy `AmazonSSMManagedInstanceCore`.
4. Name the role `CloudOps-EC2-SSM-Role`.

This role provides the instance with SSM permissions. It does not give students permission to access SSM. Each student needs a separate authorized IAM Identity Center identity or IAM principal, with least-privilege session access to the lab instance and approved SSM documents. Do not share the root account, access keys or administrator credentials.

### Step 6.2 — Launch the instance

Open **EC2 → Instances → Launch instances**.

| Configuration | Value |
| --- | --- |
| Name | astronomy-dev-01 |
| AMI | Ubuntu Server 24.04 LTS (64-bit x86) |
| Instance type | t3.large preferred |
| Key pair | Proceed without key pair if SSM has been configured and approved |
| VPC | cloudops-dev-vpc |
| Subnet | cloudops-public-subnet-01 |
| Auto-assign public IP | Enable for outbound internet connectivity |
| Security group | astronomy-dev-sg |
| Storage | 40 GiB gp3, encrypted |
| IAM instance profile | CloudOps-EC2-SSM-Role |
| Metadata | IMDSv2 required |
| Tags | Project=astronomy-shop, Environment=dev, Team=cloudops-engineering |

Wait for the instance status checks and its Systems Manager online status. If reusing an undersized instance, obtain approval, stop it, change the instance type, and start it. Plan the interruption and note that an automatically assigned public IPv4 address may change after a stop/start.

### Step 6.3 — Connect

Open **EC2 → Instances → select astronomy-dev-01 → Connect → Session Manager → Connect**.

If the session fails, check the instance profile, SSM Agent, outbound HTTPS access to required AWS endpoints, and operator IAM permissions.

## 7. Verify the server

Run these commands inside the EC2 shell:

```bash
whoami
cat /etc/os-release
uname -m
nproc
free -h
df -h /
```

Confirm the correct instance, available CPU, RAM, and disk capacity. A system with 1–2 GiB of RAM should not be treated as a supported deployment target for this runbook.

## 8. Install Docker and Docker Compose

If both Docker Engine and the Compose plugin are already installed and working, skip the installation and proceed to verification. Do not replace an existing Docker installation used by another workload without approval.

Run on a fresh Ubuntu 24.04 EC2 instance:

```bash
sudo apt update
sudo apt install -y ca-certificates curl git

sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF_DOCKER
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF_DOCKER

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin

sudo systemctl enable --now docker
```

Verify:

```bash
sudo docker --version
sudo docker compose version
sudo systemctl is-active docker
sudo docker info
```

Use `sudo` in this training runbook. Membership in the Docker group grants root-equivalent control of the host; do not grant it to everyone merely for convenience.

## 9. Checkout the application

For a fresh deployment:

```bash
git clone https://github.com/cloudops-engineering/ecom-project-astronomy.git
cd ecom-project-astronomy
git switch develop
git status
git rev-parse HEAD
```

If the repository is already cloned, enter the existing directory instead. Coordinate with the team before updating an existing deployment. Record the approved Git commit in Jira and deploy that commit for repeatable results:

```bash
# For repeatable deployments, use the actual approved commit SHA.
# git checkout --detach APPROVED_COMMIT_SHA
ls -la
```

## 10. Restore missing environment files

During repository inspection, the `develop` branch was missing `.env` and `.env.override`. These hidden files may have been omitted during the original source import.

The checked Compose file matches upstream commit:

`bc82e79f8e7224c4604e9f6bf1df2d81cd471d73`

Both files exist in that upstream revision. The following block downloads **only missing files**, never overwrites existing environment configuration, and rejects an unexpected Compose version.

```bash
(
  set -e
  EXPECTED_BLOB=da6f8c6d62dcf97dc52e6d30652da5ce59ffa358
  CURRENT_BLOB="$(git hash-object compose.yaml)"

  if [ "$CURRENT_BLOB" != "$EXPECTED_BLOB" ]; then
    echo "Compose file has changed. Review and use the matching upstream revision."
    exit 1
  fi

  UPSTREAM_COMMIT=bc82e79f8e7224c4604e9f6bf1df2d81cd471d73
  BASE_URL="https://raw.githubusercontent.com/open-telemetry/opentelemetry-demo/$UPSTREAM_COMMIT"

  for f in .env .env.override; do
    if [ ! -f "$f" ]; then
      curl -fsSL "$BASE_URL/$f" -o "$f.download"
      mv "$f.download" "$f"
    fi
  done

  test -f .env
  test -f .env.override
  ls -la .env .env.override compose.yaml
)
```

If the block fails, stop and investigate before deploying. Do not download environment files from upstream `main` blindly.

**Repository improvement:** create a feature branch and PR to restore reviewed, non-secret configuration files/templates. Do not commit real secrets; keep local secret overrides out of Git. The lab must use fictional data and demo-only credentials. Never paste the full environment file or fully rendered configuration into public Jira comments, PRs or chat.

## 11. Deploy in lightweight mode

Use the following Bash command array to make every Compose operation consistent. Run it in the same terminal session from the repository root.

```bash
COMPOSE=(
  sudo env
  DEMO_VERSION=3.2.0
  LOCUST_AUTOSTART=false
  docker compose
  --project-name astronomy
  --env-file .env
  --env-file .env.override
  -f compose.yaml
)
```

| Setting | Purpose |
| --- | --- |
| DEMO_VERSION=3.2.0 | Selects the matching upstream demo image release tag instead of latest |
| LOCUST_AUTOSTART=false | Disables automatic simulated traffic, reducing load |
| --project-name astronomy | Sets a stable Docker Compose project identity |
| --env-file | Loads upstream and local override variables |
| -f compose.yaml | Uses only core services |
| --no-build | Prevents compiling application images on EC2 |

The tag is based on the matching upstream environment file's `IMAGE_VERSION`. It is not a guarantee that every tag is currently available in the registry. Pull and verify the approved images; for stronger reproducibility, record their digests.

### Step 11.1 — Validate configuration

```bash
"${COMPOSE[@]}" config --quiet
"${COMPOSE[@]}" config --services
"${COMPOSE[@]}" config --images
```

Expected: validation succeeds and the service list contains core components without the excluded observability or Kafka services.

Do not continue if validation fails, required variables are missing or images are not approved.

### Step 11.2 — Check existing deployments

```bash
sudo docker compose ls
sudo docker ps -a
```

If an older full demo is already running, coordinate a maintenance window before switching modes. The repo uses fixed container names and a fixed network name; do not attempt to run two copies on the same instance.

On an existing installation, use its actual Compose project name and original file list to stop it cleanly. Do not delete named volumes. For example, if the existing stack was started with the documented full-mode files and the project name astronomy:

```bash
# Run ONLY for the confirmed existing full-mode lab stack.
sudo docker compose --project-name astronomy \
  --env-file .env --env-file .env.override \
  -f compose.yaml -f compose.full.yaml \
  -f compose.observability.yaml -f compose.extras.yaml down
```

Adjust the options to the actual original command. Confirm the old containers are stopped before starting the core deployment. Named volumes remain unless explicitly deleted.

### Step 11.3 — Pull images

```bash
"${COMPOSE[@]}" pull
```

Pulling prebuilt images saves time and CPU. If a tag cannot be pulled, investigate registry access, outbound network, DNS, image architecture and tag availability. Do not silently switch to latest or build all services on a small instance.

### Step 11.4 — Start containers

```bash
"${COMPOSE[@]}" up -d --no-build
```

Allow time for service health checks and dependencies to become ready.

### Step 11.5 — Verify container status and resources

```bash
"${COMPOSE[@]}" ps -a
sudo docker stats --no-stream
free -h
df -h /
sudo docker system df
```

Inspect any service that is unhealthy, restarting or exited:

```bash
"${COMPOSE[@]}" logs --tail=100
"${COMPOSE[@]}" logs --tail=100 frontend-proxy
```

## 12. Validate the application on EC2

```bash
curl -I http://127.0.0.1:8080/
```

<img width="1912" height="941" alt="image" src="https://github.com/user-attachments/assets/23b99b2b-87e6-4f49-aeb9-6430110f27d1" />

Or use a failing exit status for HTTP errors:

```bash
curl -fsS --max-time 15 -o /dev/null \
  -w 'HTTP status: %{http_code}\n' http://127.0.0.1:8080/
```

Expected: HTTP 200 when the frontend is ready. This is an expected result, not a recorded output.

Check the host port mapping if the request fails:

```bash
"${COMPOSE[@]}" port frontend-proxy 8080
sudo ss -lntp
```

A successful HTTP response verifies reachability only. It is not a full functional or production readiness test.

## 13. Access the application securely through SSM

On the engineer's local workstation (not the EC2 shell), install AWS CLI v2 and the Session Manager plugin using the official installation instructions. Authenticate with your assigned AWS identity, preferably IAM Identity Center.

```bash
aws --version
session-manager-plugin --version
aws sts get-caller-identity
```

For an IAM Identity Center named profile:

```bash
# First-time setup if required:
# aws configure sso --profile cloudops-dev
aws sso login --profile cloudops-dev
```

Get the lab instance ID from the AWS Console and replace the placeholder:

```bash
INSTANCE_ID=i-REPLACE_WITH_ACTUAL_INSTANCE_ID

aws ssm start-session \
  --profile cloudops-dev \
  --target "$INSTANCE_ID" \
  --region ap-south-1 \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["8080"],"localPortNumber":["8080"]}'
```

If using a different authorized AWS profile or already authenticated default credentials, adjust/remove the profile flag. The instance must be online in Systems Manager, support port forwarding, and the human operator must have permission to start this session against this instance and document.

Keep the local terminal open and navigate to:

**http://localhost:8080/**

If port 8080 is already occupied locally, use local port 18080 and open http://localhost:18080/ instead. The EC2-side port remains 8080.

For a Codespaces-based operator, run the SSM tunnel inside Codespaces and forward the corresponding local port through its Ports panel with **Private** visibility. Do not expose the port publicly.

Do not open port 8080 or the Envoy admin port to 0.0.0.0/0. This demo is not a public production service, and it includes operational endpoints.

## 14. Functional smoke test

| Test | Expected outcome |
| --- | --- |
| Open homepage | Store loads |
| Browse products | Product catalog is visible |
| Open a product | Product details load |
| Add product to cart | Cart updates |
| Checkout | Demo order succeeds with fictional test data |
| Verify resource consumption | No unexplained container restarts or sustained host exhaustion |
| Verify security | Application reachable through authorized SSM session, no public inbound rule |

Use only fictional demo data. Do not enter actual payment details, personal customer information or production credentials.

## 15. Troubleshooting guide

| Symptom | Investigation / action |
| --- | --- |
| docker: unknown command: docker compose | Install the Docker Compose plugin using the supported package source; verify version |
| Permission denied for Docker socket | Use authorized sudo; do not chmod 777 the socket |
| Missing .env / variables | Restore the matched non-secret config, then rerun config validation |
| Image pull fails | Check DNS, outbound routing, registry access, image/version and disk space |
| Container Exited | Inspect its logs, state and dependencies |
| Exit 137 | Check whether it was OOM-killed; exit 137 alone is not proof |
| High CPU | Confirm LOCUST_AUTOSTART=false was applied; investigate individual containers and T3 CPU credits |
| Insufficient memory | Confirm via free, docker stats and OOM evidence; resize with approval rather than disabling required services randomly |
| No space left on device | Check df and docker system df; enlarge EBS or safely clean approved unused resources |
| curl: connection refused | Check frontend proxy state, logs and published port |
| HTTP 200 on EC2 but no browser access | Check SSM tunnel, local port, operator identity and region |
| SSM TargetNotConnected | Check SSM Agent, instance role, network egress and managed-node online status |
| SSM AccessDeniedException | Check operator IAM access to the target and session document |

### Resource and root-cause commands

```bash
free -h
top
df -h /
sudo docker stats --no-stream
sudo docker ps -a
sudo journalctl -u docker --since "30 minutes ago" --no-pager
sudo journalctl -k --since "30 minutes ago" --no-pager | grep -Ei 'oom|out of memory|killed process'
```

For a specific container, replace the example name if needed:

```bash
sudo docker inspect --format '{{.State.Status}} OOMKilled={{.State.OOMKilled}} ExitCode={{.State.ExitCode}}' frontend
"${COMPOSE[@]}" logs --tail=100 frontend
```

If the host cannot reliably run the core application even after automatic traffic is disabled, resize it to an approved higher-capacity instance. A smaller separate three-tier project is another training option; it is not an equivalent drop-in replacement for Astronomy Shop.

## 16. Team workflow — realistic company practice

| Role | Responsibility |
| --- | --- |
| Cloud Engineer | VPC, subnet, route table, security group, EC2 sizing and IAM coordination |
| Linux / System Administrator | OS checks, Docker setup, server resource troubleshooting |
| DevOps Engineer | Approved checkout, Compose validation, image pulls and deployment |
| SRE / QA reviewer | Functional validation, resource observations, incident evidence and handover |
| Technical Lead | Approve cost, access, implementation changes and task closure |

1. Pick up the existing Jira deployment ticket and move it to In Progress.
2. Confirm scope and share blockers in the team's Microsoft Teams channel.
3. Record resource sizing and deployment commit before execution.
4. If repository changes are needed, use a feature branch linked to the Jira ticket, open a PR to develop and request review.
5. Deploy the reviewed configuration, execute the smoke test and capture sanitized evidence.
6. Document the outcome in Confluence and request reviewer acceptance before closing the ticket.

## 17. Jira and Confluence evidence template

Copy this information into the actual deployment ticket, without including account IDs, passwords, tokens, personal details or public IP addresses in public documents.

- Ticket key:
- Environment: DEV
- Deployment date:
- Assigned engineer:
- Reviewer:
- Git commit SHA:
- Image release tag and recorded digests:
- EC2 instance type:
- Region:
- Deployment mode:
- Container health:
- CPU / RAM / disk observations:
- HTTP validation:
- Functional smoke test:
- Issues and root causes:
- Fixes or outstanding risks:
- Cleanup / next steps:
- Review status:

### Acceptance criteria

- [ ] AWS resources and costs approved.
- [ ] Correct approved repository commit deployed.
- [ ] Missing environment files handled safely.
- [ ] Only selected core components deployed.
- [ ] Automatic load generation disabled.
- [ ] Required services healthy / running as expected.
- [ ] Homepage, product list, cart and demo checkout verified.
- [ ] SSM access verified with no public inbound rule.
- [ ] Evidence captured and reviewed.
- [ ] Lab cleanup or reuse plan agreed.

## 18. Cleanup and resource cost

Stop the Compose deployment after the session, if approved:

```bash
# Use the same COMPOSE array and repository directory from Step 11.
"${COMPOSE[@]}" down
```

This removes the project containers/network but normally retains named volumes. Do **not** add `-v` unless permanent deletion of lab data is specifically approved.

- Close the local SSM port-forwarding terminal using Ctrl+C.
- Stop the EC2 instance if it will be reused.
- Terminate the EC2 instance only after confirming it is dedicated to this lab and required records/data have been retained.
- Check retained EBS volumes, snapshots, Elastic IP addresses and other chargeable resources.
- Delete dedicated VPC resources only when they are no longer needed and have no shared dependencies.

AWS billing can continue for retained resources even when the instance is stopped.

## 19. Interview questions based on this task

**Q1. Why did you choose the minimal deployment?**  
The full demo includes resource-intensive optional services. For a DEV cloud deployment, we selected core mode and disabled automatic load generation. This reduced the footprint while preserving the shopping workflow.

**Q2. Why did you use Docker Compose?**  
The application already had multiple service definitions, dependencies, networks and volumes. Compose let us manage the environment as one repeatable deployment instead of starting containers manually.

**Q3. How did you make the deployment more repeatable?**  
We selected an approved source commit, used matching environment files, specified the Compose file and project name explicitly, and selected an image release tag. Image digests provide stronger reproducibility than tags alone.

**Q4. What would you do if a container exited with code 137?**  
I would inspect the container state and kernel logs for OOM evidence, check host resources and review the container's actual memory settings before resizing or changing the configuration.

**Q5. Why did you not expose port 8080 publicly?**  
This is a DEV demo. Authorized SSM port forwarding provides access without an inbound public application rule. Production exposure would require a separate security and availability design.

**Q6. Does HTTP 200 mean the deployment is complete?**  
No. I would also verify the service states, resource stability and actual user flows such as product browsing, cart and checkout.

**Q7. What is the difference between this lab and production?**  
This lab runs on one EC2 instance without HA, external observability backends, automated CI/CD or production-grade secret management. Production requires approved architecture, security controls, monitoring, deployment automation, backups and recovery procedures.

These are example interview answers. Adapt them to what was actually implemented and verified; do not claim production experience from a training lab.

## 20. Next phase

After the core AWS deployment passes acceptance:

1. Automate image build, testing and security checks with CI.
2. Store approved images in ECR and identify them by release/digest.
3. Automate DEV deployment with Jenkins and controlled rollback.
4. Add infrastructure as code and environment-specific configuration.
5. Enable observability on adequate infrastructure.
6. Evaluate EKS and Helm for the later deployment phase.

## References

- [Existing project deployment guides](https://github.com/cloudops-engineering/ecom-project-astronomy/tree/main/Deploy)
- [Official OpenTelemetry Docker deployment and modes](https://opentelemetry.io/docs/demo/docker-deployment/)
- [Official OpenTelemetry architecture](https://opentelemetry.io/docs/demo/architecture/)
- [Matched upstream Compose file](https://github.com/open-telemetry/opentelemetry-demo/blob/bc82e79f8e7224c4604e9f6bf1df2d81cd471d73/compose.yaml)
- [Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Docker Compose plugin](https://docs.docker.com/compose/install/linux/)
- [AWS VPC Internet Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)
- [Connect to EC2 using Session Manager](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-with-systems-manager-session-manager.html)
- [AWS Session Manager — starting sessions](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html)
- [AWS Session Manager plugin installation](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html)
- [AWS CLI installation](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
