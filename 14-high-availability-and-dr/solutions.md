# Solutions: High Availability and Disaster Recovery

Complete solutions for all exercises.

## Exercise 1: Multi-AZ EC2 Deployment

**Solution:**

```bash
# Get VPC ID
VPC_ID=$(aws ec2 describe-vpcs --query 'Vpcs[0].VpcId' --output text)

# Create subnets in different AZs
SUBNET_1A=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a \
  --query 'Subnet.SubnetId' --output text)

SUBNET_1B=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.2.0/24 \
  --availability-zone us-east-1b \
  --query 'Subnet.SubnetId' --output text)

# Launch instances
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t2.micro \
  --subnet-id $SUBNET_1A \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web-1a}]'

aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t2.micro \
  --subnet-id $SUBNET_1B \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web-1b}]'

# Verify
aws ec2 describe-instances \
  --query 'Reservations[*].Instances[*].[Tags[?Key==`Name`].Value|[0],Placement.AvailabilityZone]'
```

**Explanation:** Multi-AZ deployment ensures availability when one AZ experiences outage. Subnets in different AZs provide isolation.

---

## Exercise 2: Configure Load Balancer

**Solution:**

```bash
# Create ALB
ALB_ARN=$(aws elbv2 create-load-balancer \
  --name my-alb \
  --subnets $SUBNET_1A $SUBNET_1B \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)

# Create target group
TG_ARN=$(aws elbv2 create-target-group \
  --name web-servers \
  --protocol HTTP \
  --port 80 \
  --vpc-id $VPC_ID \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

# Get instance IDs
INST_1=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=web-1a" --query 'Reservations[0].Instances[0].InstanceId' --output text)
INST_2=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=web-1b" --query 'Reservations[0].Instances[0].InstanceId' --output text)

# Register targets
aws elbv2 register-targets \
  --target-group-arn $TG_ARN \
  --targets Id=$INST_1 Id=$INST_2

# Create listener
aws elbv2 create-listener \
  --load-balancer-arn $ALB_ARN \
  --protocol HTTP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN

# Get DNS name
aws elbv2 describe-load-balancers \
  --load-balancer-arns $ALB_ARN \
  --query 'LoadBalancers[0].DNSName' --output text
```

**Explanation:** ALB distributes traffic across instances. Multi-AZ configuration ensures availability if one AZ fails.

---

## Exercise 3: Application Load Balancer Rules

**Solution:**

```bash
# Create second target group
TG2_ARN=$(aws elbv2 create-target-group \
  --name api-servers \
  --protocol HTTP \
  --port 8080 \
  --vpc-id $VPC_ID \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

# Add path-based rule
aws elbv2 create-rule \
  --listener-arn arn:aws:elasticloadbalancing:... \
  --priority 1 \
  --conditions Field=path-pattern,Values=/api \
  --actions Type=forward,TargetGroupArn=$TG2_ARN

# Add host-based rule
aws elbv2 create-rule \
  --listener-arn arn:aws:elasticloadbalancing:... \
  --priority 2 \
  --conditions Field=host-header,Values=api.example.com \
  --actions Type=forward,TargetGroupArn=$TG2_ARN

# Add redirect rule
aws elbv2 create-rule \
  --listener-arn arn:aws:elasticloadbalancing:... \
  --priority 3 \
  --conditions Field=path-pattern,Values=/old \
  --actions Type=redirect,RedirectConfig='{Protocol=HTTP,Port=80,Path=/new,StatusCode=HTTP_301}'
```

**Explanation:** ALB routing rules enable advanced traffic distribution. Path and host-based routing useful for microservices.

---

## Exercise 4: Auto Scaling Group Setup

**Solution:**

```bash
# Create launch template
LT_ID=$(aws ec2 create-launch-template \
  --launch-template-name web-template \
  --launch-template-data '{
    "ImageId": "ami-0c55b159cbfafe1f0",
    "InstanceType": "t2.micro"
  }' \
  --query 'LaunchTemplate.LaunchTemplateId' --output text)

# Create ASG
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name web-asg \
  --launch-template LaunchTemplateName=web-template,Version=$Latest \
  --min-size 2 \
  --max-size 6 \
  --desired-capacity 2 \
  --vpc-zone-identifier "$SUBNET_1A,$SUBNET_1B" \
  --health-check-type ELB \
  --health-check-grace-period 300

# Attach to load balancer
aws autoscaling attach-load-balancer-target-groups \
  --auto-scaling-group-name web-asg \
  --target-group-arns $TG_ARN

# Verify
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].[MinSize,MaxSize,DesiredCapacity,Instances]'
```

**Explanation:** ASG automatically maintains desired capacity. Replaces unhealthy instances. Spans multiple AZs for HA.

---

## Exercise 5: Auto Scaling Policies

**Solution:**

```bash
# Create target tracking scaling policy
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name web-asg \
  --policy-name target-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "TargetValue": 70.0,
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ASGAverageCPUUtilization"
    },
    "ScaleOutCooldown": 60,
    "ScaleInCooldown": 300
  }'

# Simulate load to trigger scale-out
# SSH to instance and run: stress-ng --cpu 4 --timeout 300s

# Monitor scaling activity
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name web-asg \
  --max-records 10 \
  --query 'Activities[*].[StartTime,Description,Cause]'

# Check current instances
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].Instances'
```

**Explanation:** Target tracking policy adjusts capacity to maintain target metric. Simpler than step scaling.

---

## Exercise 6: RDS Multi-AZ Configuration

**Solution:**

```bash
# Create Multi-AZ RDS instance
aws rds create-db-instance \
  --db-instance-identifier mydb \
  --db-instance-class db.t2.micro \
  --engine mysql \
  --master-username admin \
  --master-user-password MyPassword123! \
  --allocated-storage 20 \
  --multi-az \
  --backup-retention-period 7 \
  --preferred-backup-window "03:00-04:00" \
  --preferred-maintenance-window "sun:04:00-sun:05:00"

# Wait for creation
aws rds wait db-instance-available --db-instance-identifier mydb

# Create read replica
aws rds create-db-instance-read-replica \
  --db-instance-identifier mydb-read-replica \
  --source-db-instance-identifier mydb \
  --db-instance-class db.t2.micro

# Test failover (forces reboot)
aws rds reboot-db-instance \
  --db-instance-identifier mydb \
  --force-failover

# Verify Multi-AZ
aws rds describe-db-instances \
  --db-instance-identifier mydb \
  --query 'DBInstances[0].[DBInstanceStatus,MultiAZ,PreferredBackupWindow]'
```

**Explanation:** Multi-AZ provides automatic failover. Read replicas scale read queries. Backups enable point-in-time recovery.

---

## Exercise 7: Database Backup and Recovery

**Solution:**

```bash
# Create manual snapshot
SNAP_ID=$(aws rds create-db-snapshot \
  --db-instance-identifier mydb \
  --db-snapshot-identifier mydb-snapshot-$(date +%Y%m%d) \
  --query 'DBSnapshot.DBSnapshotIdentifier' --output text)

# List snapshots
aws rds describe-db-snapshots \
  --query 'DBSnapshots[*].[DBSnapshotIdentifier,SnapshotCreateTime,Engine]'

# Restore from snapshot
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier mydb-restored \
  --db-snapshot-identifier $SNAP_ID

# Point-in-time restore
aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier mydb \
  --target-db-instance-identifier mydb-pitr \
  --restore-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S)

# Verify restored instance
aws rds describe-db-instances \
  --db-instance-identifier mydb-restored \
  --query 'DBInstances[0].DBInstanceStatus'
```

**Explanation:** Snapshots enable restore to previous state. Point-in-time recovery recovers to specific moment.

---

## Exercise 8: Route 53 Health Checks

**Solution:**

```bash
# Create health check for ALB
HC_ID=$(aws route53 create-health-check \
  --health-check-config '{
    "Type": "HTTP",
    "ResourcePath": "/health",
    "FullyQualifiedDomainName": "my-alb-123.us-east-1.elb.amazonaws.com",
    "Port": 80,
    "RequestInterval": 30,
    "FailureThreshold": 3
  }' \
  --query 'HealthCheck.Id' --output text)

# Create primary failover record
aws route53 change-resource-record-sets \
  --hosted-zone-id Z12345678 \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "app.example.com",
        "Type": "A",
        "SetIdentifier": "Primary",
        "Failover": "PRIMARY",
        "TTL": 60,
        "AliasTarget": {
          "HostedZoneId": "Z35SXDOTRQ7X7K",
          "DNSName": "my-alb-123.us-east-1.elb.amazonaws.com",
          "EvaluateTargetHealth": true
        },
        "HealthCheckId": "'$HC_ID'"
      }
    }]
  }'

# Create secondary failover record
aws route53 change-resource-record-sets \
  --hosted-zone-id Z12345678 \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "app.example.com",
        "Type": "A",
        "SetIdentifier": "Secondary",
        "Failover": "SECONDARY",
        "TTL": 60,
        "ResourceRecords": [{"Value": "backup-server-ip"}]
      }
    }]
  }'

# Test failover
aws route53 test-dns-answer \
  --hosted-zone-id Z12345678 \
  --record-name app.example.com \
  --record-type A
```

**Explanation:** Health checks enable automatic failover. Primary fails over to secondary when unhealthy.

---

## Exercise 9: Disaster Recovery Plan

**Solution:**

```bash
# Document DR strategy
cat > DR-Plan.md << 'EOF'
# Disaster Recovery Plan

## RTO and RPO Targets
- RTO: 1 hour (acceptable downtime)
- RPO: 15 minutes (acceptable data loss)

## Current Infrastructure
- Production: us-east-1 (multi-AZ)
- Backup Region: us-west-2 (standby)
- Database: RDS Multi-AZ
- Backups: Daily snapshots to S3

## Failover Procedure
1. Detect outage (automated health checks)
2. Restore database from latest backup (15 min)
3. Update Route 53 to backup region (30 sec)
4. Verify application health (5 min)
5. Notify stakeholders (5 min)

## Testing Schedule
- Monthly failover drill
- Quarterly full DR test
- Annual backup restoration test

## Key Contacts
- On-call: +1-555-0100
- Manager: manager@example.com
EOF

cat DR-Plan.md
```

**Explanation:** DR plan documents RTO/RPO, procedures, and testing. Regular drills validate procedures work.

---

## Exercise 10: DR Drill and Testing

**Solution:**

```bash
# Execute failover procedure
# 1. Simulate primary region failure

# 2. Update Route 53 to secondary
aws route53 change-resource-record-sets \
  --hosted-zone-id Z12345678 \
  --change-batch file://failover.json

# 3. Restore database if needed
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier mydb-dr \
  --db-snapshot-identifier latest-snapshot

# 4. Verify application health
curl http://app.example.com/health

# 5. Monitor DNS propagation
dig app.example.com

# Document results
cat > DR-Drill-Results.txt << 'EOF'
Date: 2024-01-15
RTO Achieved: 15 minutes (target: 60 min)
RPO Achieved: 12 minutes (target: 15 min)
Issues: Minor DNS propagation delay
Recommendations: Reduce TTL to 30 seconds
EOF

cat DR-Drill-Results.txt
```

**Explanation:** Regular DR drills validate procedures and identify improvements. RTO/RPO targets confirmed.
