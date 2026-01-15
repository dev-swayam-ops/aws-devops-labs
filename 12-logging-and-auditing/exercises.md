# Exercises: Logging and Auditing

Master CloudTrail, CloudWatch Logs, and audit logging for compliance.

## Exercise 1: Enable CloudTrail
**Difficulty:** ⭐ Easy

Set up API auditing with CloudTrail.

**Tasks:**
1. Create S3 bucket for trail logs
2. Create CloudTrail for multi-region
3. Enable global service events
4. Start logging
5. Verify trail is active
6. Check bucket policy

**Success Criteria:** Trail created and logging events to S3

---

## Exercise 2: Query CloudTrail Events
**Difficulty:** ⭐ Easy

Search and filter CloudTrail events.

**Tasks:**
1. Look up recent events
2. Filter by event name
3. Filter by resource
4. Filter by time range
5. Find user who made changes
6. Identify failed API calls

**Success Criteria:** Can retrieve and filter events successfully

---

## Exercise 3: CloudTrail Log File Validation
**Difficulty:** ⭐⭐ Medium

Ensure log integrity with validation.

**Tasks:**
1. Enable log file validation on trail
2. Understand validation mechanism
3. Validate log files
4. Detect tampering
5. Create alert for validation failure
6. Document validation process

**Success Criteria:** Log file validation working and alerts configured

---

## Exercise 4: Enable VPC Flow Logs
**Difficulty:** ⭐ Easy

Monitor network traffic with Flow Logs.

**Tasks:**
1. Create log group for Flow Logs
2. Enable Flow Logs on VPC
3. Enable Flow Logs on ENI
4. Start generating traffic
5. View Flow Logs in CloudWatch
6. Verify ACCEPT and REJECT flows

**Success Criteria:** Flow Logs capturing and visible in CloudWatch

---

## Exercise 5: Analyze VPC Flow Logs
**Difficulty:** ⭐⭐ Medium

Query and analyze network traffic patterns.

**Tasks:**
1. Use CloudWatch Logs Insights
2. Query rejected connections
3. Find top traffic sources
4. Identify communication patterns
5. Detect unusual traffic
6. Create metric from logs

**Success Criteria:** Can query and analyze flow patterns

---

## Exercise 6: S3 Server Access Logs
**Difficulty:** ⭐⭐ Medium

Enable S3 bucket auditing.

**Tasks:**
1. Create logging bucket
2. Enable logging on data bucket
3. Generate S3 access events
4. View access logs
5. Analyze bucket usage
6. Set up log retention

**Success Criteria:** Access logs generated and visible

---

## Exercise 7: Log Retention Policies
**Difficulty:** ⭐ Easy

Manage log retention for cost optimization.

**Tasks:**
1. Set retention on CloudWatch Logs
2. Understand retention options
3. Archive old logs to S3
4. Delete expired logs
5. Calculate retention costs
6. Create retention schedule

**Success Criteria:** Retention policy applied and working

---

## Exercise 8: CloudTrail Insights
**Difficulty:** ⭐⭐ Medium

Detect unusual API activity with Insights.

**Tasks:**
1. Enable CloudTrail Insights
2. Understand insight types
3. Generate insight events
4. Review insight details
5. Create alarm for insights
6. Integrate with SIEM

**Success Criteria:** Insights detecting and alerting on anomalies

---

## Exercise 9: Multi-Account Auditing
**Difficulty:** ⭐⭐ Medium

Centralize logs from multiple accounts.

**Tasks:**
1. Create organization trail
2. Enable trail in member accounts
3. Aggregate logs in central bucket
4. Query across accounts
5. Federate permissions
6. Document audit trail

**Success Criteria:** Logs from multiple accounts aggregated

---

## Exercise 10: Compliance Reporting
**Difficulty:** ⭐⭐ Medium

Generate audit reports for compliance.

**Tasks:**
1. Collect CloudTrail events
2. Export logs to S3
3. Create compliance report
4. Document API changes
5. Identify unauthorized access
6. Archive reports

**Success Criteria:** Compliance report generated with audit evidence
