# DevOps Mock Interview — 4 Years of Experience

**Project:** E-Commerce Microservices Application — Astronomy Shop  
**Role:** Cloud & DevOps Engineer  
**Interview type:** Project-based, technical and scenario-based  
**Difficulty:** Intermediate to Advanced

> This is a company-style mock interview for the hands-on Astronomy Shop training project. Adapt the sample answers to responsibilities and work actually performed. AWS implementation questions describe the proposed approach; do not claim that a deployment, incident or production activity occurred unless it was completed and verified.

---

## Q1. Tell me about your recent project and your responsibilities.

**Answer:**

I worked on an e-commerce application based on microservices architecture. The application allows customers to browse products, manage shopping carts and complete orders.

We have multiple independent services, including frontend, product catalog, cart, checkout, payment, shipping, recommendation and notification services. We use PostgreSQL and Valkey for data persistence and fast data access.

From the DevOps perspective, my responsibilities involve managing repositories, maintaining branching strategies, preparing deployment environments, managing containerized applications, troubleshooting infrastructure and application deployment issues, and ensuring that deployments are properly validated and documented.

We use GitHub for source code management, Jira for tracking engineering activities, Confluence for technical documentation and Microsoft Teams for team communication.

Our focus is to make application deployments consistent, repeatable, secure and easier to maintain.

---

## Q2. Explain your application architecture and how a request flows through it.

**Answer:**

Our application follows a microservices architecture where different business functionalities are handled by independent services.

The frontend proxy acts as the entry point for incoming requests and forwards them to the frontend application. Based on the user action, the frontend communicates with the required backend services.

For example, when a customer adds a product to the cart and proceeds to checkout, multiple services are involved, including product catalog, cart, checkout, payment and shipping.

```mermaid
flowchart TD
    U[Customer] --> P[Envoy Frontend Proxy]
    P --> F[Frontend Application]
    subgraph B[Backend Microservices]
        PC[Product Catalog]
        CA[Cart]
        CH[Checkout]
        PY[Payment]
        SH[Shipping]
        CU[Currency]
        RE[Recommendation]
        EM[Email]
        AD[Ads]
    end
    F --> PC
    F --> CA
    F --> CH
    F --> CU
    F --> RE
    F --> AD
    F --> SH
    CH --> CA
    CH --> PC
    CH --> PY
    CH --> SH
    CH --> CU
    CH --> EM
    PC --> PG[(PostgreSQL)]
    CA --> V[(Valkey)]
```

This is a simplified illustration of the shopping flow, not an exhaustive service dependency diagram. Each service has its own responsibility and communicates with other services over the application network.

The advantage is that we can manage, troubleshoot and potentially scale individual services independently.

---

## Q3. What are your day-to-day activities as a DevOps engineer?

**Answer:**

My day usually starts with a stand-up meeting where we discuss the previous day's progress, priorities for the current day and any blockers.

After that, I review my assigned Jira tickets and prioritize the activities based on business requirements.

My regular activities include reviewing repository changes, preparing deployment configurations, performing deployments, investigating failures, checking application health and coordinating with development and infrastructure teams.

Whenever there is a deployment issue, I collect the relevant evidence, investigate the root cause and coordinate with the responsible team.

I also maintain technical documentation so that other engineers can understand and reproduce the implementation.

---

## Q4. Explain your complete workflow from receiving a Jira ticket to deployment.

**Answer:**

Whenever I receive a Jira ticket, I first review the requirement, implementation scope and acceptance criteria. If something is unclear, I discuss it with the technical lead or the concerned developer before starting.

Once the requirement is clear, I move the ticket to In Progress and create a feature branch linked to the task.

After implementing the changes, I validate them locally, commit the changes and raise a pull request.

Once the changes are reviewed and approved, they are merged into the appropriate integration branch.

After deployment, I perform smoke testing, verify application health and update the documentation in Confluence.

I close the ticket only after the acceptance criteria are satisfied.

```mermaid
flowchart TD
    A[Jira Requirement] --> B[Feature Branch]
    B --> C[Implementation and Validation]
    C --> D[Commit and Push]
    D --> E[Pull Request and Review]
    E --> F[Merge Approved Changes]
    F --> G[Deployment]
    G --> H[Smoke Testing]
    H --> I[Confluence Documentation]
    I --> J[Jira Closure]
```

---

## Q5. What Git branching strategy do you follow in your project?

**Answer:**

We follow a branching strategy where stable application code is maintained separately from ongoing development changes.

The `main` branch represents the stable, approved version of the application. The `develop` branch is used for integrating development changes.

For individual requirements, engineers create feature or bug-fix branches from the appropriate base branch.

Once the implementation is completed, they raise a pull request for review before merging.

| Branch | Purpose |
| --- | --- |
| `main` | Stable, approved application code |
| `develop` | Integration of development changes |
| `feature/*` | New features and engineering changes |
| `bugfix/*` | Bug fixes |
| `hotfix/*` | Urgent fixes to released code |

```mermaid
flowchart LR
    D[develop] --> A[feature/A]
    D --> B[feature/B]
    A --> R[Reviewed Pull Requests]
    B --> R
    R --> I[develop integration]
    I --> M[main after approval]
```

For shared branches, I prefer enforcing pull requests, reviewer approvals and appropriate automated checks wherever supported.

This helps prevent unreviewed changes from affecting other engineers or stable environments.

---

## Q6. How did you import an existing application into your organization's GitHub repository?

**Answer:**

The application source code was available in an existing open-source repository. We needed to onboard it into our organizational repository so that we could independently manage application changes and deployment configurations.

We cloned the upstream repository and imported the application source into our organizational repository through a development branch.

One important issue we identified was that hidden configuration files could be missed when copying source files using wildcard commands.

For example, `mv *` does not normally include files such as `.env`, `.gitignore` and `.github`.

This can later cause deployment or configuration-related failures.

For a more controlled repository migration, I would preserve the Git history where required, verify branches and tags, review configuration files and licenses, and validate the imported application before approving the changes.

---

## Q7. You and another developer modified the same file. How would you resolve a merge conflict?

**Answer:**

I would first fetch the latest repository changes and integrate the target branch into my feature branch.

```bash
git fetch origin
git switch feature/deployment
git merge origin/develop
```

If Git reports conflicts, I use `git status` to identify the affected files.

```bash
git status
```

I review both sets of changes and understand their purpose before resolving the conflict.

If the changes involve business logic that I don't own, I coordinate with the concerned developer rather than making assumptions.

Once the conflict is resolved, I validate the application, commit the changes and update the pull request.

```bash
# Replace the filename with the actual resolved file.
git add path/to/resolved-file
git commit -m "Resolve deployment configuration conflict"
git push
```

My priority is to preserve the intended functionality of both changes, not simply make the merge succeed.

---

## Q8. A developer pushed incorrect changes to a shared branch. How would you undo them?

**Answer:**

If the incorrect commit has already been pushed to a shared branch, I would generally prefer `git revert`.

```bash
# Replace COMMIT_ID with the actual commit SHA.
git revert COMMIT_ID
```

It creates a new commit that reverses the selected changes without rewriting the existing Git history.

I would avoid force-pushing a reset of a shared branch because other engineers may already be working with its commits.

The choice depends on the situation:

| Command | When I would use it |
| --- | --- |
| `git restore` | Discard or restore file changes |
| `git reset` | Adjust the staging area or local commit history |
| `git revert` | Safely undo a committed change on a shared branch |

After reverting, I would validate the affected functionality and communicate the recovery action to the team.

---

## Q9. Why did your project use Docker?

**Answer:**

Our application contains multiple microservices developed using different programming languages and runtime dependencies.

Without containerization, we would need to manage those dependencies directly on each deployment server, which increases operational complexity and the possibility of environment-related issues.

Docker helps package the application along with its required runtime, libraries and dependencies into a consistent container image.

It reduces differences between deployment environments and allows us to manage individual microservices independently.

From my perspective, the main benefit is not just faster deployment. It is the ability to maintain consistent, reproducible and isolated application environments.

---

## Q10. Why did you use Docker Compose? Why not Kubernetes?

**Answer:**

Our application contains multiple interconnected services that require their own configuration, networking, storage and startup dependencies.

Docker Compose provides a convenient way to define and manage these services through a centralized configuration file.

For a single-host development environment, Compose is relatively easy to operate and troubleshoot.

```bash
docker compose up -d
```

Using Kubernetes for this specific requirement would introduce additional operational complexity, including cluster management, networking, storage and deployment manifests.

However, if the requirement includes multi-node scheduling, high availability, horizontal scaling and automated recovery across multiple hosts, I would evaluate Kubernetes.

I prefer selecting the platform based on actual application requirements rather than introducing a tool simply because it is popular.

---

## Q11. How do you manage communication between Docker containers?

**Answer:**

We use Docker networks to establish communication between application services.

When services are connected to a shared Docker Compose network, they can communicate using their service names instead of hardcoded container IP addresses.

For example, if a backend service needs to connect to the database, its connection configuration should reference the database service hostname and its internal port.

```mermaid
flowchart LR
    subgraph N[Docker Internal Network]
        A[Backend Service] -->|astronomy-db:5432| DB[(PostgreSQL)]
    end
```

This avoids unnecessary changes when containers are recreated and their IP addresses change.

I would also avoid publishing database ports externally unless there is an explicitly approved requirement.

---

## Q12. Your application is running, but after recreating the database container, all data is missing. What could be the issue?

**Answer:**

The first thing I would investigate is whether persistent storage was configured correctly.

If database files were stored inside the container's writable filesystem, removing the container could result in data loss.

Another possibility is that the recreated container is using a different volume.

I would inspect the existing volumes and container mounts:

```bash
docker volume ls
docker inspect database-container
```

For database workloads, I make sure the required data directory is mapped to persistent storage.

I also ensure that a proper backup and recovery process is defined, because persistent volumes protect against container replacement but do not protect against every type of data loss.

---

## Q13. Your application is not starting because of missing environment variables. How would you investigate?

**Answer:**

I would first identify whether the application is receiving the expected configuration values.

I would check the Compose configuration, required environment files and service-specific settings.

```bash
ls -la
docker compose config --quiet
```

One issue that can occur during repository imports is that hidden files such as `.env` are omitted while copying the source code.

If a required configuration file is missing, I would restore the correct non-secret configuration from the approved version rather than downloading an unrelated configuration from the latest branch.

I would also make sure sensitive values are handled through an appropriate secrets-management mechanism instead of committing them to GitHub.

---

## Q14. You deployed the application, but some containers are continuously restarting. How would you troubleshoot?

**Answer:**

I would begin by identifying which containers are affected.

```bash
docker ps -a
```

Then I would check the logs of the affected service:

```bash
docker logs --tail=100 container-name
```

I would also inspect the container state, restart count, runtime configuration and resource limits.

```bash
docker inspect container-name
docker stats --no-stream
```

The common causes I would investigate are:

- Incorrect environment variables.
- Database connectivity issues.
- Missing dependencies.
- Application startup failures.
- Insufficient CPU or memory.
- Failed health checks.

I would also distinguish between a container being unhealthy and actually exiting, because those situations can have different causes.

Once the exact issue is identified, I would apply the appropriate fix and validate the affected services.

---

## Q15. A container has exited with code 137. What does it indicate?

**Answer:**

Exit code 137 generally indicates that the container's main process received a SIGKILL signal.

One of the common reasons is an out-of-memory condition. However, I would not assume that memory is the root cause without checking the evidence.

```bash
docker inspect \
  --format '{{.State.OOMKilled}}' container-name
```

I would also check the host memory and kernel logs.

```bash
free -h
docker stats --no-stream
sudo journalctl -k | grep -Ei 'oom|out of memory'
```

If memory exhaustion is confirmed, I would investigate the application's memory consumption, container resource limits and available host capacity.

Depending on the findings, I would optimize the workload or increase infrastructure capacity after approval.

---

## Q16. Your application is consuming excessive CPU and memory. What would you do?

**Answer:**

I would first establish whether the resource consumption is caused by a particular application service, the host operating system or the overall workload.

At the host level, I would use:

```bash
top
uptime
free -h
```

At the container level:

```bash
docker stats --no-stream
```

Once I identify the resource-intensive container, I would review its logs, workload patterns and configuration.

For example, in a development environment, automatic load generation or optional observability components may consume resources that are not necessary for functional testing.

In that situation, I would evaluate disabling unnecessary workloads or selecting a lighter deployment configuration.

I would then compare the resource consumption before and after the changes.

My approach is to measure and optimize first rather than immediately increasing infrastructure size.

---

## Q17. How would you design AWS infrastructure for your microservices application?

**Answer:**

I would start by understanding the application workload, availability requirements, environment purpose, security requirements and budget.

For a controlled development environment, I would provision a dedicated VPC, configure the required subnet and routing, and provision an appropriately sized EC2 instance.

Application services would communicate internally over Docker networks, and administrative access would be managed through AWS Systems Manager.

```mermaid
flowchart TD
    U[Authorized Engineer] --> SSM[Systems Manager]
    subgraph AWS[AWS Region - ap-south-1]
        subgraph VPC[VPC - 10.20.0.0/16]
            subgraph SUB[Development Subnet]
                subgraph EC2[EC2 + Security Group]
                    A[SSM Agent] --> C[Docker Compose / Frontend Proxy]
                    C --> M[Application Services]
                    M --> D[(PostgreSQL / Valkey)]
                end
            end
            R[Route Table] --> I[Internet Gateway]
        end
    end
    SSM <--> A
    A -. outbound connectivity .-> R
```

For a production environment, I would evaluate private application subnets, load balancing, multiple availability zones, managed databases, centralized monitoring and automated deployment mechanisms.

The architecture would depend on the actual operational requirements.

---

## Q18. How do you decide the EC2 instance type for an application?

**Answer:**

I generally select the instance type based on workload characteristics rather than selecting an instance only because it is inexpensive.

I consider the application's CPU and memory requirements, expected concurrent users, storage requirements and whether the workload needs sustained performance.

For a microservices application, I also consider the combined resource consumption of all services and their dependencies.

I prefer starting with an appropriately sized instance, monitoring the actual resource utilization and then right-sizing the infrastructure.

For development environments, I also evaluate whether optional components can be disabled to reduce unnecessary resource consumption and cost.

---

## Q19. You launched an EC2 instance, but it cannot access the internet. How would you troubleshoot?

**Answer:**

I would investigate the connectivity issue in layers.

First, I would check whether the EC2 instance has the appropriate IP configuration for its intended network architecture.

Next, I would verify the subnet's route table and whether the required Internet Gateway or NAT path is configured.

I would also check security group outbound rules, network ACLs and DNS resolution.

At the operating-system level, I would use:

```bash
ip addr
ip route
getent hosts github.com
curl -I https://github.com
```

For an EC2 instance in a public subnet using an Internet Gateway for IPv4 connectivity, I would verify that it has a public IPv4 address and that its subnet is associated with the correct route table.

I would avoid changing multiple network configurations at the same time because that makes identifying the actual root cause more difficult.

---

## Q20. Your application works inside EC2 but is not accessible from the browser. How would you investigate?

**Answer:**

First, I would verify application availability directly from the EC2 instance.

```bash
curl -I http://localhost:8080
```

If I receive a successful response, I know the local HTTP endpoint is responding.

Next, I would check whether Docker has published the required port and whether the application is listening correctly.

```bash
docker ps
sudo ss -lntp
```

After confirming that, I would investigate the external access path.

Depending on the architecture, that could involve checking security groups, network ACLs, load balancer configuration, routing or an SSM port-forwarding session.

I would not immediately expose the application port to the entire internet just to make it accessible.

---

## Q21. Your security team does not allow inbound SSH or application ports. How would you access the EC2 instance and application?

**Answer:**

I would use AWS Systems Manager Session Manager.

It allows authorized engineers to establish administrative sessions without opening inbound SSH ports.

For application access, I would use SSM port forwarding.

```mermaid
flowchart TD
    U[Local Browser - localhost:8080] --> S[Authenticated SSM Tunnel]
    S --> E[EC2 - Application Port 8080]
```

For this to work, the EC2 instance must have an appropriate IAM role, a functioning SSM Agent and network connectivity to the required AWS endpoints.

The engineer also needs individual IAM permissions to access the target instance.

This approach reduces unnecessary inbound network exposure and provides controlled access.

---

## Q22. Multiple engineers are working in the same AWS account. How would you manage their access?

**Answer:**

I would never recommend sharing the root account or common administrator credentials among team members.

I would provide individual identities, preferably through IAM Identity Center, and organize permissions according to their responsibilities.

For instance, infrastructure engineers may require permissions to provision cloud resources, while application engineers may only require access to specific development instances.

For applications running on EC2, I would prefer IAM roles rather than storing permanent access keys on the server.

I would follow the principle of least privilege, review permissions periodically and remove unnecessary access.

This improves security, accountability and operational governance.

---

## Q23. A developer accidentally pushed a sensitive access token into GitHub. What would you do?

**Answer:**

I would treat it as a security incident.

The first action would be to revoke or rotate the exposed credential, because removing it from the latest file version does not remove it from Git history.

I would notify the responsible security or technical team and investigate whether the credential was used unexpectedly.

After that, I would coordinate an approved cleanup of the repository history, if required.

To prevent similar incidents, I would introduce secret scanning, appropriate repository configuration and controlled secrets management.

My priority would be to invalidate the exposed credential before performing repository cleanup.

---

## Q24. How do you ensure a deployment is successful before handing it over to the QA team?

**Answer:**

I perform deployment validation at multiple levels.

First, I verify the infrastructure health and available resources.

Then I check container status, application logs and required service connectivity.

```bash
docker compose ps -a
docker compose logs --tail=100
docker stats --no-stream
```

After that, I verify application availability.

```bash
curl -I http://localhost:8080
```

However, an HTTP 200 response only confirms that the endpoint is responding.

I also perform functional smoke testing, including product browsing, adding products to the cart and completing a demo checkout.

Once the acceptance criteria are satisfied, I document the validation results and hand over the environment to the QA team.

---

## Q25. A new deployment has failed. How would you perform a rollback?

**Answer:**

My immediate priority would be to limit the impact and restore application availability.

I would first identify the failed release and the last known working version.

For a containerized application, I would prefer redeploying the previously approved image version or digest with its compatible configuration.

If the issue was introduced by a configuration change in Git, I would evaluate reverting the relevant commit through the agreed repository workflow.

Before rolling back, I would verify whether any database schema changes or persistent-data modifications could affect compatibility.

After recovery, I would validate application functionality and perform a root cause analysis for the failed deployment.

I consider rollback a recovery mechanism, not a permanent solution to the underlying problem.

---

## Q26. How would you communicate a critical issue that you haven't resolved yet?

**Answer:**

I would provide a clear and factual status update rather than making assumptions about the root cause or promising an unrealistic resolution time.

For example:

> We are currently investigating an application availability issue. The application is experiencing container startup failures, and we are reviewing service logs, infrastructure utilization and recent configuration changes. The root cause has not yet been confirmed. I will provide the next update after completing the initial investigation.

I would also explain the known business impact and whether a rollback or temporary mitigation is available.

Meanwhile, I would keep the incident ticket updated and coordinate with the responsible development and infrastructure teams.

---

## Q27. How do you manage AWS infrastructure costs?

**Answer:**

I start by ensuring that infrastructure is sized according to the actual workload.

I avoid overprovisioning development environments and regularly review CPU, memory and storage utilization.

For non-production environments, I evaluate stopping unused instances outside working hours and removing resources that are no longer required.

I also review retained EBS volumes, snapshots, public IP addresses and other chargeable resources.

Additionally, I prefer tagging resources based on project, environment and ownership so that costs can be identified and attributed correctly.

Where appropriate, I configure budget alerts to help identify unexpected spending.

---

## Q28. What improvements would you suggest for your current deployment process?

**Answer:**

I would approach the improvements incrementally rather than introducing multiple technologies at the same time.

My first priority would be standardizing the existing deployment configurations and making the deployment process fully repeatable.

After that, I would focus on automating build, testing, image validation and deployment.

I would also introduce security scanning, centralized secrets management, monitoring and a controlled rollback mechanism.

Once the application requires higher availability or independent scaling across multiple hosts, I would evaluate a managed orchestration platform such as AWS EKS.

However, every improvement should address an actual business or operational requirement.

My objective is to improve reliability, security and maintainability while keeping the platform manageable for the engineering team.

---

## Important: How a four-year-experience candidate should communicate

| Quality | How to demonstrate it |
| --- | --- |
| Ownership | Explain your responsibility and the outcome expected from your work. |
| Troubleshooting | Investigate systematically before applying a solution. |
| Security awareness | Consider access control, secrets and unnecessary network exposure. |
| Decision-making | Explain why you selected a particular tool or approach. |
| Communication | Coordinate with stakeholders and document confirmed findings. |

Avoid memorizing these answers word for word. Understand the reasoning behind each answer and adjust it to your actual project experience. For AWS activities and proposed future improvements, use scenario-based explanations rather than claiming deployments that have not been completed.

### Project references

- [Existing interview guide](Interview_Guide.md)
- [Deployment documentation](Deploy/)
- [Lightweight AWS EC2 deployment](Deploy/04-lightweight-ec2-docker-compose.md)
- [Upstream application architecture](https://opentelemetry.io/docs/demo/architecture/)
