# Cheatsheet: Containers - ECS and ECR

Quick reference for ECR and ECS commands.

## ECR Repository Management

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ecr create-repository` | Create registry | `aws ecr create-repository --repository-name my-app` |
| `aws ecr describe-repositories` | List repositories | `aws ecr describe-repositories` |
| `aws ecr delete-repository` | Delete repository | `aws ecr delete-repository --repository-name my-app --force` |
| `aws ecr get-repository-policy` | Get repo policy | `aws ecr get-repository-policy --repository-name my-app` |
| `aws ecr set-repository-policy` | Set repo policy | `aws ecr set-repository-policy --repository-name my-app --policy-text file://policy.json` |

## Docker Authentication

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ecr get-login-password` | Get auth token | `aws ecr get-login-password --region us-east-1` |
| `docker login` | Authenticate Docker | `aws ecr get-login-password --region us-east-1 \| docker login --username AWS --password-stdin ACCOUNT.dkr.ecr.REGION.amazonaws.com` |
| `docker logout` | Logout | `docker logout ACCOUNT.dkr.ecr.REGION.amazonaws.com` |

## Docker Image Operations

| Command | Purpose | Example |
|---------|---------|---------|
| `docker build` | Build image | `docker build -t my-app:1.0 .` |
| `docker tag` | Tag image | `docker tag my-app:1.0 ACCOUNT.dkr.ecr.REGION.amazonaws.com/my-app:1.0` |
| `docker push` | Push to ECR | `docker push ACCOUNT.dkr.ecr.REGION.amazonaws.com/my-app:1.0` |
| `docker pull` | Pull from ECR | `docker pull ACCOUNT.dkr.ecr.REGION.amazonaws.com/my-app:1.0` |
| `docker images` | List local images | `docker images` |
| `docker rmi` | Delete image | `docker rmi my-app:1.0` |

## ECR Image Management

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ecr describe-images` | List images in repo | `aws ecr describe-images --repository-name my-app` |
| `aws ecr batch-get-image` | Get image details | `aws ecr batch-get-image --repository-name my-app --image-ids imageTag=1.0` |
| `aws ecr batch-delete-image` | Delete images | `aws ecr batch-delete-image --repository-name my-app --image-ids imageTag=1.0` |
| `aws ecr put-image-tag-mutability` | Lock image tags | `aws ecr put-image-tag-mutability --repository-name my-app --image-tag-mutability IMMUTABLE` |

## ECR Scanning

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ecr put-image-scan-configuration` | Enable scanning | `aws ecr put-image-scan-configuration --repository-name my-app --image-scan-configuration scanOnPush=true` |
| `aws ecr describe-image-scan-findings` | Get scan results | `aws ecr describe-image-scan-findings --repository-name my-app --image-id imageTag=1.0` |
| `aws ecr wait image-scan-complete` | Wait for scan | `aws ecr wait image-scan-complete --repository-name my-app --image-id imageTag=1.0` |

## ECR Lifecycle

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ecr put-lifecycle-policy` | Set lifecycle rule | `aws ecr put-lifecycle-policy --repository-name my-app --lifecycle-policy-text file://policy.json` |
| `aws ecr get-lifecycle-policy` | Get lifecycle policy | `aws ecr get-lifecycle-policy --repository-name my-app` |
| `aws ecr batch-delete-image` | Delete by lifecycle | Auto-run per policy |

## ECS Cluster Management

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ecs create-cluster` | Create cluster | `aws ecs create-cluster --cluster-name my-cluster` |
| `aws ecs describe-clusters` | Get cluster details | `aws ecs describe-clusters --clusters my-cluster` |
| `aws ecs list-clusters` | List all clusters | `aws ecs list-clusters` |
| `aws ecs delete-cluster` | Delete cluster | `aws ecs delete-cluster --cluster my-cluster` |

## ECS Task Definition

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ecs register-task-definition` | Create task def | `aws ecs register-task-definition --cli-input-json file://task.json` |
| `aws ecs describe-task-definition` | Get task def | `aws ecs describe-task-definition --task-definition my-task:1` |
| `aws ecs list-task-definitions` | List task defs | `aws ecs list-task-definitions` |
| `aws ecs deregister-task-definition` | Remove task def | `aws ecs deregister-task-definition --task-definition my-task:1` |

## ECS Task Execution

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ecs run-task` | Run one-off task | `aws ecs run-task --cluster my-cluster --task-definition my-task:1 --launch-type FARGATE` |
| `aws ecs describe-tasks` | Get task details | `aws ecs describe-tasks --cluster my-cluster --tasks TASK_ARN` |
| `aws ecs list-tasks` | List running tasks | `aws ecs list-tasks --cluster my-cluster` |
| `aws ecs stop-task` | Stop task | `aws ecs stop-task --cluster my-cluster --task TASK_ARN` |

## ECS Services

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ecs create-service` | Deploy long-running | `aws ecs create-service --cluster my-cluster --service-name my-service --task-definition my-task:1 --desired-count 2` |
| `aws ecs describe-services` | Get service details | `aws ecs describe-services --cluster my-cluster --services my-service` |
| `aws ecs list-services` | List services | `aws ecs list-services --cluster my-cluster` |
| `aws ecs update-service` | Update service | `aws ecs update-service --cluster my-cluster --service my-service --desired-count 4` |
| `aws ecs delete-service` | Delete service | `aws ecs delete-service --cluster my-cluster --service my-service --force` |

## Task Definition Template (Fargate)

```json
{
  "family": "my-task",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "containerDefinitions": [
    {
      "name": "my-container",
      "image": "ACCOUNT.dkr.ecr.REGION.amazonaws.com/my-app:1.0",
      "portMappings": [
        {
          "containerPort": 80,
          "protocol": "tcp"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/my-task",
          "awslogs-region": "REGION",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

## Dockerfile Basics

```dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y curl
COPY app.py /app/
WORKDIR /app
EXPOSE 8080
CMD ["python3", "app.py"]
```

## Docker Build & Push

```bash
# Build image
docker build -t my-app:1.0 .

# Tag for ECR
docker tag my-app:1.0 ACCOUNT.dkr.ecr.REGION.amazonaws.com/my-app:1.0

# Login to ECR
aws ecr get-login-password --region REGION | \
  docker login --username AWS --password-stdin ACCOUNT.dkr.ecr.REGION.amazonaws.com

# Push to ECR
docker push ACCOUNT.dkr.ecr.REGION.amazonaws.com/my-app:1.0

# Tag as latest
docker tag ACCOUNT.dkr.ecr.REGION.amazonaws.com/my-app:1.0 \
  ACCOUNT.dkr.ecr.REGION.amazonaws.com/my-app:latest
docker push ACCOUNT.dkr.ecr.REGION.amazonaws.com/my-app:latest
```

## ECS Launch Types

| Type | Best For | Management |
|------|----------|-----------|
| Fargate | Serverless, simple | AWS manages EC2 |
| EC2 | Full control, cost | You manage EC2 |
| External | On-premises | Hybrid deployments |

## Common CPU/Memory Combinations (Fargate)

| CPU | Memory Options |
|-----|--------|
| 256 (.25 vCPU) | 512, 1024, 2048 MB |
| 512 (.5 vCPU) | 1024-4096 MB |
| 1024 (1 vCPU) | 2048-8192 MB |
| 2048 (2 vCPU) | 4096-16384 MB |
| 4096 (4 vCPU) | 8192-30720 MB |

## CloudWatch Logs for ECS

```bash
# Create log group
aws logs create-log-group --log-group-name /ecs/my-task

# Tail logs
aws logs tail /ecs/my-task --follow

# Get logs for specific time
aws logs filter-log-events --log-group-name /ecs/my-task \
  --start-time $(date -d '1 hour ago' +%s)000
```

## Quick Commands

```bash
# Get ECR URI
aws ecr describe-repositories --repository-names my-app \
  --query 'repositories[0].repositoryUri' --output text

# List all running tasks
aws ecs list-tasks --cluster my-cluster --query 'taskArns'

# Get task IP
aws ecs describe-tasks --cluster my-cluster --tasks TASK_ARN \
  --query 'tasks[0].attachments[?name==`elasticNetworkInterface`].details[?name==`privateIPv4Address`].value' --output text

# View service events
aws ecs describe-services --cluster my-cluster --services my-service \
  --query 'services[0].events[0:5]'
```

---

**Next Module:** [06-kubernetes-eks](../06-kubernetes-eks/README.md)
