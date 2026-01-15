# Logging and Auditing

Master CloudTrail, CloudWatch Logs, and VPC Flow Logs for compliance.

## What You'll Learn

- CloudTrail for API auditing
- CloudWatch Logs configuration
- VPC Flow Logs for network monitoring
- Log retention and analysis
- S3 bucket auditing with server access logs
- Security and compliance logging

**Estimated Time:** 90 minutes

## Prerequisites

- AWS account with CLI configured
- CloudWatch Logs knowledge
- Basic S3, EC2, VPC understanding
- IAM role management basics

## Key Concepts

### CloudTrail
**API Auditing** - Track AWS API calls and user actions.

- **Event:** Single API call (CreateInstance, DeleteBucket)
- **Trail:** Tracking mechanism for events
- **Management Events:** API calls (default 90 days)
- **Data Events:** S3 and Lambda activity (additional cost)
- **Insight Events:** Unusual API activity detection
- **CloudTrail Lake:** Query events with SQL

### CloudWatch Logs
**Log Aggregation** - Centralize logs from services.

- **Log Group:** Named collection of log streams
- **Log Stream:** Individual resource logs
- **Log Events:** Structured data with timestamps
- **Retention:** Days to keep logs
- **Metric Filter:** Create metrics from logs
- **Log Insights:** SQL-like querying

### VPC Flow Logs
**Network Auditing** - Monitor network traffic.

- **Flow Log:** Network traffic snapshot
- **Accept/Reject:** Allowed or blocked traffic
- **Source/Destination:** IP addresses and ports
- **Bytes/Packets:** Traffic volume
- **CloudWatch Logs:** Destination for flow logs
- **S3:** Archive old logs cost-effectively

## Hands-on Lab

### Step 1: Enable CloudTrail (15 minutes)

```bash
# Create S3 bucket for CloudTrail logs
aws s3 mb s3://my-cloudtrail-logs-$(date +%s)

export TRAIL_BUCKET="my-cloudtrail-logs-1705326600"

# Create trail
aws cloudtrail create-trail \
  --name my-trail \
  --s3-bucket-name $TRAIL_BUCKET \
  --is-multi-region-trail \
  --include-global-service-events

# Output shows:
# {
#     "TrailARN": "arn:aws:cloudtrail:us-east-1:123456789012:trail/my-trail",
#     "S3BucketName": "my-cloudtrail-logs-1705326600"
# }

# Start logging
aws cloudtrail start-logging --trail-name my-trail

# List trails
aws cloudtrail describe-trails
```

### Step 2: Query CloudTrail Events (15 minutes)

```bash
# Lookup events
aws cloudtrail lookup-events \
  --max-results 10

# Output shows:
# [
#     {
#         "EventName": "CreateInstance",
#         "EventTime": "2024-01-15T10:30:00Z",
#         "Username": "user@example.com",
#         "Resources": [...]
#     }
# ]

# Filter by event name
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=CreateInstance

# Filter by resource
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceName,AttributeValue=my-instance

# Filter by time range
aws cloudtrail lookup-events \
  --start-time 2024-01-01T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z
```

### Step 3: Enable VPC Flow Logs (15 minutes)

```bash
# Get VPC ID
VPC_ID=$(aws ec2 describe-vpcs --query 'Vpcs[0].VpcId' --output text)

# Create log group
aws logs create-log-group --log-group-name /aws/vpc/flowlogs

# Create IAM role for Flow Logs
# (Simplified - normally done in CloudFormation)

# Enable Flow Logs
aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids $VPC_ID \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flowlogs

# Output shows:
# {
#     "FlowLogIds": ["fl-1234567890abcdef"],
#     "Unsuccessful": []
# }

# Describe flow logs
aws ec2 describe-flow-logs
```

### Step 4: Enable S3 Server Access Logs (20 minutes)

```bash
# Create logging bucket
aws s3 mb s3://my-logs-bucket-$(date +%s)

export LOGS_BUCKET="my-logs-bucket-1705326600"

# Create data bucket
aws s3 mb s3://my-data-bucket-$(date +%s)

export DATA_BUCKET="my-data-bucket-1705326601"

# Enable logging on data bucket
aws s3api put-bucket-logging \
  --bucket $DATA_BUCKET \
  --bucket-logging-status \
  '{
    "LoggingEnabled": {
      "TargetBucket": "'$LOGS_BUCKET'",
      "TargetPrefix": "s3-access-logs/"
    }
  }'

# Upload file to trigger logs
aws s3 cp file.txt s3://$DATA_BUCKET/

# View logs
aws s3 ls s3://$LOGS_BUCKET/s3-access-logs/
```

### Step 5: Analyze and Retain Logs (25 minutes)

```bash
# Set retention on CloudWatch Logs
aws logs put-retention-policy \
  --log-group-name /aws/vpc/flowlogs \
  --retention-in-days 90

# Query VPC Flow Logs
aws logs start-query \
  --log-group-name /aws/vpc/flowlogs \
  --query-string 'fields action, srcAddr, dstAddr | filter action = "REJECT"'

# Export logs to S3
aws logs create-export-task \
  --log-group-name /aws/vpc/flowlogs \
  --from $(date +%s -d '7 days ago')000 \
  --to $(date +%s)000 \
  --destination $LOGS_BUCKET \
  --destination-prefix flowlogs-export

# Check export status
aws logs describe-export-tasks
```

## Validation

```bash
# Verify CloudTrail enabled
aws cloudtrail describe-trails \
  --query 'trailList[?IsMultiRegionTrail==`true`]'

# Verify Flow Logs exist
aws ec2 describe-flow-logs --query 'FlowLogs[?FlowLogStatus==`ACTIVE`]'

# Verify S3 logging enabled
aws s3api get-bucket-logging --bucket my-data-bucket

# Verify logs collected
aws logs describe-log-groups --query 'logGroups[?contains(logGroupName, `vpc`)]'
```

## Cleanup

```bash
# Stop CloudTrail logging
aws cloudtrail stop-logging --trail-name my-trail

# Delete trail
aws cloudtrail delete-trail --trail-name my-trail

# Delete Flow Logs
aws ec2 delete-flow-logs --flow-log-ids fl-1234567890abcdef

# Delete log groups
aws logs delete-log-group --log-group-name /aws/vpc/flowlogs

# Empty and delete S3 buckets
aws s3 rm s3://$TRAIL_BUCKET --recursive
aws s3 rb s3://$TRAIL_BUCKET

aws s3 rm s3://$LOGS_BUCKET --recursive
aws s3 rb s3://$LOGS_BUCKET

aws s3 rm s3://$DATA_BUCKET --recursive
aws s3 rb s3://$DATA_BUCKET
```

## Common Mistakes

1. **Not enabling CloudTrail** - Miss API changes and security events
2. **S3 bucket not encrypted** - Sensitive logs unprotected
3. **Logs not retained** - Cannot investigate old incidents
4. **CloudTrail to public bucket** - Audit logs exposed
5. **No log file validation** - Cannot verify logs not tampered
6. **Flow Logs not on all VPCs** - Missing network visibility
7. **No analysis/monitoring** - Logs collected but not used
8. **S3 bucket logging costs** - High storage for large buckets

## Troubleshooting

**CloudTrail not logging:**
```bash
# Check trail status
aws cloudtrail get-trail-status --name my-trail

# Check S3 bucket permissions
aws s3api get-bucket-policy --bucket $TRAIL_BUCKET

# Verify trail is running
aws cloudtrail describe-trails --trail-name-list my-trail
```

**Flow Logs not appearing:**
```bash
# Check Flow Logs status
aws ec2 describe-flow-logs \
  --filter "Name=resource-id,Values=$VPC_ID"

# Check log group for errors
aws logs describe-log-streams --log-group-name /aws/vpc/flowlogs

# Verify IAM role permissions
aws iam get-role --role-name vpc-flow-logs-role
```

**S3 logs not generated:**
```bash
# Verify logging enabled
aws s3api get-bucket-logging --bucket $DATA_BUCKET

# Check bucket permissions
aws s3api get-bucket-policy --bucket $LOGS_BUCKET

# Verify logs bucket is accessible
aws s3 ls s3://$LOGS_BUCKET/
```

## Next Steps

- [Cost Optimization](../13-cost-optimization/README.md)
- [High Availability and DR](../14-high-availability-and-dr/README.md)
- Advanced: CloudTrail Lake, log analytics, security compliance automation

---

**Time to complete:** 90 minutes  
**Difficulty:** Beginner → Intermediate
