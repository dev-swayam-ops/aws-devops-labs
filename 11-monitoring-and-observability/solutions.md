# Solutions: Monitoring and Observability

Complete solutions for all exercises.

## Exercise 1: Create CloudWatch Dashboard

**Solution:**

```bash
# Create dashboard
aws cloudwatch put-dashboard \
  --dashboard-name my-dashboard \
  --dashboard-body '{
    "widgets": [
      {
        "type": "metric",
        "properties": {
          "metrics": [["AWS/EC2", "CPUUtilization"]],
          "period": 300,
          "stat": "Average",
          "region": "us-east-1",
          "title": "EC2 CPU Usage"
        }
      },
      {
        "type": "metric",
        "properties": {
          "metrics": [["AWS/EC2", "NetworkIn"]],
          "period": 300,
          "stat": "Sum",
          "title": "Network Traffic"
        }
      }
    ]
  }'

# Get dashboard
aws cloudwatch get-dashboard --dashboard-name my-dashboard

# Update dashboard
aws cloudwatch put-dashboard \
  --dashboard-name my-dashboard \
  --dashboard-body file://dashboard.json
```

**Explanation:** Dashboards visualize metrics using widgets. Multiple metrics displayed in single view for monitoring.

---

## Exercise 2: Create Log Groups and Streams

**Solution:**

```bash
# Create log group
aws logs create-log-group --log-group-name /aws/myapp

# Create log streams
aws logs create-log-stream \
  --log-group-name /aws/myapp \
  --log-stream-name application
aws logs create-log-stream \
  --log-group-name /aws/myapp \
  --log-stream-name errors

# Put log events
aws logs put-log-events \
  --log-group-name /aws/myapp \
  --log-stream-name application \
  --log-events timestamp=$(date +%s000),message="App started"

# View logs
aws logs describe-log-streams --log-group-name /aws/myapp
aws logs get-log-events \
  --log-group-name /aws/myapp \
  --log-stream-name application

# Set retention (30 days)
aws logs put-retention-policy \
  --log-group-name /aws/myapp \
  --retention-in-days 30
```

**Explanation:** Log groups organize streams. Retention policy reduces costs. Streams collect logs from applications.

---

## Exercise 3: CloudWatch Logs Insights Queries

**Solution:**

```bash
# Query for errors
aws logs start-query \
  --log-group-name /aws/myapp \
  --start-time $(date +%s -d '1 hour ago') \
  --end-time $(date +%s) \
  --query-string 'fields @timestamp, @message | filter @message like /ERROR/'

# Aggregate by level
aws logs start-query \
  --log-group-name /aws/myapp \
  --query-string 'fields level | stats count() by level'

# Calculate latency stats
aws logs start-query \
  --log-group-name /aws/myapp \
  --query-string 'fields duration | stats avg(duration), max(duration), count()'

# Get query results
aws logs get-query-results --query-id <query-id-from-above>

# Save query for reuse
# (Use console or create script with same query string)
```

**Explanation:** Logs Insights provides SQL-like querying. Useful for debugging and analytics without storing separately.

---

## Exercise 4: Create CloudWatch Alarms

**Solution:**

```bash
# Create SNS topic
aws sns create-topic --name my-alarms

# Get topic ARN
TOPIC_ARN=$(aws sns list-topics --query 'Topics[?contains(TopicArn, `my-alarms`)].TopicArn' --output text)

# Create CPU alarm
aws cloudwatch put-metric-alarm \
  --alarm-name high-cpu \
  --alarm-description "Alert when CPU > 80%" \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 1 \
  --alarm-actions $TOPIC_ARN

# Create disk space alarm
aws cloudwatch put-metric-alarm \
  --alarm-name low-disk \
  --alarm-description "Alert when disk < 10%" \
  --metric-name DiskAvailablePercent \
  --namespace AWS/EC2 \
  --statistic Average \
  --period 300 \
  --threshold 10 \
  --comparison-operator LessThanThreshold \
  --evaluation-periods 2 \
  --alarm-actions $TOPIC_ARN

# View alarms
aws cloudwatch describe-alarms --alarm-names high-cpu low-disk
```

**Explanation:** Alarms monitor thresholds and trigger actions. SNS sends notifications. Multiple evaluation periods reduce false positives.

---

## Exercise 5: Custom Metrics and Dashboards

**Solution:**

```bash
# Put custom metric
aws cloudwatch put-metric-data \
  --namespace MyApp \
  --metric-name RequestCount \
  --value 100 \
  --unit Count

# Put metric with dimensions
aws cloudwatch put-metric-data \
  --namespace MyApp \
  --metric-name ResponseTime \
  --value 250 \
  --unit Milliseconds \
  --dimensions Environment=Prod,Service=API

# Create alarm on custom metric
aws cloudwatch put-metric-alarm \
  --alarm-name slow-response \
  --alarm-description "Alert if response > 500ms" \
  --metric-name ResponseTime \
  --namespace MyApp \
  --statistic Average \
  --period 300 \
  --threshold 500 \
  --comparison-operator GreaterThanThreshold \
  --dimensions Name=Environment,Value=Prod \
  --evaluation-periods 1 \
  --alarm-actions $TOPIC_ARN

# List custom metrics
aws cloudwatch list-metrics --namespace MyApp
```

**Explanation:** Custom metrics track application-specific data. Dimensions organize metrics (e.g., by environment, service).

---

## Exercise 6: Log Subscriptions and Filters

**Solution:**

```bash
# Create subscription filter (forward to Lambda)
aws logs put-subscription-filter \
  --log-group-name /aws/myapp \
  --filter-name error-processor \
  --filter-pattern "ERROR" \
  --destination-arn arn:aws:lambda:us-east-1:123456789012:function:ProcessErrors

# Create metric filter (count errors)
aws logs put-metric-filter \
  --log-group-name /aws/myapp \
  --filter-name error-count \
  --filter-pattern "ERROR" \
  --metric-transformations metricName=ErrorCount,metricNamespace=MyApp,metricValue=1

# Create alarm on metric from logs
aws cloudwatch put-metric-alarm \
  --alarm-name high-error-rate \
  --metric-name ErrorCount \
  --namespace MyApp \
  --statistic Sum \
  --period 300 \
  --threshold 50 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 1

# View subscription filters
aws logs describe-subscription-filters --log-group-name /aws/myapp
```

**Explanation:** Subscription filters process logs in real-time. Metric filters create metrics from logs. Enables alerting on log patterns.

---

## Exercise 7: VPC Flow Logs

**Solution:**

```bash
# Get VPC ID
VPC_ID=$(aws ec2 describe-vpcs --query 'Vpcs[0].VpcId' --output text)

# Create log group
aws logs create-log-group --log-group-name /aws/vpc/flowlogs

# Create IAM role for Flow Logs (simplified)
# Normally done in CloudFormation or separate

# Enable Flow Logs
aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids $VPC_ID \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flowlogs

# Query Flow Logs
aws logs start-query \
  --log-group-name /aws/vpc/flowlogs \
  --query-string 'fields srcaddr, dstaddr, action | stats count() by action'

# Analyze traffic
aws logs start-query \
  --log-group-name /aws/vpc/flowlogs \
  --query-string 'fields srcaddr | stats count() as traffic by srcaddr'
```

**Explanation:** Flow Logs capture network traffic. Useful for security analysis and troubleshooting connectivity issues.

---

## Exercise 8: CloudWatch Events and Rules

**Solution:**

```bash
# Create EventBridge rule
aws events put-rule \
  --name ec2-state-change \
  --event-pattern '{
    "source": ["aws.ec2"],
    "detail-type": ["EC2 Instance State-change Notification"],
    "detail": {"state": ["running", "stopped"]}
  }' \
  --state ENABLED

# Create scheduled rule
aws events put-rule \
  --name daily-health-check \
  --schedule-expression "cron(0 9 * * ? *)" \
  --state ENABLED

# Add Lambda target
aws events put-targets \
  --rule ec2-state-change \
  --targets "Id"="1","Arn"="arn:aws:lambda:us-east-1:123456789012:function:HandleEC2Change"

# List rules
aws events list-rules

# Get rule details
aws events describe-rule --name ec2-state-change
```

**Explanation:** EventBridge rules respond to AWS events. Targets execute Lambda, SNS, or other services automatically.

---

## Exercise 9: X-Ray Service Map and Tracing

**Solution:**

```bash
# Create sampling rule
aws xray create-sampling-rule \
  --sampling-rule '{
    "ruleName": "Default",
    "priority": 1000,
    "version": 1,
    "reservoirSize": 1,
    "fixedRate": 0.05,
    "urlPath": "*",
    "host": "*",
    "HTTPMethod": "*",
    "serviceType": "*",
    "serviceName": "*"
  }'

# List sampling rules
aws xray list-sampling-rules

# Get service graph
aws xray get-service-graph \
  --start-time $(date +%s -d '1 hour ago') \
  --end-time $(date +%s)

# Get traces
aws xray batch-get-traces --trace-ids trace-id-1 trace-id-2

# Get trace summary
aws xray get-trace-summaries \
  --start-time $(date +%s -d '1 hour ago') \
  --end-time $(date +%s)
```

**Explanation:** X-Ray traces requests across services. Service map shows dependencies. Identifies latency hotspots.

---

## Exercise 10: Monitoring Best Practices

**Solution:**

```bash
# Define key metrics to monitor
cat > monitoring-plan.md << 'EOF'
# Monitoring Plan

## Key Metrics
1. Application Metrics
   - Request Count (per minute)
   - Response Time (p50, p95, p99)
   - Error Rate (%)
   - Active Users

2. Infrastructure Metrics
   - CPU Utilization
   - Memory Utilization
   - Network I/O
   - Disk Space

3. Database Metrics
   - Query Latency
   - Connection Pool Usage
   - Replication Lag
   - Failed Transactions

## Alert Thresholds
- High CPU: > 80% for 5 min
- High Memory: > 85% for 10 min
- High Error Rate: > 5% for 1 min
- High Latency: p95 > 500ms for 5 min

## Runbooks
- High CPU: Check for spike, scale up, or investigate
- High Error Rate: Review logs, check deployment, rollback if needed
EOF

# Create comprehensive dashboard
aws cloudwatch put-dashboard \
  --dashboard-name production-monitoring \
  --dashboard-body file://dashboard.json

# Document retention policies
cat > retention-policy.md << 'EOF'
# Log Retention Policy
- Production logs: 90 days
- Staging logs: 30 days
- Development logs: 7 days
- Audit logs: 1 year
EOF

# Set retention
aws logs put-retention-policy \
  --log-group-name /aws/production \
  --retention-in-days 90
```

**Explanation:** Comprehensive monitoring requires planning. Document metrics, thresholds, and runbooks. Retention policies reduce costs.
