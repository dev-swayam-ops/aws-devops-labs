# Solutions: Cost Optimization

Complete solutions for all exercises.

## Exercise 1: Cost Explorer Analysis

**Solution:**

```bash
# Get monthly costs by service
aws ce get-cost-and-usage \
  --time-period Start=2023-10-01,End=2024-01-01 \
  --granularity MONTHLY \
  --metrics "BlendedCost" \
  --group-by Type=DIMENSION,Key=SERVICE

# Get daily costs for trend
aws ce get-cost-and-usage \
  --time-period Start=2024-01-01,End=2024-01-31 \
  --granularity DAILY \
  --metrics "BlendedCost" \
  --group-by Type=DIMENSION,Key=SERVICE

# Get costs by region
aws ce get-cost-and-usage \
  --time-period Start=2024-01-01,End=2024-01-31 \
  --granularity MONTHLY \
  --metrics "BlendedCost" \
  --group-by Type=DIMENSION,Key=REGION

# Export to file
aws ce get-cost-and-usage \
  --time-period Start=2024-01-01,End=2024-01-31 \
  --granularity MONTHLY \
  --metrics "BlendedCost" \
  --group-by Type=DIMENSION,Key=SERVICE \
  --output json > costs.json
```

**Explanation:** Cost Explorer provides spending visibility. Top services: EC2 (compute), RDS (database), S3 (storage).

---

## Exercise 2: Create Budgets and Alerts

**Solution:**

```bash
# Create budget
aws budgets create-budget \
  --account-id 123456789012 \
  --budget '{
    "BudgetName": "monthly-budget",
    "BudgetLimit": {"Amount": "500", "Unit": "USD"},
    "TimeUnit": "MONTHLY",
    "BudgetType": "COST"
  }'

# Create notification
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

# Create production budget
aws budgets create-budget \
  --account-id 123456789012 \
  --budget '{
    "BudgetName": "prod-budget",
    "BudgetLimit": {"Amount": "400", "Unit": "USD"},
    "TimeUnit": "MONTHLY",
    "BudgetType": "COST",
    "CostFilters": {"Environment": ["Production"]}
  }'

# List all budgets
aws budgets describe-budgets --account-id 123456789012
```

**Explanation:** Budgets trigger alerts at thresholds. Prevents spending surprises. Notifications sent to SNS topics.

---

## Exercise 3: Cost Allocation with Tags

**Solution:**

```bash
# Tag EC2 instance
aws ec2 create-tags \
  --resources i-1234567890abcdef0 \
  --tags Key=Project,Value=ProjectA Key=Environment,Value=Prod

# Tag RDS instance
aws rds add-tags-to-resource \
  --resource-name arn:aws:rds:us-east-1:123456789012:db:mydb \
  --tags Key=Project,Value=ProjectB Key=Environment,Value=Dev

# Enable cost allocation tags
aws ce update-cost-category-definition \
  --name CostCenter \
  --rules-version CostCategoryExpression.v1 \
  --rules '[
    {
      "Value": "Engineering",
      "Rule": "{ \"Tags\": { \"Key\": \"Department\", \"Values\": [\"Engineering\"] } }"
    }
  ]'

# View costs by tag (wait 24 hours for activation)
aws ce get-cost-and-usage \
  --time-period Start=2024-01-01,End=2024-01-31 \
  --granularity MONTHLY \
  --metrics "BlendedCost" \
  --group-by Type=TAG,Key=Project
```

**Explanation:** Tags enable cost allocation. Activate tags to see costs by project/environment. Essential for chargeback.

---

## Exercise 4: Analyze Savings Plans Opportunity

**Solution:**

```bash
# Get Savings Plans recommendations
aws savingsplans get-savings-plans-purchase-recommendation \
  --service EC2 \
  --lookback-period THIRTY_DAYS \
  --payment-option ALL_UPFRONT

# Output shows potential savings

# Compare offerings
aws savingsplans describe-savings-plans-offerings \
  --filters key=SERVICE,value=EC2 \
  --query 'products[*].[term,paymentOption,rate]'

# Calculate ROI
# Current: 100 hours/month × $0.20 = $2000
# 1-Year Plan: 100 hours/month × $0.15 = $1500 = $6000/year
# Savings: $2000 - $1500 = $500/month = $6000/year
# ROI: ($6000/year) / ($0/upfront) = ∞

# 3-Year Plan cost analysis
# Upfront: $15000, Monthly: $100
# Monthly cost: $15000/36 + $100 = $516.67
# Annual savings: $6000
# 3-year total savings: $18000
```

**Explanation:** Savings Plans offer 10-70% discounts. Calculate ROI based on utilization confidence. 3-year plans more flexible than RIs.

---

## Exercise 5: Purchase Savings Plan

**Solution:**

```bash
# Review current hourly commitment needs
# Based on average usage

# Purchase Compute Savings Plan
aws savingsplans purchase-savings-plan \
  --savings-plan-offering-id sp-12345678 \
  --commitment "500.00"

# Verify purchase
aws savingsplans describe-savings-plans \
  --query 'savingsPlans[?state==`ACTIVE`]'

# View discount applied
aws savingsplans describe-savings-plans \
  --query 'savingsPlans[0].[term,paymentOption,commitment]'

# Monitor utilization
aws ce get-cost-and-usage \
  --time-period Start=2024-01-01,End=2024-01-31 \
  --metrics "SavingsPlansCoveredUsage" \
  --granularity DAILY
```

**Explanation:** Savings Plans provide automatic discounts on matching usage. Monitor utilization to verify benefit.

---

## Exercise 6: Spot Instance Pricing Analysis

**Solution:**

```bash
# Get Spot price history
aws ec2 describe-spot-price-history \
  --instance-types t2.micro \
  --max-results 10

# Compare with On-Demand
aws ec2 describe-instance-types \
  --instance-types t2.micro \
  --query 'InstanceTypes[0].VCpuInfo'

# Analyze pricing over time
aws ec2 describe-spot-price-history \
  --instance-types t2.micro,t2.small,t2.medium \
  --start-time $(date -u -d '30 days ago' +%Y-%m-%dT%H:%M:%S) \
  --query 'SpotPriceHistory[*].[InstanceType,SpotPrice,Timestamp]'

# Calculate savings
# On-Demand: t2.micro = $0.0116/hour = $84.48/month
# Spot: t2.micro = $0.0035/hour = $25.55/month
# Savings: $58.93/month = 70% discount
```

**Explanation:** Spot prices fluctuate based on supply. Up to 90% cheaper than On-Demand. Best for flexible workloads.

---

## Exercise 7: Launch Spot Instances

**Solution:**

```bash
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

# Check request status
aws ec2 describe-spot-instance-requests \
  --query 'SpotInstanceRequests[*].[SpotInstanceRequestId,Status.Code,InstanceId]'

# Wait for fulfillment
sleep 30
aws ec2 describe-spot-instance-requests \
  --spot-instance-request-ids sir-1234567890abcdef0

# Verify instance running
aws ec2 describe-instances \
  --instance-ids i-1234567890abcdef0 \
  --query 'Reservations[0].Instances[0].[InstanceId,State.Name,InstanceType]'

# Monitor for interruptions
aws ec2 describe-spot-instance-requests \
  --query 'SpotInstanceRequests[?status.code==`instance-interrupted`]'
```

**Explanation:** Spot Instances have 2-minute interruption notice. Use for fault-tolerant workloads. Bid below current market price.

---

## Exercise 8: Trusted Advisor Review

**Solution:**

```bash
# List Trusted Advisor checks
aws support describe-trusted-advisor-checks \
  --language en

# Get cost optimization check ID
aws support describe-trusted-advisor-checks \
  --language en \
  --query 'checks[?category==`cost_optimizing`].[id,name]'

# Refresh cost optimization check
aws support refresh-trusted-advisor-check \
  --check-id "xF7FsZ8zV6"

# Get check results
aws support describe-trusted-advisor-check-result \
  --check-id "xF7FsZ8zV6" \
  --language en

# Parse results for underutilized resources
# Results include:
# - Low utilization EC2
# - Idle load balancers
# - Unassociated EIPs
# - RDS idle instances
```

**Explanation:** Trusted Advisor (Business/Enterprise support) identifies optimization opportunities. Saves 10-40% typically.

---

## Exercise 9: Right-Sizing Strategy

**Solution:**

```bash
# Get instance metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-1234567890abcdef0 \
  --start-time $(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 3600 \
  --statistics Average,Maximum

# Analyze results
# If Average < 20% and Max < 50%: downsize
# If Average < 5%: consider t2.nano

# Get network metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name NetworkIn \
  --dimensions Name=InstanceId,Value=i-1234567890abcdef0 \
  --start-time $(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 3600 \
  --statistics Average,Sum

# Right-sizing example:
# Current: m5.large ($0.096/hr) = $70/month
# Recommended: t3.medium ($0.042/hr) = $30/month
# Monthly savings: $40
# Annual savings: $480
```

**Explanation:** Monitor CPU/memory/network over 2 weeks. Right-size to match actual needs. Common issue: over-provisioning.

---

## Exercise 10: Cost Optimization Plan

**Solution:**

```bash
# Consolidate all findings
cat > cost-optimization-plan.md << 'EOF'
# Cost Optimization Plan

## Current State Analysis
- Monthly spend: $800
- Top services: EC2 (40%), RDS (35%), S3 (25%)
- Underutilized: 5 x t2.xlarge instances (20% CPU avg)
- No Savings Plans or RIs: Overpaying by 30%

## Optimization Opportunities

### Quick Wins (0-30 days) = $200/month savings
1. Right-size 5 t2.xlarge → t3.medium: $150/month
2. Delete 3 unused EIPs: $12/month
3. Enable S3 lifecycle policy: $38/month

### Medium-term (30-60 days) = $150/month savings
1. Purchase 3-year Savings Plan: $100/month
2. Enable RDS Auto-Scaling: $50/month

### Long-term (60-90 days) = $100/month savings
1. Migrate to managed services: $80/month
2. Reserve capacity for peak: $20/month

## Total Projected Savings
- Current: $800/month
- Optimized: $350/month
- Total savings: $450/month ($5,400/year)
- Savings rate: 56%

## Implementation Timeline
- Week 1: Right-sizing analysis
- Week 2: Right-size instances
- Week 3: Purchase Savings Plans
- Week 4+: Ongoing monitoring
EOF

# Document in repository
cat cost-optimization-plan.md
```

**Explanation:** Comprehensive plan identifies opportunities across quick wins, medium-term, and long-term with ROI projections.
