<img width="1478" height="718" alt="image" src="https://github.com/user-attachments/assets/ba22041b-c49a-4494-bd4e-c43c0f24a3ac" />


---

# E-Commerce DevSecOps — Day 02: Astronomy Shop Deployment

**CloudOps Engineering | Sprint 1 — Project Onboarding & Knowledge Transfer**

## 1. Jira Ticket

| Field | Details |
|---|---|
| Ticket | [ECD-13](https://abhipraydh96.atlassian.net/browse/ECD-13) |
| Title | Run local Astronomy Shop baseline |
| Epic | Project Onboarding & KT |
| Priority | High |
| Business Requirement | Validate the existing application before cloud implementation. |
| Acceptance Criteria | Deploy the application, perform functional testing, troubleshoot issues and document findings. |

**GitHub Repository:** https://github.com/cloudops-engineering/ecom-devops

**Confluence Documentation:** https://abhipraydh96.atlassian.net/wiki/spaces/ECD/pages/1441793

## 2. Objective

Establish a working baseline of the Astronomy Shop microservices application using Docker Compose in GitHub Codespaces before implementing cloud infrastructure and CI/CD automation.

## 3. Prerequisites

| Component | Recommended Configuration |
|---|---|
| Operating System | Ubuntu |
| CPU | 2 cores minimum for the initial attempt; 4 cores preferred |
| RAM | 8 GB |
| Storage | 32 GB |
| Tools | Git, Docker, Docker Compose, Make, Curl |

## 4. Create GitHub Codespace

1. Open the GitHub repository.
2. Click Code.
3. Select Codespaces.
4. Create a new Codespace.
5. Open the terminal.

## 5. Verify System Resources

```bash
nproc
free -h
df -h
cat /etc/os-release
```

## 6. Install Required Utilities

```bash
sudo apt update
sudo apt install -y git curl wget make jq unzip
```

Verify Docker and Docker Compose:

```bash
docker --version
docker compose version
docker info
```

If Docker Compose is missing on an Ubuntu system using distribution-provided Docker packages:

```bash
sudo apt install -y docker-compose-v2
```

If Docker was installed from Docker's official APT repository, install `docker-compose-plugin` instead.

Test Docker:

```bash
docker run --rm hello-world
```

## 7. Clone the Application Repository

```bash
cd /workspaces

git clone https://github.com/cloudops-engineering/ecom-project-astronomy.git

cd ecom-project-astronomy

git switch develop

git pull --ff-only origin develop

ls -la
```

Skip cloning if the Codespace already contains the repository.

Verify the repository:

```bash
pwd
git branch
git remote -v
git rev-parse HEAD
```

## 8. Prepare Environment Configuration

Check whether the required environment files exist:

```bash
ls -la
```

If `.env` and `.env.override` are missing, recover them from a compatible upstream revision.

```bash
UPSTREAM_REF=bc82e79f8e7224c4604e9f6bf1df2d81cd471d73

UPSTREAM_BASE="https://raw.githubusercontent.com/open-telemetry/opentelemetry-demo/$UPSTREAM_REF"

umask 077

if [ ! -f .env ]; then
  curl -fL "$UPSTREAM_BASE/.env" -o .env
fi

if [ ! -f .env.override ]; then
  curl -fL "$UPSTREAM_BASE/.env.override" -o .env.override
fi
```

Verify the files:

```bash
ls -l .env .env.override
```

Never commit personal access tokens, passwords or sensitive environment variables.

## 9. Understand Docker Compose Files

| File | Description |
|---|---|
| compose.yaml | Core application microservices |
| compose.full.yaml | Additional services including Kafka |
| compose.observability.yaml | Monitoring and observability services |
| compose.extras.yaml | Optional customizations |
| .env | Environment configuration |
| .env.override | Local configuration overrides |
| Makefile | Automated application management commands |

## 10. Validate Application Configuration

```bash
export DEMO_VERSION=3.2.0
export LOCUST_AUTOSTART=false
```

Validate the Compose configuration:

```bash
docker compose --env-file .env --env-file .env.override -f compose.yaml config --quiet
```

List all application services:

```bash
docker compose --env-file .env --env-file .env.override -f compose.yaml config --services
```

## 11. Deploy the Application

```bash
docker compose --env-file .env --env-file .env.override -f compose.yaml up -d --no-build
```

### Command Explanation

- `up`: Creates and starts containers.
- `-d`: Runs containers in detached mode.
- `--no-build`: Uses existing container images instead of building them.
- `DEMO_VERSION`: Specifies the application image version.
- `LOCUST_AUTOSTART=false`: Disables automatic load generation.

## 12. Verify Application Deployment

Check running containers:

```bash
docker compose ps
docker ps
```

Inspect resource consumption:

```bash
docker stats --no-stream
```

Verify HTTP connectivity:

```bash
curl -I http://localhost:8080
```

Expected result: HTTP 200 OK.

An HTTP 200 response confirms frontend connectivity but does not guarantee that every microservice is functioning correctly.

## 13. Access Application in Browser

1. Open the Ports tab in GitHub Codespaces.
2. Select Forward a Port.
3. Enter port 8080.
4. Keep port visibility Private.
5. Click Open in Browser.

## 14. Functional Testing

- [ ] Verify application homepage.
- [ ] Browse available products.
- [ ] Add a product to the cart.
- [ ] Perform a demo checkout using dummy data.
- [ ] Verify application logs.
- [ ] Confirm container health.

## 15. Troubleshooting

### High CPU Utilization

```bash
top
```

```bash
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head -15
```

```bash
docker stats --no-stream
```

If the load generator is identified as the source of unnecessary CPU consumption:

```bash
docker compose stop load-generator
```

Identify the root cause before stopping any process.

### Container Failure

```bash
docker compose ps -a
```

```bash
docker compose logs --tail=100 frontend
```

```bash
docker compose logs --tail=100 frontend-proxy
```

### System Resource Verification

```bash
uptime
free -h
df -h
```

## 16. Optional: Deploy Monitoring Stack

After confirming resource availability and core application functionality:

```bash
make start-minimal
```

| Service | URL Path |
|---|---|
| Astronomy Shop | / |
| Grafana | /grafana/ |
| Jaeger | /jaeger/ui/ |
| Load Generator | /loadgen/ |
| Feature Flags | /feature/ |

Use the private forwarded Codespaces URL to access these services.

## 17. Application Cleanup

For the core deployment:

```bash
docker compose --env-file .env --env-file .env.override -f compose.yaml down
```

If the optional monitoring stack was started:

```bash
docker compose --env-file .env --env-file .env.override \
  -f compose.yaml -f compose.observability.yaml \
  -f compose.extras.yaml down
```

```bash
docker ps -a
docker system df
```

Stop the Codespace when the exercise is finished.

Avoid removing persistent volumes without approval.

## 18. Definition of Done

- [ ] GitHub Codespace configured.
- [ ] Docker and Docker Compose verified.
- [ ] Application configuration validated.
- [ ] Application containers running.
- [ ] Application accessible in browser.
- [ ] Functional testing completed.
- [ ] Resource utilization and logs reviewed.
- [ ] Implementation evidence documented in Confluence.
- [ ] Application cleanup completed.
- [ ] Jira ticket updated and reviewed.

## 19. Interview Scenarios

1. Why do we validate an existing application before migrating it to the cloud?
2. What happens when hidden configuration files are missing?
3. Why is Docker Compose useful for microservices applications?
4. What is the difference between building and pulling Docker images?
5. How would you troubleshoot high CPU utilization?
6. Why is HTTP 200 insufficient to confirm complete application health?
7. How would you troubleshoot a running container that is not accessible through the browser?
8. How do you document implementation evidence and close a Jira ticket?

## 20. References

- [OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo)
- [Docker Deployment Documentation](https://opentelemetry.io/docs/demo/docker-deployment/)
- [GitHub Codespaces](https://docs.github.com/en/codespaces)
- [Jira Ticket ECD-13](https://abhipraydh96.atlassian.net/browse/ECD-13)

---

**Maintained by CloudOps Engineering**

This is a practical DevOps training project based on the open-source OpenTelemetry Astronomy Shop application.
