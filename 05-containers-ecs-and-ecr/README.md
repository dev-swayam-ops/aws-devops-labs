# Module 5: Containers - ECS and ECR

Containerize applications with Docker and deploy them on AWS with ECS.

## What You'll Learn

- ✅ Understand Docker and container basics
- ✅ Create and push Docker images to ECR (Elastic Container Registry)
- ✅ Create ECS clusters and task definitions
- ✅ Deploy containers as ECS tasks
- ✅ Manage container logs and monitoring
- ✅ Update and scale container services
- ✅ Understand container networking

## Prerequisites

- Completed Module 3: Compute - EC2
- Completed Module 4: Storage (S3)
- Docker installed locally (optional for building images)
- Understanding of containerization concepts
- AWS CLI configured

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| **Docker** | Container platform - packages app with dependencies |
| **Image** | Template for creating containers (like AMI) |
| **Container** | Running instance of an image (like EC2 instance) |
| **ECR** | Elastic Container Registry - private Docker image repository in AWS |
| **ECS** | Elastic Container Service - orchestrate containers on EC2 or Fargate |
| **Task Definition** | Blueprint defining container config (image, CPU, memory, ports) |
| **Cluster** | Collection of resources running ECS tasks |
| **Fargate** | Serverless compute for containers (no EC2 management) |

## Hands-on Lab: Create ECR Repository and Push Image

### Step 1: Create ECR Repository

```bash
# Create ECR repository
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
```

### Step 2: Get Docker Login Token

```bash
# Get ECR login token
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin $ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com

# Output:
# Login Succeeded
```

### Step 3: Create Dockerfile (Local Machine)

```bash
# Create Dockerfile
cat > Dockerfile << 'EOF'
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y curl
RUN echo "Hello from container" > /app.txt
CMD ["cat", "/app.txt"]
EOF
```

### Step 4: Build Docker Image

```bash
# Build image
docker build -t my-app:1.0 .

# Output:
# Successfully tagged my-app:1.0

# Verify image exists
docker images | grep my-app
```

### Step 5: Tag Image for ECR

```bash
# Tag image for ECR
docker tag my-app:1.0 $ECR_URI:1.0

# Verify tag
docker images | grep my-app
```

### Step 6: Push Image to ECR

```bash
# Push image
docker push $ECR_URI:1.0

# Output:
# The push refers to repository [123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app]
# 1.0: digest: sha256:abcd1234...

# Verify in ECR
aws ecr describe-images --repository-name my-app --region us-east-1
```

### Step 7: Create ECS Cluster (Optional - for advanced use)

```bash
# Create cluster
aws ecs create-cluster --cluster-name my-cluster --region us-east-1

# Output:
# {
#     "cluster": {
#         "clusterName": "my-cluster",
#         "clusterArn": "arn:aws:ecs:us-east-1:123456789012:cluster/my-cluster"
#     }
# }

# Verify cluster
aws ecs list-clusters --region us-east-1
```

### Step 8: Cleanup

```bash
# Delete image from ECR
aws ecr batch-delete-image --repository-name my-app \
  --image-ids imageTag=1.0 --region us-east-1

# Delete repository
aws ecr delete-repository --repository-name my-app --force --region us-east-1

# Delete local images
docker rmi my-app:1.0
docker rmi $ECR_URI:1.0

# Delete cluster (if created)
aws ecs delete-cluster --cluster my-cluster --region us-east-1
```

## Validation Checklist

- [ ] ECR repository created
- [ ] Docker login to ECR succeeds
- [ ] Docker image built locally
- [ ] Image tagged for ECR
- [ ] Image pushed to ECR successfully
- [ ] Can view image in ECR console
- [ ] Image digest/sha256 visible

## Cleanup

```bash
# Remove all images from repository
aws ecr batch-delete-image --repository-name my-app \
  --image-ids imageTag='*' --region us-east-1

# Delete repository
aws ecr delete-repository --repository-name my-app --force --region us-east-1

# Delete local Docker images
docker rmi $(docker images --format "{{.Repository}}:{{.Tag}}" | grep my-app)
```

## Common Mistakes

| Mistake | Solution |
|---------|----------|
| "docker: command not found" | Install Docker from https://www.docker.com/ |
| Login fails - credentials invalid | Re-run `aws ecr get-login-password` |
| Image push fails - unauthorized | Ensure Docker is logged in to ECR |
| Can't push large images | Check Docker disk space, increase if needed |
| Repository already exists | Delete repo first or use different name |

## Troubleshooting

### Issue: "Cannot connect to Docker daemon"
```bash
# Docker daemon not running
# Start Docker (macOS/Windows):
# Open Docker Desktop application

# Start Docker (Linux):
sudo systemctl start docker

# Verify:
docker ps
```

### Issue: "denied: User is not authorized to perform: ecr:PutImage"
```bash
# IAM user lacks ECR permissions
# Add policy: AmazonEC2ContainerRegistryPowerUser

aws iam attach-user-policy --user-name USERNAME \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPowerUser
```

### Issue: "Error response from daemon: manifest unknown"
```bash
# Image tag doesn't exist in ECR
# Verify pushed tag:
aws ecr describe-images --repository-name my-app
```

## Next Steps

- ✅ **Advanced ECS:** Task definitions, services, Auto Scaling
- ✅ **Fargate:** Serverless container deployment
- ✅ **Module 6:** Databases - RDS and DynamoDB
- ✅ **Module 7:** CI/CD - Automated deployments

---

**Estimated Time:** 60 minutes  
**Difficulty Level:** Intermediate  
**Cost Estimate:** Free tier eligible (12 months free ECR)
