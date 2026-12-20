
# CloudOps Engineering — DevOps Project Interview Guide

## Project 01: E-Commerce Cloud Modernization & DevSecOps

| Project Information | Details |
|---|---|
| Application | OpenTelemetry Astronomy Shop |
| Architecture | Microservices |
| Role | DevOps Engineer |
| Source Control | GitHub |
| Project Management | Jira |
| Documentation | Confluence |
| Team Communication | Microsoft Teams |
| Development Environment | GitHub Codespaces |
| Containerization | Docker and Docker Compose |

> This is a hands-on DevOps training project based on an open-source application. Candidates should describe completed activities as practical experience, simulated incidents as exercises, and upcoming implementations as planned work.

---

## Table of Contents

1. Project Onboarding and Team Collaboration
2. Git and GitHub
3. Branching Strategy and Pull Requests
4. Application Architecture
5. GitHub Codespaces and Environment Setup
6. Docker and Docker Compose
7. Real-Time Troubleshooting Scenarios
8. Industry Best Practices
9. Interview Preparation Guidelines

---

# 1. Project Onboarding and Team Collaboration

### Q1. Can you explain your current project?

**Answer:**

I am working on an E-Commerce DevSecOps training project based on the open-source OpenTelemetry Astronomy Shop application.

It is a microservices-based application where users can browse products, add products to their cart and perform simulated purchases.

Our objective is to implement CI/CD, automated deployments, security scanning, cloud infrastructure and monitoring.

So far, we have completed repository setup, source-code import, pull requests and local application deployment.

### Q2. What are your roles and responsibilities as a DevOps Engineer?

**Answer:**

My responsibilities include:

- Managing source code and repositories.
- Managing application environments.
- Implementing deployment automation.
- Configuring CI/CD pipelines.
- Implementing security controls.
- Managing infrastructure.
- Troubleshooting application issues.
- Maintaining technical documentation.

Currently, I have worked on repository setup, branching, pull requests and local application deployment. The remaining implementations are planned.

### Q3. How do different teams collaborate?

**Answer:**

Developers maintain application code, QA engineers validate functionality, DevOps engineers manage infrastructure and delivery, and security engineers help review security controls.

We coordinate through Jira tickets, meetings, Microsoft Teams, technical documentation and pull requests.

Application quality and security are shared responsibilities.

### Q4. What happens in a daily stand-up meeting?

**Answer:**

During the daily stand-up, I explain:

- What I completed previously.
- What I am planning to work on today.
- Whether I have any blockers.

For example, yesterday I completed the application deployment. Today, I will investigate microservice dependencies.

Detailed troubleshooting discussions are handled separately with the relevant engineers.

### Q5. How do you communicate a technical blocker?

**Answer:**

I investigate the problem, collect error messages and document what I have already tried.

If I require support, I update the Jira ticket and inform the appropriate team through Microsoft Teams.

I explain the problem, impact, investigation and required support.

Critical incidents are escalated immediately instead of waiting for the next stand-up.

### Q6. Which collaboration tools do you use?

**Answer:**

| Tool | Purpose |
|---|---|
| Microsoft Teams | Communication and meetings |
| Jira | Task management and progress tracking |
| Confluence | Technical documentation and knowledge sharing |
| GitHub | Source code management and reviews |
| GitHub Codespaces | Development and application testing |

### Q7. What is the difference between Jira and Confluence?

**Answer:**

Jira is used to track work, responsibilities, deadlines and progress.

Confluence is used to maintain technical documentation, architecture diagrams, deployment procedures and troubleshooting guides.

For example, our local deployment task is tracked in Jira, while its deployment procedure is documented in Confluence.

### Q8. What are acceptance criteria?

**Answer:**

Acceptance criteria are measurable conditions that must be satisfied before a task can be considered complete.

For our application deployment task, acceptance criteria may include:

- Successful application startup.
- Application accessibility.
- Business functionality verification.
- Technical documentation.
- Required testing evidence.

### Q9. Explain the lifecycle of a Jira ticket.

**Answer:**

A Jira ticket is created, prioritized and assigned to an engineer.

The engineer understands the requirements, implements the changes, tests the solution, completes the required review and provides evidence.

A typical workflow is:

To Do → In Progress → Review → Done

The actual workflow depends on the company's Jira configuration.

### Q10. When should a Jira ticket be marked as Done?

**Answer:**

Only after:

- Acceptance criteria are satisfied.
- Implementation is completed.
- Required testing is successful.
- Required reviews are completed.
- Documentation and evidence are available.

If verification is pending, the ticket should remain open.

---

# 2. Git and GitHub

### Q11. What is the difference between Git and GitHub?

**Answer:**

Git is a distributed version control tool used to track source code changes.

GitHub is a platform used to host Git repositories, collaborate with team members and review code through pull requests.

In our project, we use Git commands locally and GitHub for team collaboration.

### Q12. Why did you create a GitHub organization?

**Answer:**

We created the `cloudops-engineering` organization to manage project repositories centrally.

This allows the team to manage:

- Repository ownership.
- User access.
- Team permissions.
- Collaboration.
- Security policies.

Repositories should belong to the organization rather than depending entirely on individual developers.

### Q13. Why did you import the original OpenTelemetry repository?

**Answer:**

Our focus is DevOps rather than application development from scratch.

We selected an existing open-source application and imported its source code into our organization so that we could implement infrastructure, deployment automation, security and monitoring.

For a controlled import, we should preserve the upstream version information, required licensing and attribution.

A complete repository migration is different from an initial source import because it may require preserving Git history, branches, tags and Git LFS objects.

### Q14. What is the difference between cloning and forking?

**Answer:**

Cloning creates a local copy of a Git repository.

Forking creates a separate hosted repository under another account or organization, maintaining an upstream relationship.

We used cloning for the initial source import.

### Q15. What is a Personal Access Token?

**Answer:**

A Personal Access Token is a credential used for authorized GitHub operations.

I prefer organization-approved authentication methods such as Git Credential Manager, GitHub CLI or SSH.

If a PAT is required, I use minimum permissions, configure an expiration date and store it securely.

For automation, I prefer scoped workflow credentials, GitHub Apps or short-lived workload identities where appropriate.

Tokens must never be committed to source code or exposed in documentation.

### Q16. Why do you configure Git username and email?

**Answer:**

Git uses this information to identify the author of a commit.

These settings identify commit authorship but do not authenticate us to GitHub.

```bash
git config user.name "Your Name"
git config user.email "your-approved-email@example.com"
```

### Q17. What is the .git directory?

**Answer:**

The `.git` directory contains Git repository metadata, including commit history, branch references and configuration.

We should not overwrite the `.git` directory when importing source files into another initialized repository.

### Q18. Explain git add, git commit and git push.

**Answer:**

- `git add` stages intended changes.
- `git commit` records staged changes locally.
- `git push` sends commits to the remote repository.

Before committing, I review my changes and ensure sensitive files are excluded.

```bash
git status
git diff
git add path/to/changed-file
git diff --cached
git commit -m "ECD-12: Document application architecture"
git push -u origin HEAD
```

I replace the example file path with the actual changed file.

### Q19. What is git remote?

**Answer:**

A Git remote represents another repository from which we can fetch or push changes.

I verify the remote URL before pushing changes to ensure I am working with the correct organization repository.

```bash
git remote -v
```

### Q20. What is the difference between git fetch and git pull?

**Answer:**

`git fetch` downloads remote changes without integrating them into my current branch.

`git pull` downloads and integrates changes into my current branch according to the configured Git strategy.

I use fetch when I want to review incoming changes before integrating them.

---

# 3. Branching Strategy and Pull Requests

### Q21. What branching strategy are you following?

**Answer:**

Our project currently uses `main` and `develop` branches.

For individual tasks, we plan to use short-lived feature branches and merge changes through reviewed pull requests.

```mermaid
flowchart TD
    A[Develop] --> B[Feature Branch]
    B --> C[Pull Request]
    C --> D[Peer Review and Required Checks]
    D --> E[Develop Integration]
    E --> F[Release Pull Request]
    F --> G[Main]
```

Other organizations may use GitHub Flow, GitFlow or trunk-based development depending on their release requirements.

Automated checks are part of our upcoming CI implementation.

### Q22. What is the purpose of different branches?

**Answer:**

| Branch | Purpose |
|---|---|
| main | Stable, release-ready code |
| develop | Integration of ongoing development |
| feature/* | Short-lived branch for an individual task |
| hotfix/* | Urgent, reviewed fix for released code |

Hotfix changes should also be integrated into relevant development branches when necessary.

### Q23. Why should developers avoid direct pushes to main?

**Answer:**

Direct pushes can introduce unreviewed changes into stable code.

We follow a pull request process so that changes can be reviewed, tested and approved before merging.

Production repositories should have enforceable branch protection and required checks.

### Q24. What is a pull request?

**Answer:**

A pull request is a proposal to review and merge changes from one branch into another.

In our project, we pushed the imported application code to `develop`, created a pull request and merged it into `main`.

### Q25. Who should review and approve a pull request?

**Answer:**

An authorized reviewer, technical lead or code owner should review the changes.

The reviewer checks:

- Whether requirements are satisfied.
- Code and configuration quality.
- Security concerns.
- Testing results.
- Potential impact.

Mandatory independent reviews should not be bypassed.

### Q26. What is a merge conflict?

**Answer:**

A merge conflict occurs when Git cannot automatically combine overlapping changes.

I synchronize my task branch, review the conflicting files, coordinate with the relevant developer, resolve the conflict and test the result.

Example of a merge-based workflow:

```bash
git fetch origin
git switch feature/ECD-12-architecture-review
git merge origin/develop
git status
```

After resolving an actual conflict:

```bash
git add path/to/resolved-file
git commit
git push
```

I never blindly overwrite another developer's changes.

### Q27. What is branch protection?

**Answer:**

Branch protection or rulesets are used to prevent uncontrolled changes to important branches.

They can enforce:

- Pull request reviews.
- Required approvals.
- Successful pipeline checks.
- Restrictions on direct pushes.
- Restrictions on force pushes.

Our training repository encountered a GitHub plan limitation affecting enforcement. Therefore, we follow the review process manually for now.

Manual review is not equivalent to enforced production branch protection.

### Q28. What happens if two developers modify the same file?

**Answer:**

If the developers modify different sections, Git may merge the changes automatically.

If their changes conflict, we must resolve them manually.

I coordinate with the relevant developer and test the combined result.

Short-lived branches and frequent integration reduce conflicts.

### Q29. How do you associate Jira tickets with Git changes?

**Answer:**

We include the Jira issue key in branch names, commit messages and pull request descriptions.

```bash
git fetch origin
git switch -c feature/ECD-12-architecture-review origin/develop
```

Example commit message:

```text
ECD-12: Document application architecture
```

This makes changes traceable.

Automatic development links in Jira require a correctly configured GitHub–Jira integration.

### Q30. Explain the complete Jira-to-PR workflow.

**Answer:**

1. Receive and understand the Jira ticket.
2. Clarify acceptance criteria.
3. Create a task branch.
4. Implement changes.
5. Test the changes.
6. Review and stage intended files.
7. Commit and push the branch.
8. Create a pull request.
9. Complete required reviews and checks.
10. Merge approved changes.
11. Verify the result.
12. Update Confluence and Jira.
13. Close the ticket after acceptance criteria are met.

```mermaid
flowchart TD
    A[Jira Ticket] --> B[Create Branch]
    B --> C[Implement Changes]
    C --> D[Test Changes]
    D --> E[Commit and Push]
    E --> F[Create Pull Request]
    F --> G{Review and Checks Passed?}
    G -->|No| C
    G -->|Yes| H[Merge]
    H --> I[Verify and Document]
    I --> J[Close Ticket]
```

---

# 4. Application Architecture

### Q31. What is the business purpose of Astronomy Shop?

**Answer:**

Astronomy Shop is a demonstration E-commerce application where customers can browse products, manage their shopping cart and perform simulated purchases.

We use this application to practice deployment, DevSecOps, infrastructure and troubleshooting.

It is not a real commercial payment system.

### Q32. Is your application monolithic or microservices-based?

**Answer:**

It is a microservices-based application.

The application contains separate services for product catalog, cart, checkout, payment, shipping and other functionalities.

### Q33. What is the difference between monolithic and microservices architecture?

**Answer:**

In a monolithic application, most functionalities are packaged and deployed together.

In microservices architecture, functionalities are divided into independently deployable components.

Microservices provide flexibility for individual service deployments and scaling, but introduce additional networking, data consistency and operational complexity.

### Q34. Why are different programming languages used?

**Answer:**

Different microservices can use technologies suitable for their requirements.

Examples from the upstream Astronomy Shop application:

| Service | Technology |
|---|---|
| Frontend | Next.js and TypeScript |
| Product Catalog | Go |
| Cart | .NET |
| Checkout | Go |
| Payment | JavaScript |
| Shipping | Rust |
| Recommendation | Java |
| Email | Ruby |

As a DevOps Engineer, I need to understand service build processes, dependencies, configuration and deployment requirements.

### Q35. What is the entry point of your application?

**Answer:**

The Envoy frontend proxy is the browser-facing entry point of the upstream application.

It forwards incoming requests to the appropriate user-facing components.

The frontend communicates with backend services to perform business operations.

### Q36. What is the purpose of Envoy proxy?

**Answer:**

Envoy acts as a reverse proxy that receives incoming requests and routes them to configured upstream services.

It provides a controlled entry point and avoids exposing every backend service directly.

Only required interfaces should be exposed.

### Q37. What happens when a customer adds a product to the cart?

**Answer:**

According to the upstream architecture, the request travels through the frontend proxy to the frontend.

The frontend communicates with the cart service using gRPC.

The cart service accesses Valkey to maintain shopping cart information.

```mermaid
flowchart LR
    A[Customer] --> B[Envoy Proxy]
    B --> C[Frontend]
    C -->|gRPC| D[Cart Service]
    D --> E[(Valkey)]
```

I would verify the request flow using application functionality, logs and traces where available.

### Q38. Explain the checkout flow.

**Answer:**

The checkout service coordinates multiple business services.

It retrieves cart information, product details, currency information, processes simulated payment, arranges shipping and requests email confirmation.

```mermaid
flowchart TD
    A[Frontend] -->|gRPC| B[Checkout]
    B -->|gRPC| C[Cart]
    B -->|gRPC| D[Product Catalog]
    B -->|gRPC| E[Currency]
    B -->|gRPC| F[Payment]
    B -->|HTTP| G[Shipping]
    B -->|HTTP| H[Email]
```

Depending on the deployment configuration, checkout can also produce events for downstream Kafka-based processing.

This is a simplified dependency diagram. The complete architecture is available in the official OpenTelemetry documentation.

### Q39. Why are PostgreSQL and Valkey used?

**Answer:**

PostgreSQL provides relational data storage, including product catalog information.

Valkey is an in-memory data store used by the cart service for shopping cart information.

Both have distinct responsibilities. We should not assume they store identical copies of application data.

### Q40. What is the difference between HTTP APIs and gRPC?

**Answer:**

REST-style HTTP APIs commonly use JSON for exchanging data.

gRPC is a remote procedure call framework that typically uses HTTP/2 and Protocol Buffers.

Our application uses both REST-style HTTP communication and gRPC.

gRPC itself uses HTTP, so these are not mutually exclusive protocols.

### Q41. How do microservices communicate with each other?

**Answer:**

In Docker Compose, services connected to the same network can normally communicate using their service names and internal ports.

I avoid using hardcoded container IP addresses because they can change.

Kubernetes service discovery will be covered when we introduce Kubernetes.

### Q42. What is a service dependency?

**Answer:**

A dependency means one service requires another component to perform its functionality.

Examples:

- Cart depends on Valkey.
- Product Catalog depends on PostgreSQL.
- Checkout depends on multiple business services.

If a required dependency fails, the corresponding business functionality may fail.

Official Architecture:

https://opentelemetry.io/docs/demo/architecture/

---

# 5. GitHub Codespaces and Environment Setup

### Q43. What is GitHub Codespaces?

**Answer:**

GitHub Codespaces provides a cloud-hosted development environment where we can access repositories, execute commands, install tools and run applications.

We used Codespaces to run our application in a development environment.

It is not our production hosting environment.

### Q44. Why did you choose Codespaces?

**Answer:**

Initially, our practice environment had limited resources and the Docker Compose command was unavailable.

We moved to Codespaces because it provided more resources and a working Docker and Compose installation.

Environment selection should depend on workload requirements, access policies and cost.

### Q45. What prerequisites are required to run your application?

**Answer:**

- Supported Linux environment.
- Git.
- Docker Engine.
- Docker Compose.
- Sufficient CPU, memory and disk space.
- Authorized access to container registries.
- Application source code.
- Correct application configuration.

### Q46. How do you check CPU, memory and disk space?

**Answer:**

Before deploying the application, I verify system resources.

```bash
nproc
free -h
df -h
cat /etc/os-release
```

| Command | Purpose |
|---|---|
| nproc | Available logical CPU count |
| free -h | Memory utilization and availability |
| df -h | Filesystem utilization |
| cat /etc/os-release | Operating system information |

I check available memory rather than assuming low free memory indicates a problem.

### Q47. How do you verify Docker installation?

**Answer:**

```bash
docker --version
docker compose version
docker info
```

The version commands verify the CLI and Compose plugin.

`docker info` helps confirm that the Docker client can communicate with the daemon.

### Q48. What is port forwarding in Codespaces?

**Answer:**

The application runs inside a remote development workspace.

Port forwarding allows us to access a service running inside that workspace through a browser.

I keep forwarded ports private by default and share them only according to the organization's access policy.

### Q49. What does HTTP 200 OK mean?

**Answer:**

HTTP 200 indicates that a particular HTTP request was successful.

I first identify the correct published application port.

```bash
docker compose ps
```

Example verification, after replacing HOST_PORT with the actual port:

```bash
curl --fail --silent --show-error --output /dev/null \
  --write-out '%{http_code}\n' \
  http://localhost:HOST_PORT/
```

### Q50. Does HTTP 200 guarantee that the entire application is healthy?

**Answer:**

No. It only confirms that the specific request succeeded.

The homepage may return HTTP 200 while cart or checkout functionality is unavailable.

Therefore, I also verify:

- Container health.
- Service dependencies.
- Application logs.
- Business functionality.
- Available metrics and traces.

---

# 6. Docker and Docker Compose

### Q51. What problem does Docker solve?

**Answer:**

Docker packages applications and their dependencies into a consistent runtime environment.

It helps reduce issues caused by software version differences, missing dependencies and inconsistent environments.

Configuration and infrastructure differences still need to be managed.

### Q52. What is the difference between a Dockerfile, image and container?

**Answer:**

- Dockerfile: Instructions for building an image.
- Image: Packaged application and dependencies.
- Container: An instance of an image, running or stopped.

```mermaid
flowchart LR
    A[Dockerfile] -->|Build| B[Image]
    B -->|Run| C[Container]
```

In a controlled CI/CD process, we should build an image once and promote the same verified artifact across environments.

### Q53. Why does your application contain multiple Dockerfiles?

**Answer:**

Our application contains multiple services using different technologies.

Each service may require different dependencies, build commands and runtime configurations.

Separate Dockerfiles allow these services to be packaged independently.

For future CI implementation, we will use approved base images, appropriate version pinning, vulnerability scanning and non-root execution where supported.

### Q54. What is Docker Compose?

**Answer:**

Docker Compose is a tool used to define and manage multi-container applications using YAML configuration files.

We used it to run interconnected application services in our development environment.

### Q55. Why did you use Docker Compose instead of individual docker run commands?

**Answer:**

Our application contains many services.

Managing each container manually would require separate commands, networks, volumes and configurations.

Docker Compose provides a repeatable way to manage the application.

```bash
docker compose config --quiet
docker compose config --services
docker compose up -d
```

Use the appropriate Compose files and environment options for the intended deployment.

Starting containers does not automatically prove that every service is ready.

### Q56. What information does a Compose YAML file contain?

**Answer:**

A Compose file can define:

- Application services.
- Container images.
- Build instructions.
- Ports.
- Environment variables.
- Networks.
- Volumes.
- Secrets.
- Service dependencies.
- Health checks.
- Resource and restart settings.

### Q57. What is the purpose of a .env file?

**Answer:**

A `.env` file can provide values used for variable substitution in Compose configuration.

Examples include application ports and image versions.

The Compose configuration determines which variables are passed into containers.

Sensitive credentials should be managed through approved secret-management mechanisms and must not be committed to Git.

A safe `.env.example` file can contain placeholders.

### Q58. How do you check running and stopped containers?

**Answer:**

```bash
docker ps
docker ps -a
docker compose ps -a
```

- `docker ps` shows running containers.
- `docker ps -a` shows all containers.
- `docker compose ps -a` shows containers belonging to the Compose project.

### Q59. How do you check container logs?

**Answer:**

I check relevant logs to identify application errors, startup problems and failed dependency connections.

```bash
docker compose config --services
docker compose logs --since 15m --tail=100 cart
docker compose logs --tail=100 frontend
```

I confirm actual service names before running commands and avoid sharing sensitive log information.

### Q60. How do containers communicate using Docker networks?

**Answer:**

Containers connected to the same Compose network can normally communicate using service names.

I check network membership and use internal application ports.

```bash
docker network ls
docker network inspect NETWORK_NAME
```

I replace NETWORK_NAME with the actual network name.

Backend services should not be exposed publicly unless required and authorized.

### Q61. What is the difference between host port and container port?

**Answer:**

The container port is the port used by the application inside the container.

The published host port allows access through the Docker host.

Example:

```yaml
ports:
  - "127.0.0.1:8080:80"
```

Here, host port 8080 forwards to container port 80 on the local loopback interface.

Port exposure should match the approved environment configuration.

### Q62. What is the difference between docker compose stop and docker compose down?

**Answer:**

`docker compose stop` stops containers without removing them.

`docker compose down` stops and removes the project's containers and non-external networks.

Named volumes are normally retained unless explicitly removed.

Before running either command in a shared environment, I verify the impact.

I never delete persistent volumes without authorization and a recovery plan.

### Q63. What is a container health check?

**Answer:**

A health check tests whether a container's application or dependency satisfies a configured health condition.

A running container is not necessarily a healthy application.

Compose can wait for dependencies configured with appropriate health checks.

Health checks should be combined with business functionality testing.

### Q64. How do you monitor container resource utilization?

**Answer:**

```bash
docker stats --no-stream
top
free -h
df -h
```

These commands help identify container-level and system-level resource pressure.

For future production monitoring, we plan to configure centralized metrics, alerts and dashboards.

---

# 7. Real-Time Troubleshooting Scenarios

> These scenarios describe recommended investigation and recovery procedures. They should not be represented as actual production incidents unless personally experienced and verified.

## Scenario 01: GitHub Authentication Failure

### Q65. You cannot clone a private GitHub repository. How will you troubleshoot?

**Answer:**

I first verify:

1. Repository URL.
2. GitHub account.
3. Organization membership.
4. Repository permissions.
5. Authentication method.
6. Credential expiration and required permissions.

```bash
git ls-remote https://github.com/cloudops-engineering/ecom-devops.git
```

If access is missing, I request the required permissions through the appropriate channel.

I never share credentials or grant unnecessary permissions.

---

## Scenario 02: Incorrect Code Pushed to Main

### Q66. A developer pushes incorrect code to main. What will you do?

**Answer:**

First, I assess the impact and inform the responsible team.

If a deployment or customer functionality is affected, I coordinate the approved containment or rollback process.

I identify the problematic commit.

```bash
git fetch origin
git log --oneline origin/main
```

For a simple erroneous commit, I create a fix branch and propose a revert through a pull request.

```bash
git switch -c fix/revert-problematic-change origin/main
git revert COMMIT_ID
git push -u origin HEAD
```

I replace COMMIT_ID with the verified commit, test the change and submit it for review.

Merge commits require additional care when reverting.

I avoid force-pushing shared branches and rewriting Git history.

For an affected production deployment, restoring a known-good approved artifact may be more appropriate. Database compatibility must also be considered.

---

## Scenario 03: Merge Conflict

### Q67. Two developers modify the same configuration file. How will you resolve it?

**Answer:**

I identify the conflicting files and review both versions.

```bash
git status
git diff
```

I communicate with the other developer, understand the expected configuration, resolve the conflict and validate the result.

After testing, I commit the resolution and push the updated branch for review.

---

## Scenario 04: Docker Compose Missing

### Q68. Docker is installed, but docker compose is not recognized. What will you do?

**Answer:**

We encountered a similar problem during our initial Ubuntu lab setup.

I verify the installed tools.

```bash
docker --version
docker compose version
docker info
```

I identify the installation source and install the compatible Compose package using the approved procedure.

For a system configured with Docker's official APT repository:

```bash
sudo apt-get update
sudo apt-get install docker-compose-plugin
docker compose version
```

The package may differ if Docker was installed from Ubuntu's distribution repository.

I avoid mixing incompatible package sources or modifying managed hosts without approval.

We eventually moved to Codespaces, where Docker and Compose were already available.

---

## Scenario 05: High CPU Utilization

### Q69. Codespaces reports 100% CPU utilization. How will you troubleshoot?

**Answer:**

We received a high CPU utilization alert during our local deployment exercise. A confirmed root cause was not documented.

I would investigate system and container utilization.

```bash
nproc
top
free -h
docker stats --no-stream
docker compose ps -a
```

I would check whether the problem is caused by:

- Container startup activity.
- Image building.
- Load generation.
- Excessive application traffic.
- An inefficient service.

Based on the evidence, I may reduce unnecessary lab workloads, investigate the affected service or request more resources.

I do not increase infrastructure capacity without understanding the problem.

---

## Scenario 06: Website Unavailable

### Q70. All containers are running, but the website is inaccessible. What will you check?

**Answer:**

I investigate the request path layer by layer.

1. Check container status and health.
2. Verify published application ports.
3. Test the endpoint locally.
4. Check frontend proxy logs.
5. Verify frontend logs.
6. Check network access, DNS, TLS or port forwarding as applicable.
7. Verify accessibility from the user's perspective.

```bash
docker compose ps -a
ss -lntp
docker compose logs --since 15m --tail=100 frontend-proxy
docker compose logs --since 15m --tail=100 frontend
```

I fix the specific issue instead of exposing all ports or disabling security controls.

---

## Scenario 07: Partial Application Failure

### Q71. The website opens, but users cannot add products to their cart. How will you troubleshoot?

**Answer:**

Since the website is accessible, I focus on the cart request flow.

```mermaid
flowchart TD
    A[Reproduce Cart Failure] --> B[Check Frontend]
    B --> C[Check Cart Service]
    C --> D[Check Valkey Dependency]
    D --> E[Check Network and Configuration]
    E --> F[Identify Cause]
    F --> G[Approved Recovery]
    G --> H[Verify Cart Functionality]
```

Commands:

```bash
docker compose config --services
docker compose ps -a
docker compose logs --since 15m --tail=100 frontend
docker compose logs --since 15m --tail=100 cart
```

I identify the actual cache service, verify its health and investigate connectivity.

When tracing is available, I use it to identify the failed request.

After applying the least disruptive approved fix, I verify that the cart functionality works.

I avoid restarting the entire application unnecessarily.

---

## Scenario 08: Container Continuously Restarting

### Q72. One microservice continuously restarts. How will you investigate?

**Answer:**

I inspect the container state, exit code, restart count and application logs.

```bash
docker compose ps -a
docker logs --tail=100 CONTAINER_NAME
docker inspect CONTAINER_NAME \
  --format '{{.State.ExitCode}} {{.State.OOMKilled}} {{.RestartCount}}'
```

Possible causes include:

- Missing dependencies.
- Incorrect environment variables.
- Application startup errors.
- Database connection failures.
- Insufficient memory.
- Permission problems.

I identify and fix the underlying cause instead of repeatedly restarting the container.

---

## Scenario 09: Port Already in Use

### Q73. Deployment fails because a port is already in use. What will you do?

**Answer:**

I identify which process or container is using the required port.

```bash
sudo ss -lntp
docker ps
```

I verify the purpose and ownership of the existing application.

In an isolated lab, I can configure an available host port if the application supports it.

In production, I coordinate the change with the responsible team and verify network routing and application functionality.

I never terminate an unknown process just to free a port.

---

## Scenario 10: Container Communication Failure

### Q74. Two containers are running but cannot communicate. What will you investigate?

**Answer:**

I verify:

- Docker network membership.
- Service hostname.
- DNS resolution.
- Internal application port.
- Application health.
- Network restrictions.
- Connection configuration.

```bash
docker network ls
docker network inspect NETWORK_NAME
```

I test the expected protocol from an authorized diagnostic environment.

For gRPC services, I use a compatible diagnostic client or configured health endpoint.

I correct the intended network path rather than making backend services publicly accessible.

---

## Scenario 11: RCA and Incident Documentation

### Q75. You resolved an application issue. What will you document?

**Answer:**

I update the Jira ticket with the impact, investigation, mitigation, verification and remaining actions.

For significant incidents, I prepare a blameless RCA or post-incident review in Confluence.

RCA stands for Root Cause Analysis.

Its purpose is to identify the underlying cause of an incident and define actions to reduce recurrence.

### Example RCA — Planned Lab Exercise

| Field | Example |
|---|---|
| Incident | Add to Cart functionality fails |
| Environment | Isolated training environment |
| Impact | Shopping cart functionality unavailable |
| Investigation | Frontend logs, cart status and dependency health |
| Root Cause | Cart service intentionally stopped, if verified during the exercise |
| Recovery | Start the stopped service |
| Verification | Successfully add and remove products |
| Preventive Action | Review health monitoring and alerting |
| Evidence | Actual commands, observations and results |

A root cause should not be considered confirmed simply because restarting an application resolves the symptom.

Complete the RCA only after collecting actual evidence.

---

# 8. Industry Best Practices

| Area | Recommended Practice |
|---|---|
| Git | Short-lived branches and reviewed pull requests |
| Branch Protection | Required approvals and automated checks |
| Credentials | Least privilege and secure secret management |
| Automation | Scoped credentials and short-lived identities |
| CI/CD | Repeatable automated workflows |
| Artifacts | Build once and promote verified artifacts |
| Docker | Approved base images, appropriate version pinning and vulnerability scanning |
| Container Security | Non-root execution where supported |
| Networking | Expose only required services |
| Configuration | Version-controlled, reviewed changes |
| Production Deployment | Controlled deployment and rollback procedures |
| Monitoring | Centralized metrics, logs, traces and alerts |
| Troubleshooting | Evidence-based investigation |
| Incident Management | Escalation, approved recovery and verification |
| Documentation | Jira traceability and Confluence knowledge sharing |

Production practices are implementation targets, not claims about the work completed so far.

---

# 9. Interview Preparation Guidelines

## How to Answer Scenario-Based Questions

Follow this structure:

1. Problem — What was reported?
2. Impact — What functionality was affected?
3. Investigation — What evidence did you collect?
4. Resolution — What approved fix did you apply or propose?
5. Verification — How did you confirm recovery?
6. Prevention — What follow-up actions would reduce recurrence?

If you have not experienced a particular incident, explain:

"I have not encountered this issue in production, but my approach would be..."

Do not invent production experience, project results or implementation details.

---

## Current Project Progress

| Activity | Status |
|---|---|
| Project Onboarding | Completed |
| GitHub Organization Setup | Completed |
| Application Source Import | Completed |
| Branching and Pull Request Demonstration | Completed |
| Codespaces Environment Setup | Completed |
| Local Application Deployment | Successful as reported by the team |
| Application Architecture Verification | Pending practical verification |
| Incident Simulation and RCA | Planned |
| CI/CD Implementation | Upcoming |
| Security Scanning | Upcoming |
| AWS and Kubernetes Deployment | Upcoming |
| Production Monitoring | Upcoming |

---

## Student Practical Assessment

- [ ] Explain the project without reading notes.
- [ ] Explain the complete Jira-to-PR workflow.
- [ ] Explain application architecture.
- [ ] Identify microservices and their dependencies.
- [ ] Verify actual container health and service ports.
- [ ] Investigate CPU and memory utilization.
- [ ] Investigate container logs.
- [ ] Verify an application request flow.
- [ ] Perform an approved troubleshooting exercise.
- [ ] Prepare an RCA using verified evidence.
- [ ] Update Jira and Confluence.

---

## Project References

- GitHub: https://github.com/cloudops-engineering/ecom-devops
- Official Architecture: https://opentelemetry.io/docs/demo/architecture/
- Jira ECD-12: https://abhipraydh96.atlassian.net/browse/ECD-12
- Confluence Architecture: https://abhipraydh96.atlassian.net/wiki/spaces/ECD/pages/1933313
- GitHub Flow: https://docs.github.com/en/get-started/using-github/github-flow
- GitHub Repository Migration: https://docs.github.com/en/repositories/creating-and-managing-repositories/duplicating-a-repository
- Docker Documentation: https://docs.docker.com/
- Docker Compose Installation: https://docs.docker.com/compose/install/linux/
- Docker Compose Health Checks: https://docs.docker.com/compose/how-tos/startup-order/

---

**CloudOps Engineering**

Learn through real project workflows, practical implementation, independently verified troubleshooting and professional team collaboration.
