# Module 2: Networking and VPC

Design secure, isolated networks in AWS with VPCs, subnets, and routing.

## What You'll Learn

- ✅ Create and configure Virtual Private Clouds (VPCs)
- ✅ Design public and private subnets
- ✅ Set up Internet Gateways for public internet access
- ✅ Configure Route Tables for traffic direction
- ✅ Understand NAT Gateways for private subnet internet access
- ✅ Configure Security Groups for firewall rules

## Prerequisites

- Completed Module 0: Setup and Prerequisites
- Completed Module 1: IAM and Security
- AWS CLI configured
- Basic understanding of IP addresses and CIDR notation
- Default VPC still available (or skip Step 1)

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| **VPC** | Isolated virtual network where resources live |
| **Subnet** | Smaller network within VPC (public or private) |
| **CIDR** | IP address range notation (e.g., 10.0.0.0/16) |
| **Route Table** | Rules determining where traffic goes |
| **Internet Gateway** | Connects VPC to public internet |
| **NAT Gateway** | Allows private subnets to access internet outbound |
| **Security Group** | Virtual firewall controlling inbound/outbound traffic |

## Hands-on Lab: Create VPC with Public and Private Subnets

### Step 1: Create a VPC

```bash
# Create VPC with CIDR 10.0.0.0/16
aws ec2 create-vpc --cidr-block 10.0.0.0/16

# Output:
# {
#     "Vpc": {
#         "VpcId": "vpc-0123456789abcdef0",
#         "CidrBlock": "10.0.0.0/16",
#         "State": "available"
#     }
# }

# Save VPC ID for next steps
export VPC_ID="vpc-0123456789abcdef0"
```

### Step 2: Create Internet Gateway

```bash
# Create Internet Gateway
aws ec2 create-internet-gateway

# Output:
# {
#     "InternetGateway": {
#         "InternetGatewayId": "igw-0123456789abcdef0"
#     }
# }

export IGW_ID="igw-0123456789abcdef0"

# Attach to VPC
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
```

### Step 3: Create Public Subnet

```bash
# Create public subnet (10.0.1.0/24)
aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a

# Output:
# {
#     "Subnet": {
#         "SubnetId": "subnet-0123456789abcdef0",
#         "CidrBlock": "10.0.1.0/24",
#         "AvailabilityZone": "us-east-1a"
#     }
# }

export PUBLIC_SUBNET="subnet-0123456789abcdef0"
```

### Step 4: Create Private Subnet

```bash
# Create private subnet (10.0.2.0/24)
aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.2.0/24 \
  --availability-zone us-east-1a

export PRIVATE_SUBNET="subnet-0123456789abcdef0"
```

### Step 5: Configure Route Table for Public Subnet

```bash
# Get VPC route table
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID"

export RT_ID=$(aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" \
  --query "RouteTables[0].RouteTableId" --output text)

# Add route to Internet Gateway (0.0.0.0/0 → IGW)
aws ec2 create-route --route-table-id $RT_ID \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id $IGW_ID

# Associate route table with public subnet
aws ec2 associate-route-table --subnet-id $PUBLIC_SUBNET \
  --route-table-id $RT_ID
```

### Step 6: Create Security Group

```bash
# Create security group in VPC
aws ec2 create-security-group --group-name web-sg \
  --description "Allow HTTP/HTTPS" --vpc-id $VPC_ID

# Output:
# {
#     "GroupId": "sg-0123456789abcdef0"
# }

export SG_ID="sg-0123456789abcdef0"

# Allow HTTP (port 80)
aws ec2 authorize-security-group-ingress --group-id $SG_ID \
  --protocol tcp --port 80 --cidr 0.0.0.0/0

# Allow HTTPS (port 443)
aws ec2 authorize-security-group-ingress --group-id $SG_ID \
  --protocol tcp --port 443 --cidr 0.0.0.0/0

# Allow SSH (port 22) - from your IP only
aws ec2 authorize-security-group-ingress --group-id $SG_ID \
  --protocol tcp --port 22 --cidr YOUR_IP/32
```

### Step 7: Verify Configuration

```bash
# List VPCs
aws ec2 describe-vpcs --vpc-ids $VPC_ID --output table

# List subnets
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --output table

# View route table
aws ec2 describe-route-tables --route-table-ids $RT_ID --output table

# View security group rules
aws ec2 describe-security-groups --group-ids $SG_ID --output table
```

## Validation Checklist

- [ ] VPC created with CIDR 10.0.0.0/16
- [ ] Internet Gateway created and attached
- [ ] Public subnet created (10.0.1.0/24)
- [ ] Private subnet created (10.0.2.0/24)
- [ ] Route table configured with IGW route
- [ ] Security group allows HTTP, HTTPS, SSH
- [ ] Can list all resources via CLI

## Cleanup

```bash
# Detach Internet Gateway
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID

# Delete Internet Gateway
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID

# Delete subnets
aws ec2 delete-subnet --subnet-id $PUBLIC_SUBNET
aws ec2 delete-subnet --subnet-id $PRIVATE_SUBNET

# Delete security group
aws ec2 delete-security-group --group-id $SG_ID

# Delete VPC
aws ec2 delete-vpc --vpc-id $VPC_ID
```

## Common Mistakes

| Mistake | Solution |
|---------|----------|
| Subnet CIDR overlaps with VPC | Use correct subset (e.g., 10.0.1.0/24 within 10.0.0.0/16) |
| IGW not attached to VPC | Public subnet still can't reach internet without IGW |
| Route to IGW missing | Add route: 0.0.0.0/0 → IGW in route table |
| Security group too restrictive | Verify ingress rules allow needed ports |
| Can't delete VPC | Delete all subnets, IGW, route tables first |

## Troubleshooting

### Issue: "InvalidSubnet.Conflict"
```bash
# Subnet CIDR overlaps with another subnet
# List existing subnets to check CIDR blocks
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID"
# Choose non-overlapping CIDR (e.g., 10.0.2.0/24 instead of 10.0.1.0/24)
```

### Issue: "InvalidParameterValue" on CIDR
```bash
# Invalid CIDR notation
# Correct format: 10.0.0.0/16 (network/bits)
# Valid: 10.0.0.0/16, 172.31.0.0/16, 192.168.0.0/16
```

### Issue: Can't delete VPC
```bash
# VPC has dependencies
# Delete in order: Instances → ENIs → IGW → Subnets → Route tables → VPC
aws ec2 describe-instances --filters "Name=vpc-id,Values=$VPC_ID"
```

## Next Steps

- ✅ **Module 3:** Compute - Launch EC2 instances in VPC
- ✅ **Module 4:** Storage - Work with S3 buckets
- ✅ **Advanced:** Configure NAT Gateway, VPN, VPC Peering

---

**Estimated Time:** 45 minutes  
**Difficulty Level:** Beginner → Intermediate  
**Cost Estimate:** Free tier eligible (VPC is free, IGW is free)
