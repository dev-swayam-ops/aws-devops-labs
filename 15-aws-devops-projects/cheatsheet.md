# Cheatsheet: AWS DevOps Projects

Quick reference for complete DevOps projects.

## CloudFormation Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `validate-template` | Validate CloudFormation template | `aws cloudformation validate-template --template-body file://template.yaml` |
| `create-stack` | Deploy CloudFormation stack | `aws cloudformation create-stack --stack-name devops-stack --template-body file://template.yaml` |
| `describe-stacks` | List stacks and status | `aws cloudformation describe-stacks --stack-name devops-stack` |
| `update-stack` | Update stack with new template | `aws cloudformation update-stack --stack-name devops-stack --template-body file://template.yaml` |
| `delete-stack` | Delete stack and resources | `aws cloudformation delete-stack --stack-name devops-stack` |
| `describe-stack-events` | View stack creation events | `aws cloudformation describe-stack-events --stack-name devops-stack` |

## CodePipeline & CodeBuild

| Command | Purpose | Example |
|---------|---------|---------|
| `create-project` | Create CodeBuild project | `aws codebuild create-project --name build-project --source type=GITHUB --artifacts type=S3` |
| `start-build` | Trigger build manually | `aws codebuild start-build --project-name build-project` |
| `create-pipeline` | Create CI/CD pipeline | `aws codepipeline create-pipeline --cli-input-json file://pipeline.json` |
| `start-pipeline-execution` | Trigger pipeline | `aws codepipeline start-pipeline-execution --pipeline-name devops-pipeline` |
| `get-pipeline-state` | Check pipeline status | `aws codepipeline get-pipeline-state --pipeline-name devops-pipeline` |
| `batch-get-builds` | View build details | `aws codebuild batch-get-builds --ids build-id-1 build-id-2` |

## EC2 Auto Scaling

| Command | Purpose | Example |
|---------|---------|---------|
| `create-launch-template` | Create launch template | `aws ec2 create-launch-template --launch-template-name web-template --launch-template-data file://data.json` |
| `create-auto-scaling-group` | Create ASG | `aws autoscaling create-auto-scaling-group --auto-scaling-group-name web-asg --launch-template ...` |
| `put-scaling-policy` | Add scaling policy | `aws autoscaling put-scaling-policy --auto-scaling-group-name web-asg --policy-type TargetTrackingScaling` |
| `set-desired-capacity` | Change desired instances | `aws autoscaling set-desired-capacity --auto-scaling-group-name web-asg --desired-capacity 4` |
| `describe-auto-scaling-groups` | List ASGs | `aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg` |
| `describe-scaling-activities` | View scaling history | `aws autoscaling describe-scaling-activities --auto-scaling-group-name web-asg --max-records 10` |

## Load Balancing

| Command | Purpose | Example |
|---------|---------|---------|
| `create-load-balancer` | Create ALB | `aws elbv2 create-load-balancer --name web-alb --subnets subnet-1 subnet-2` |
| `create-target-group` | Create target group | `aws elbv2 create-target-group --name web-targets --protocol HTTP --port 80 --vpc-id vpc-123` |
| `register-targets` | Register instances | `aws elbv2 register-targets --target-group-arn arn:... --targets Id=i-123 Id=i-456` |
| `create-listener` | Add listener rule | `aws elbv2 create-listener --load-balancer-arn arn:... --protocol HTTP --port 80` |
| `describe-target-health` | Check target status | `aws elbv2 describe-target-health --target-group-arn arn:...` |

## RDS Database

| Command | Purpose | Example |
|---------|---------|---------|
| `create-db-instance` | Create DB instance | `aws rds create-db-instance --db-instance-identifier mydb --engine mysql --multi-az` |
| `create-db-snapshot` | Manual snapshot | `aws rds create-db-snapshot --db-instance-identifier mydb --db-snapshot-identifier snap-1` |
| `restore-db-instance-from-db-snapshot` | Restore from snapshot | `aws rds restore-db-instance-from-db-snapshot --db-instance-identifier mydb-restored --db-snapshot-identifier snap-1` |
| `modify-db-instance` | Modify DB settings | `aws rds modify-db-instance --db-instance-identifier mydb --storage-encrypted --apply-immediately` |
| `reboot-db-instance` | Reboot DB | `aws rds reboot-db-instance --db-instance-identifier mydb --force-failover` |
| `create-db-instance-read-replica` | Create read replica | `aws rds create-db-instance-read-replica --db-instance-identifier mydb-read --source-db-instance-identifier mydb` |

## CloudWatch Monitoring

| Command | Purpose | Example |
|---------|---------|---------|
| `create-log-group` | Create log group | `aws logs create-log-group --log-group-name /aws/app/logs` |
| `put-metric-alarm` | Create alarm | `aws cloudwatch put-metric-alarm --alarm-name high-cpu --metric-name CPUUtilization --threshold 80` |
| `put-dashboard` | Create dashboard | `aws cloudwatch put-dashboard --dashboard-name MyDashboard --dashboard-body file://dashboard.json` |
| `get-metric-statistics` | Get metric data | `aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --start-time 2024-01-01T00:00:00Z --end-time 2024-01-02T00:00:00Z --period 300 --statistics Average` |
| `describe-alarms` | List alarms | `aws cloudwatch describe-alarms --alarm-names high-cpu` |
| `put-metric-data` | Put custom metric | `aws cloudwatch put-metric-data --namespace DevOps --metric-name Latency --value 150` |

## Security & IAM

| Command | Purpose | Example |
|---------|---------|---------|
| `create-role` | Create IAM role | `aws iam create-role --role-name ServiceRole --assume-role-policy-document file://policy.json` |
| `put-role-policy` | Attach inline policy | `aws iam put-role-policy --role-name ServiceRole --policy-name S3Access --policy-document file://policy.json` |
| `create-secret` | Store secret | `aws secretsmanager create-secret --name db-password --secret-string MyPassword123!` |
| `get-secret-value` | Retrieve secret | `aws secretsmanager get-secret-value --secret-id db-password --query SecretString` |
| `enable-key-rotation` | Enable KMS rotation | `aws kms enable-key-rotation --key-id key-id` |

## S3 Storage

| Command | Purpose | Example |
|---------|---------|---------|
| `create-bucket` | Create S3 bucket | `aws s3api create-bucket --bucket devops-artifacts --region us-east-1` |
| `put-bucket-encryption` | Enable encryption | `aws s3api put-bucket-encryption --bucket devops-artifacts --server-side-encryption-configuration ...` |
| `put-bucket-versioning` | Enable versioning | `aws s3api put-bucket-versioning --bucket devops-artifacts --versioning-configuration Status=Enabled` |
| `put-bucket-replication` | Enable replication | `aws s3api put-bucket-replication --bucket devops-artifacts --replication-configuration file://replication.json` |
| `sync` | Upload files | `aws s3 sync . s3://devops-artifacts/backup/` |

## ECS Container Orchestration

| Command | Purpose | Example |
|---------|---------|---------|
| `register-task-definition` | Create task definition | `aws ecs register-task-definition --family web-app --container-definitions file://containers.json` |
| `create-service` | Create ECS service | `aws ecs create-service --cluster production --service-name web --task-definition web-app --desired-count 2` |
| `update-service` | Update service | `aws ecs update-service --cluster production --service web --desired-count 4` |
| `list-tasks` | List running tasks | `aws ecs list-tasks --cluster production --service-name web` |
| `describe-tasks` | Task details | `aws ecs describe-tasks --cluster production --tasks task-id-1 task-id-2` |

## SNS Notifications

| Command | Purpose | Example |
|---------|---------|---------|
| `create-topic` | Create SNS topic | `aws sns create-topic --name devops-alerts` |
| `subscribe` | Subscribe to topic | `aws sns subscribe --topic-arn arn:aws:sns:... --protocol email --notification-endpoint ops@example.com` |
| `publish` | Publish message | `aws sns publish --topic-arn arn:aws:sns:... --message "Alert message"` |
| `delete-topic` | Delete topic | `aws sns delete-topic --topic-arn arn:aws:sns:...` |

## DevOps Best Practices Quick Reference

**Version Control:**
```bash
git init
git add .
git commit -m "Initial commit"
git push origin main
```

**Infrastructure as Code:**
- Define all infrastructure in CloudFormation
- Store templates in version control
- Test templates before deployment
- Use parameters for environment variables

**CI/CD Pipeline:**
- Source → Build → Test → Deploy to Staging → Deploy to Production
- Automate all testing
- Implement health checks
- Enable automatic rollback

**Monitoring & Logging:**
- CloudWatch for metrics (CPU, memory, network)
- CloudWatch Logs for application logs
- X-Ray for distributed tracing
- Custom metrics for business metrics

**Security:**
- Use IAM roles, not credentials
- Enable encryption at rest and in transit
- Enable CloudTrail for audit logs
- Use Secrets Manager for sensitive data
- Implement least privilege access

**High Availability:**
- Multi-AZ deployments
- Load balancing
- Auto Scaling
- RDS Multi-AZ
- Cross-region backups

**Cost Optimization:**
- Right-size instances
- Use Reserved Instances
- Enable auto-scaling
- Delete unused resources
- Monitor CloudWatch costs

## Common Troubleshooting Patterns

**CloudFormation Stack Fails:**
```bash
aws cloudformation describe-stack-events --stack-name stack-name
# Check Status for CREATE_FAILED events
```

**Pipeline Stuck:**
```bash
aws codepipeline get-pipeline-state --pipeline-name pipeline-name
# Check each stage status
```

**Application Unhealthy:**
```bash
# Check target health
aws elbv2 describe-target-health --target-group-arn arn:...

# Check instance logs
ssh -i key.pem ec2-user@instance
sudo tail -f /var/log/app.log

# Check security groups
aws ec2 describe-security-groups --group-ids sg-123
```

**Scaling Not Triggering:**
```bash
# Check ASG status
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names asg-name

# Check CloudWatch metrics
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --start-time 2024-01-01T00:00:00Z --end-time 2024-01-02T00:00:00Z --period 300 --statistics Average

# Check scaling activities
aws autoscaling describe-scaling-activities --auto-scaling-group-name asg-name
```

## Lambda & Serverless Integration

```bash
# Create function
aws lambda create-function \
  --function-name devops-function \
  --runtime python3.9 \
  --role arn:aws:iam::ACCOUNT:role/lambda-role \
  --handler index.handler \
  --zip-file fileb://function.zip

# Invoke function
aws lambda invoke --function-name devops-function response.json

# Create API Gateway
aws apigateway create-rest-api --name devops-api

# Create Lambda trigger
aws lambda create-event-source-mapping \
  --event-source-arn arn:aws:kinesis:region:account:stream/name \
  --function-name devops-function \
  --enabled
```
