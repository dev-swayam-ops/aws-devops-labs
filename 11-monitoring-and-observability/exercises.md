# Exercises: Monitoring and Observability

Master CloudWatch, logs, and X-Ray for application observability.

## Exercise 1: Create CloudWatch Dashboard
**Difficulty:** ⭐ Easy

Build custom dashboard to visualize metrics.

**Tasks:**
1. Create CloudWatch dashboard
2. Add EC2 CPU metric widget
3. Add memory utilization widget
4. Add custom metric widget
5. Set time range to 1 hour
6. View dashboard in console

**Success Criteria:** Dashboard displays all metrics and updates automatically

---

## Exercise 2: Create Log Groups and Streams
**Difficulty:** ⭐ Easy

Set up log collection infrastructure.

**Tasks:**
1. Create log group for application
2. Create multiple log streams
3. Put log events
4. View log entries
5. Set retention policy
6. List all logs

**Success Criteria:** Logs ingested and visible in CloudWatch

---

## Exercise 3: CloudWatch Logs Insights Queries
**Difficulty:** ⭐⭐ Medium

Query logs using SQL-like syntax.

**Tasks:**
1. Create log group with structured logs
2. Write query for error logs
3. Query by time range
4. Aggregate logs by field
5. Calculate statistics
6. Save query

**Success Criteria:** Queries return correct results and can be reused

---

## Exercise 4: Create CloudWatch Alarms
**Difficulty:** ⭐⭐ Medium

Set up alerts for metric thresholds.

**Tasks:**
1. Create SNS topic for notifications
2. Create high CPU alarm
3. Create low disk space alarm
4. Set alarm threshold and actions
5. Test alarm by simulating condition
6. Verify notification received

**Success Criteria:** Alarms trigger and send notifications

---

## Exercise 5: Custom Metrics and Dashboards
**Difficulty:** ⭐⭐ Medium

Publish custom application metrics.

**Tasks:**
1. Create custom metric namespace
2. Put metric data
3. Add dimensions to metrics
4. Create alarm on custom metric
5. Add to dashboard
6. Monitor metric values

**Success Criteria:** Custom metrics collected and alarmed on

---

## Exercise 6: Log Subscriptions and Filters
**Difficulty:** ⭐⭐ Medium

Forward logs to other AWS services.

**Tasks:**
1. Create subscription filter
2. Forward logs to Lambda function
3. Forward logs to Kinesis stream
4. Process filtered logs
5. Create metric from logs
6. Verify data flow

**Success Criteria:** Logs successfully streamed to destinations

---

## Exercise 7: VPC Flow Logs
**Difficulty:** ⭐⭐ Medium

Monitor network traffic with Flow Logs.

**Tasks:**
1. Create log group for VPC Flow Logs
2. Enable Flow Logs on VPC
3. Enable Flow Logs on ENI
4. Analyze accepted/rejected traffic
5. Create CloudWatch Insights query
6. Identify traffic patterns

**Success Criteria:** Flow Logs captured and analyzed

---

## Exercise 8: CloudWatch Events and Rules
**Difficulty:** ⭐⭐ Medium

Automate responses to AWS events.

**Tasks:**
1. Create EventBridge rule
2. Target Lambda function
3. Trigger on EC2 state change
4. Create rule for scheduled events
5. Test rule execution
6. View rule metrics

**Success Criteria:** Events trigger actions automatically

---

## Exercise 9: X-Ray Service Map and Tracing
**Difficulty:** ⭐⭐ Medium

Trace requests across services.

**Tasks:**
1. Enable X-Ray in application
2. Create sampling rule
3. Send test requests
4. View service map
5. Analyze trace data
6. Identify latency hotspots

**Success Criteria:** Service map shows all services and dependencies

---

## Exercise 10: Monitoring Best Practices
**Difficulty:** ⭐⭐ Medium

Implement comprehensive monitoring strategy.

**Tasks:**
1. Define monitoring requirements
2. Select key metrics to track
3. Set appropriate alarm thresholds
4. Create runbooks for alerts
5. Document dashboards
6. Plan log retention

**Success Criteria:** Complete monitoring strategy documented
