# Exercises: Containers - ECS and ECR

Master container orchestration with ECR and ECS.

## Exercise 1: ECR Repository Management
**Difficulty:** ⭐ Easy

Create and manage ECR repositories.

**Tasks:**
1. Create ECR repository: my-app
2. Verify repository created
3. List all repositories
4. Get repository details (URI, ARN)
5. Understand image naming conventions

**Success Criteria:** Repository created and visible in listing

---

## Exercise 2: Docker Authentication
**Difficulty:** ⭐ Easy

Authenticate Docker with ECR.

**Tasks:**
1. Get ECR login token
2. Authenticate Docker CLI
3. Verify Docker login success
4. Check Docker credentials file
5. Understand token expiration (12 hours)

**Success Criteria:** Docker successfully authenticated to ECR

---

## Exercise 3: Build and Tag Docker Image
**Difficulty:** ⭐⭐ Medium

Create Docker images locally.

**Tasks:**
1. Create simple Dockerfile
2. Build image: `docker build -t my-app:1.0 .`
3. List local images
4. Tag image for ECR: proper naming convention
5. Verify tag format: `account-id.dkr.ecr.region.amazonaws.com/repo:tag`

**Success Criteria:** Image tagged correctly for ECR

---

## Exercise 4: Push Image to ECR
**Difficulty:** ⭐⭐ Medium

Upload Docker images to ECR.

**Tasks:**
1. Push image to ECR: `docker push`
2. Wait for upload completion
3. Verify in ECR console/CLI
4. Get image digest/SHA256
5. List image details

**Success Criteria:** Image visible in ECR repository

---

## Exercise 5: Multiple Image Versions
**Difficulty:** ⭐⭐ Medium

Manage different image versions.

**Tasks:**
1. Build image v1 and push
2. Modify Dockerfile
3. Build image v2 and push
4. Build with multiple tags (latest, stable, v2)
5. List all versions in ECR
6. Pull specific version from ECR

**Success Criteria:** Can manage multiple versions

---

## Exercise 6: Image Scanning and Security
**Difficulty:** ⭐⭐ Medium

Scan images for vulnerabilities.

**Tasks:**
1. Enable ECR image scanning
2. Push image and wait for scan
3. Review scan results
4. Understand severity levels (Critical, High, Medium, Low)
5. Set lifecycle policy to delete old images
6. Understand image retention

**Success Criteria:** Understand vulnerability scanning

---

## Exercise 7: Create ECS Cluster
**Difficulty:** ⭐⭐ Medium

Set up ECS infrastructure.

**Tasks:**
1. Create ECS cluster: my-cluster
2. Choose launch type (EC2 or Fargate)
3. Verify cluster created
4. List clusters
5. Get cluster details (ARN, status)
6. Understand cluster vs task vs service

**Success Criteria:** ECS cluster created

---

## Exercise 8: Create Task Definition
**Difficulty:** ⭐⭐ Medium

Define container configuration.

**Tasks:**
1. Create task definition in JSON
2. Specify: image, CPU, memory, port mapping
3. Register task definition with ECS
4. List task definitions
5. Get task definition details
6. Create new revision

**Success Criteria:** Task definition registered in ECS

---

## Exercise 9: Run ECS Task
**Difficulty:** ⭐⭐ Medium

Execute containers in ECS.

**Tasks:**
1. Run task from task definition
2. Specify cluster and task definition
3. Monitor task status
4. Get task details (public IP, container status)
5. View logs in CloudWatch
6. Stop running task

**Success Criteria:** Task runs successfully

---

## Exercise 10: Create ECS Service (Advanced)
**Difficulty:** ⭐⭐ Medium

Deploy long-running services.

**Tasks:**
1. Create ECS service from task definition
2. Set desired task count: 2
3. Configure load balancer (optional)
4. Monitor service status
5. Scale service (increase/decrease tasks)
6. Update task definition and redeploy

**Success Criteria:** Service maintains running tasks

---

**Estimated Time:** 120 minutes  
**Difficulty Range:** Easy → Medium  
**Skills Tested:** Docker, ECR, task definitions, ECS clusters/services
