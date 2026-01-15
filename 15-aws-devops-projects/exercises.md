# Exercises: AWS DevOps Projects

Build complete DevOps projects integrating multiple AWS services.

## Exercise 1: Design Multi-Tier Architecture
**Difficulty:** ⭐ Easy

Plan a complete DevOps project architecture.

**Tasks:**
1. Sketch infrastructure diagram (web, app, database tiers)
2. Identify required AWS services
3. Plan security groups and network isolation
4. Document data flow between tiers
5. List monitoring and logging requirements
6. Plan backup and disaster recovery strategy

**Success Criteria:** Complete architecture design document

---

## Exercise 2: Create CloudFormation Base Template
**Difficulty:** ⭐ Easy

Build foundational infrastructure as code.

**Tasks:**
1. Create VPC with subnets in multiple AZs
2. Define security groups
3. Create Internet Gateway and routing
4. Add S3 buckets for artifacts
5. Create SNS topic for notifications
6. Validate template syntax

**Success Criteria:** CloudFormation template creates VPC and networking

---

## Exercise 3: Deploy RDS with High Availability
**Difficulty:** ⭐⭐ Medium

Implement resilient database tier.

**Tasks:**
1. Create RDS instance with Multi-AZ
2. Enable automated backups
3. Create manual snapshot
4. Configure parameter group
5. Test failover
6. Verify replica data

**Success Criteria:** RDS Multi-AZ deployed with working failover

---

## Exercise 4: Setup CI/CD Pipeline
**Difficulty:** ⭐⭐ Medium

Implement continuous integration and deployment.

**Tasks:**
1. Create GitHub repository
2. Setup CodeBuild project for builds
3. Configure CodePipeline stages
4. Add CodeDeploy for deployment
5. Create build artifacts bucket
6. Test pipeline with code commit

**Success Criteria:** Code commit triggers automated deployment

---

## Exercise 5: Configure Application Load Balancer
**Difficulty:** ⭐⭐ Medium

Distribute traffic across instances.

**Tasks:**
1. Create ALB in multiple AZs
2. Define target groups
3. Create listener and routing rules
4. Configure health checks
5. Add SSL/TLS certificate
6. Test load balancing

**Success Criteria:** ALB distributes traffic to healthy targets

---

## Exercise 6: Implement Auto Scaling
**Difficulty:** ⭐⭐ Medium

Enable automatic capacity management.

**Tasks:**
1. Create launch template
2. Create Auto Scaling group
3. Configure scaling policies (target tracking)
4. Set min/max/desired capacity
5. Simulate load to trigger scaling
6. Monitor scaling activities

**Success Criteria:** ASG scales up and down based on metrics

---

## Exercise 7: Setup Monitoring and Dashboards
**Difficulty:** ⭐⭐ Medium

Implement comprehensive observability.

**Tasks:**
1. Create CloudWatch log groups
2. Configure application logging
3. Create custom metrics
4. Build CloudWatch dashboard
5. Set up alarms for key metrics
6. Configure SNS notifications

**Success Criteria:** Dashboard displays real-time metrics and alarms

---

## Exercise 8: Implement Security Best Practices
**Difficulty:** ⭐⭐ Medium

Secure the entire infrastructure.

**Tasks:**
1. Create IAM roles for services
2. Enable S3 bucket encryption
3. Enable RDS encryption
4. Configure VPC Flow Logs
5. Enable CloudTrail auditing
6. Implement secrets management

**Success Criteria:** All components encrypted and audited

---

## Exercise 9: Deploy Containerized Application
**Difficulty:** ⭐⭐ Medium

Run application in containers.

**Tasks:**
1. Build Docker image
2. Push to ECR repository
3. Create ECS task definition
4. Launch ECS service
5. Configure ALB integration
6. Scale container tasks

**Success Criteria:** Containerized app running and load balanced

---

## Exercise 10: Create Disaster Recovery Plan
**Difficulty:** ⭐⭐ Medium

Implement complete recovery strategy.

**Tasks:**
1. Define RTO and RPO targets
2. Create multi-region backup strategy
3. Automate snapshot creation
4. Test cross-region restore
5. Document failover procedures
6. Perform DR drill

**Success Criteria:** DR plan documented and tested
