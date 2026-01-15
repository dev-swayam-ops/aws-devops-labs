# Solutions: Containers - ECS and ECR

Complete solutions for container and ECS exercises.

## Exercise 1: ECR Repository Management

**Solution:**

```bash
# Create repository
aws ecr create-repository --repository-name my-app --region us-east-1

# Output:
# {
#     "repository": {
#         "repositoryUri": "123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app",
#         "repositoryArn": "arn:aws:ecr:us-east-1:123456789012:repository/my-app"
#     }
# }

export ECR_URI="123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app"
export ACCOUNT_ID="123456789012"

# List repositories
aws ecr describe-repositories --region us-east-1

# Output shows all repositories with URIs

# Get specific repository details
aws ecr describe-repositories --repository-names my-app --region us-east-1
```

**Explanation:**  
ECR repository acts like Docker Hub. URI = account-id.dkr.ecr.region.amazonaws.com/repo-name. Private by default.

---

## Exercise 2: Docker Authentication

**Solution:**

```bash
# Get login token (12-hour expiration)
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin $ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com

# Output:
# Login Succeeded

# Alternative: Old get-login command (deprecated)
# aws ecr get-login --region us-east-1 --no-include-email

# Check credentials file
cat ~/.docker/config.json

# Output shows base64-encoded credentials for ECR

# Verify Docker authenticated
docker ps
# Should work without errors
```

**Explanation:**  
Token valid 12 hours. Run command again to refresh. Credentials stored in `~/.docker/config.json`.

---

## Exercise 3: Build and Tag Docker Image

**Solution:**

```bash
# Create Dockerfile
cat > Dockerfile << 'EOF'
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y curl
RUN echo "Hello from my-app" > /app.txt
ENTRYPOINT ["cat", "/app.txt"]
EOF

# Build image
docker build -t my-app:1.0 .

# Output:
# Successfully built abc1234567890
# Successfully tagged my-app:1.0

# List local images
docker images | grep my-app

# Output:
# my-app     1.0     abc1234567890     10 minutes ago     100MB

# Tag for ECR (proper naming convention)
docker tag my-app:1.0 $ECR_URI:1.0
docker tag my-app:1.0 $ECR_URI:latest

# Verify tags
docker images | grep ECR_URI

# Output shows both tags pointing to same image
```

**Explanation:**  
Image naming: `repo:tag`. ECR format: `account.dkr.ecr.region.amazonaws.com/repo:tag`. Multiple tags point to same image layer.

---

## Exercise 4: Push Image to ECR

**Solution:**

```bash
# Push image to ECR
docker push $ECR_URI:1.0

# Output:
# The push refers to repository [123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app]
# Digest: sha256:abc123def456...
# Status: Pushed

# Verify in ECR
aws ecr describe-images --repository-name my-app --region us-east-1

# Output shows:
# {
#     "imageDetails": [
#         {
#             "imageId": {
#                 "imageDigest": "sha256:abc123def456...",
#                 "imageTag": "1.0"
#             },
#             "imageSizeInBytes": 104857600,
#             "imagePushedAt": "2024-01-15T10:35:00+00:00"
#         }
#     ]
# }

# Get image digest
aws ecr describe-images --repository-name my-app \
  --query 'imageDetails[0].imageId.imageDigest' --output text
```

**Explanation:**  
Push uploads image layers to ECR. Image digest = unique identifier (SHA256). Multiple tags can share same digest.

---

## Exercise 5: Multiple Image Versions

**Solution:**

```bash
# Build and push v1
docker build -t my-app:1.0 .
docker tag my-app:1.0 $ECR_URI:1.0
docker push $ECR_URI:1.0

# Modify Dockerfile
cat > Dockerfile << 'EOF'
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y curl
RUN echo "Hello from my-app v2" > /app.txt
ENTRYPOINT ["cat", "/app.txt"]
EOF

# Build and push v2
docker build -t my-app:2.0 .
docker tag my-app:2.0 $ECR_URI:2.0
docker tag my-app:2.0 $ECR_URI:latest
docker push $ECR_URI:2.0
docker push $ECR_URI:latest

# List all versions
aws ecr describe-images --repository-name my-app --region us-east-1 \
  --query 'imageDetails[*].[imageTags, imagePushedAt]' --output table

# Output shows:
# ['1.0']     2024-01-15T10:35:00+00:00
# ['2.0', 'latest']     2024-01-15T10:45:00+00:00

# Pull specific version
docker pull $ECR_URI:1.0

# Run image
docker run $ECR_URI:1.0
# Output: Hello from my-app
```

**Explanation:**  
Tags allow versioning. `latest` tag points to most recent image. Can have multiple tags on same image.

---

## Exercise 6: Image Scanning

**Solution:**

```bash
# Enable image scanning
aws ecr put-image-scan-configuration \
  --repository-name my-app \
  --image-scan-configuration scanOnPush=true \
  --region us-east-1

# Verify scanning enabled
aws ecr describe-repositories --repository-names my-app \
  --region us-east-1 --query 'repositories[0].imageScanningConfiguration'

# Push image (auto-scanned)
docker push $ECR_URI:1.0

# Wait for scan (takes 2-5 minutes)
aws ecr wait image-scan-complete --repository-name my-app \
  --image-id imageTag=1.0 --region us-east-1

# Get scan results
aws ecr describe-image-scan-findings --repository-name my-app \
  --image-id imageTag=1.0 --region us-east-1

# Output shows vulnerability counts:
# CRITICAL, HIGH, MEDIUM, LOW, INFORMATIONAL

# Set lifecycle policy (delete old images)
cat > lifecycle.json << 'EOF'
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Keep last 5 images",
      "selection": {
        "tagStatus": "any",
        "countType": "imageCountMoreThan",
        "countNumber": 5
      },
      "action": {
        "type": "expire"
      }
    }
  ]
}
EOF

# Apply lifecycle
aws ecr put-lifecycle-policy --repository-name my-app \
  --lifecycle-policy-text file://lifecycle.json --region us-east-1
```

**Explanation:**  
ECR scans for known vulnerabilities. Fix vulnerabilities by updating base image. Lifecycle policies clean up old images automatically.

---

## Exercise 7: Create ECS Cluster

**Solution:**

```bash
# Create Fargate cluster (serverless)
aws ecs create-cluster --cluster-name my-cluster \
  --capacity-providers FARGATE --region us-east-1

# Output:
# {
#     "cluster": {
#         "clusterName": "my-cluster",
#         "clusterArn": "arn:aws:ecs:us-east-1:123456789012:cluster/my-cluster"
#     }
# }

export CLUSTER_ARN="arn:aws:ecs:us-east-1:123456789012:cluster/my-cluster"

# List clusters
aws ecs list-clusters --region us-east-1

# Output:
# {
#     "clusterArns": [
#         "arn:aws:ecs:us-east-1:123456789012:cluster/my-cluster"
#     ]
# }

# Describe cluster
aws ecs describe-clusters --clusters my-cluster --region us-east-1

# Output shows cluster details (status, registered services, tasks)
```

**Explanation:**  
ECS Cluster = logical grouping of resources. Fargate = serverless (AWS manages infrastructure). EC2 = manage instances yourself.

---

## Exercise 8: Create Task Definition

**Solution:**

```bash
# Create task definition
cat > task-definition.json << 'EOF'
{
  "family": "my-task",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "containerDefinitions": [
    {
      "name": "my-container",
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0",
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
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
EOF

# Register task definition
aws ecs register-task-definition \
  --cli-input-json file://task-definition.json \
  --region us-east-1

# Output shows task definition ARN and revision number

# List task definitions
aws ecs list-task-definitions --region us-east-1

# Get specific task definition
aws ecs describe-task-definition --task-definition my-task \
  --region us-east-1

# Create new revision (update task definition)
# Modify task-definition.json and:
aws ecs register-task-definition \
  --cli-input-json file://task-definition.json \
  --region us-east-1
# Creates revision :2
```

**Explanation:**  
Task Definition = blueprint. Specifies image, CPU, memory, ports, logs. Fargate requires awsvpc network mode.

---

## Exercise 9: Run ECS Task

**Solution:**

```bash
# Create CloudWatch log group (required for Fargate)
aws logs create-log-group --log-group-name /ecs/my-task --region us-east-1

# Run task (one-off execution)
aws ecs run-task \
  --cluster my-cluster \
  --task-definition my-task:1 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-xxx],securityGroups=[sg-xxx],assignPublicIp=ENABLED}" \
  --region us-east-1

# Output:
# {
#     "tasks": [
#         {
#             "taskArn": "arn:aws:ecs:us-east-1:123456789012:task/my-cluster/abc123...",
#             "lastStatus": "PROVISIONING",
#             "desiredStatus": "RUNNING"
#         }
#     ]
# }

export TASK_ARN="arn:aws:ecs:us-east-1:123456789012:task/my-cluster/abc123..."

# Monitor task status
aws ecs describe-tasks --cluster my-cluster --tasks $TASK_ARN \
  --region us-east-1

# Output shows task status (PROVISIONING → RUNNING → STOPPED)

# View logs
aws logs tail /ecs/my-task --follow --region us-east-1

# Stop task
aws ecs stop-task --cluster my-cluster --task $TASK_ARN --region us-east-1
```

**Explanation:**  
Task = running container instance. Requires subnet and security group for Fargate. Logs go to CloudWatch Logs.

---

## Exercise 10: Create ECS Service

**Solution:**

```bash
# Create load balancer target group (optional)
# aws elbv2 create-target-group ...

# Create ECS service
cat > service.json << 'EOF'
{
  "serviceName": "my-service",
  "taskDefinition": "my-task:1",
  "desiredCount": 2,
  "launchType": "FARGATE",
  "networkConfiguration": {
    "awsvpcConfiguration": {
      "subnets": ["subnet-xxx"],
      "securityGroups": ["sg-xxx"],
      "assignPublicIp": "ENABLED"
    }
  }
}
EOF

# Create service
aws ecs create-service --cluster my-cluster \
  --cli-input-json file://service.json \
  --region us-east-1

# List services
aws ecs list-services --cluster my-cluster --region us-east-1

# Describe service
aws ecs describe-services --cluster my-cluster --services my-service \
  --region us-east-1

# Output shows:
# desiredCount: 2
# runningCount: (will reach 2)

# Scale service (increase tasks)
aws ecs update-service --cluster my-cluster --service my-service \
  --desired-count 4 --region us-east-1

# Wait for tasks to start
# Then scale down
aws ecs update-service --cluster my-cluster --service my-service \
  --desired-count 1 --region us-east-1

# Delete service (stops tasks)
aws ecs delete-service --cluster my-cluster --service my-service \
  --force --region us-east-1
```

**Explanation:**  
Service = keeps N tasks running. Auto-restarts failed tasks. Scale by changing desiredCount. Load balancer distributes traffic.

---

**Summary:**  
You now understand Docker, ECR, and ECS. Ready for CI/CD and monitoring modules!
