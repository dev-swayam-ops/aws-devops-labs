# Solutions: Logging and Auditing

Complete solutions for all exercises.

## Exercise 1: Enable CloudTrail

**Solution:**

```bash
# Create S3 bucket
aws s3 mb s3://my-cloudtrail-logs-$(date +%s)

export BUCKET="my-cloudtrail-logs-1705326600"

# Create trail
aws cloudtrail create-trail \
  --name my-trail \
  --s3-bucket-name $BUCKET \
  --is-multi-region-trail \
  --include-global-service-events

# Start logging
aws cloudtrail start-logging --trail-name my-trail

# Verify
aws cloudtrail describe-trails --trail-name-list my-trail \
  --query 'trailList[0].[Name,S3BucketName,IsMultiRegionTrail]'

# Check bucket policy (created automatically)
aws s3api get-bucket-policy --bucket $BUCKET
```

**Explanation:** Multi-region trail captures all API calls. Global service events track IAM/CloudFront changes.

---

## Exercise 2: Query CloudTrail Events

**Solution:**

```bash
# Recent events
aws cloudtrail lookup-events --max-results 10

# Filter by event
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=CreateInstance

# Filter by resource
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceName,AttributeValue=my-bucket

# Filter by user
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=Username,AttributeValue=user@example.com

# Time range
aws cloudtrail lookup-events \
  --start-time 2024-01-01T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z \
  --query 'Events[?CloudTrailEvent]'

# Find failed API calls
aws cloudtrail lookup-events \
  --query 'Events[?contains(CloudTrailEvent, `errorCode`)]'
```

**Explanation:** Lookup Events queries 90 days of management events. For older logs, query CloudTrail Lake or S3.

---

## Exercise 3: CloudTrail Log File Validation

**Solution:**

```bash
# Enable log file validation
aws cloudtrail update-trail \
  --name my-trail \
  --enable-log-file-validation

# Verify enabled
aws cloudtrail describe-trails \
  --trail-name-list my-trail \
  --query 'trailList[0].LogFileValidationEnabled'

# Validate logs (manually download from S3)
aws s3 cp s3://$BUCKET/trail-logs/AWSLogs/123456789012/CloudTrail/us-east-1/2024/01/15/ . --recursive

# Use CloudTrail digest file to verify integrity
# (AWS provides validation tools)

# Create alarm for validation failure
aws cloudwatch put-metric-alarm \
  --alarm-name cloudtrail-validation-failure \
  --alarm-description "Alert on log file validation failure" \
  --metric-name LogFileValidationFailure \
  --namespace CloudTrail \
  --statistic Sum \
  --period 3600 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold
```

**Explanation:** Log file validation uses digest files and hash chains. Detects unauthorized log modifications.

---

## Exercise 4: Enable VPC Flow Logs

**Solution:**

```bash
# Get VPC ID
VPC_ID=$(aws ec2 describe-vpcs --query 'Vpcs[0].VpcId' --output text)

# Create log group
aws logs create-log-group --log-group-name /aws/vpc/flowlogs

# Create Flow Logs
aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids $VPC_ID \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flowlogs

# Enable on ENI
ENI_ID=$(aws ec2 describe-network-interfaces --query 'NetworkInterfaces[0].NetworkInterfaceId' --output text)

aws ec2 create-flow-logs \
  --resource-type NetworkInterface \
  --resource-ids $ENI_ID \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flowlogs

# Verify
aws ec2 describe-flow-logs \
  --query 'FlowLogs[?FlowLogStatus==`ACTIVE`]'

# View logs
aws logs describe-log-streams --log-group-name /aws/vpc/flowlogs
```

**Explanation:** Flow Logs capture network metadata. ALL includes accepted and rejected traffic. Creates one stream per ENI.

---

## Exercise 5: Analyze VPC Flow Logs

**Solution:**

```bash
# Query rejected connections
aws logs start-query \
  --log-group-name /aws/vpc/flowlogs \
  --query-string 'fields srcAddr, dstAddr, action | filter action = "REJECT"'

# Top traffic sources
aws logs start-query \
  --log-group-name /aws/vpc/flowlogs \
  --query-string 'fields srcAddr | stats count() as traffic by srcAddr | sort traffic desc | limit 10'

# Unusual traffic patterns
aws logs start-query \
  --log-group-name /aws/vpc/flowlogs \
  --query-string 'fields dstPort, action | stats count() by dstPort, action'

# Create metric filter
aws logs put-metric-filter \
  --log-group-name /aws/vpc/flowlogs \
  --filter-name rejected-traffic \
  --filter-pattern '[version, account, eni, source, destination, srcport, destport="22", protocol="6", packets, bytes, start, end, action="REJECT"]' \
  --metric-transformations metricName=RejectedSSH,metricNamespace=VPC,metricValue=1

# Create alarm
aws cloudwatch put-metric-alarm \
  --alarm-name high-rejected-ssh \
  --metric-name RejectedSSH \
  --namespace VPC \
  --threshold 100 \
  --comparison-operator GreaterThanThreshold
```

**Explanation:** Logs Insights queries network patterns. Metric filters create metrics for alerting on threats.

---

## Exercise 6: S3 Server Access Logs

**Solution:**

```bash
# Create logging bucket
aws s3 mb s3://my-logs-bucket-$(date +%s)

export LOGS_BUCKET="my-logs-bucket-1705326600"

# Create data bucket
aws s3 mb s3://my-data-bucket-$(date +%s)

export DATA_BUCKET="my-data-bucket-1705326601"

# Enable logging
aws s3api put-bucket-logging \
  --bucket $DATA_BUCKET \
  --bucket-logging-status \
  '{
    "LoggingEnabled": {
      "TargetBucket": "'$LOGS_BUCKET'",
      "TargetPrefix": "access-logs/"
    }
  }'

# Generate access events
aws s3 cp file.txt s3://$DATA_BUCKET/test.txt
aws s3 ls s3://$DATA_BUCKET/

# View logs (may take time to appear)
aws s3 ls s3://$LOGS_BUCKET/access-logs/

# Analyze logs
aws logs start-query \
  --log-group-name /aws/s3/access-logs \
  --query-string 'fields requester, operation | stats count() by operation'
```

**Explanation:** S3 access logs record bucket requests. Useful for security analysis and usage tracking.

---

## Exercise 7: Log Retention Policies

**Solution:**

```bash
# Set retention (30 days)
aws logs put-retention-policy \
  --log-group-name /aws/vpc/flowlogs \
  --retention-in-days 30

# Set to never delete
aws logs put-retention-policy \
  --log-group-name /aws/cloudtrail \
  --retention-in-days 3653

# Export old logs to S3
aws logs create-export-task \
  --log-group-name /aws/vpc/flowlogs \
  --from $(date +%s -d '90 days ago')000 \
  --to $(date +%s -d '30 days ago')000 \
  --destination $LOGS_BUCKET \
  --destination-prefix flowlogs-archive

# Check export status
aws logs describe-export-tasks \
  --query 'exportTasks[?status==`PENDING` || status==`RUNNING`]'

# Cost calculation
# 30 days × $0.50/GB = $15/month per GB of logs
```

**Explanation:** Retention balances compliance needs with costs. Export to S3 for long-term archive at lower cost.

---

## Exercise 8: CloudTrail Insights

**Solution:**

```bash
# Enable Insights
aws cloudtrail put-insight-selectors \
  --trail-name my-trail \
  --insight-selectors Name=ApiCallRateInsight

# Verify enabled
aws cloudtrail get-insight-selectors --trail-name my-trail

# Look up insight events
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=CloudTrailInsight

# Get insight details
aws cloudtrail describe-trails \
  --trail-name-list my-trail \
  --query 'trailList[0].InsightSelectors'

# Create alarm for insights
aws events put-rule \
  --name cloudtrail-insights \
  --event-pattern '{
    "source": ["aws.cloudtrail"],
    "detail-type": ["AWS API Call via CloudTrail"],
    "detail": {"eventName": ["InsightEvent"]}
  }'

# Add SNS target
aws events put-targets \
  --rule cloudtrail-insights \
  --targets "Id"="1","Arn"="arn:aws:sns:us-east-1:123456789012:alerts"
```

**Explanation:** Insights detect unusual API activity (volume spikes, permission changes). Useful for threat detection.

---

## Exercise 9: Multi-Account Auditing

**Solution:**

```bash
# In organization master account
aws organizations describe-organization

# Create organization trail
aws cloudtrail create-trail \
  --name org-trail \
  --s3-bucket-name $BUCKET \
  --is-organization-trail \
  --is-multi-region-trail

# Enable for all accounts
aws cloudtrail start-logging --trail-name org-trail

# In member accounts, create trails that send to master bucket
# (Requires trust relationship)

# Query aggregated logs
aws cloudtrail lookup-events \
  --max-results 50 \
  --query 'Events[?contains(CloudTrailEvent, `assumeRole`)]'

# Export all events
aws logs create-export-task \
  --log-group-name /aws/cloudtrail \
  --destination $BUCKET \
  --destination-prefix all-accounts-logs
```

**Explanation:** Organization trail simplifies multi-account auditing. All member accounts log to single bucket.

---

## Exercise 10: Compliance Reporting

**Solution:**

```bash
# Export CloudTrail logs
aws logs create-export-task \
  --log-group-name /aws/cloudtrail \
  --from $(date +%s -d '1 month ago')000 \
  --to $(date +%s)000 \
  --destination $BUCKET \
  --destination-prefix compliance-report-$(date +%Y-%m-%d)

# Query for API changes
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=PutBucketPolicy \
  --query 'Events[*].[EventTime,Username,EventName]'

# Identify unauthorized access attempts
aws cloudtrail lookup-events \
  --query 'Events[?contains(CloudTrailEvent, `UnauthorizedOperation`)]'

# Generate report
cat > compliance-report.txt << 'EOF'
# AWS Audit Report
Date: $(date)
Period: Last 30 days

## API Changes
$(aws cloudtrail lookup-events --max-results 100)

## Failed Access Attempts
$(aws cloudtrail lookup-events --query 'Events[?errorCode]')

## Policy Changes
$(aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=PutUserPolicy)
EOF

# Archive report
aws s3 cp compliance-report.txt s3://$BUCKET/compliance-reports/
```

**Explanation:** Compliance reports document changes and access. Use for audits, certifications, incident investigation.
