# Cheatsheet: High Availability and Disaster Recovery

Quick reference for HA and DR implementation.

## Load Balancing Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `create-load-balancer` | Create ALB/NLB | `aws elbv2 create-load-balancer --name my-alb --subnets subnet-1 subnet-2` |
| `create-target-group` | Create target group | `aws elbv2 create-target-group --name web-servers --protocol HTTP --port 80 --vpc-id vpc-123` |
| `register-targets` | Register EC2 instances | `aws elbv2 register-targets --target-group-arn arn:... --targets Id=i-1234 Id=i-5678` |
| `create-listener` | Add listener rule | `aws elbv2 create-listener --load-balancer-arn arn:... --protocol HTTP --port 80` |
| `describe-load-balancers` | List load balancers | `aws elbv2 describe-load-balancers` |
| `describe-target-health` | Check target status | `aws elbv2 describe-target-health --target-group-arn arn:...` |

## Auto Scaling Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `create-launch-template` | Create launch template | `aws ec2 create-launch-template --launch-template-name web-template --launch-template-data file://data.json` |
| `create-auto-scaling-group` | Create ASG | `aws autoscaling create-auto-scaling-group --auto-scaling-group-name web-asg --launch-template ... --min-size 2 --max-size 6` |
| `put-scaling-policy` | Create scaling policy | `aws autoscaling put-scaling-policy --auto-scaling-group-name web-asg --policy-name scale-up --policy-type TargetTrackingScaling` |
| `describe-auto-scaling-groups` | List ASGs | `aws autoscaling describe-auto-scaling-groups` |
| `describe-scaling-activities` | View scaling history | `aws autoscaling describe-scaling-activities --auto-scaling-group-name web-asg` |
| `set-desired-capacity` | Change desired instances | `aws autoscaling set-desired-capacity --auto-scaling-group-name web-asg --desired-capacity 4` |

## RDS High Availability Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `create-db-instance` | Create DB instance | `aws rds create-db-instance --db-instance-identifier mydb --db-instance-class db.t2.micro --engine mysql --multi-az` |
| `create-db-instance-read-replica` | Create read replica | `aws rds create-db-instance-read-replica --db-instance-identifier mydb-read --source-db-instance-identifier mydb` |
| `reboot-db-instance` | Reboot DB (test failover) | `aws rds reboot-db-instance --db-instance-identifier mydb --force-failover` |
| `create-db-snapshot` | Manual snapshot | `aws rds create-db-snapshot --db-instance-identifier mydb --db-snapshot-identifier snap-123` |
| `restore-db-instance-from-db-snapshot` | Restore from snapshot | `aws rds restore-db-instance-from-db-snapshot --db-instance-identifier mydb-restored --db-snapshot-identifier snap-123` |
| `restore-db-instance-to-point-in-time` | Point-in-time recovery | `aws rds restore-db-instance-to-point-in-time --source-db-instance-identifier mydb --target-db-instance-identifier mydb-pitr` |

## Route 53 Health Checks

| Command | Purpose | Example |
|---------|---------|---------|
| `create-health-check` | Create health check | `aws route53 create-health-check --health-check-config Type=HTTP,ResourcePath=/health,Port=80` |
| `get-health-check-status` | Check health status | `aws route53 get-health-check-status --health-check-id hc-123` |
| `delete-health-check` | Delete health check | `aws route53 delete-health-check --health-check-id hc-123` |
| `change-resource-record-sets` | Create failover record | `aws route53 change-resource-record-sets --hosted-zone-id Z123 --change-batch file://change.json` |

## High Availability Concepts

| Concept | Description | Implementation |
|---------|-------------|-----------------|
| Multi-AZ | Distribute across zones | EC2 in multiple AZs, ALB spans AZs |
| Load Balancing | Distribute traffic | ALB, NLB, target groups |
| Health Checks | Detect failures | ALB health checks, Route 53 health |
| Auto Scaling | Auto adjust capacity | ASG with scaling policies |
| Redundancy | Duplicate components | RDS Multi-AZ, read replicas |
| Failover | Switch on failure | Route 53 failover, RDS Multi-AZ |

## Disaster Recovery Strategies

| Strategy | RTO | RPO | Cost | Use Case |
|----------|-----|-----|------|----------|
| Backup/Restore | Hours | Hours | Low | Non-critical systems |
| Pilot Light | 15-30 min | 5-10 min | Low | Semi-critical |
| Warm Standby | 5-10 min | Near-zero | Medium | Critical |
| Hot Standby | < 1 min | Near-zero | High | Mission-critical |

## Auto Scaling Metrics

```bash
# CPU-based scaling
PredefinedMetricType: ASGAverageCPUUtilization
TargetValue: 70

# Memory-based scaling (CloudWatch metric)
CustomizedMetricSpecification:
  MetricName: MemoryUtilization
  Namespace: Custom
  Statistic: Average
  TargetValue: 75

# ALB target count scaling
ASGAverageNetworkIn
ASGAverageNetworkOut
```

## RTO/RPO Matrix

| Service | Failure Type | RTO | RPO |
|---------|-------------|-----|-----|
| EC2 | Instance failure | 1 min | 1 min |
| EC2 | AZ failure | 5 min | N/A |
| RDS | Instance failure | 2-5 min | 1 min |
| RDS | AZ failure | < 1 min | N/A |
| S3 | Object deletion | Minutes | 0 |
| EBS | Volume failure | 15 min | 1 hour |

## Multi-AZ Checklist

- [ ] Subnets in 2+ AZs
- [ ] EC2 instances in multiple AZs
- [ ] Load balancer spanning AZs
- [ ] RDS Multi-AZ enabled
- [ ] Auto Scaling across AZs
- [ ] Route 53 health checks
- [ ] Backup retention policy set
- [ ] DR plan documented
- [ ] Failover tested
- [ ] Monitoring and alerts configured

## Health Check Configuration

```bash
# HTTP health check
Type: HTTP
Port: 80
ResourcePath: /health
RequestInterval: 30
FailureThreshold: 3

# TCP health check
Type: TCP
Port: 443
RequestInterval: 10
FailureThreshold: 2

# CloudWatch alarm check
Type: CLOUDWATCH_METRIC
AlarmIdentifier: alarm-name
```

## Load Balancer Target Groups

```bash
# Health check settings
HealthCheckProtocol: HTTP
HealthCheckPath: /health
HealthCheckPort: traffic-port
HealthCheckIntervalSeconds: 30
HealthCheckTimeoutSeconds: 5
HealthyThresholdCount: 2
UnhealthyThresholdCount: 2
Matcher: "200"  # HTTP status code
```

## Best Practices

1. **Multi-AZ always** - Automatic failover within AZ
2. **Load balance** - Distribute across instances
3. **Health checks** - Remove unhealthy instances
4. **Auto Scaling** - Maintain capacity automatically
5. **RDS Multi-AZ** - Database failover
6. **Backups** - Regular automated snapshots
7. **Monitoring** - Alert on failures
8. **DR testing** - Validate recovery procedures
9. **Redundancy** - No single points of failure
10. **Documentation** - Keep runbooks updated

## Troubleshooting

**Unhealthy targets in ALB:**
```bash
# Check target health
aws elbv2 describe-target-health --target-group-arn arn:...

# Check security group
aws ec2 describe-security-groups --group-ids sg-123

# Check application logs
ssh -i key.pem ec2-user@instance
tail -f /var/log/httpd/error_log
```

**Auto Scaling not working:**
```bash
# Check ASG status
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg

# Check scaling activities
aws autoscaling describe-scaling-activities --auto-scaling-group-name web-asg

# Check CloudWatch metrics
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization
```

**RDS failover stuck:**
```bash
# Check DB status
aws rds describe-db-instances --db-instance-identifier mydb

# Check pending modifications
aws rds describe-pending-modified-values --db-instance-identifier mydb

# Wait for completion
aws rds wait db-instance-available --db-instance-identifier mydb
```
