# Phase 2 — Jenkins CI/CD with Amazon ECR and EC2

## 1. Task details

| Field | Details |
| --- | --- |
| Project | E-Commerce DevSecOps — Astronomy Shop |
| Task | Automate container release and EC2 deployment |
| Environment | DEV |
| Assigned role | DevOps Engineer |
| Status | To Do |
| Jira ticket | Link the assigned CI/CD ticket |

## 2. Business requirement and scope

Manual deployments require an engineer to update the target host and restart services. This phase creates a repeatable, traceable release process using Jenkins, a private image registry and AWS Systems Manager. Build and publish the **frontend** service first; other services use approved upstream images. Deploy the full core Compose application. Build automation for all microservices and enforcement of quality/security gates are separate follow-up tasks.

## 3. Architecture and workflow

```mermaid
flowchart TD
    Dev[Developer feature branch] --> PR[Reviewed pull request into develop]
    PR --> Jenkins[Jenkins controller]
    Jenkins --> Agent[Dedicated build agent]
    Agent --> ECR[Private Amazon ECR - frontend image]
    Agent --> S3[Private Amazon S3 - release archive]
    Agent --> SSM[Systems Manager Run Command]
    SSM --> EC2[Application EC2 / Docker Compose]
    ECR --> EC2
    S3 --> EC2
    EC2 --> Smoke[HTTP smoke test and functional verification]
```

Phase 1 must be working first. Use a separate controller, trusted CI agent and application server. Jenkins checks out an approved commit, validates Compose, builds a frontend image, pushes an immutable release tag, packages approved release configuration, and invokes a deployment script on EC2. It waits for the remote result.

## 4. Install Jenkins controller

Provision an Ubuntu 24.04 EC2 controller (initial estimate 2 vCPU, 4–8 GiB RAM); enable SSM and use restricted networking as in Phase 1. Review costs and approve capacity.

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre wget
java -version

sudo install -m 0755 -d /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" \
  | sudo tee /etc/apt/sources.list.d/jenkins.list
sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins --no-pager
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Use the initial password privately, never in screenshots. Check the official Jenkins installation page for the current signing key and supported Java versions.

Access from an authorized workstation:

```bash
aws ssm start-session --target REPLACE_WITH_JENKINS_INSTANCE_ID \
  --region ap-south-1 --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["8080"],"localPortNumber":["8081"]}'
```

Open http://localhost:8081/. Complete setup, create a named admin, disable anonymous administration and set built-in node executors to 0. Verify Pipeline, Git, Credentials Binding, and SSH Build Agents (if using SSH). Production deployments require approved TLS, SSO, RBAC, backups and plugin governance.

## 5. Configure the dedicated build agent

Provision a separate Ubuntu 24.04 EC2 agent (initial estimate: 4 vCPU, 16 GiB RAM, encrypted 60 GiB gp3). Install Docker/Compose as in Phase 1 and verify AWS CLI v2 (follow the official AWS installer and signature verification instructions).

```bash
sudo apt update
sudo apt install -y openjdk-21-jre git curl jq unzip
sudo useradd --create-home --shell /bin/bash jenkins-agent
sudo usermod -aG docker jenkins-agent
```

Use a dedicated key for an SSH-launched agent, store it in Jenkins Credentials, restrict inbound SSH to the controller security group, and verify host keys. Allow outbound registry/AWS/GitHub access.

Manage Jenkins → Nodes → New Node:

| Setting | Value |
| --- | --- |
| Name | docker-build-agent |
| Remote root | /home/jenkins-agent |
| Label | docker-build |
| Executors | 1 |
| Usage | Only matching jobs |

From a new session as the agent account:

```bash
java -version
git --version
docker --version
docker compose version
aws --version
aws sts get-caller-identity
```

Docker privileges are root-equivalent; this agent must run only trusted reviewed jobs, never arbitrary external PRs.

## 6. Configure AWS IAM roles

Separate EC2 instance profiles for agent and application server. Use temporary role credentials, never AWS access keys in Jenkinsfiles.

- CI agent: ECR authorization plus push/read on `astronomy/frontend`; S3 PutObject on the dedicated release prefix; SSM SendCommand on the approved document and specific DEV instance; GetCommandInvocation to inspect its result.
- Application server: `AmazonSSMManagedInstanceCore`, ECR authorization and pull, S3 GetObject on release prefix.
- The provisioning administrator creates repositories, bucket and approved roles separately. SSM Run Command can run administrative commands: restrict instance and document permissions. Do not use AdministratorAccess for a runtime role.

## 7. Create ECR and S3

As the authorized provisioning administrator:

```bash
export AWS_REGION=ap-south-1
aws ecr create-repository --repository-name astronomy/frontend \
  --image-tag-mutability IMMUTABLE \
  --image-scanning-configuration scanOnPush=true \
  --region "$AWS_REGION"
aws ecr describe-repositories --repository-names astronomy/frontend --region "$AWS_REGION"
```

In S3 Console, create a globally unique private bucket in the same region. Block all public access, encrypt objects and enable versioning. Scope access to the release prefix `astronomy/releases/`. Artifact names are `COMMIT_SHA-BUILD_NUMBER.tar.gz`. Tags are immutable to preserve the identity of releases. Scan-on-push detects vulnerabilities but is not a blocking quality gate.

## 8. Application server preparation

Reuse Phase 1 application host. Verify Docker Compose, AWS CLI v2, SSM access and role:

```bash
sudo docker compose version
aws --version
aws sts get-caller-identity
sudo install -d -m 0750 /opt/astronomy/releases
```

Keep the original Phase 1 working directory to recover from a first automated rollout failure.

## 9. Implement deployment script

In the application repo, create `scripts/deploy-ec2.sh`. Review and install it as root on the target host. Replace the bucket placeholder. This assumes the same core Compose mode and files as Phase 1.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

REGION="ap-south-1"
BUCKET="REPLACE_WITH_PRIVATE_RELEASE_BUCKET"
BASE="/opt/astronomy"
RELEASE_ID="${1:?Release ID is required}"

# Accept only full Git SHA plus Jenkins build number.
[[ "$RELEASE_ID" =~ ^[a-f0-9]{40}-[0-9]+$ ]] || {
  echo "Invalid release ID"; exit 1;
}

mkdir -p "$BASE/releases"
exec 9>"$BASE/deploy.lock"
flock -n 9

ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGISTRY="$ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com"
aws ecr get-login-password --region "$REGION" |
  docker login --username AWS --password-stdin "$REGISTRY"
trap 'docker logout "$REGISTRY" >/dev/null 2>&1 || true' EXIT

RELEASE_DIR="$BASE/releases/$RELEASE_ID"
if [[ ! -d "$RELEASE_DIR" ]]; then
  TEMP_DIR=$(mktemp -d "$BASE/releases/.tmp.XXXXXX")
  aws s3 cp "s3://$BUCKET/astronomy/releases/$RELEASE_ID.tar.gz" "$TEMP_DIR/release.tar.gz"
  mkdir "$TEMP_DIR/source"
  tar -xzf "$TEMP_DIR/release.tar.gz" -C "$TEMP_DIR/source"
  mv "$TEMP_DIR/source" "$RELEASE_DIR"
  rm "$TEMP_DIR/release.tar.gz"
  rmdir "$TEMP_DIR"
fi

PREVIOUS_RELEASE=$(readlink -f "$BASE/current" || true)

activate_release() (
  set -e
  cd "$1" || exit 1
  COMPOSE=(docker compose --project-name astronomy
    --env-file .env --env-file .env.override
    -f compose.yaml -f compose.release.json -f compose.lock.yaml)
  "${COMPOSE[@]}" config --quiet || exit 1
  "${COMPOSE[@]}" pull || exit 1
  "${COMPOSE[@]}" up -d --no-build --pull never --remove-orphans --wait --wait-timeout 300 || exit 1

  for attempt in $(seq 1 40); do
    STATUS=$(curl --max-time 10 -s -o /dev/null -w '%{http_code}' http://localhost:8080/ || true)
    if [[ "$STATUS" == "200" ]]; then
      "${COMPOSE[@]}" ps -a
      return 0
    fi
    sleep 5
  done
  "${COMPOSE[@]}" ps -a
  "${COMPOSE[@]}" logs --tail=100
  return 1
)

if activate_release "$RELEASE_DIR"; then
  ln -sfn "$RELEASE_DIR" "$BASE/current"
  echo "Deployment successful: $RELEASE_ID"
else
  echo "Deployment failed: $RELEASE_ID"
  if [[ -n "$PREVIOUS_RELEASE" && -d "$PREVIOUS_RELEASE" && "$PREVIOUS_RELEASE" != "$RELEASE_DIR" ]]; then
    activate_release "$PREVIOUS_RELEASE" || echo "Rollback failed; escalate."
  else
    echo "No distinct previous automated release. Restore Phase 1 manually if needed."
  fi
  exit 1
fi
```

After copying the reviewed source script to the host:

```bash
sudo install -o root -g root -m 0750 scripts/deploy-ec2.sh /usr/local/sbin/deploy-astronomy
```

The release prefix and SSM script must only be writable/invokable by approved identities. The script references a previous successful release; rollback does not reverse database migrations, destructive changes or payments.

## 10. Implement CI release script

Create `scripts/ci-release.sh`. Ensure required **non-secret** .env and .env.override files are committed or deterministically prepared. The repository inspection revealed missing environment files on main; resolve them in Phase 1 before starting. Ensure all other configured image tags are available.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
: "${AWS_REGION:?AWS region required}"
: "${RELEASE_BUCKET:?Release bucket required}"
: "${TARGET_INSTANCE:?Target instance required}"
: "${BUILD_NUMBER:?Build number required}"

COMMIT=$(git rev-parse HEAD)
RELEASE_ID="$COMMIT-$BUILD_NUMBER"
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGISTRY="$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"
IMAGE="$REGISTRY/astronomy/frontend:$RELEASE_ID"
WORK=$(mktemp -d)
cleanup() {
  docker logout "$REGISTRY" >/dev/null 2>&1 || true
  rm -rf "$WORK"
}
trap cleanup EXIT

COMPOSE=(docker compose --project-name astronomy
  --env-file .env --env-file .env.override -f compose.yaml)

"${COMPOSE[@]}" config --quiet
"${COMPOSE[@]}" config --format json |
  jq -e '.services.frontend.build != null' >/dev/null

aws ecr get-login-password --region "$AWS_REGION" |
  docker login --username AWS --password-stdin "$REGISTRY"

jq -n --arg image "$IMAGE" '{services:{frontend:{image:$image}}}' > "$WORK/compose.release.json"
"${COMPOSE[@]}" -f "$WORK/compose.release.json" build --pull frontend
docker push "$IMAGE"

mkdir "$WORK/source"
git archive HEAD | tar -x -C "$WORK/source"
cp "$WORK/compose.release.json" "$WORK/source/"
"${COMPOSE[@]}" -f "$WORK/compose.release.json" config --lock-image-digests > "$WORK/source/compose.lock.yaml"
test -f "$WORK/source/.env"
test -f "$WORK/source/.env.override"
test -f "$WORK/source/compose.yaml"

tar -czf "$WORK/$RELEASE_ID.tar.gz" -C "$WORK/source" .
aws s3 cp "$WORK/$RELEASE_ID.tar.gz" "s3://$RELEASE_BUCKET/astronomy/releases/$RELEASE_ID.tar.gz"

PARAMETERS=$(jq -n --arg command "/usr/local/sbin/deploy-astronomy $RELEASE_ID" \
  '{commands:[$command],executionTimeout:["1800"]}')
COMMAND_ID=$(aws ssm send-command --region "$AWS_REGION" \
  --instance-ids "$TARGET_INSTANCE" --document-name AWS-RunShellScript \
  --parameters "$PARAMETERS" --query 'Command.CommandId' --output text)
echo "Release: $RELEASE_ID; SSM command: $COMMAND_ID"

for attempt in $(seq 1 180); do
  STATUS=$(aws ssm get-command-invocation --region "$AWS_REGION" \
    --command-id "$COMMAND_ID" --instance-id "$TARGET_INSTANCE" \
    --query Status --output text 2>/dev/null || true)
  case "$STATUS" in
    Success|Failed|Cancelled|TimedOut)
      aws ssm get-command-invocation --region "$AWS_REGION" \
        --command-id "$COMMAND_ID" --instance-id "$TARGET_INSTANCE"
      [[ "$STATUS" == "Success" ]] && exit 0
      exit 1
      ;;
  esac
  sleep 10
done
echo "Timed out waiting for SSM execution. Check remote command before retry."
exit 1
```

The full Git archive is used because the demo has relative configuration/build files. Review the archive contents before publishing; never package secrets. Validate the installed Compose version supports `config --lock-image-digests` and `up --wait`. The generated override pins images, not secret runtime values.

## 11. Create Jenkinsfile

At the application repository root:

```groovy
pipeline {
    agent { label 'docker-build' }
    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
        timeout(time: 60, unit: 'MINUTES')
    }
    environment {
        AWS_REGION = 'ap-south-1'
        RELEASE_BUCKET = 'REPLACE_WITH_PRIVATE_RELEASE_BUCKET'
        TARGET_INSTANCE = 'i-REPLACE_WITH_INSTANCE_ID'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git log -1 --oneline'
            }
        }
        stage('Validate Environment') {
            steps {
                sh '''
                    git --version
                    docker --version
                    docker compose version
                    aws --version
                    aws sts get-caller-identity
                '''
            }
        }
        stage('Validate Configuration') {
            steps {
                sh '''
                    docker compose --env-file .env --env-file .env.override \
                      -f compose.yaml config --quiet
                '''
            }
        }
        stage('Build, Publish and Deploy') {
            steps { sh 'bash scripts/ci-release.sh' }
        }
    }
    post {
        success { echo 'DEV deployment and HTTP smoke test passed.' }
        failure { echo 'Deployment failed. Review Jenkins and SSM logs.' }
        always { deleteDir() }
    }
}
```

Keep actual environment identifiers in approved Jenkins configuration rather than the public repository. Tests, SonarQube, SBOM, enforced vulnerability scanning and DAST are future pipeline milestones. A manual approval gate is required before any production deployment.

## 12. Jira to PR workflow

```bash
git switch develop
git pull --ff-only origin develop
git switch -c feature/ci-cd-ec2
# Create/update reviewed Jenkinsfile and scripts in this branch.
git add Jenkinsfile scripts/
git commit -m "Implement Jenkins ECR and EC2 deployment"
git push -u origin feature/ci-cd-ec2
```

Create PR feature/ci-cd-ec2 → develop; link the actual assigned Jira task. Request review and merge only after approval.

## 13. Setup and run Jenkins

New Item → Pipeline → astronomy-dev-ci-cd.

- Definition: Pipeline script from SCM
- Git URL: https://github.com/cloudops-engineering/ecom-project-astronomy.git
- Credential: approved limited-scope GitHub credential if required
- Branch: */develop
- Script Path: Jenkinsfile

Select Build Now after the reviewed PR. Later add an authenticated webhook through an approved ingress; do not expose the Jenkins management interface.

Verify checkout, config validation, build, ECR push, S3 upload, successful SSM execution and smoke test.

```bash
aws ecr describe-images --repository-name astronomy/frontend --region ap-south-1
# On application host:
sudo readlink -f /opt/astronomy/current
sudo docker ps --filter label=com.docker.compose.project=astronomy
curl -fsS -o /dev/null http://localhost:8080/
```

Use the Phase 1 tunnel to validate products, cart and demo checkout.

## 14. Rollback

```bash
sudo ls -la /opt/astronomy/releases
sudo /usr/local/sbin/deploy-astronomy PREVIOUS_COMMIT_SHA-BUILD_NUMBER
```

Use a verified known-good release. Record the rollback, its result and RCA. If the first automated release fails, restore the Phase 1 working configuration manually. The HTTP test is a minimum gate, not full business validation.

## 15. Troubleshooting

- ECR AccessDenied: verify `aws sts get-caller-identity` and repository-scoped IAM policy.
- Docker permissions: verify the dedicated agent account; never chmod 777 the Docker socket.
- SSM failure: check instance registration, network, instance role and command invocation output.
- Failed application: inspect Compose service status and logs; rollback to the approved prior release; fix via PR.
- SSM timeout: check remote execution state before retrying to avoid overlapping deployments.

## 16. Acceptance criteria

- [ ] Reviewed Jenkinsfile/scripts, trusted agent, scoped IAM roles.
- [ ] Immutable frontend image available in private ECR.
- [ ] Private versioned release artifact in S3; image digests captured.
- [ ] Successful SSM deployment and functional smoke test.
- [ ] Demonstrated approved rollback and recorded evidence in Jira/Confluence.

## 17. Cleanup

After approval, stop/terminate dedicated EC2 instances and remove obsolete release versions or registry images according to retention policy. Retain known-good artifacts for the next phase. Review storage, snapshots, networking costs and unused IAM roles.

## References

- https://www.jenkins.io/doc/book/installing/linux/
- https://www.jenkins.io/doc/book/pipeline/jenkinsfile/
- https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
- https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry_auth.html
- https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-push-iam.html
- https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html
- https://docs.docker.com/reference/cli/docker/compose/config/

**Validation status:** Proposed baseline. Scripts have not been run against AWS; review, syntax-test and execute only in an approved DEV environment.
