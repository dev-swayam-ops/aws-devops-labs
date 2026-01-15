# High Availability and Disaster Recovery

Master multi-AZ deployments, failover, and disaster recovery strategies.

## What You'll Learn

- Multi-AZ deployment architecture
- Application Load Balancers and Auto Scaling
- RDS Multi-AZ and failover
- Route 53 health checks and routing
- Backup strategies and recovery
- Disaster recovery planning (RTO/RPO)

**Estimated Time:** 90 minutes

## Prerequisites

- AWS account with CLI configured
- EC2, RDS, VPC knowledge
- Load balancing concepts
- Backup and recovery understanding

## Key Concepts

### High Availability
**Eliminate Single Points of Failure** - Applications remain available despite failures.

- **Multi-AZ:** Distribute across availability zones
- **Load Balancing:** Distribute traffic across instances
- **Auto Scaling:** Automatically adjust capacity
- **Health Checks:** Detect and replace unhealthy instances
- **Failover:** Automatic switchover on failure
- **Redundancy:** Duplicate critical components

### Disaster Recovery
**Recover from Major Failures** - Plan for worst-case scenarios.

- **RTO:** Recovery Time Objective (max downtime acceptable)
- **RPO:** Recovery Point Objective (max data loss acceptable)
- **Backup:** Regular snapshots of data and configuration
- **Replication:** Keep copy of data in different region
- **Failover:** Switch to backup environment
- **Testing:** Regular DR drills to validate plan

### Database High Availability
**Ensure Database Continuity** - Database always accessible.

- **Multi-AZ:** Primary and standby replica
- **Automatic Failover:** Switchover on primary failure
- **Read Replicas:** Scale read-heavy workloads
- **Backups:** Automated daily snapshots
- **Restore:** Point-in-time recovery (35 days default)
- **Cluster:** Aurora distributed cluster

## Hands-on Lab

### Step 1: Create Load Balanced EC2 Instances (15 minutes)

```bash
# Create two subnets in different AZs
aws ec2 create-subnet \
  --vpc-id vpc-12345678 \
  --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a

aws ec2 create-subnet \
  --vpc-id vpc-12345678 \
  --cidr-block 10.0.2.0/24 \
  --availability-zone us-east-1b

# Launch EC2 instances in each AZ
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t2.micro \
  --subnet-id subnet-12345678 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web-server-1a}]'

aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t2.micro \
  --subnet-id subnet-87654321 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web-server-1b}]'

# Output shows:
# {
#     "Instances": [
#         {"InstanceId": "i-1234567890abcdef0", "SubnetId": "subnet-12345678"}
#     ]
# }
```

### Step 2: Create Application Load Balancer (15 minutes)

```bash
# Create Application Load Balancer
aws elbv2 create-load-balancer \
  --name my-alb \
  --subnets subnet-12345678 subnet-87654321 \
  --security-groups sg-12345678

# Output shows:
# {
#     "LoadBalancers": [
#         {
#             "LoadBalancerArn": "arn:aws:elasticloadbalancing:...",
#             "DNSName": "my-alb-123456789.us-east-1.elb.amazonaws.com"
#         }
#     ]
# }

# Create target group
aws elbv2 create-target-group \
  --name web-servers \
  --protocol HTTP \
  --port 80 \
  --vpc-id vpc-12345678

# Register targets (EC2 instances)
aws elbv2 register-targets \
  --target-group-arn arn:aws:elasticloadbalancing:... \
  --targets Id=i-1234567890abcdef0 Id=i-0987654321fedcba0

# Create listener
aws elbv2 create-listener \
  --load-balancer-arn arn:aws:elasticloadbalancing:... \
  --protocol HTTP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn=arn:aws:elasticloadbalancing:...
```

### Step 3: Configure Auto Scaling (15 minutes)

```bash
# Create launch template
aws ec2 create-launch-template \
  --launch-template-name web-template \
  --launch-template-data '{
    "ImageId": "ami-0c55b159cbfafe1f0",
    "InstanceType": "t2.micro"
  }'

# Create Auto Scaling group
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name web-asg \
  --launch-template LaunchTemplateName=web-template,Version=$Latest \
  --min-size 2 \
  --max-size 6 \
  --desired-capacity 2 \
  --vpc-zone-identifier "subnet-12345678,subnet-87654321"

# Attach to load balancer
aws autoscaling attach-load-balancer-target-groups \
  --auto-scaling-group-name web-asg \
  --target-group-arns arn:aws:elasticloadbalancing:...

# Create scaling policy
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name web-asg \
  --policy-name scale-up \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration TargetValue=70.0,PredefinedMetricSpecification={PredefinedMetricType=ASGAverageCPUUtilization}
```

### Step 4: Configure RDS Multi-AZ (20 minutes)

```bash
# Create RDS instance with Multi-AZ
aws rds create-db-instance \
  --db-instance-identifier mydb \
  --db-instance-class db.t2.micro \
  --engine mysql \
  --master-username admin \
  --master-user-password mypassword \
  --allocated-storage 20 \
  --multi-az \
  --db-subnet-group-name default

# Output shows:
# {
#     "DBInstance": {
#         "DBInstanceIdentifier": "mydb",
#         "MultiAZ": true,
#         "DBInstanceStatus": "creating"
#     }
# }

# Monitor creation
aws rds describe-db-instances \
  --db-instance-identifier mydb \
  --query 'DBInstances[0].[DBInstanceStatus,MultiAZ]'

# Test failover
aws rds reboot-db-instance \
  --db-instance-identifier mydb \
  --force-failover
```

### Step 5: Configure Route 53 Health Checks (25 minutes)

```bash
# Create health check for load balancer
aws route53 create-health-check \
  --health-check-config IPAddress=1.2.3.4,Port=80,Type=HTTP,ResourcePath=/health

# Output shows health check ID

# Create Route 53 record with failover
aws route53 change-resource-record-sets \
  --hosted-zone-id Z12345678 \
  --change-batch '{
    "Changes": [
      {
        "Action": "CREATE",
        "ResourceRecordSet": {
          "Name": "app.example.com",
          "Type": "A",
          "SetIdentifier": "Primary",
          "Failover": "PRIMARY",
          "TTL": 60,
          "ResourceRecords": [{"Value": "1.2.3.4"}],
          "HealthCheckId": "health-check-id"
        }
      }
    ]
  }'

# Verify failover routing
aws route53 test-dns-answer \
  --hosted-zone-id Z12345678 \
  --record-name app.example.com \
  --record-type A
```

## Validation

```bash
# Verify multi-AZ deployment
aws ec2 describe-instances \
  --query 'Reservations[*].Instances[*].[InstanceId,Placement.AvailabilityZone,State.Name]'

# Verify load balancer has targets
aws elbv2 describe-target-health \
  --target-group-arn arn:aws:elasticloadbalancing:...

# Verify Auto Scaling group
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].[MinSize,MaxSize,DesiredCapacity]'

# Verify RDS Multi-AZ
aws rds describe-db-instances \
  --db-instance-identifier mydb \
  --query 'DBInstances[0].[MultiAZ,DBInstanceStatus]'

# Verify Route 53 health check
aws route53 get-health-check-status \
  --health-check-id health-check-id
```

## Cleanup

```bash
# Delete Auto Scaling group
aws autoscaling delete-auto-scaling-group \
  --auto-scaling-group-name web-asg \
  --force-delete

# Delete load balancer
aws elbv2 delete-load-balancer \
  --load-balancer-arn arn:aws:elasticloadbalancing:...

# Delete target group
aws elbv2 delete-target-group \
  --target-group-arn arn:aws:elasticloadbalancing:...

# Terminate EC2 instances
aws ec2 terminate-instances --instance-ids i-1234567890abcdef0 i-0987654321fedcba0

# Delete RDS instance
aws rds delete-db-instance \
  --db-instance-identifier mydb \
  --skip-final-snapshot

# Delete Route 53 record
aws route53 change-resource-record-sets --hosted-zone-id Z12345678 --change-batch file://delete.json

# Delete Route 53 health check
aws route53 delete-health-check --health-check-id health-check-id
```

## Common Mistakes

1. **Single AZ deployment** - Single point of failure
2. **No load balancer** - No traffic distribution
3. **No health checks** - Unhealthy instances still receive traffic
4. **RDS not Multi-AZ** - Database failover not automatic
5. **No backups** - Data loss in disaster
6. **No DR testing** - Untested recovery procedures fail
7. **High RTO/RPO** - Recovery takes too long
8. **No Route 53 failover** - Application not routed to backup

## Troubleshooting

**Load balancer shows unhealthy targets:**
```bash
# Check target health
aws elbv2 describe-target-health \
  --target-group-arn arn:aws:elasticloadbalancing:...

# Check security group allows port 80
aws ec2 describe-security-groups --group-ids sg-12345678

# Check instance has web server running
ssh -i key.pem ec2-user@instance-ip
sudo systemctl status httpd
```

**Auto Scaling not scaling:**
```bash
# Check scaling activities
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name web-asg \
  --max-records 10

# Check CloudWatch metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=AutoScalingGroupName,Value=web-asg
```

**RDS failover stuck:**
```bash
# Check RDS status
aws rds describe-db-instances \
  --db-instance-identifier mydb \
  --query 'DBInstances[0].DBInstanceStatus'

# Check pending modifications
aws rds describe-db-instances \
  --db-instance-identifier mydb \
  --query 'DBInstances[0].PendingModifiedValues'
```

## Next Steps

- [AWS DevOps Projects](../15-aws-devops-projects/README.md)
- Advanced: Multi-region HA, chaos engineering, RPO/RTO optimization

---

**Time to complete:** 90 minutes  
**Difficulty:** Beginner → Intermediate
