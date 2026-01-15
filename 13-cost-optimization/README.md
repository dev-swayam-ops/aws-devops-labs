# Cost Optimization

Master AWS cost monitoring, analysis, and optimization strategies.

## What You'll Learn

- Cost monitoring with AWS Cost Explorer
- Budget alerts and anomaly detection
- Reserved Instances and Savings Plans
- Spot Instances for cost reduction
- Right-sizing recommendations
- Cost allocation and tagging

**Estimated Time:** 90 minutes

## Prerequisites

- AWS account with CLI configured
- Billing and Cost Management access
- EC2 and storage knowledge
- CloudWatch monitoring basics

## Key Concepts

### Cost Monitoring
**Track and Analyze Spending** - Understand AWS costs.

- **Cost Explorer:** Visualize spending trends
- **Budget:** Set spending limits and alerts
- **Anomaly Detection:** Alert on unusual spending
- **Cost Allocation Tags:** Organize costs by department/project
- **Reserved Capacity Report:** Show potential savings
- **AWS Trusted Advisor:** Best practices recommendations

### Commitment Discounts
**Reduce Costs with Commitments** - Pay less by committing.

- **Reserved Instances:** 1 or 3 year commitment (30-70% discount)
- **Savings Plans:** Flexible commitment (10-70% discount)
- **Compute Savings Plans:** EC2, Fargate, Lambda
- **Instance Family:** Match instance type to workload
- **Utilization:** Ensure reserved capacity is used

### Spot Instances
**Use Spare Capacity Cheaply** - Up to 90% discount.

- **Spot Price:** Market price for unused capacity
- **Interruption:** Instance can be stopped anytime
- **Spot Fleets:** Mix of Spot and On-Demand
- **Savings:** 70-90% discount vs On-Demand
- **Use Cases:** Batch, CI/CD, analytics

## Hands-on Lab

### Step 1: Analyze Costs with Cost Explorer (15 minutes)

```bash
# View monthly costs (via console)
# AWS Cost Management > Cost Explorer

# Get cost and usage data (CLI)
aws ce get-cost-and-usage \
  --time-period Start=2024-01-01,End=2024-01-31 \
  --granularity MONTHLY \
  --metrics "BlendedCost" \
  --group-by Type=DIMENSION,Key=SERVICE

# Output shows:
# {
#     "ResultsByTime": [
#         {
#             "Groups": [
#                 {"Keys": ["EC2"], "Metrics": {"BlendedCost": {"Amount": "150.00"}}},
#                 {"Keys": ["RDS"], "Metrics": {"BlendedCost": {"Amount": "75.00"}}}
#             ]
#         }
#     ]
# }

# Filter by tag
aws ce get-cost-and-usage \
  --time-period Start=2024-01-01,End=2024-01-31 \
  --granularity MONTHLY \
  --metrics "BlendedCost" \
  --filter '{
    "Tags": {
      "Key": "Environment",
      "Values": ["Production"]
    }
  }'
```

### Step 2: Create Budget and Alerts (15 minutes)

```bash
# Create monthly budget
aws budgets create-budget \
  --account-id 123456789012 \
  --budget '{
    "BudgetName": "monthly-budget",
    "BudgetLimit": {"Amount": "500", "Unit": "USD"},
    "TimeUnit": "MONTHLY",
    "BudgetType": "COST",
    "CostFilters": {"Region": ["us-east-1"]}
  }'

# Output shows budget created

# Create budget alert
aws budgets create-notification \
  --account-id 123456789012 \
  --budget-name monthly-budget \
  --notification '{
    "NotificationType": "FORECASTED",
    "ComparisonOperator": "GREATER_THAN",
    "Threshold": 80,
    "ThresholdType": "PERCENTAGE"
  }' \
  --subscribers-list '[
    {
      "SubscriptionType": "EMAIL",
      "Address": "user@example.com"
    }
  ]'

# List budgets
aws budgets describe-budgets --account-id 123456789012
```

### Step 3: Check Savings Plans Opportunities (15 minutes)

```bash
# Get Savings Plans recommendations
aws savingsplans get-savings-plans-purchase-recommendation \
  --service EC2 \
  --lookback-period THIRTY_DAYS \
  --payment-option ALL_UPFRONT

# Output shows:
# {
#     "recommendations": [
#         {
#             "accountId": "123456789012",
#             "savingsPlansType": "COMPUTE",
#             "term": "THREE_YEARS",
#             "recommendedCommitmentAmount": "500"
#         }
#     ]
# }

# Get purchase recommendation
aws savingsplans describe-savings-plans-offerings \
  --filters key=SERVICE,value=EC2 \
  --max-results 5

# Calculate potential savings
# Current hourly rate: $0.20
# Savings Plan (All Upfront): $0.10 per hour
# Monthly savings: ($0.20 - $0.10) × 730 hours = $73/month
```

### Step 4: Launch Spot Instance (20 minutes)

```bash
# Get Spot pricing
aws ec2 describe-spot-price-history \
  --instance-types t2.micro \
  --max-results 5

# Output shows current spot prices

# Request Spot Instance
aws ec2 request-spot-instances \
  --spot-price "0.01" \
  --instance-count 1 \
  --launch-specification '{
    "ImageId": "ami-0c55b159cbfafe1f0",
    "InstanceType": "t2.micro",
    "KeyName": "my-key",
    "SecurityGroups": ["default"]
  }'

# View spot requests
aws ec2 describe-spot-instance-requests

# Determine interruption rate
aws ec2 describe-spot-price-history \
  --instance-types t2.micro \
  --start-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --query 'SpotPriceHistory[*].[Timestamp,SpotPrice]'
```

### Step 5: Right-Sizing with Trusted Advisor (25 minutes)

```bash
# Get Trusted Advisor checks (requires Business/Enterprise support)
aws support describe-trusted-advisor-checks

# Refresh check
aws support refresh-trusted-advisor-check --check-id "xF7FsZ8zV6"

# Get check results
aws support describe-trusted-advisor-check-result \
  --check-id "xF7FsZ8zV6" \
  --language en

# Analyze underutilized EC2
# Results show instances with low CPU/memory usage

# Right-size recommendations
# - Small instances: downsize to t2.nano
# - Idle instances: stop or terminate
# - Production instances: use Reserved Instances
```

## Validation

```bash
# View cost summary
aws ce get-cost-and-usage \
  --time-period Start=2024-01-01,End=2024-01-31 \
  --granularity MONTHLY \
  --metrics "BlendedCost"

# Check budget status
aws budgets describe-budgets \
  --account-id 123456789012 \
  --query 'Budgets[0].[BudgetName,BudgetLimit]'

# Verify Savings Plans
aws savingsplans describe-savings-plans

# Verify Spot Instances
aws ec2 describe-spot-instance-requests \
  --query 'SpotInstanceRequests[?Status.Code==`active`]'
```

## Cleanup

```bash
# Delete budget
aws budgets delete-budget \
  --account-id 123456789012 \
  --budget-name monthly-budget

# Cancel Spot request
aws ec2 cancel-spot-instance-requests \
  --spot-instance-request-ids sir-1234567890abcdef0

# Terminate Spot Instance
aws ec2 terminate-instances --instance-ids i-1234567890abcdef0
```

## Common Mistakes

1. **Unused resources** - Stop/delete instances not in use
2. **Wrong instance type** - Right-size to actual workload
3. **No Reserved Instances** - Miss 30-70% savings
4. **No cost alerts** - Overspending goes unnoticed
5. **Poor tagging** - Cannot allocate costs by project
6. **Over-provisioning** - Buy more than needed
7. **Data transfer costs** - NAT gateway/inter-region transfers
8. **No Savings Plans** - Miss flexible commitment discounts

## Troubleshooting

**Cost anomalies detected:**
```bash
# Review recent charges
aws ce get-cost-and-usage \
  --time-period Start=$(date +%Y-%m-01),End=$(date +%Y-%m-%d) \
  --granularity DAILY \
  --metrics BlendedCost \
  --group-by Type=DIMENSION,Key=SERVICE

# Check for new resources
aws ec2 describe-instances --query 'Reservations[*].Instances[*].[LaunchTime,InstanceType,State.Name]'
```

**Budget alerts not working:**
```bash
# Verify SNS subscription
aws sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:us-east-1:123456789012:budgets

# Check budget notification
aws budgets describe-notifications-for-budget \
  --account-id 123456789012 \
  --budget-name monthly-budget
```

**Savings Plans not purchased:**
```bash
# Verify check results
aws support describe-trusted-advisor-check-result \
  --check-id "xF7FsZ8zV6"

# Review utilization trends
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-1234567890abcdef0
```

## Next Steps

- [High Availability and DR](../14-high-availability-and-dr/README.md)
- [AWS DevOps Projects](../15-aws-devops-projects/README.md)
- Advanced: Cost allocation modeling, chargeback automation, cost forecasting

---

**Time to complete:** 90 minutes  
**Difficulty:** Beginner → Intermediate
