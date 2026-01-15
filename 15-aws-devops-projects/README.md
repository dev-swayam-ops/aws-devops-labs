# AWS DevOps Projects: Real-World Capstone

## What You'll Learn

- **End-to-End DevOps Workflow** - From CI/CD to monitoring and scaling
- **Multi-Service Orchestration** - Integrate EC2, RDS, Lambda, S3, and more
- **Infrastructure Automation** - CloudFormation for reproducible deployments
- **Continuous Integration/Deployment** - GitHub/CodePipeline and CodeDeploy
- **Monitoring & Observability** - CloudWatch, X-Ray, and performance tuning
- **Security & Compliance** - IAM, encryption, and best practices

## Prerequisites

- Completed Modules 0-14
- AWS CLI configured with credentials
- Familiarity with DevOps concepts
- Basic Linux/Bash knowledge
- Git and GitHub account

## Key Concepts

### 1. DevOps Lifecycle
End-to-end process: Plan → Code → Build → Test → Release → Deploy → Operate → Monitor → Feedback

### 2. Infrastructure as Code (IaC)
- CloudFormation templates define entire environments
- Version control infrastructure changes
- Reproducible, scalable deployments

### 3. Continuous Delivery Pipeline
- Code commit triggers automated builds
- Tests run automatically
- Deployments to staging/production automated
- Rollback capability always available

### 4. Multi-Tier Application Architecture
- Web tier: Load-balanced EC2 instances
- Application tier: Containerized services or Lambda
- Database tier: RDS with Multi-AZ and backups
- Static assets: S3 with CloudFront CDN

### 5. Monitoring & Feedback Loop
- CloudWatch collects metrics and logs
- Alarms trigger on anomalies
- Dashboards provide visibility
- Metrics inform scaling and optimization decisions

## Hands-on Lab: Deploy a Complete DevOps Project (120 minutes)

### Step 1: Create CloudFormation Template (20 min)

Create `devops-project-template.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Complete DevOps Project Stack'

Parameters:
  EnvironmentName:
    Type: String
    Default: dev
  DBPassword:
    Type: String
    NoEcho: true

Resources:
  # VPC and Networking
  ProjectVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      Tags:
        - Key: Name
          Value: !Sub '${EnvironmentName}-vpc'

  PublicSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref ProjectVPC
      CidrBlock: 10.0.1.0/24
      AvailabilityZone: us-east-1a

  PublicSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref ProjectVPC
      CidrBlock: 10.0.2.0/24
      AvailabilityZone: us-east-1b

  # Security Groups
  ALBSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: ALB security group
      VpcId: !Ref ProjectVPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0

  # Application Load Balancer
  ApplicationLoadBalancer:
    Type: AWS::ElasticLoadBalancingV2::LoadBalancer
    Properties:
      Subnets:
        - !Ref PublicSubnet1
        - !Ref PublicSubnet2
      SecurityGroups:
        - !Ref ALBSecurityGroup

  # RDS Database
  ProjectDB:
    Type: AWS::RDS::DBInstance
    Properties:
      DBInstanceIdentifier: !Sub '${EnvironmentName}-db'
      Engine: mysql
      DBInstanceClass: db.t2.micro
      AllocatedStorage: 20
      MasterUsername: admin
      MasterUserPassword: !Ref DBPassword
      MultiAZ: true
      BackupRetentionPeriod: 7

Outputs:
  LoadBalancerDNS:
    Description: DNS name of load balancer
    Value: !GetAtt ApplicationLoadBalancer.DNSName
  DatabaseEndpoint:
    Description: RDS database endpoint
    Value: !GetAtt ProjectDB.Endpoint.Address
```

**Expected Output:**
```
CloudFormation stack creation initiated
Stack name: devops-project-stack
Status: CREATE_IN_PROGRESS
```

### Step 2: Setup CI/CD Pipeline with CodePipeline (30 min)

```bash
# Create S3 bucket for artifacts
aws s3api create-bucket \
  --bucket devops-project-artifacts-$(date +%s) \
  --region us-east-1

# Create CodePipeline service role
aws iam create-role \
  --role-name CodePipelineServiceRole \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "codepipeline.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# Create CodeBuild project
aws codebuild create-project \
  --name devops-project-build \
  --source type=GITHUB,location=https://github.com/user/repo
```

**Expected Output:**
```
Pipeline created: devops-project-pipeline
Source stage: GitHub
Build stage: CodeBuild
Deploy stage: CodeDeploy
```

### Step 3: Configure Auto Scaling and Health Checks (25 min)

```bash
# Create launch template
aws ec2 create-launch-template \
  --launch-template-name devops-project-template \
  --launch-template-data '{
    "ImageId": "ami-0c55b159cbfafe1f0",
    "InstanceType": "t2.micro"
  }'

# Create Auto Scaling group
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name devops-project-asg \
  --launch-template LaunchTemplateName=devops-project-template,Version=1 \
  --min-size 2 --max-size 6 --desired-capacity 2 \
  --vpc-zone-identifier "subnet-12345678,subnet-87654321"

# Create scaling policy
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name devops-project-asg \
  --policy-name scale-based-cpu --policy-type TargetTrackingScaling
```

**Expected Output:**
```
Launch template created: devops-project-template
Auto Scaling group created: devops-project-asg
Scaling policy created with target 70% CPU
```

### Step 4: Configure Monitoring and Logging (25 min)

```bash
# Create CloudWatch log group
aws logs create-log-group \
  --log-group-name /aws/devops-project/application

# Create CloudWatch dashboard
aws cloudwatch put-dashboard \
  --dashboard-name DevOpsProjectDashboard \
  --dashboard-body file://dashboard.json

# Create alarm for high CPU
aws cloudwatch put-metric-alarm \
  --alarm-name devops-project-high-cpu \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold
```

**Expected Output:**
```
Log group created: /aws/devops-project/application
Dashboard created: DevOpsProjectDashboard
Alarms created: high-cpu, unhealthy-targets
```

### Step 5: Implement Security and Backup (20 min)

```bash
# Enable encryption for S3 bucket
aws s3api put-bucket-encryption \
  --bucket devops-project-artifacts \
  --server-side-encryption-configuration file://encryption.json

# Create RDS snapshot
aws rds create-db-snapshot \
  --db-instance-identifier devops-project-db \
  --db-snapshot-identifier devops-project-backup-$(date +%Y%m%d)

# Create SNS topic for alerts
aws sns create-topic --name devops-project-alerts
```

**Expected Output:**
```
S3 encryption enabled
RDS snapshot created
SNS topic created: devops-project-alerts
```

## Validation

Verify all components deployed:

```bash
# Check CloudFormation stack
aws cloudformation describe-stacks --stack-name devops-project-stack

# Check Auto Scaling
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names devops-project-asg

# Verify CloudWatch alarms
aws cloudwatch describe-alarms --alarm-names devops-project-high-cpu
```

## Cleanup

Remove all resources:

```bash
# Delete CloudFormation stack
aws cloudformation delete-stack --stack-name devops-project-stack

# Empty and delete S3 bucket
aws s3 rm s3://devops-project-artifacts --recursive
aws s3api delete-bucket --bucket devops-project-artifacts

# Delete SNS topic
aws sns delete-topic --topic-arn arn:aws:sns:us-east-1:ACCOUNT:devops-project-alerts
```

## Common Mistakes

1. **Forgetting IAM roles** - Services need proper permissions
2. **Hardcoding passwords** - Use AWS Secrets Manager
3. **Single AZ deployment** - Always use Multi-AZ for production
4. **No backup strategy** - Automate snapshots and test restores
5. **Insufficient monitoring** - Set up alarms before production
6. **Manual deployments** - Always automate with CI/CD
7. **No security groups** - Restrict traffic properly
8. **Ignoring costs** - Monitor and optimize resource usage

## Troubleshooting

**Deployment fails:**
```bash
# Check CloudFormation events
aws cloudformation describe-stack-events --stack-name devops-project-stack
```

**Instances unhealthy:**
```bash
# Check target health
aws elbv2 describe-target-health --target-group-arn arn:...
```

**Database connectivity issues:**
```bash
# Verify security group
aws ec2 describe-security-groups --group-ids sg-123
```

## Next Steps

- **Advanced:** Implement blue-green deployments with CodeDeploy
- **Security:** Add WAF rules to ALB
- **Performance:** Enable CloudFront CDN for static assets
- **Cost:** Analyze bills and optimize reserved instances
- **DevOps:** Expand to multi-region disaster recovery
- **Kubernetes:** Migrate to EKS for container orchestration
