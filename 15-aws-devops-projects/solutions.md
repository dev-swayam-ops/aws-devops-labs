# Solutions: AWS DevOps Projects

Complete solutions for all exercises.

## Exercise 1: Design Multi-Tier Architecture

**Solution:**

```markdown
# DevOps Project Architecture

## Components
- **Web Tier:** ALB in public subnets across 2 AZs
- **Application Tier:** EC2 instances in Auto Scaling group
- **Database Tier:** RDS Multi-AZ with read replicas
- **Storage:** S3 for artifacts and backups
- **CDN:** CloudFront for static assets
- **Logging:** CloudWatch for centralized logs

## Network Design
- VPC: 10.0.0.0/16
- Public subnets: 10.0.1.0/24 (AZ1), 10.0.2.0/24 (AZ2)
- Private subnets: 10.0.10.0/24 (AZ1), 10.0.20.0/24 (AZ2)
- NAT Gateway in public subnet for private egress

## Security Groups
- ALB: Allow 80/443 from 0.0.0.0/0
- EC2: Allow 80/443 from ALB, 22 from admin IPs
- RDS: Allow 3306 from EC2 security group
- Bastion: Allow 22 from specific IPs

## Monitoring
- CloudWatch metrics: CPU, memory, disk, network
- Application logs: CloudWatch Logs
- Database logs: RDS error/slow query logs
- VPC Flow Logs: Network traffic analysis

## Backup Strategy
- RDS snapshots: Daily automated + weekly manual
- S3: Versioning enabled, lifecycle policies
- AMI: Weekly snapshots of production instances
- Cross-region backups for disaster recovery
```

**Explanation:** Complete architecture integrates web, app, and database tiers with redundancy, monitoring, and backup.

---

## Exercise 2: Create CloudFormation Base Template

**Solution:**

```bash
# Create and validate template
cat > base-template.yaml << 'EOF'
AWSTemplateFormatVersion: '2010-09-09'
Description: 'DevOps Project Base Template'

Resources:
  ProjectVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsHostnames: true
      EnableDnsSupport: true
      Tags:
        - Key: Name
          Value: devops-vpc

  PublicSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref ProjectVPC
      CidrBlock: 10.0.1.0/24
      AvailabilityZone: us-east-1a
      MapPublicIpOnLaunch: true

  PublicSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref ProjectVPC
      CidrBlock: 10.0.2.0/24
      AvailabilityZone: us-east-1b

  InternetGateway:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags:
        - Key: Name
          Value: devops-igw

  AttachGateway:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref ProjectVPC
      InternetGatewayId: !Ref InternetGateway

  ArtifactsBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub 'devops-artifacts-${AWS::AccountId}'
      VersioningConfiguration:
        Status: Enabled

  AlertsTopic:
    Type: AWS::SNS::Topic
    Properties:
      TopicName: devops-alerts

Outputs:
  VPCId:
    Value: !Ref ProjectVPC
  PublicSubnet1Id:
    Value: !Ref PublicSubnet1
  ArtifactsBucketName:
    Value: !Ref ArtifactsBucket
EOF

# Validate template
aws cloudformation validate-template --template-body file://base-template.yaml

# Create stack
aws cloudformation create-stack \
  --stack-name devops-base \
  --template-body file://base-template.yaml
```

**Explanation:** CloudFormation template creates VPC, subnets, S3, and SNS. IaC enables reproducible deployments.

---

## Exercise 3: Deploy RDS with High Availability

**Solution:**

```bash
# Create DB subnet group
aws rds create-db-subnet-group \
  --db-subnet-group-name devops-db-group \
  --db-subnet-group-description "DB subnet group" \
  --subnet-ids subnet-12345678 subnet-87654321

# Create RDS instance with Multi-AZ
aws rds create-db-instance \
  --db-instance-identifier devops-db \
  --db-instance-class db.t2.micro \
  --engine mysql \
  --master-username admin \
  --master-user-password MyPassword123! \
  --allocated-storage 20 \
  --db-subnet-group-name devops-db-group \
  --multi-az \
  --backup-retention-period 7 \
  --storage-encrypted

# Create manual snapshot
aws rds create-db-snapshot \
  --db-instance-identifier devops-db \
  --db-snapshot-identifier devops-db-backup-$(date +%Y%m%d)

# Test failover
aws rds reboot-db-instance \
  --db-instance-identifier devops-db \
  --force-failover

# Verify Multi-AZ
aws rds describe-db-instances \
  --db-instance-identifier devops-db \
  --query 'DBInstances[0].[DBInstanceStatus,MultiAZ,AvailabilityZone]'
```

**Explanation:** Multi-AZ RDS provides automatic failover. Automated backups enable point-in-time recovery.

---

## Exercise 4: Setup CI/CD Pipeline

**Solution:**

```bash
# Create CodeBuild service role
aws iam create-role \
  --role-name CodeBuildServiceRole \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "codebuild.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# Create CodeBuild project
aws codebuild create-project \
  --name devops-build \
  --source type=GITHUB,location=https://github.com/user/repo.git \
  --artifacts type=S3,location=devops-artifacts-bucket \
  --environment type=LINUX_CONTAINER,image=aws/codebuild/standard:1.0,computeType=BUILD_GENERAL1_SMALL \
  --service-role arn:aws:iam::ACCOUNT:role/CodeBuildServiceRole

# Create CodePipeline
aws codepipeline create-pipeline \
  --cli-input-json '{
    "pipeline": {
      "name": "devops-pipeline",
      "roleArn": "arn:aws:iam::ACCOUNT:role/CodePipelineServiceRole",
      "stages": [
        {
          "name": "Source",
          "actions": [{
            "name": "GitHub",
            "actionTypeId": {"category": "Source", "owner": "GitHub", "provider": "GitHub"},
            "configuration": {"Owner": "user", "Repo": "repo", "Branch": "main"},
            "outputArtifacts": [{"name": "SourceOutput"}]
          }]
        },
        {
          "name": "Build",
          "actions": [{
            "name": "Build",
            "actionTypeId": {"category": "Build", "owner": "AWS", "provider": "CodeBuild"},
            "configuration": {"ProjectName": "devops-build"},
            "inputArtifacts": [{"name": "SourceOutput"}],
            "outputArtifacts": [{"name": "BuildOutput"}]
          }]
        },
        {
          "name": "Deploy",
          "actions": [{
            "name": "Deploy",
            "actionTypeId": {"category": "Deploy", "owner": "AWS", "provider": "CodeDeploy"},
            "configuration": {"ApplicationName": "devops-app", "DeploymentGroupName": "devops-deploy"}
          }]
        }
      ]
    }
  }'

# Verify pipeline
aws codepipeline get-pipeline --name devops-pipeline
```

**Explanation:** Pipeline automates build and deployment on code commit. Reduces manual errors and enables continuous delivery.

---

## Exercise 5: Configure Application Load Balancer

**Solution:**

```bash
# Create ALB
ALB_ARN=$(aws elbv2 create-load-balancer \
  --name devops-alb \
  --subnets subnet-12345678 subnet-87654321 \
  --security-groups sg-12345678 \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)

# Create target group
TG_ARN=$(aws elbv2 create-target-group \
  --name devops-targets \
  --protocol HTTP \
  --port 80 \
  --vpc-id vpc-12345678 \
  --health-check-path /health \
  --health-check-interval-seconds 30 \
  --health-check-timeout-seconds 5 \
  --healthy-threshold-count 2 \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

# Create listener
aws elbv2 create-listener \
  --load-balancer-arn $ALB_ARN \
  --protocol HTTP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN

# Register targets
aws elbv2 register-targets \
  --target-group-arn $TG_ARN \
  --targets Id=i-12345678 Id=i-87654321

# Verify targets
aws elbv2 describe-target-health --target-group-arn $TG_ARN
```

**Explanation:** ALB distributes traffic across instances. Health checks remove unhealthy targets automatically.

---

## Exercise 6: Implement Auto Scaling

**Solution:**

```bash
# Create launch template
aws ec2 create-launch-template \
  --launch-template-name devops-template \
  --launch-template-data '{
    "ImageId": "ami-0c55b159cbfafe1f0",
    "InstanceType": "t2.micro",
    "SecurityGroupIds": ["sg-12345678"],
    "IamInstanceProfile": {"Name": "EC2InstanceProfile"},
    "UserData": "IyEvYmluL2Jhc2gKc3VkbyB5dW0gdXBkYXRlIC15..."
  }'

# Create ASG
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name devops-asg \
  --launch-template LaunchTemplateName=devops-template,Version=\$Latest \
  --min-size 2 \
  --max-size 6 \
  --desired-capacity 2 \
  --vpc-zone-identifier "subnet-12345678,subnet-87654321" \
  --health-check-type ELB \
  --health-check-grace-period 300

# Create scaling policy
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name devops-asg \
  --policy-name scale-up \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "TargetValue": 70.0,
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ASGAverageCPUUtilization"
    },
    "ScaleOutCooldown": 60,
    "ScaleInCooldown": 300
  }'

# Monitor scaling
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name devops-asg --max-records 5
```

**Explanation:** Auto Scaling maintains desired capacity based on demand. Spans multiple AZs for HA.

---

## Exercise 7: Setup Monitoring and Dashboards

**Solution:**

```bash
# Create log group
aws logs create-log-group --log-group-name /aws/devops/app

# Create custom metric
aws cloudwatch put-metric-data \
  --namespace DevOpsProject \
  --metric-name RequestLatency \
  --value 150 \
  --unit Milliseconds

# Create alarm
aws cloudwatch put-metric-alarm \
  --alarm-name devops-high-cpu \
  --alarm-description "Alert when CPU high" \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 2 \
  --alarm-actions arn:aws:sns:us-east-1:ACCOUNT:devops-alerts

# Create dashboard
aws cloudwatch put-dashboard \
  --dashboard-name DevOpsProject \
  --dashboard-body file://dashboard.json

# Get dashboard
aws cloudwatch get-dashboard --dashboard-name DevOpsProject
```

**Explanation:** CloudWatch provides visibility. Alarms trigger notifications. Dashboards enable quick decision making.

---

## Exercise 8: Implement Security Best Practices

**Solution:**

```bash
# Create IAM role for EC2
aws iam create-role \
  --role-name EC2InstanceRole \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "ec2.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# Enable S3 encryption
aws s3api put-bucket-encryption \
  --bucket devops-artifacts-bucket \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }]
  }'

# Enable RDS encryption
aws rds modify-db-instance \
  --db-instance-identifier devops-db \
  --storage-encrypted \
  --apply-immediately

# Enable CloudTrail
aws cloudtrail create-trail \
  --name devops-trail \
  --s3-bucket-name devops-cloudtrail-bucket

# Enable VPC Flow Logs
aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids vpc-12345678 \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flowlogs

# Store secrets in Secrets Manager
aws secretsmanager create-secret \
  --name devops/db/password \
  --secret-string MyPassword123!
```

**Explanation:** IAM, encryption, and auditing secure the infrastructure. Secrets Manager protects sensitive data.

---

## Exercise 9: Deploy Containerized Application

**Solution:**

```bash
# Create ECR repository
aws ecr create-repository --repository-name devops-app

# Build and push Docker image
docker build -t devops-app:1.0 .
aws ecr get-login-password | docker login --username AWS --password-stdin ACCOUNT.dkr.ecr.us-east-1.amazonaws.com
docker tag devops-app:1.0 ACCOUNT.dkr.ecr.us-east-1.amazonaws.com/devops-app:1.0
docker push ACCOUNT.dkr.ecr.us-east-1.amazonaws.com/devops-app:1.0

# Create ECS task definition
aws ecs register-task-definition \
  --family devops-app \
  --container-definitions '[{
    "name": "devops-app",
    "image": "ACCOUNT.dkr.ecr.us-east-1.amazonaws.com/devops-app:1.0",
    "memory": 512,
    "cpu": 256,
    "essential": true,
    "portMappings": [{"containerPort": 80, "hostPort": 80}]
  }]'

# Create ECS service
aws ecs create-service \
  --cluster devops-cluster \
  --service-name devops-service \
  --task-definition devops-app \
  --desired-count 2 \
  --launch-type EC2 \
  --load-balancers targetGroupArn=arn:aws:elasticloadbalancing:...,containerName=devops-app,containerPort=80

# Scale service
aws ecs update-service \
  --cluster devops-cluster \
  --service devops-service \
  --desired-count 4
```

**Explanation:** Containers enable consistent deployments. ECS orchestrates container tasks. ALB balances traffic.

---

## Exercise 10: Create Disaster Recovery Plan

**Solution:**

```bash
# Create cross-region snapshot copy
aws rds copy-db-snapshot \
  --source-db-snapshot-identifier arn:aws:rds:us-east-1:...:snapshot:devops-db-backup \
  --target-db-snapshot-identifier devops-db-backup-dr \
  --destination-region us-west-2

# Create S3 cross-region replication
aws s3api put-bucket-replication \
  --bucket devops-artifacts \
  --replication-configuration '{
    "Role": "arn:aws:iam::ACCOUNT:role/s3-replication",
    "Rules": [{
      "Status": "Enabled",
      "Priority": 1,
      "Destination": {
        "Bucket": "arn:aws:s3:::devops-artifacts-dr",
        "ReplicationTime": {"Status": "Enabled", "Time": {"Minutes": 15}},
        "Metrics": {"Status": "Enabled", "EventThreshold": {"Minutes": 15}}
      }
    }]
  }'

# Test restore in secondary region
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier devops-db-dr \
  --db-snapshot-identifier devops-db-backup-dr

# Document DR procedure
cat > DR-PLAN.md << 'EOF'
# Disaster Recovery Plan

## RTO: 1 hour
## RPO: 15 minutes

## Failover Steps:
1. Detect primary region outage
2. Restore RDS from secondary region snapshot
3. Update Route 53 to secondary ALB
4. Verify application health
5. Notify stakeholders

## Testing:
- Monthly: Restore database from snapshot
- Quarterly: Full failover drill
- Annually: Cross-region failover test
EOF

# Perform DR drill
aws route53 change-resource-record-sets \
  --hosted-zone-id Z123 \
  --change-batch file://failover.json
```

**Explanation:** Cross-region replication provides disaster recovery. Regular drills validate procedures.
