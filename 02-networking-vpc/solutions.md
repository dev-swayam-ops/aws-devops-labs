# Solutions: Networking and VPC

Complete solutions for all VPC and networking exercises.

## Exercise 1: VPC Creation

**Solution:**

```bash
# Create VPC
aws ec2 create-vpc --cidr-block 172.16.0.0/16

# Output:
# {
#     "Vpc": {
#         "VpcId": "vpc-0abc123def456ghi",
#         "CidrBlock": "172.16.0.0/16",
#         "State": "available"
#     }
# }

export VPC_ID="vpc-0abc123def456ghi"
```

```bash
# List all VPCs
aws ec2 describe-vpcs --output table

# Get specific VPC details
aws ec2 describe-vpcs --vpc-ids $VPC_ID
```

**Explanation:**  
VPC ID is unique identifier for your virtual network. CIDR 172.16.0.0/16 gives 65,536 IP addresses (172.16.0.0 to 172.16.255.255) for subnets.

---

## Exercise 2: Internet Gateway Setup

**Solution:**

```bash
# Create Internet Gateway
aws ec2 create-internet-gateway

# Output:
# {
#     "InternetGateway": {
#         "InternetGatewayId": "igw-0abc123def456ghi",
#         "Attachments": []
#     }
# }

export IGW_ID="igw-0abc123def456ghi"

# Attach to VPC
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID

# Verify attachment
aws ec2 describe-internet-gateways --internet-gateway-ids $IGW_ID

# Output shows:
# "Attachments": [{"State": "available", "VpcId": "vpc-..."}]
```

**Explanation:**  
Internet Gateway is gateway enabling communication between VPC and public internet. Must be attached to VPC to function.

---

## Exercise 3: Create Subnets

**Solution:**

```bash
# Public subnet 1
aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 172.16.1.0/24 \
  --availability-zone us-east-1a

# Output:
# {
#     "Subnet": {
#         "SubnetId": "subnet-public1",
#         "CidrBlock": "172.16.1.0/24",
#         "AvailabilityZone": "us-east-1a"
#     }
# }

export PUBLIC_1="subnet-public1"

# Public subnet 2
aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 172.16.2.0/24 \
  --availability-zone us-east-1b

export PUBLIC_2="subnet-public2"

# Private subnet
aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 172.16.10.0/24 \
  --availability-zone us-east-1a

export PRIVATE="subnet-private1"

# List all subnets
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --output table
```

**Explanation:**  
Subnets divide VPC into smaller networks. Each subnet is in one availability zone. Use /24 CIDR for typical subnet (256 addresses, ~251 usable).

---

## Exercise 4: Route Table Configuration

**Solution:**

```bash
# Get main route table
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID"

export RT_MAIN=$(aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" \
  --query "RouteTables[0].RouteTableId" --output text)

# Add route to IGW
aws ec2 create-route --route-table-id $RT_MAIN \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id $IGW_ID

# Create private route table
aws ec2 create-route-table --vpc-id $VPC_ID

export RT_PRIVATE=$(aws ec2 describe-route-tables --vpc-id $VPC_ID \
  --query "RouteTables[1].RouteTableId" --output text)

# Associate public subnets with main (public) route table
aws ec2 associate-route-table --subnet-id $PUBLIC_1 --route-table-id $RT_MAIN
aws ec2 associate-route-table --subnet-id $PUBLIC_2 --route-table-id $RT_MAIN

# Associate private subnet with private route table
aws ec2 associate-route-table --subnet-id $PRIVATE --route-table-id $RT_PRIVATE

# Verify routes
aws ec2 describe-route-tables --route-table-ids $RT_MAIN --output table
```

**Explanation:**  
Route 0.0.0.0/0 means "all internet traffic". Pointing to IGW makes subnet public (can reach internet). Private subnets have no such route.

---

## Exercise 5: Security Group Creation

**Solution:**

```bash
# Create security group
aws ec2 create-security-group --group-name web-sg \
  --description "Web server security group" --vpc-id $VPC_ID

# Output:
# {
#     "GroupId": "sg-0abc123def456ghi"
# }

export SG_WEB="sg-0abc123def456ghi"

# Add HTTP rule
aws ec2 authorize-security-group-ingress --group-id $SG_WEB \
  --protocol tcp --port 80 --cidr 0.0.0.0/0

# Add HTTPS rule
aws ec2 authorize-security-group-ingress --group-id $SG_WEB \
  --protocol tcp --port 443 --cidr 0.0.0.0/0

# Add SSH rule (restricted)
aws ec2 authorize-security-group-ingress --group-id $SG_WEB \
  --protocol tcp --port 22 --cidr 10.0.0.0/8

# List rules
aws ec2 describe-security-groups --group-ids $SG_WEB --output table
```

**Explanation:**  
Security groups are stateful firewalls. Inbound rules control what traffic can enter. 0.0.0.0/0 means from anywhere. SSH restricted to 10.0.0.0/8 (private networks only).

---

## Exercise 6: Modify Security Group Rules

**Solution:**

```bash
# Add custom port rule
aws ec2 authorize-security-group-ingress --group-id $SG_WEB \
  --protocol tcp --port 8080 --cidr 172.16.0.0/16

# Add ICMP for ping
aws ec2 authorize-security-group-ingress --group-id $SG_WEB \
  --protocol icmp --from-port -1 --to-port -1 --cidr 0.0.0.0/0

# List rules to verify
aws ec2 describe-security-groups --group-ids $SG_WEB

# Remove ICMP rule
aws ec2 revoke-security-group-ingress --group-id $SG_WEB \
  --protocol icmp --from-port -1 --to-port -1 --cidr 0.0.0.0/0

# Revoke HTTP from all
aws ec2 revoke-security-group-ingress --group-id $SG_WEB \
  --protocol tcp --port 80 --cidr 0.0.0.0/0

# Verify final rules
aws ec2 describe-security-groups --group-ids $SG_WEB
```

**Explanation:**  
`authorize-security-group-ingress` adds rules. `revoke-security-group-ingress` removes them. ICMP protocol uses special port range (-1 to -1 for all ICMP types).

---

## Exercise 7: Multiple Security Groups

**Solution:**

```bash
# Create app security group
aws ec2 create-security-group --group-name app-sg \
  --description "Application servers" --vpc-id $VPC_ID

export SG_APP="sg-app123"

# Create database security group
aws ec2 create-security-group --group-name db-sg \
  --description "Database servers" --vpc-id $VPC_ID

export SG_DB="sg-db456"

# Allow app-sg to accept traffic from web-sg
aws ec2 authorize-security-group-ingress --group-id $SG_APP \
  --protocol tcp --port 8080 --source-group $SG_WEB

# Allow db-sg to accept traffic from app-sg
aws ec2 authorize-security-group-ingress --group-id $SG_DB \
  --protocol tcp --port 3306 --source-group $SG_APP

# Verify layered rules
aws ec2 describe-security-groups --group-ids $SG_WEB
aws ec2 describe-security-groups --group-ids $SG_APP
aws ec2 describe-security-groups --group-ids $SG_DB
```

**Explanation:**  
Security groups can reference each other. This creates layered security: Web → App → Database. Each layer only accepts from previous layer (principle of least privilege).

---

## Exercise 8: Subnet Association

**Solution:**

```bash
# Create additional subnet
aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 172.16.3.0/24 \
  --availability-zone us-east-1a

export PUBLIC_3="subnet-public3"

# Create new route table
aws ec2 create-route-table --vpc-id $VPC_ID

export RT_NEW=$(aws ec2 describe-route-tables --vpc-id $VPC_ID \
  --query "RouteTables[-1].RouteTableId" --output text)

# Add IGW route to new table
aws ec2 create-route --route-table-id $RT_NEW \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id $IGW_ID

# Associate new subnet with new route table
aws ec2 associate-route-table --subnet-id $PUBLIC_3 --route-table-id $RT_NEW

# List associations
aws ec2 describe-route-tables --vpc-id $VPC_ID

# Change association to different route table
ASSOC_ID=$(aws ec2 describe-route-tables --route-table-ids $RT_NEW \
  --query "RouteTables[0].Associations[0].RouteTableAssociationId" --output text)

aws ec2 replace-route-table-association --association-id $ASSOC_ID \
  --route-table-id $RT_MAIN
```

**Explanation:**  
Each subnet must have route table association. `associate-route-table` creates new association. `replace-route-table-association` changes existing association.

---

## Exercise 9: VPC Details Inspection

**Solution:**

```bash
# Describe VPC attributes
aws ec2 describe-vpcs --vpc-ids $VPC_ID --output table

# List all route tables
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" --output table

# List subnets with associations
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" \
  --query "Subnets[*].[SubnetId,CidrBlock,AvailabilityZone]" --output table

# List Internet Gateways
aws ec2 describe-internet-gateways --filters "Name=attachment.vpc-id,Values=$VPC_ID"

# Count resources
echo "Subnets: $(aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --query 'length(Subnets)' --output text)"
echo "Route Tables: $(aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" --query 'length(RouteTables)' --output text)"
echo "Security Groups: $(aws ec2 describe-security-groups --filters "Name=vpc-id,Values=$VPC_ID" --query 'length(SecurityGroups)' --output text)"
```

**Explanation:**  
Comprehensive VPC inspection shows networking topology. Query filters extract specific fields for readability.

---

## Exercise 10: Cleanup and Deletion

**Solution:**

```bash
# List all resources to delete
echo "=== Resources to Delete ==="
aws ec2 describe-security-groups --filters "Name=vpc-id,Values=$VPC_ID" \
  --query "SecurityGroups[?GroupName!='default'].GroupId" --output text

# Delete security groups (except default)
for sg in $(aws ec2 describe-security-groups --filters "Name=vpc-id,Values=$VPC_ID" \
  --query "SecurityGroups[?GroupName!='default'].GroupId" --output text); do
  aws ec2 delete-security-group --group-id $sg
done

# Detach Internet Gateway
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID

# Delete Internet Gateway
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID

# Delete subnets
for subnet in $(aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" \
  --query "Subnets[].SubnetId" --output text); do
  aws ec2 delete-subnet --subnet-id $subnet
done

# Delete route tables (except main)
for rt in $(aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" \
  --query "RouteTables[?Associations[?Main!=\`true\`]].RouteTableId" --output text); do
  aws ec2 delete-route-table --route-table-id $rt
done

# Delete VPC
aws ec2 delete-vpc --vpc-id $VPC_ID

# Verify deletion
aws ec2 describe-vpcs --vpc-ids $VPC_ID 2>&1 | grep -i "does not exist"
```

**Explanation:**  
Deletion order matters: Security Groups → IGW → Subnets → Route Tables → VPC. Main route table cannot be deleted; VPC deletion fails if dependencies remain.

---

## Bonus Challenge: Multi-AZ HA Design

**Solution:**

```bash
# Create 2 public subnets in 2 AZs
aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 172.16.1.0/24 \
  --availability-zone us-east-1a
aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 172.16.2.0/24 \
  --availability-zone us-east-1b

# Create 2 private subnets in 2 AZs
aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 172.16.10.0/24 \
  --availability-zone us-east-1a
aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 172.16.11.0/24 \
  --availability-zone us-east-1b

# Create IGW and attach
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID

# Create public route table with IGW
aws ec2 create-route --route-table-id $RT_PUBLIC \
  --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID

# Associate both public subnets with public route table
```

**Why this design is good:**
- **High Availability:** Resources across 2 AZs survive AZ failures
- **Redundancy:** Multiple instances can run in parallel AZs
- **Load Distribution:** Can use load balancer across AZs
- **Cost Efficient:** Public subnets share one IGW

---

**Summary:**  
You now understand VPC networking: creating isolated networks, routing traffic, and securing with security groups. Ready for EC2 module!
