# Monitoring and Observability

Master CloudWatch, X-Ray, and application monitoring on AWS.

## What You'll Learn

- CloudWatch metrics and dashboards
- CloudWatch Logs and log groups
- CloudWatch Alarms and notifications
- Custom metrics and dashboards
- Distributed tracing with X-Ray
- Application performance monitoring

**Estimated Time:** 90 minutes

## Prerequisites

- AWS account with CLI configured
- EC2 or Lambda knowledge
- Basic understanding of logs and metrics
- SNS topic knowledge

## Key Concepts

### CloudWatch
**Monitoring Service** - Collect, visualize, and analyze metrics and logs.

- **Metric:** Time-series data (CPU, memory, requests)
- **Log Group:** Container for logs from applications/services
- **Log Stream:** Sequence of log events from source
- **Dashboard:** Visualize metrics and logs
- **Alarm:** Trigger action when metric crosses threshold
- **Namespace:** Container for metrics (AWS/EC2, AWS/Lambda, Custom)

### CloudWatch Logs
**Log Aggregation** - Centralize logs from all sources.

- **Log Group:** Organization unit for logs
- **Log Stream:** Individual data stream (application, container)
- **Log Event:** Single log entry with timestamp
- **Log Insights:** SQL-like query language for logs
- **Retention:** Days to keep logs (never, 7, 30, 90, 365)
- **Subscription Filter:** Forward logs to Lambda/Kinesis

### X-Ray
**Distributed Tracing** - Track requests across services.

- **Trace:** End-to-end request through system
- **Segment:** Unit of work (service call, database query)
- **Subsegment:** Detail within segment
- **Sampling:** Percentage of requests to trace
- **Service Map:** Visual representation of service dependencies
- **Error Analysis:** Identify where failures occur

## Hands-on Lab

### Step 1: Create CloudWatch Dashboard (15 minutes)

```bash
# Create dashboard with EC2 metrics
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
      }
    ]
  }'

# Output shows dashboard created

# List dashboards
aws cloudwatch list-dashboards

# Get dashboard content
aws cloudwatch get-dashboard --dashboard-name my-dashboard
```

### Step 2: Create Log Groups and Streams (15 minutes)

```bash
# Create log group
aws logs create-log-group --log-group-name /aws/myapp

# Create log stream
aws logs create-log-stream \
  --log-group-name /aws/myapp \
  --log-stream-name application

# Put log events
aws logs put-log-events \
  --log-group-name /aws/myapp \
  --log-stream-name application \
  --log-events timestamp=$(date +%s000),message="Application started"

# Output shows log event ingested

# Describe log groups
aws logs describe-log-groups

# Describe log streams
aws logs describe-log-streams --log-group-name /aws/myapp
```

### Step 3: Create Custom Metrics and Alarms (20 minutes)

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
  --dimensions Environment=Production

# Create SNS topic for alarm
aws sns create-topic --name my-alarms

# Create alarm
aws cloudwatch put-metric-alarm \
  --alarm-name high-response-time \
  --alarm-description "Alert when response time is high" \
  --metric-name ResponseTime \
  --namespace MyApp \
  --statistic Average \
  --period 300 \
  --threshold 500 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 1 \
  --alarm-actions arn:aws:sns:us-east-1:123456789012:my-alarms

# Output shows alarm created

# List alarms
aws cloudwatch describe-alarms
```

### Step 4: Query Logs with CloudWatch Insights (20 minutes)

```bash
# Create log group with structured logs
aws logs create-log-group --log-group-name /aws/lambda/myfunction

# Put structured JSON logs
aws logs put-log-events \
  --log-group-name /aws/lambda/myfunction \
  --log-stream-name execution \
  --log-events timestamp=$(date +%s000),message='{"level":"ERROR","message":"Database connection failed","duration":1250}'

# Query logs with Insights
aws logs start-query \
  --log-group-name /aws/lambda/myfunction \
  --start-time $(date +%s) -3600 \
  --end-time $(date +%s) \
  --query-string 'fields level, duration | stats count() by level'

# Output shows query ID (asynchronous)

# Get query results (wait for completion)
aws logs get-query-results --query-id query-id-from-above
```

### Step 5: Enable X-Ray Tracing (20 minutes)

```bash
# Create X-Ray sampling rule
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

# Output shows sampling rule created

# List sampling rules
aws xray list-sampling-rules

# Get service graph (after requests traced)
aws xray get-service-graph --start-time $(date +%s) -60 --end-time $(date +%s)

# Get traces
aws xray batch-get-traces --trace-ids trace-id-1 trace-id-2
```

## Validation

```bash
# Verify dashboard exists
aws cloudwatch list-dashboards --query 'DashboardEntries[?DashboardName==`my-dashboard`]'

# Verify log group exists
aws logs describe-log-groups --query 'logGroups[?logGroupName==`/aws/myapp`]'

# Verify alarm exists
aws cloudwatch describe-alarms --query 'MetricAlarms[?AlarmName==`high-response-time`]'

# Verify custom metric
aws cloudwatch list-metrics --namespace MyApp
```

## Cleanup

```bash
# Delete dashboard
aws cloudwatch delete-dashboards --dashboard-names my-dashboard

# Delete log group (deletes all streams and events)
aws logs delete-log-group --log-group-name /aws/myapp
aws logs delete-log-group --log-group-name /aws/lambda/myfunction

# Delete alarms
aws cloudwatch delete-alarms --alarm-names high-response-time

# Delete SNS topic
aws sns delete-topic --topic-arn arn:aws:sns:us-east-1:123456789012:my-alarms

# Delete sampling rule
aws xray delete-sampling-rule --rule-name Default
```

## Common Mistakes

1. **Too many metrics** - Creates noise, use relevant metrics only
2. **Alarm thresholds too sensitive** - Causes false positives/alert fatigue
3. **No retention policy** - Logs grow indefinitely, increasing costs
4. **Sampling too low** - Missing important traces for debugging
5. **Logs not structured** - Makes querying difficult
6. **Alarms without actions** - Alerts fire but no one acts on them

## Troubleshooting

**Metrics not appearing:**
```bash
# Check metric data
aws cloudwatch list-metrics --namespace MyApp

# Verify put-metric-data succeeded
# Check IAM permissions for CloudWatch
aws iam get-user --query 'User.Arn'
```

**Logs not collected:**
```bash
# Check log group exists
aws logs describe-log-groups --query 'logGroups[?logGroupName==`/aws/myapp`]'

# Check log stream exists
aws logs describe-log-streams --log-group-name /aws/myapp

# Verify IAM role has CloudWatch Logs permission
```

**Alarms not triggering:**
```bash
# Check alarm state
aws cloudwatch describe-alarms \
  --alarm-names high-response-time \
  --query 'MetricAlarms[0].StateValue'

# Check alarm history
aws cloudwatch describe-alarm-history \
  --alarm-name high-response-time
```

## Next Steps

- [Logging and Auditing](../12-logging-and-auditing/README.md)
- [Cost Optimization](../13-cost-optimization/README.md)
- Advanced: EventBridge rules, metric math, anomaly detection

---

**Time to complete:** 90 minutes  
**Difficulty:** Beginner → Intermediate
