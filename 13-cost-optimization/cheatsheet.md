# Cheatsheet: Cost Optimization

Quick reference for AWS cost monitoring and optimization.

## Cost Management Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `get-cost-and-usage` | Retrieve cost data | `aws ce get-cost-and-usage --time-period Start=2024-01-01,End=2024-01-31 --granularity MONTHLY --metrics BlendedCost` |
| `create-budget` | Set spending limit | `aws budgets create-budget --account-id 123456789012 --budget file://budget.json` |
| `describe-budgets` | List budgets | `aws budgets describe-budgets --account-id 123456789012` |
| `create-notification` | Create budget alert | `aws budgets create-notification --account-id 123456789012 --budget-name monthly --notification file://notification.json` |
| `update-cost-category-definition` | Define cost allocation | `aws ce update-cost-category-definition --name CostCenter --rules file://rules.json` |

## Savings Plans Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `get-savings-plans-purchase-recommendation` | Recommend Savings Plans | `aws savingsplans get-savings-plans-purchase-recommendation --service EC2 --lookback-period THIRTY_DAYS` |
| `describe-savings-plans-offerings` | List available plans | `aws savingsplans describe-savings-plans-offerings --filters key=SERVICE,value=EC2` |
| `purchase-savings-plan` | Buy Savings Plan | `aws savingsplans purchase-savings-plan --savings-plan-offering-id sp-12345 --commitment 500.00` |
| `describe-savings-plans` | View purchased plans | `aws savingsplans describe-savings-plans --filters key=state,value=ACTIVE` |

## Spot Instance Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `describe-spot-price-history` | Get Spot pricing | `aws ec2 describe-spot-price-history --instance-types t2.micro --max-results 10` |
| `request-spot-instances` | Request Spot Instance | `aws ec2 request-spot-instances --spot-price 0.01 --instance-count 1 --launch-specification file://spec.json` |
| `describe-spot-instance-requests` | View Spot requests | `aws ec2 describe-spot-instance-requests` |
| `cancel-spot-instance-requests` | Cancel request | `aws ec2 cancel-spot-instance-requests --spot-instance-request-ids sir-123456` |

## Cost Analysis Queries

| Query | Purpose | Command |
|-------|---------|---------|
| Costs by service | Top services | `aws ce get-cost-and-usage --time-period Start=2024-01-01,End=2024-01-31 --metrics BlendedCost --group-by Type=DIMENSION,Key=SERVICE` |
| Costs by region | Regional breakdown | `aws ce get-cost-and-usage --time-period Start=2024-01-01,End=2024-01-31 --metrics BlendedCost --group-by Type=DIMENSION,Key=REGION` |
| Costs by tag | Project costs | `aws ce get-cost-and-usage --time-period Start=2024-01-01,End=2024-01-31 --metrics BlendedCost --group-by Type=TAG,Key=Project` |
| Daily costs | Spend trends | `aws ce get-cost-and-usage --time-period Start=2024-01-01,End=2024-01-31 --granularity DAILY --metrics BlendedCost` |
| Forecasted costs | Predicted spending | `aws ce get-cost-forecast --time-period Start=2024-02-01,End=2024-02-28 --metric BlendedCost --granularity MONTHLY` |

## Tagging for Cost Allocation

```bash
# Tag EC2 instance
aws ec2 create-tags \
  --resources i-1234567890abcdef0 \
  --tags Key=Project,Value=ProjectA Key=Environment,Value=Prod Key=CostCenter,Value=Engineering

# Tag RDS instance
aws rds add-tags-to-resource \
  --resource-name arn:aws:rds:us-east-1:123456789012:db:mydb \
  --tags Key=Project,Value=ProjectB Key=Environment,Value=Dev

# Tag S3 bucket (using lifecycle)
# Use bucket naming convention instead: project-a-bucket

# Enable cost allocation tags (24-48 hour delay)
aws ce update-cost-category-definition \
  --name CostAllocation \
  --rules-version CostCategoryExpression.v1 \
  --rules file://rules.json
```

## Budget Configuration Example

```json
{
  "BudgetName": "monthly-budget",
  "BudgetLimit": {
    "Amount": "500",
    "Unit": "USD"
  },
  "TimeUnit": "MONTHLY",
  "BudgetType": "COST",
  "CostFilters": {
    "Region": ["us-east-1", "us-west-2"],
    "Environment": ["Production"]
  }
}
```

## Savings Plan Comparison

| Feature | 1-Year | 3-Year |
|---------|--------|--------|
| Discount | 30-50% | 50-70% |
| Commitment | 1 year | 3 years |
| Flexibility | Instance family | Same family |
| Cost | Lower annual | Higher upfront |
| Best for | Variable demand | Stable workloads |

## Pricing Examples (US East 1)

| Service | Type | Price | Annual |
|---------|------|-------|--------|
| EC2 t2.micro | On-Demand | $0.0116/hr | $101.66 |
| EC2 t2.micro | Spot | $0.0035/hr | $30.66 |
| EC2 t2.micro | 1-Year RI | $0.0087/hr | $76.03 |
| EC2 t2.micro | 3-Year RI | $0.0058/hr | $50.77 |
| RDS t2.micro | On-Demand | $0.017/hr | $148.75 |
| RDS t2.micro | 1-Year RI | $0.013/hr | $113.88 |
| S3 Standard | Storage | $0.023/GB | - |
| NAT Gateway | Processed | $0.045/GB | - |

## Cost Optimization Best Practices

1. **Enable Cost Explorer** - Understand spending
2. **Create budgets** - Set limits and alerts
3. **Use cost allocation tags** - Track by project/team
4. **Purchase Savings Plans** - 30-70% savings
5. **Right-size instances** - Match usage
6. **Use Spot Instances** - Up to 90% savings
7. **Eliminate idle resources** - Stop unused instances
8. **Use managed services** - Reduce operational overhead
9. **Optimize data transfer** - Minimize cross-region
10. **Review Trusted Advisor** - Monthly recommendations

## Common Cost Drivers

| Item | Cost | Optimization |
|------|------|--------------|
| EC2 instances | 40% | Right-size, Spot, RI/SP |
| Data transfer | 20% | Minimize NAT, use VPC endpoints |
| RDS databases | 15% | RI/SP, stop non-prod |
| S3 storage | 10% | Lifecycle, Glacier, delete |
| Other | 15% | Monitor and eliminate |

## ROI Calculation

```
Savings Plan ROI = (Monthly Savings × 12) / Initial Investment
Example: $100/month saving with $500 upfront
ROI = ($100 × 12) / $500 = 2.4x = 240%
Payback = 5 months
```

## Spot Savings Calculator

```
On-Demand Cost = Instance Type Rate × Hours/Month
Spot Cost = Spot Price × Hours/Month
Savings = On-Demand Cost - Spot Cost
Savings % = (Savings / On-Demand Cost) × 100

Example (t2.micro, 730 hours/month):
On-Demand: $0.0116 × 730 = $8.47
Spot: $0.0035 × 730 = $2.55
Savings: $5.92 = 70%
```

## Troubleshooting

**Budget alerts not sending:**
```bash
# Check SNS subscription
aws sns list-subscriptions-by-topic --topic-arn arn:aws:sns:us-east-1:123456789012:budgets

# Verify budget notification
aws budgets describe-notifications-for-budget \
  --account-id 123456789012 \
  --budget-name monthly-budget
```

**Spot Instance keeps interrupting:**
```bash
# Check interruption rate
aws ec2 describe-spot-price-history \
  --instance-types t2.micro \
  --start-time $(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%S)

# Switch to more stable instance type or use On-Demand
```

**Savings Plans not applied:**
```bash
# Verify plan is active
aws savingsplans describe-savings-plans \
  --query 'savingsPlans[?state==`ACTIVE`]'

# Check utilization
aws ce get-cost-and-usage \
  --time-period Start=2024-01-01,End=2024-01-31 \
  --metrics SavingsPlansCoveredUsage
```
