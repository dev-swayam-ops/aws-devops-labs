# Cheatsheet: Logging and Auditing

Quick reference for CloudTrail, Flow Logs, and S3 auditing.

## CloudTrail Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `create-trail` | Create audit trail | `aws cloudtrail create-trail --name my-trail --s3-bucket-name my-bucket --is-multi-region-trail` |
| `start-logging` | Begin logging events | `aws cloudtrail start-logging --trail-name my-trail` |
| `stop-logging` | Stop logging | `aws cloudtrail stop-logging --trail-name my-trail` |
| `lookup-events` | Query events | `aws cloudtrail lookup-events --max-results 10` |
| `describe-trails` | List trails | `aws cloudtrail describe-trails` |
| `delete-trail` | Remove trail | `aws cloudtrail delete-trail --trail-name my-trail` |
| `put-insight-selectors` | Enable Insights | `aws cloudtrail put-insight-selectors --trail-name my-trail --insight-selectors Name=ApiCallRateInsight` |
| `get-trail-status` | Check trail status | `aws cloudtrail get-trail-status --trail-name my-trail` |

## CloudTrail Query Examples

| Query | Purpose | Command |
|-------|---------|---------|
| Recent events | Last events | `aws cloudtrail lookup-events --max-results 10` |
| By event name | Specific action | `aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=CreateInstance` |
| By resource | Affected resource | `aws cloudtrail lookup-events --lookup-attributes AttributeKey=ResourceName,AttributeValue=my-bucket` |
| By user | Who made change | `aws cloudtrail lookup-events --lookup-attributes AttributeKey=Username,AttributeValue=user@example.com` |
| Failed API calls | Access denied | `aws cloudtrail lookup-events --query 'Events[?contains(CloudTrailEvent, "errorCode")]'` |
| Time range | Date filter | `aws cloudtrail lookup-events --start-time 2024-01-01T00:00:00Z --end-time 2024-01-15T23:59:59Z` |

## VPC Flow Logs Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `create-flow-logs` | Enable Flow Logs | `aws ec2 create-flow-logs --resource-type VPC --resource-ids vpc-123 --traffic-type ALL --log-destination-type cloud-watch-logs --log-group-name /aws/vpc/flowlogs` |
| `describe-flow-logs` | List Flow Logs | `aws ec2 describe-flow-logs` |
| `delete-flow-logs` | Disable Flow Logs | `aws ec2 delete-flow-logs --flow-log-ids fl-123456` |

## CloudWatch Logs Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `create-log-group` | Create log collection | `aws logs create-log-group --log-group-name /aws/vpc/flowlogs` |
| `create-log-stream` | Create log stream | `aws logs create-log-stream --log-group-name /aws/vpc/flowlogs --log-stream-name vpc1` |
| `describe-log-groups` | List log groups | `aws logs describe-log-groups` |
| `put-retention-policy` | Set retention | `aws logs put-retention-policy --log-group-name /aws/vpc/flowlogs --retention-in-days 90` |
| `start-query` | Query logs | `aws logs start-query --log-group-name /aws/vpc/flowlogs --query-string 'fields action'` |
| `create-export-task` | Export to S3 | `aws logs create-export-task --log-group-name /aws/vpc/flowlogs --destination my-bucket` |
| `delete-log-group` | Delete logs | `aws logs delete-log-group --log-group-name /aws/vpc/flowlogs` |

## S3 Auditing Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `put-bucket-logging` | Enable access logs | `aws s3api put-bucket-logging --bucket my-bucket --bucket-logging-status '{...}'` |
| `get-bucket-logging` | View logging config | `aws s3api get-bucket-logging --bucket my-bucket` |
| `put-bucket-versioning` | Enable versioning | `aws s3api put-bucket-versioning --bucket my-bucket --versioning-configuration Status=Enabled` |
| `put-object-lock-configuration` | Lock objects | `aws s3api put-object-lock-configuration --bucket my-bucket --object-lock-configuration '{...}'` |
| `get-bucket-acl` | Check permissions | `aws s3api get-bucket-acl --bucket my-bucket` |

## CloudWatch Logs Insights Queries

```sql
# Find rejected connections
fields srcAddr, dstAddr, action | filter action = "REJECT"

# Top traffic sources
fields srcAddr | stats count() as traffic by srcAddr | sort traffic desc

# Network protocol distribution
fields protocol | stats count() by protocol

# Port scanning detection
fields dstPort | stats count() by dstPort | filter count > 50

# User API activity
fields userIdentity.principalId, eventName | stats count() by userIdentity.principalId, eventName

# Failed login attempts
fields sourceIPAddress | filter errorCode = "UnauthorizedOperation"

# Policy changes
fields eventName, userIdentity.principalId | filter eventName like /Put.*Policy/

# Resource deletions
fields eventName, eventTime, userIdentity.principalId | filter eventName like /Delete/
```

## CloudTrail Event Fields

| Field | Description | Example |
|-------|-------------|---------|
| EventTime | When event occurred | 2024-01-15T10:30:00Z |
| EventName | API action | CreateInstance, DeleteBucket |
| EventSource | AWS service | ec2.amazonaws.com, s3.amazonaws.com |
| Username | User who made call | user@example.com, AIDAI... |
| Resources | What was affected | arn:aws:ec2:...:instance/i-123 |
| ErrorCode | Error if failed | AccessDenied, InvalidParameter |
| SourceIPAddress | Where call came from | 203.0.113.42 |
| UserAgent | Client tool | aws-cli/2.0.0 |

## VPC Flow Log Format

```
version account-id interface-id srcaddr dstaddr srcport destport protocol packets bytes windowstart windowend action tcpflags log-status
```

**Example:**
```
2 123456789012 eni-1a2b3c4d 10.0.1.194 10.0.1.4 49761 3389 6 20 4249 1418530010 1418530070 ACCEPT 2 OK
```

## S3 Access Log Format

```
bucket-owner bucket [timestamp] source-ip principal request-id operation key request-uri http-status error-code bytes-sent bytes-received time-taken referrer user-agent version-id
```

## Log Retention Pricing

| Days | Cost | Use Case |
|------|------|----------|
| 1 | $0.50/GB/month | Development |
| 7 | $0.50/GB/month | Testing |
| 30 | $0.50/GB/month | Standard |
| 90 | $0.50/GB/month | Production |
| Never | $0.50/GB/month | Compliance |
| S3 Archive | $0.025/GB/month | Long-term |

## Compliance Best Practices

1. **Enable CloudTrail** - Track all API activity
2. **Enable log file validation** - Detect tampering
3. **Encrypt logs in transit** - Use HTTPS/KMS
4. **Enable MFA Delete** - Protect S3 logs
5. **Set log retention** - Balance compliance and cost
6. **Archive old logs** - Use S3 Glacier
7. **Monitor logs** - Create alarms for suspicious activity
8. **Document retention** - Maintain audit trail
9. **Test restore** - Verify log accessibility
10. **Review regularly** - Quarterly compliance audits

## Troubleshooting

**No CloudTrail events appearing:**
```bash
# Check trail is running
aws cloudtrail get-trail-status --trail-name my-trail

# Verify S3 bucket permissions
aws s3api get-bucket-policy --bucket my-bucket

# Check bucket has encryption enabled
aws s3api get-bucket-encryption --bucket my-bucket
```

**Flow Logs not visible:**
```bash
# Check Flow Logs status
aws ec2 describe-flow-logs --filter "Name=resource-id,Values=vpc-123"

# Verify log group exists
aws logs describe-log-groups | grep flowlogs

# Check CloudWatch Logs IAM role
aws iam get-role --role-name vpc-flow-logs-role
```

**S3 logs not appearing:**
```bash
# Verify logging enabled
aws s3api get-bucket-logging --bucket my-bucket

# Check target bucket exists and accessible
aws s3 ls s3://my-logs-bucket/

# Generate test traffic
aws s3 cp test.txt s3://my-bucket/test.txt
```
