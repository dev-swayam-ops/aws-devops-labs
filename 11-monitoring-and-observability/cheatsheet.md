# Cheatsheet: Monitoring and Observability

Quick reference for CloudWatch, Logs, and X-Ray.

## CloudWatch Metrics Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `put-metric-data` | Publish custom metric | `aws cloudwatch put-metric-data --namespace MyApp --metric-name Requests --value 100` |
| `get-metric-statistics` | Retrieve metric data | `aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --start-time 2024-01-01T00:00:00Z --end-time 2024-01-02T00:00:00Z --period 3600 --statistics Average` |
| `list-metrics` | List available metrics | `aws cloudwatch list-metrics --namespace MyApp` |
| `describe-alarms` | Get alarm details | `aws cloudwatch describe-alarms --alarm-names my-alarm` |

## CloudWatch Dashboard Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `put-dashboard` | Create/update dashboard | `aws cloudwatch put-dashboard --dashboard-name my-dash --dashboard-body file://dashboard.json` |
| `get-dashboard` | Get dashboard content | `aws cloudwatch get-dashboard --dashboard-name my-dash` |
| `delete-dashboards` | Delete dashboard | `aws cloudwatch delete-dashboards --dashboard-names my-dash` |
| `list-dashboards` | List all dashboards | `aws cloudwatch list-dashboards` |

## CloudWatch Alarms Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `put-metric-alarm` | Create alarm | `aws cloudwatch put-metric-alarm --alarm-name high-cpu --metric-name CPUUtilization --threshold 80 --comparison-operator GreaterThanThreshold` |
| `delete-alarms` | Delete alarm | `aws cloudwatch delete-alarms --alarm-names high-cpu` |
| `set-alarm-state` | Change alarm state | `aws cloudwatch set-alarm-state --alarm-name high-cpu --state-value ALARM --state-reason "Testing"` |
| `describe-alarm-history` | Get alarm history | `aws cloudwatch describe-alarm-history --alarm-name high-cpu` |

## CloudWatch Logs Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `create-log-group` | Create log group | `aws logs create-log-group --log-group-name /aws/myapp` |
| `create-log-stream` | Create log stream | `aws logs create-log-stream --log-group-name /aws/myapp --log-stream-name app` |
| `put-log-events` | Write logs | `aws logs put-log-events --log-group-name /aws/myapp --log-stream-name app --log-events timestamp=...,message="..."` |
| `get-log-events` | Read logs | `aws logs get-log-events --log-group-name /aws/myapp --log-stream-name app` |
| `describe-log-groups` | List log groups | `aws logs describe-log-groups` |
| `delete-log-group` | Delete log group | `aws logs delete-log-group --log-group-name /aws/myapp` |
| `put-retention-policy` | Set retention days | `aws logs put-retention-policy --log-group-name /aws/myapp --retention-in-days 30` |

## CloudWatch Logs Insights Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `start-query` | Start log query | `aws logs start-query --log-group-name /aws/myapp --query-string 'fields @timestamp, @message \| filter @message like /ERROR/'` |
| `get-query-results` | Get query results | `aws logs get-query-results --query-id query-id` |
| `stop-query` | Stop query | `aws logs stop-query --query-id query-id` |

## CloudWatch Logs Filter Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `put-metric-filter` | Create metric from logs | `aws logs put-metric-filter --log-group-name /aws/myapp --filter-name errors --filter-pattern "ERROR" --metric-transformations metricName=ErrorCount,metricValue=1` |
| `put-subscription-filter` | Forward logs to Lambda | `aws logs put-subscription-filter --log-group-name /aws/myapp --filter-name processor --filter-pattern "" --destination-arn arn:aws:lambda:...` |
| `describe-subscription-filters` | List filters | `aws logs describe-subscription-filters --log-group-name /aws/myapp` |

## X-Ray Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `create-sampling-rule` | Create sampling rule | `aws xray create-sampling-rule --sampling-rule file://rule.json` |
| `list-sampling-rules` | List sampling rules | `aws xray list-sampling-rules` |
| `get-service-graph` | Get service map | `aws xray get-service-graph --start-time 1640000000 --end-time 1640001000` |
| `batch-get-traces` | Get trace details | `aws xray batch-get-traces --trace-ids trace-id-1 trace-id-2` |
| `get-trace-summaries` | Get trace summaries | `aws xray get-trace-summaries --start-time 1640000000 --end-time 1640001000` |

## EventBridge Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `put-rule` | Create rule | `aws events put-rule --name my-rule --event-pattern '{"source":["aws.ec2"]}'` |
| `put-targets` | Add target | `aws events put-targets --rule my-rule --targets Id=1,Arn=arn:aws:lambda:...` |
| `list-rules` | List rules | `aws events list-rules` |
| `describe-rule` | Get rule details | `aws events describe-rule --name my-rule` |
| `delete-rule` | Delete rule | `aws events delete-rule --name my-rule --force` |

## CloudWatch Logs Insights Query Examples

```sql
# Find errors
fields @timestamp, @message | filter @message like /ERROR/

# Count by level
fields level | stats count() by level

# Latency statistics
fields duration | stats avg(duration), max(duration), pct(duration, 95)

# Top 10 IPs
fields ip | stats count() as requests by ip | sort requests desc | limit 10

# Errors by service
fields service, level | filter level = "ERROR" | stats count() by service

# Response time percentiles
fields duration | stats pct(duration, 50), pct(duration, 95), pct(duration, 99)
```

## Metric Alarm Components

```
Metric Name: CPUUtilization
Namespace: AWS/EC2
Statistic: Average
Period: 300 (seconds)
Threshold: 80
Comparison: GreaterThanThreshold
Evaluation Periods: 1
Datapoints to Alarm: 1
Treat Missing Data: missing
```

## Dashboard Widget JSON

```json
{
  "widgets": [
    {
      "type": "metric",
      "properties": {
        "metrics": [["AWS/EC2", "CPUUtilization"]],
        "period": 300,
        "stat": "Average",
        "region": "us-east-1",
        "title": "EC2 CPU"
      }
    },
    {
      "type": "log",
      "properties": {
        "query": "fields @timestamp, @message | stats count()",
        "region": "us-east-1",
        "title": "Log Statistics"
      }
    }
  ]
}
```

## X-Ray Sampling Rule Format

```json
{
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
}
```

## Metric Statistics Available

| Statistic | Purpose |
|-----------|---------|
| Sum | Total value (requests, bytes) |
| Average | Mean value (latency, CPU) |
| Minimum | Lowest value |
| Maximum | Highest value |
| Count | Number of data points |
| SampleCount | Raw count |
| Percentile (p50, p95, p99) | Percentile values |

## CloudWatch Logs Retention Options

| Days | Cost | Use Case |
|------|------|----------|
| 1 | Minimal | Development |
| 7 | Low | Testing |
| 30 | Medium | Staging |
| 90 | Higher | Production |
| 365 | High | Compliance/Audit |
| Never | Highest | Long-term archive |

## Best Practices

1. **Use structured logging** - JSON for easy parsing
2. **Sample strategically** - Balance cost and visibility
3. **Set meaningful thresholds** - Avoid alert fatigue
4. **Document alarms** - Include runbooks
5. **Archive old logs** - Use S3 for cost savings
6. **Monitor monitors** - Ensure monitoring works
7. **Use dimensions** - Organize metrics logically
8. **Clean up resources** - Remove old alarms/dashboards
