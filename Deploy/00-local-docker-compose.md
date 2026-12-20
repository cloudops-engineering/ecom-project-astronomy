# Phase 0 — Local Deployment of Astronomy Shop using Docker Compose

CloudOps Engineering | E-Commerce DevSecOps | Local development baseline

**Verified milestone:** Docker Engine and Compose were verified in Codespaces, and the application responded successfully through Envoy (HTTP 200). End-to-end checkout, container health, and cleanup evidence remain outstanding.

## 1. Jira ticket and business requirement

| Field | Details |
| --- | --- |
| Ticket | ECD-13 |
| Ticket title | Run local Astronomy Shop baseline |
| Epic | ECD-1 — Project Onboarding & KT |
| Priority | High |
| Verification status | Local frontend deployment verified |
| Business requirement | Validate the application before cloud implementation. |
| Acceptance criteria | Start the approved reduced profile; complete a synthetic browse, cart and checkout smoke test; record logs and cleanup steps. |
| Expected evidence | Reviewed implementation or documentation, validation output and Jira update. |
| Scope | Development baseline in a dedicated Codespace; no production deployment, AWS provisioning, custom image build, or automated CI/CD in this exercise. |

GitHub Codespaces is a hosted development environment; “local” here means the application runs inside the development Docker environment, not on a production Kubernetes cluster.

## Deployment architecture

```mermaid
flowchart TD
    Repo[GitHub application repository] --> CS
    Images[Approved upstream container images] --> DC
    subgraph CS[GitHub Codespaces — development environment]
        DC[Docker Engine and Compose] --> Envoy[Frontend proxy 8080]
        Envoy --> Frontend[Frontend]
        Frontend --> Services[Application microservices]
        Services --> Data[Data services]
        Services --> OTel[OpenTelemetry Collector]
    end
    User[Authorized browser user] --> Forwarding[Private forwarded port 8080]
    Forwarding --> Envoy
```

## 2. Why we changed the environment

The initial Ubuntu lab environment had Docker Engine installed and running, but the CLI did not recognize docker compose. It had only 1 vCPU and approximately 2 GiB RAM. 

```bash
docker --version
docker compose version
docker info
```

On Ubuntu 24.04 using distribution packages, the missing Compose component can be installed as follows (not necessary in the later Codespace).

```bash
sudo apt update
sudo apt install -y docker-compose-v2
docker compose version
```

Because the original host had insufficient resources for the complete service stack, we moved the exercise to GitHub Codespaces. A minimal/core deployment was selected to reduce CPU and memory demand.

## 3. Step 1 — Create or open a GitHub Codespace

- Open the repository in GitHub and select Code → Codespaces → Create codespace. For this session, an existing Codespace was used.
- Recommended for this exercise: a 2-core, 8 GiB RAM Codespace for the core stack; consider 4 cores only if resources and billing allow. Keep all forwarded application ports private.
- Open the terminal. 

```bash
pwd
nproc
free -h
df -h
cat /etc/os-release
```

| Resource | Observed in Codespace |
| --- | --- |
| Operating system | Ubuntu 24.04 LTS |
| CPU | 2 vCPUs |
| Memory | Approximately 8 GiB |
| Workspace storage | Approximately 32 GB total |
| Docker environment | Linux x86\_64; Docker server inside Codespaces |

Storage and memory are snapshots, not guaranteed headroom. The image pull can consume additional disk space, and the 2-core machine can experience CPU saturation. Do not resize or incur additional charges without approval.

## 4. Step 2 — Install required utilities and verify Docker

The following commands were executed successfully to install or verify the supporting utilities.

```bash
sudo apt update
sudo apt install -y git curl wget make jq unzip
```

```bash
docker --version
docker compose version
docker info
```

No Docker or Compose installation was needed in Codespaces. Docker info established that the daemon was reachable. Optional container-level verification (recommended; output not supplied):

```bash
docker run --rm hello-world
```

## 5. Step 3 — Clone the engineering repository

The organization repository contains the imported Astronomy Shop source. Clone it in a separate workspace directory. The training source clone was named ecom-devops; the commands below use the current public project repository. If already cloned, skip git clone and enter the existing directory. These are the documented steps for repeating the session.

```bash
cd /workspaces
git clone https://github.com/cloudops-engineering/ecom-project-astronomy.git ecom-devops
cd ecom-devops
git switch develop
git pull --ff-only origin develop
ls -la
```

```bash
pwd
git branch --show-current
git remote -v
git rev-parse HEAD
```

Expected working directory: /workspaces/ecom-devops. The integration branch is develop. If access is denied, request individual repository access or create a Codespace directly from the organization repository. Never embed a personal access token in the clone URL, share credentials, or commit secrets.

## 6. Step 4 — Recover missing environment configuration

During Day 01, the source import used mv \*; shell globbing omitted root dotfiles. Repository inspection confirmed .env and .env.override were absent on main and develop. Do not blindly use upstream main, which has changed since the initial import.

For reproducibility, the investigation identified upstream commit [bc82e79f8e7224c4604e9f6bf1df2d81cd471d73](https://github.com/open-telemetry/opentelemetry-demo/commit/bc82e79f8e7224c4604e9f6bf1df2d81cd471d73). The training investigation identified this snapshot, and the current public repository's develop branch compose.yaml blob matches this upstream commit. Both upstream environment files were verified to exist at that revision. This is evidence of compatibility, not complete full-tree verification.

In the ecom-devops directory, download the original upstream defaults only if the files do not exist. The corresponding commands were given during the session; actual download output and local file checks are not present in the supplied transcript.

```bash
cd /workspaces/ecom-devops
umask 077
UPSTREAM_REF=bc82e79f8e7224c4604e9f6bf1df2d81cd471d73
UPSTREAM_BASE=https://raw.githubusercontent.com/open-telemetry/opentelemetry-demo/$UPSTREAM_REF

if [ ! -f .env ]; then
  curl -fL "$UPSTREAM_BASE/.env" -o .env.download && mv .env.download .env
fi
if [ ! -f .env.override ]; then
  curl -fL "$UPSTREAM_BASE/.env.override" -o .env.override.download && mv .env.override.download .env.override
fi

test -f .env
test -f .env.override
ls -l .env .env.override
grep -E '^(IMAGE_NAME|IMAGE_VERSION|DEMO_VERSION|ENVOY_PORT)=' .env
```

The verified upstream defaults include IMAGE\_NAME=ghcr.io/open-telemetry/demo, IMAGE\_VERSION=3.2.0, DEMO\_VERSION=latest, and ENVOY\_PORT=8080. The runbook pins DEMO\_VERSION=3.2.0 for the suggested deployment; actual running image IDs/tags must still be recorded.

Stop if either download or file test fails. Treat .env.override as local configuration; never insert production credentials in the repository. Review the missing dotfiles, license/NOTICE, upstream provenance and .gitignore as a separate ticket/PR before making persistent repository changes. Do not copy upstream .git or overwrite organization history.

## 7. Step 5 — Understand deployment configuration

| File | Function |
| --- | --- |
| `compose.yaml` | Core web store, dependencies and telemetry collector; selected for the baseline. |
| `compose.full.yaml` | Additional services, including Kafka and dependent components. |
| `compose.observability.yaml` | Observability backends such as Grafana, Prometheus and Jaeger. |
| `compose.extras.yaml` | Optional extras/customizations layer. |
| `.env` | Upstream defaults for image repositories/tags, ports and configuration paths. |
| `.env.override` | Local overrides for developer-specific settings. |
| `Makefile` | Automation targets to launch supported combinations of Compose layers. |

The baseline intentionally uses only compose.yaml. It does not include the additional Kafka group or the full monitoring backends. A reduced deployment limits the initial resource demand.

## 8. Step 6 — Validate and start core services

The session instructed the following core deployment commands. Keep the same environment variables in the terminal for subsequent inspection/cleanup. The explicit --env-file flags in this runbook also apply .env.override and make the inputs unambiguous.

```bash
cd /workspaces/ecom-devops
export DEMO_VERSION=3.2.0
export LOCUST_AUTOSTART=false

docker compose --env-file .env --env-file .env.override -f compose.yaml config --quiet
docker compose --env-file .env --env-file .env.override -f compose.yaml config --services
```

A successful config --quiet returns without a configuration error. Stop and investigate if required variables, files or image names are missing.

```bash
docker compose --env-file .env --env-file .env.override -f compose.yaml up -d --no-build
```

- up creates and starts the configured services, including the required networks and volumes.
- -d runs the containers in the background.
- --no-build uses the existing container images rather than building application source. Missing images are pulled as required according to Compose image-pull behavior.
- DEMO\_VERSION=3.2.0 selects the release-tagged demo images; LOCUST\_AUTOSTART=false disables the load generator’s automatic test traffic, reducing unnecessary load.

If a release tag cannot be pulled, capture the exact image and registry error. Do not silently substitute latest; agree on a compatible image tag and document it. Image pull output and exact deployed image digests were not captured in the supplied transcript.

## 9. Step 7 — Verify the running baseline

```bash
docker compose --env-file .env --env-file .env.override -f compose.yaml ps -a
docker stats --no-stream
curl -I http://localhost:8080
```

**Verified result:** the frontend returned HTTP 200 OK through the Envoy proxy during the training session.

| Observation | Meaning |
| --- | --- |
| HTTP 200 OK | The HTTP request to the web frontend succeeded. |
| x-powered-by: Next.js | Response identifies the frontend application framework. |
| server: envoy | The request was served via Envoy proxy. |

HTTP 200 provides frontend connectivity evidence only. It does not demonstrate every microservice is healthy, that checkout works, or that a load or performance target has been achieved.

## 10. Step 8 — Access the application in the browser

- In Codespaces (VS Code web), open the Ports view in the bottom panel.
- Select Forward a Port and enter 8080.
- Open the forwarded URL in the browser. Keep visibility Private; do not expose demo administration or internal service endpoints.
- Browse the product catalog, add a synthetic product to the cart, and complete the simulated checkout. Use only dummy test information. Capture the result with a screenshot or terminal evidence.

The application endpoint inside the Codespace is http://localhost:8080. The external forwarded URL is generated by Codespaces; do not replace it with a guessed URL. Browser forwarding and checkout success have not been confirmed in the supplied transcript.

## 11. Troubleshooting — High CPU utilization

A high CPU utilization warning was observed during the training session. The root cause has not been established: it may be startup, image extraction, background processes, or container workload. Diagnose before taking action.

```bash
uptime
free -h
df -h
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head -15
docker stats --no-stream
docker compose --env-file .env --env-file .env.override -f compose.yaml ps -a
```

For interactive analysis use top (Shift+P sorts by CPU usage, q exits). If the load-generator is running and is confirmed unnecessary for this functional smoke test, stop only that service:

```bash
docker compose --env-file .env --env-file .env.override -f compose.yaml stop load-generator
```

Capture the before/after CPU readings if corrective action is taken. Do not kill processes blindly, remove persistent volumes, or claim a resolved RCA without evidence. If saturation persists, consider a higher-capacity Codespace after approval and quota/billing review.

## 12. Other common deployment problems

| Symptom | Diagnostic / action |
| --- | --- |
| docker: unknown command: docker compose | Verify Docker installation and the platform-specific Compose plugin; on Ubuntu distribution Docker use docker-compose-v2. |
| Cannot connect to Docker daemon | Inspect docker info. In Codespaces, verify the dev container supports Docker; do not assume systemd is available. |
| Unset variables or invalid image references | Check .env and .env.override, selected upstream ref, and docker compose config --quiet. |
| Image pull error | Identify the specific image/tag, registry access, DNS or disk constraint; retry only after fixing cause. |
| Container exited or restarting | Inspect docker compose ps -a, docker compose logs --tail=100 SERVICE, and resource usage. |
| Port 8080 not accessible | Check curl inside Codespaces, frontend-proxy logs and private port forwarding; verify port conflicts. |

## 13. Collect evidence and clean up

Record the Git commit SHA, resolved images, service status, sanitized logs, screenshots, and the functional smoke-test result. Capture only non-sensitive outputs; never paste .env values wholesale into Jira or Confluence.

```bash
git rev-parse HEAD
docker compose --env-file .env --env-file .env.override -f compose.yaml config --images
docker compose --env-file .env --env-file .env.override -f compose.yaml ps -a
docker compose --env-file .env --env-file .env.override -f compose.yaml logs --tail=100 frontend frontend-proxy
curl -I http://localhost:8080
```

When the exercise is finished, stop and remove core containers and network. Preserve named data volumes by default; avoid --volumes unless intentional deletion is approved.

```bash
docker compose --env-file .env --env-file .env.override -f compose.yaml down
docker ps -a
docker system df
```

Stop the Codespace from GitHub Codespaces when no longer needed to reduce compute usage. Cleanup output has not yet been supplied.

## 14. Acceptance criteria and completion evidence

| Acceptance criterion | Evidence / status |
| --- | --- |
| Development environment ready | Verified: Ubuntu, Docker, Compose, 2 vCPUs and approximately 8 GiB RAM. |
| Reduced profile started | Frontend endpoint returned 200; capture docker compose ps and image references to verify the exact deployed profile. |
| Browse, cart and demo checkout smoke test | Pending — browser and functional test evidence required. |
| Logs and resource usage recorded | Pending — CPU warning observed; container logs, utilization and diagnosis not supplied. |
| Cleanup documented | Commands provided; execution remains pending. |
| Documentation and Jira update | This implementation document records the known evidence. Link the runbook and record sanitized validation evidence in ECD-13 after remaining tests. |

Definition of done: obtain peer/lead review, attach the actual validation evidence and cleanup result, and follow the team's Jira review and closure process. This public runbook does not alter Jira status.

## 15. Optional next iteration — Minimal deployment with observability

After core functionality is verified, and adequate memory/disk capacity is available, the repository supports make start-minimal for the core services plus observability and extras. It requires both environment files. This is a later exercise, not evidence from the current baseline.

```bash
make start-minimal
```

Use the same supported layers for inspection and shutdown. Do not use make stop unless you intend to remove the volumes; the repository’s Makefile stop target includes --volumes.

```bash
docker compose --env-file .env --env-file .env.override \
  -f compose.yaml -f compose.observability.yaml -f compose.extras.yaml down
```

## 16. Interview and knowledge-transfer discussion

- Why do we start an existing application before implementing Cloud infrastructure and CI/CD?
- What happens when mv \* is used during repository import? How do we restore omitted configuration from a verified revision?
- Why is an HTTP 200 response insufficient to prove end-to-end health?
- How would you distinguish high CPU due to image extraction, background processes and a microservice?
- What is the difference between pulling existing images and building service images from the source code?

## 17. Next phase

Continue with [Phase 1 — Manual AWS EC2 deployment](01-ec2-docker-compose.md) after completing the remaining functional checks.

## 18. References

- <https://github.com/cloudops-engineering/ecom-project-astronomy>
- <https://github.com/open-telemetry/opentelemetry-demo/commit/bc82e79f8e7224c4604e9f6bf1df2d81cd471d73>
- <https://opentelemetry.io/docs/demo/docker-deployment/>
- <https://docs.github.com/en/codespaces/developing-in-a-codespace/forwarding-ports-in-your-codespace>

**Publication note:** Raw terminal outputs and private workspace details are intentionally omitted. Local frontend connectivity was verified during training; full business-flow verification, exact running image digests, and cleanup evidence remain separate checks. No AWS resources were provisioned in this phase.
