# CloudOps To-Do

A small full-stack task manager and AWS learning project. The browser UI is built with React and Vite. A Node.js/Express API stores tasks in MySQL. Docker packages the frontend and backend separately, and GitHub Actions has independent CI/CD workflows for the two services.

## Current project state

The deployed architecture described below was inspected on 2026-11-29. It is preserved as a rebuild reference; the AWS infrastructure was torn down on 2026-12-01. The CloudOps To-Do VPC, ECS services, ALB, RDS instance, bastion, VPC endpoints, CloudWatch dashboard, log groups, and deployment event rule have been removed. The final database snapshot is retained as described in [Rebuild checkpoint](#rebuild-checkpoint). CloudFront and AWS WAF were not created.
## Architecture

```mermaid
flowchart LR
  U[Browser / user] -->|HTTP :80| ALB[Internet-facing Application Load Balancer]
  ALB -->|default route| FTG[Frontend target group]
  ALB -->|/api/*| BTG[Backend target group]
  FTG --> FE[Frontend ECS Fargate service\n2 tasks, private subnets]
  BTG --> BE[Backend ECS Fargate service\n2 tasks, private subnets]
  BE -->|MySQL :3306| RDS[(Private RDS MySQL 8.4)]
  SM[Secrets Manager] -. DB credentials via ECS task definition .-> BE
  BE --> CW[CloudWatch logs and metrics]
  FE --> CW
  RDS -. log groups prepared; export pending .-> CW
  GH[GitHub Actions on main] -->|OIDC roles| ECR[Separate frontend/backend ECR repositories]
  ECR -->|new image / task definition| ECS[ECS services]
  BASTION[Stopped bastion EC2\nSSH source IP restricted] -. optional admin path .-> RDS
```

### Request flow

1. The internet-facing ALB listens on HTTP port 80 in the VPC's public subnets.
2. Requests matching `/api/*` go to `cloudops-todo-backend-tg`; the default route goes to `cloudops-todo-frontend-tg`.
3. The frontend service runs Nginx serving the built React app. The backend service runs the Express API.
4. The backend connects to the private MySQL RDS instance. The database security group allows MySQL from the backend task security group and the bastion security group.
5. The bastion is currently stopped. Its SSH ingress rule is restricted to an individual public IP; start it only when database administration is needed.

### AWS resources currently present

| Layer | Resource | Current configuration |
|---|---|---|
| Region | `ap-southeast-2` | Project resources are in the selected Region. |
| Network | VPC `vpc-0275fa3831dc0385d` | Three public and three private subnets across `ap-southeast-2a`, `2b`, and `2c`. |
| Load balancing | `cloudops-todo-alb` | Internet-facing ALB, HTTP port 80, in the three public subnets. ALB security group permits port 80 from the internet. There is no HTTPS listener or certificate. |
| Routing | `cloudops-todo-backend-tg` | Listener priority 10 routes `/api/*` to the backend. |
| Routing | `cloudops-todo-frontend-tg` | Default ALB route sends other paths to the frontend. |
| ECS | `cloudops-todo-cluster` | ECS Fargate cluster. Container Insights is disabled. |
| ECS frontend | `cloudops-todo-frontend` | Desired 2, running 2 when inspected; task definition revision 2; 0.25 vCPU and 512 MiB per task; container port 80. |
| ECS backend | `cloudops-todo-backend` | Desired 2, running 2 when inspected; task definition revision 1; 0.25 vCPU and 512 MiB per task; container port 3000. |
| ECS IAM | `cloudops-todo-ecs-task-role` | Application task role attached to task definitions. |
| ECS IAM | `cloudops-todo-ecs-execution-role` | Task execution role used by ECS to start tasks, pull images, and retrieve configured secrets/logs. |
| Container images | ECR repositories `cloudops-todo-frontend` and `cloudops-todo-backend` | Image scanning on push and immutable image tags. GitHub Actions tags images with the commit SHA. |
| Database | `cloudops-todo-db` | MySQL 8.4.11, `db.t4g.micro`, encrypted storage, private (`PubliclyAccessible=false`), single-AZ, `gp2`, one-day backup retention. The DB subnet group is `cloudops-todo-db-subnets`. |
| Database access | `cloudops-todo-db-sg` | Inbound TCP 3306 from the backend ECS security group and the bastion security group. |
| Bastion | EC2 `i-02e063bdc2da6b96b` | `t3.micro`, currently stopped, in a public subnet. Its security group allows SSH only from the configured `/32` source address. |
| Secrets | AWS Secrets Manager | Backend task definition injects `DB_USER` and `DB_PASSWORD`; secret values are not stored in this repository. `DB_HOST`, `DB_PORT`, and `DB_NAME` are runtime environment settings. |
| Monitoring | CloudWatch dashboard `cloudops-todo-health` | ECS CPU and memory gauges, per-service live task counts, RDS connections/CPU/memory/storage/latency, ALB response time/request/5XX metrics, and log query panels. |
| Logs | ECS and RDS CloudWatch log groups | Encrypted with `alias/cloudops-todo-observability-logs`. ECS app logs retain 7 days; ECS deployment events and the prepared RDS log groups retain 30 days. RDS log export is not enabled yet. |
| Deployment events | EventBridge rule `cloudops-todo-ecs-deployment-state` | Captures deployment state changes for the two ECS services into `/ecs/cloudops-todo-deployments`. |

### Not deployed yet

- **CloudFront:** no distribution is present. The ALB is currently the public origin/entry point.
- **AWS WAF:** no CloudFront-scope Web ACL is currently present.
- **ALB HTTPS:** the listener is HTTP-only. A domain and ACM certificate are not configured for the ALB.
- **RDS CloudWatch exports:** `/aws/rds/instance/cloudops-todo-db/error` and `/aws/rds/instance/cloudops-todo-db/slowquery` log groups are prepared and encrypted, but `EnabledCloudwatchLogsExports` is empty. Slow-query logging also needs a custom MySQL parameter group and a database reboot to apply.
- **RDS high availability:** this instance is single-AZ with a one-day backup retention setting; it is not configured as a Multi-AZ production database.

These are descriptions of the resources observed at the date above. AWS configuration can change after this README is updated.

## Application

### Frontend

- React 18 with Vite.
- Built to static files and served by Nginx in the frontend container.
- Calls the API through same-origin paths under `/api/`.

### Backend

- Node.js 20 and Express 4, with Helmet security headers.
- Uses `mysql2` and a connection pool capped at five connections per backend task.
- At startup, verifies required DB variables, creates the configured database if permitted, and creates the `todos` table if absent.
- Task inputs are limited to 200 characters. SQL statements use parameters for user-provided values.

### API endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Checks API/database connectivity and returns health status. |
| `GET` | `/api/todos` | Lists tasks, newest first. |
| `POST` | `/api/todos` | Creates a task. JSON body: `{"title":"Write documentation"}`. |
| `PATCH` | `/api/todos/:id` | Updates a task title and/or completion state. Example: `{"completed":true}`. |
| `DELETE` | `/api/todos/:id` | Deletes a task. |

## Run locally

Prerequisites: Docker Desktop/Engine with Docker Compose, Node.js 20 for non-container development, and a reachable MySQL server. The repository's Compose stack does not include a database; provide a local MySQL server yourself. The backend creates the `cloudops_todos` database and `todos` table, so the configured local DB user needs permission to create the database and table.

The Compose stack includes the backend, frontend, and a local Nginx gateway. The gateway maps `/api/*` to the backend and other paths to the frontend. To pass local DB settings to the backend container, create a local, untracked `docker-compose.override.yml` in the project root:

```yaml
services:
  backend:
    environment:
      PORT: "3000"
      DB_HOST: host.docker.internal
      DB_PORT: "3306"
      DB_NAME: cloudops_todos
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
```

Set credentials in the current PowerShell session (replace the sample values; never commit credentials):

```powershell
$env:DB_USER = "your-local-db-user"
$env:DB_PASSWORD = "your-local-db-password"
docker compose up --build -d
docker compose ps
```

Open <http://localhost:8080>. Check the API and create a sample task:

```powershell
Invoke-RestMethod http://localhost:8080/health
Invoke-RestMethod http://localhost:8080/api/todos
Invoke-RestMethod http://localhost:8080/api/todos -Method Post -ContentType 'application/json' -Body '{"title":"Practice ECS deployment"}'
```

Stop the local containers with:

```powershell
docker compose down
```

The local override contains environment variable references only; add it to `.git/info/exclude` if you do not want it to appear as an untracked file. AWS credentials are not required to run locally.

## Configuration

The backend requires these runtime variables:

| Variable | Required | Default | Description |
|---|---:|---|---|
| `PORT` | No | `3000` | HTTP port used by Express. |
| `DB_HOST` | Yes | — | MySQL host name. |
| `DB_PORT` | No | `3306` | MySQL port. |
| `DB_NAME` | No | `cloudops_todos` | Database name; letters, numbers, and underscores only. |
| `DB_USER` | Yes | — | MySQL username. In ECS this comes from Secrets Manager. |
| `DB_PASSWORD` | Yes | — | MySQL password. In ECS this comes from Secrets Manager. |

Do not put production database credentials in source code, Docker images, GitHub workflow files, or README examples. ECS injects the backend credentials from Secrets Manager when tasks start.

## CI/CD and collaboration

There are two independent workflows:

- `.github/workflows/frontend.yml` installs frontend dependencies, builds the Vite app, and builds the Docker image.
- `.github/workflows/backend.yml` installs backend dependencies, checks JavaScript syntax, and builds the Docker image.

Both workflows run CI checks for pull requests targeting `main`. After merge, a push to `main` deploys only the service whose files changed (frontend paths trigger frontend deployment; backend paths trigger backend deployment). A README-only change does not rebuild or deploy either service.

The deploy jobs use GitHub Actions OIDC to assume separate AWS deployment roles (`cloudops-todo-github-frontend-deploy` and `cloudops-todo-github-backend-deploy`). The workflows use GitHub environment variables `AWS_ROLE_FRONTEND` and `AWS_ROLE_BACKEND` and environments `production-frontend` and `production-backend`. They build and push a commit-SHA-tagged image, register a task-definition revision, update the matching ECS service, then wait for the service to become stable. No long-lived AWS access key should be stored in GitHub.

`CODEOWNERS` requests review from `@amarbanerjee` for application and deployment files. Configure GitHub branch protection/rulesets for `main` if you want approvals and required checks to be enforced before merging; CODEOWNERS alone does not enforce branch protection.

## Repository layout

```text
backend/                 Express API, MySQL integration, and backend Dockerfile
frontend/                React/Vite UI, Nginx config, and frontend Dockerfile
gateway/nginx.conf       Local Compose gateway routing
.github/workflows/       Independent frontend and backend CI/CD workflows
CODEOWNERS               Requested code review ownership
docker-compose.yml       Local frontend/backend/gateway stack
```

## Troubleshooting

- **Backend container exits on startup:** confirm `DB_HOST`, `DB_USER`, and `DB_PASSWORD` are available in the container and that MySQL is reachable from Docker.
- **Database access denied:** check the MySQL grants for the configured user. The application startup needs database/table creation privileges if they do not already exist.
- **ALB returns 5XX:** check ECS service events, task health, target group health, and `/ecs/cloudops-todo-backend` or `/ecs/cloudops-todo-frontend` logs.
- **Slow-query panel is empty:** RDS CloudWatch log export and slow-query parameters have not been enabled; the log group by itself does not cause RDS to publish logs.
- **GitHub OIDC `Not authorized to perform sts:AssumeRoleWithWebIdentity`:** check the role trust policy's GitHub OIDC provider, repository/environment `sub` condition, audience, and the workflow's `AWS_ROLE_FRONTEND` or `AWS_ROLE_BACKEND` value.
- **A README-only merge does not deploy:** the workflows intentionally filter deploy jobs by frontend/backend source paths.

## Rebuild checkpoint

This section records the teardown state to make a later rebuild recoverable. The application source and GitHub repository remain intact.

### AWS state after teardown (2026-12-01)

- **Selected Region:** `ap-southeast-2`.
- **Deleted:** VPC `vpc-0275fa3831dc0385d` (`10.0.0.0/16`), its three public and three private subnets across `ap-southeast-2a`, `2b`, and `2c`, Internet Gateway, custom route tables, and project security groups.
- **Deleted:** ECS frontend/backend services (both scaled to zero first), task definition revisions, ECS cluster workload, internet-facing ALB and target groups, stopped bastion EC2, its EBS volumes, and project VPC endpoints.
- **Deleted:** RDS DB instance `cloudops-todo-db`, DB subnet group, automated backups, and its RDS-managed master secret. CloudWatch dashboard `cloudops-todo-health`, project log groups, deployment EventBridge rule, and its log resource policy were removed.
- **Retained database data:** final RDS snapshot `cloudops-todo-db-final-20261201`, verified `available` and encrypted. The snapshot uses the AWS-managed RDS KMS key in `ap-southeast-2`; it is independent of the project CloudWatch Logs key. Snapshot storage continues to incur charges while retained. Restore it with `aws rds restore-db-instance-from-db-snapshot` in `ap-southeast-2`, then attach a new DB subnet group and security group.
- **Log encryption key:** customer-managed key `ca0239ac-66ac-4635-a5fe-5207b66cf694` was scheduled for deletion on 2026-12-08 after its log groups were deleted. Create a new key and log groups when rebuilding.
- **Rebuild scaffolding retained:** empty ECR repositories `cloudops-todo-frontend` and `cloudops-todo-backend`, plus the task, execution, and GitHub OIDC deployment IAM roles. ECR image storage was cleared. These resources do not run compute; the GitHub Actions workflows still reference these repository and role names.
- **Cross-project connection:** VPC peering `pcx-05c64f0019ae79d63` between the deleted app VPC and the separate `kube-microservice` VPC (`10.20.0.0/16`) was deleted with approval. The kube-microservice VPC and its resources were not deleted. Recreate the peering and the necessary reciprocal routes/security-group rules only if that integration is still needed. The other project's route table may need its stale peering route removed or replaced.
- **Other resources left untouched:** the separate Aurora PostgreSQL DB `database-1-instance-1` and EIPs/ENIs associated with the kube-microservice VPC.

### Rebuild outline

1. Recreate the `cloudops-todo-vpc` network (`10.0.0.0/16`) with three public and three private subnets in the three selected Availability Zones. Add an Internet Gateway and public routes. Add private egress only if required; the old design used private ECR API/Docker, Secrets Manager, CloudWatch Logs, and S3 VPC endpoints.
2. Restore the RDS final snapshot to a private DB instance. Recreate the DB subnet group and a DB security group that permits MySQL only from the backend task security group. Check the restored DB's secret and IAM permissions; do not put database credentials in source code.
3. Recreate ECS Fargate cluster, task definitions and services from the preserved task roles and ECR repositories. Each task used 0.25 vCPU and 512 MiB, and each service had desired count 2 before teardown.
4. Recreate the internet-facing HTTP ALB in public subnets, frontend/backend target groups, `/api/*` backend rule, and default frontend rule. The removed ALB had only HTTP on port 80; HTTPS requires a domain and ACM certificate. No CloudFront or WAF distribution existed at teardown.
5. Recreate encrypted CloudWatch application/database log groups, retention policies, deployment event capture, and the `cloudops-todo-health` dashboard. RDS error/slow-query exports and slow-query parameter-group configuration had not been enabled before teardown.
6. The GitHub workflows deploy only on pushes to `main` and depend on ECR repositories, task definitions, ECS services, OIDC roles, and GitHub environment variables. Recreate the deleted workload resources before merging source changes intended to deploy.
## Useful AWS documentation

- [Amazon ECS service metrics](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/available-metrics.html)
- [ECS deployment state change events](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_service_deployment_events.html)
- [Publishing RDS MySQL logs to CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_LogAccess.MySQLDB.PublishtoCloudWatchLogs.html)
- [CloudWatch dashboard body structure](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Dashboard-Body-Structure.html)
