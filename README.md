<!-- markdownlint-disable-next-line -->
# <img src="https://opentelemetry.io/img/logos/opentelemetry-logo-nav.png" alt="OTel logo" width="45"> OpenTelemetry Demo

[![Slack](https://img.shields.io/badge/slack-@cncf/otel/demo-brightgreen.svg?logo=slack)](https://cloud-native.slack.com/archives/C03B4CWV4DA)
[![Version](https://img.shields.io/github/v/release/open-telemetry/opentelemetry-demo?color=blueviolet)](https://github.com/open-telemetry/opentelemetry-demo/releases)
[![Commits](https://img.shields.io/github/commits-since/open-telemetry/opentelemetry-demo/latest?color=ff69b4&include_prereleases)](https://github.com/open-telemetry/opentelemetry-demo/graphs/commit-activity)
[![Downloads](https://img.shields.io/docker/pulls/otel/demo)](https://hub.docker.com/r/otel/demo)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg?color=red)](https://github.com/open-telemetry/opentelemetry-demo/blob/main/LICENSE)
[![Telemetry Tests](https://github.com/open-telemetry/opentelemetry-demo/actions/workflows/run-telemetry-tests.yml/badge.svg)](https://github.com/open-telemetry/opentelemetry-demo/actions/workflows/run-telemetry-tests.yml)
[![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/opentelemetry-demo)](https://artifacthub.io/packages/helm/opentelemetry-helm/opentelemetry-demo)
[![FOSSA Status](https://app.fossa.com/api/projects/custom%2B162%2Fgithub.com%2Fopen-telemetry%2Fopentelemetry-demo.svg?type=shield&issueType=license)](https://app.fossa.com/projects/custom%2B162%2Fgithub.com%2Fopen-telemetry%2Fopentelemetry-demo?ref=badge_shield&issueType=license)
[![FOSSA Status](https://app.fossa.com/api/projects/custom%2B162%2Fgithub.com%2Fopen-telemetry%2Fopentelemetry-demo.svg?type=shield&issueType=security)](https://app.fossa.com/projects/custom%2B162%2Fgithub.com%2Fopen-telemetry%2Fopentelemetry-demo?ref=badge_shield&issueType=security)
[![OpenSSF Scorecard for opentelemetry-demo](https://api.scorecard.dev/projects/github.com/open-telemetry/opentelemetry-demo/badge)](https://scorecard.dev/viewer/?uri=github.com/open-telemetry/opentelemetry-demo)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/9247/badge)](https://www.bestpractices.dev/en/projects/9247)

## Welcome to the OpenTelemetry Astronomy Shop Demo

This repository contains the OpenTelemetry Astronomy Shop, a microservice-based
distributed system intended to illustrate the implementation of OpenTelemetry in
a near real-world environment.

Our goals are threefold:

- Provide a realistic example of a distributed system that can be used to
  demonstrate OpenTelemetry instrumentation and observability.
- Build a base for vendors, tooling authors, and others to extend and
  demonstrate their OpenTelemetry integrations.
- Create a living example for OpenTelemetry contributors to use for testing new
  versions of the API, SDK, and other components or enhancements.

We've already made [huge
progress](https://github.com/open-telemetry/opentelemetry-demo/blob/main/CHANGELOG.md),
and development is ongoing. We hope to represent the full feature set of
OpenTelemetry across its languages in the future.

If you'd like to help (**which we would love**), check out our [contributing
guidance](./CONTRIBUTING.md).

If you'd like to extend this demo or maintain a fork of it, read our
[fork guidance](https://opentelemetry.io/docs/demo/forking/).

## Quick start

You can be up and running with the demo in a few minutes. Check out the docs for
your preferred deployment method:

- [Docker](https://opentelemetry.io/docs/demo/docker_deployment/)
- [Kubernetes](https://opentelemetry.io/docs/demo/kubernetes_deployment/)

## Documentation

For detailed documentation, see [Demo Documentation][docs]. If you're curious
about a specific feature, the [docs landing page][docs] can point you in the
right direction.

## Demos featuring the Astronomy Shop

We welcome any vendor to fork the project to demonstrate their services and
adding a link below. The community is committed to maintaining the project and
keeping it up to date for you.

|                           |                |                                  |
|---------------------------|----------------|----------------------------------|
| [AlibabaCloud LogService] | [Google Cloud] | [Rootprint]                      |
| [Amazon Web Services]     | [Grafana Labs] | [Sentry]                         |
| [Apache Doris]            | [Guance]       | [ServiceNow Cloud Observability] |
| [AppDynamics]             | [Honeycomb.io] | [SigNoz]                         |
| [Aspecto]                 | [Instana]      | [SolarWinds Observability]       |
| [Axiom]                   | [Kloudfuse]    | [Splunk]                         |
| [Axoflow]                 | [Kopai]        | [Sumo Logic]                     |
| [Azure Data Explorer]     | [Last9]        | [Tayga]                          |
| [Bronto]                  | [Liatrio]      | [TelemetryHub]                   |
| [Causely]                 | [Logz.io]      | [Teletrace]                      |
| [ClickStack]              | [New Relic]    | [Tinybird]                       |
| [Coralogix]               | [Oodle]        | [Trace0]                         |
| [Dash0]                   | [OpenObserve]  | [Tracetest]                      |
| [Datadog]                 | [OpenSearch]   | [Tsuga]                          |
| [Dynatrace]               | [Oracle]       | [Uptrace]                        |
| [Elastic]                 | [Parseable]    | [VictoriaMetrics]                |

## Contributing

To get involved with the project see our [CONTRIBUTING](CONTRIBUTING.md)
documentation. Our [SIG Calls](CONTRIBUTING.md#join-a-sig-call) are every other
Wednesday at 8:30 AM PST and anyone is welcome.

New to CNCF Slack? [Create an account](https://slack.cncf.io/) first, then join
us in
[`#otel-community-demo`](https://cloud-native.slack.com/archives/C03B4CWV4DA).

### Maintainers

- [Cyrille Le Clerc](https://github.com/cyrille-leclerc), Datadog
- [Juliano Costa](https://github.com/julianocosta89), Dash0
- [Shenoy Pratik](https://github.com/ps48), AWS OpenSearch

For more information about the maintainer role, see the [community repository](https://github.com/open-telemetry/community/blob/main/guides/contributor/membership.md#maintainer).

### Approvers

- [D&#xF3;nal O'Sullivan](https://github.com/osullivandonal), Elastic
- [Matthew Wimpelberg](https://github.com/mwimpelberg28), Grafana Labs
- [Piotr Kie&#x142;kowicz](https://github.com/Kielek), Splunk

For more information about the approver role, see the [community repository](https://github.com/open-telemetry/community/blob/main/guides/contributor/membership.md#approver).

### Emeritus

- [Austin Parker](https://github.com/austinlparker), Maintainer
- [Carter Socha](https://github.com/cartersocha), Maintainer
- [Cedric Ziel](https://github.com/cedricziel), Approver
- [Michael Maxwell](https://github.com/mic-max), Approver
- [Mikko Viitanen](https://github.com/mviitane), Maintainer
- [Morgan McLean](https://github.com/mtwo), Approver
- [Penghan Wang](https://github.com/wph95), Approver
- [Pierre Tessier](https://github.com/puckpuck), Maintainer
- [Reiley Yang](https://github.com/reyang), Approver
- [Roger Coll](https://github.com/rogercoll), Maintainer
- [Ziqi Zhao](https://github.com/fatsheep9146), Approver

For more information about the emeritus role, see the [community repository](https://github.com/open-telemetry/community/blob/main/guides/contributor/membership.md#emeritus-maintainerapprovertriager).

### Thanks to all the people who have contributed

[![contributors](https://contributors-img.web.app/image?repo=open-telemetry/opentelemetry-demo)](https://github.com/open-telemetry/opentelemetry-demo/graphs/contributors)

[docs]: https://opentelemetry.io/docs/demo/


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
