# Astronomy Shop — AWS Deployment Runbooks

A practical CloudOps Engineering training project based on the open-source [OpenTelemetry Demo (Astronomy Shop)](https://github.com/open-telemetry/opentelemetry-demo). The goal is to simulate a real engineering team's application delivery workflow, from manual cloud deployment to automated releases and Kubernetes.

## Implementation roadmap

| Phase | Runbook | Role | Status |
| --- | --- | --- | --- |
| 1 | [Manual EC2 deployment](01-ec2-docker-compose.md) | Cloud Engineer | Planned |
| 2 | [Jenkins CI/CD, ECR and EC2](02-jenkins-ecr-ec2.md) | DevOps Engineer | Planned |
| 3 | [EKS deployment with Helm](03-eks-helm.md) | Cloud DevOps Engineer | Planned |

The team has previously validated Git/GitHub collaboration and local Docker Compose deployment in its training environment. These runbooks describe the **next planned AWS tasks**, not verified cloud deployments.

## How to use

1. Read the runbooks in order.
2. Configure an approved AWS sandbox and spending budget; no phase is guaranteed to be free.
3. Replace all example values with your own approved environment configuration.
4. Use the application source repository and an exact reviewed Git commit, not the Deploy directory, when executing build/deployment steps.
5. Verify Compose file names, environment files, build configuration and the matching Helm chart version against the imported application revision.
6. Capture actual results and failures in the assigned Jira ticket and team documentation.

## Engineering workflow

Jira ticket → Teams discussion → Feature branch → Implementation → Pull request → Review → Testing → Confluence documentation → Jira Done.

## Scope and safety

- Documentation-only changes in the application repository: no secrets, real account IDs, IAM keys, credentials or private deployment data.
- The initial EC2 and EKS labs use restricted access and do not expose application or administration ports directly to the internet.
- Phase 2 builds and publishes the frontend service; the complete Compose deployment uses approved images for the other services. It is not an all-service build pipeline.
- These examples have not been executed against a live AWS account or the team's exact imported source. Review and test before use.
- Production hardening, full security gates, Terraform, and automated EKS delivery are subsequent tasks.

## Upstream references

- [OpenTelemetry Demo architecture](https://opentelemetry.io/docs/demo/architecture/)
- [Docker deployment](https://opentelemetry.io/docs/demo/docker-deployment/)
- [Kubernetes deployment](https://opentelemetry.io/docs/demo/kubernetes-deployment/)
