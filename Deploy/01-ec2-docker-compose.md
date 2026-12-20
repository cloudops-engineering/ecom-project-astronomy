# Phase 1 — Manual deployment on AWS EC2 using Docker Compose

## 1. Task details

| Field | Details |
| --- | --- |
| Project | E-Commerce DevSecOps — Astronomy Shop |
| Task | Deploy the locally validated application to AWS EC2 |
| Environment | DEV |
| Assigned role | Cloud Engineer |
| Status | To Do |
| Jira ticket | Link the assigned deployment ticket |

## 2. Business requirement

The application was validated locally using Docker Compose. Create a shared AWS development environment so authorized developers and testers can access the same deployment independently of a developer's workstation.

## 3. Architecture

```mermaid
flowchart TD
    GitHub[Reviewed application source] --> EC2
    subgraph VPC["AWS VPC — restricted lab network"]
      subgraph EC2["Amazon EC2 / Ubuntu"]
        Compose[Docker Engine and Compose] --> Proxy[Frontend proxy :8080]
        Proxy --> Frontend[Frontend]
        Frontend --> Services[Backend microservices]
        Services --> Data[Data services]
      end
    end
    Registry[Approved image registries] --> Compose
    User[Authorized operator] --> SSM[AWS Systems Manager]
    SSM --> Proxy
```

## 4. Prerequisites and sizing

- Approved AWS sandbox and cost budget; temporary IAM credentials.
- GitHub access, approved application commit, successful local run.
- AWS CLI v2 and Session Manager plugin on the operator workstation.

| Setting | Initial lab recommendation |
| --- | --- |
| Name | astronomy-dev-01 |
| Region | ap-south-1 |
| OS | Ubuntu Server 24.04 LTS, x86_64 |
| Instance type | m6i.xlarge or equivalent (4 vCPU, 16 GiB) |
| EBS | 40 GiB encrypted gp3 |
| Tags | Project=astronomy-shop, Environment=dev |
| Administration | Systems Manager |

Sizing is an estimate; inspect actual resource requirements and service usage. Review regional capacity, quotas and AWS costs. This is a development lab, not a free-tier or HA production design.

## 5. Provision EC2 and networking

1. In the AWS console, open EC2 → Launch instances.
2. Choose the configuration above in an approved VPC.
3. For this initial lab, use a public subnet with controlled outbound internet connectivity for registry pulls and SSM. Do not open inbound SSH, Docker or application ports to the internet. Ensure routing and DNS work.
4. Enable IMDSv2 and encrypted EBS. Attach an EC2 instance profile with `AmazonSSMManagedInstanceCore`.
5. Verify the SSM Agent is installed, running, and the instance appears online in Systems Manager.

For a production environment, use private application subnets and approved egress/private endpoints. Avoid exposing the demo application or its dashboards publicly.

## 6. Connect and verify server resources

EC2 → Instances → Connect → Session Manager; or use the operator terminal:

```bash
export AWS_REGION=ap-south-1
export INSTANCE_ID="i-REPLACE_WITH_INSTANCE_ID"

aws sts get-caller-identity
aws ssm start-session --target "$INSTANCE_ID" --region "$AWS_REGION"
```

On EC2:

```bash
cat /etc/os-release
nproc
free -h
df -h
sudo apt update
sudo apt install -y git curl ca-certificates jq unzip make
```

## 7. Install Docker Engine and Compose

Use the official Docker APT repository on a fresh Ubuntu 24.04 host. Review any conflicting existing packages before installation.

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<DOCKER_REPO
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
DOCKER_REPO

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker

sudo docker --version
sudo docker compose version
sudo systemctl status docker --no-pager
sudo docker run --rm hello-world
```

Docker group membership grants root-equivalent privileges. Do not give every user access to the Docker socket.

## 8. Clone the reviewed application source

Use the organization's application repository and approved credentials (execute at the repository root, not in Deploy). For a private repository, prefer authorized, limited-scope access; never put tokens into URLs, scripts, or Git history.

```bash
cd "$HOME"
git clone https://github.com/cloudops-engineering/ecom-project-astronomy.git ecom-devops
cd ecom-devops
git switch develop
git status
git log -1 --oneline
git checkout --detach APPROVED_COMMIT_SHA
git rev-parse HEAD
ls -la
git ls-files | grep -E '(^|/)(compose|docker-compose|\.env)'
```

Replace `APPROVED_COMMIT_SHA` with the reviewed commit that passed local testing. Older imports may use `docker-compose.yaml` or other configuration. A previous `mv *` style import could have omitted hidden files such as `.env`; restore required non-secret files from the same upstream revision via a reviewed PR. Never copy developer secrets.

### Configuration recovery — required if environment files are missing

Repository inspection found that `.env` and `.env.override` are absent from the main branch, although `compose.yaml` references interpolation variables. Do not try to deploy until this is resolved.

On a developer workstation, create a feature branch from the team's development branch, add the official upstream remote if it is not already configured, and fetch it:

```bash
git switch develop
git pull --ff-only origin develop
git switch -c feature/restore-demo-config
git remote add upstream https://github.com/open-telemetry/opentelemetry-demo.git
git fetch upstream --tags
```

Identify the exact approved upstream commit/tag corresponding to the imported source. Do not assume upstream main is compatible.

```bash
UPSTREAM_COMMIT="REPLACE_WITH_MATCHING_UPSTREAM_COMMIT"
git ls-tree --name-only "$UPSTREAM_COMMIT" -- .env .env.override .gitignore
git restore --source="$UPSTREAM_COMMIT" -- .env
```

Restore `.env.override` and `.gitignore` from the same upstream commit if tracked. If the matching upstream instructions explicitly require an empty local override, create it locally with `touch .env.override` (never include secrets). For Phase 2, either commit an approved empty/non-secret override or have the pipeline recreate that empty file consistently. Review the diff and run Compose validation and local smoke testing. Submit a PR into develop and promote according to the team branching process. Record the resolved commit before starting cloud deployment.

## 9. Validate Compose configuration

The following commands assume the recent upstream file layout: `compose.yaml`, `.env` and `.env.override`. Confirm all exist, and use the exact files that passed your local test if the imported version differs.

```bash
test -f compose.yaml
test -f .env
test -f .env.override

COMPOSE=(
  sudo docker compose
  --project-name astronomy
  --env-file .env
  --env-file .env.override
  -f compose.yaml
)

"${COMPOSE[@]}" config --quiet
"${COMPOSE[@]}" config --services
"${COMPOSE[@]}" config --images
```

These commands deploy the core web-store mode. The current upstream full deployment uses additional Compose files for observability, Kafka and extras; enable those only after verifying compatibility and capacity.

## 10. Deploy and validate

```bash
"${COMPOSE[@]}" pull
"${COMPOSE[@]}" up -d --no-build
"${COMPOSE[@]}" ps -a
"${COMPOSE[@]}" logs --tail=100
sudo docker stats --no-stream
sudo docker system df

curl -fsS -o /dev/null -w 'HTTP status: %{http_code}\n' http://localhost:8080/
```

- `pull` retrieves approved registry images.
- `up -d` runs containers in the background.
- `--no-build` prevents compilation on the deployment host.
- The stable project name preserves the environment's identity.

Expected HTTP status: 200. Check all required services and investigate missing/unavailable images instead of silently building on the target host.

## 11. Secure browser access

In a second terminal on the operator workstation, keep the session running:

```bash
aws ssm start-session --target "$INSTANCE_ID" --region "$AWS_REGION" \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["8080"],"localPortNumber":["8080"]}'
```

Open http://localhost:8080/. This uses SSM port forwarding without an inbound HTTP rule.

## 12. Functional smoke test

- [ ] Home page and product list load.
- [ ] Product details and cart work.
- [ ] Checkout succeeds with fictional demonstration data.
- [ ] Required services are running; no unexplained restarts.

HTTP 200 alone is not evidence that the business flow works. Never enter real payment details into the demo.

## 13. Troubleshooting scenarios

| Problem | Investigation |
| --- | --- |
| Web store inaccessible | `"${COMPOSE[@]}" ps -a`, `"${COMPOSE[@]}" logs --tail=100 frontend-proxy`, `sudo ss -lntp`; verify SSM tunnel |
| Container restarting | `"${COMPOSE[@]}" logs --tail=200 SERVICE_NAME`; review dependencies and configuration |
| High CPU or memory | `top`, `free -h`, `sudo docker stats --no-stream`; examine load generator and resources |
| Full disk | `df -h`, `sudo docker system df`; identify unused resources; approved storage expansion if needed |

Do not blindly delete volumes, images or logs.

## 14. Acceptance criteria

- [ ] EC2 deployed using approved sizing, encrypted storage and restricted network access.
- [ ] Docker/Compose working; exact approved commit recorded.
- [ ] Required application containers running; authorized SSM access works.
- [ ] Functional smoke test passed.
- [ ] Evidence, errors and fixes recorded in Jira/Confluence; reviewer approval received.

## 15. Cleanup

```bash
"${COMPOSE[@]}" down
```

This stops the project without deleting named volumes. Stop EC2 if it will be reused, or terminate the dedicated lab after approval. Check EBS, snapshots, public IPv4 and other retained billable resources. Stopping the instance does not remove all AWS charges.

## 16. References

- https://opentelemetry.io/docs/demo/docker-deployment/
- https://docs.docker.com/engine/install/ubuntu/
- https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html

**Validation status:** Planned, not executed on live AWS. Record actual results before marking the ticket Done.
