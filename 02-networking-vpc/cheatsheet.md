# Cheatsheet: Networking and VPC

Quick reference for VPC and networking commands.

## VPC Management

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ec2 create-vpc` | Create VPC | `aws ec2 create-vpc --cidr-block 10.0.0.0/16` |
| `aws ec2 describe-vpcs` | List VPCs | `aws ec2 describe-vpcs` |
| `aws ec2 delete-vpc` | Delete VPC | `aws ec2 delete-vpc --vpc-id vpc-xxx` |
| `aws ec2 modify-vpc-attribute` | Modify VPC settings | `aws ec2 modify-vpc-attribute --vpc-id vpc-xxx --enable-dns-hostnames` |

## Internet Gateway

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ec2 create-internet-gateway` | Create IGW | `aws ec2 create-internet-gateway` |
| `aws ec2 attach-internet-gateway` | Attach to VPC | `aws ec2 attach-internet-gateway --igw-id igw-xxx --vpc-id vpc-xxx` |
| `aws ec2 detach-internet-gateway` | Detach from VPC | `aws ec2 detach-internet-gateway --igw-id igw-xxx --vpc-id vpc-xxx` |
| `aws ec2 delete-internet-gateway` | Delete IGW | `aws ec2 delete-internet-gateway --igw-id igw-xxx` |
| `aws ec2 describe-internet-gateways` | List IGWs | `aws ec2 describe-internet-gateways` |

## Subnet Management

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ec2 create-subnet` | Create subnet | `aws ec2 create-subnet --vpc-id vpc-xxx --cidr-block 10.0.1.0/24 --az us-east-1a` |
| `aws ec2 describe-subnets` | List subnets | `aws ec2 describe-subnets --filters "Name=vpc-id,Values=vpc-xxx"` |
| `aws ec2 delete-subnet` | Delete subnet | `aws ec2 delete-subnet --subnet-id subnet-xxx` |
| `aws ec2 modify-subnet-attribute` | Modify subnet | `aws ec2 modify-subnet-attribute --subnet-id subnet-xxx --map-public-ip-on-launch` |

## Route Tables

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ec2 create-route-table` | Create route table | `aws ec2 create-route-table --vpc-id vpc-xxx` |
| `aws ec2 describe-route-tables` | List route tables | `aws ec2 describe-route-tables --filters "Name=vpc-id,Values=vpc-xxx"` |
| `aws ec2 create-route` | Add route | `aws ec2 create-route --route-table-id rtb-xxx --destination-cidr-block 0.0.0.0/0 --gateway-id igw-xxx` |
| `aws ec2 delete-route` | Remove route | `aws ec2 delete-route --route-table-id rtb-xxx --destination-cidr-block 0.0.0.0/0` |
| `aws ec2 associate-route-table` | Attach to subnet | `aws ec2 associate-route-table --subnet-id subnet-xxx --route-table-id rtb-xxx` |
| `aws ec2 disassociate-route-table` | Detach from subnet | `aws ec2 disassociate-route-table --association-id rtbassoc-xxx` |

## Security Groups

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ec2 create-security-group` | Create SG | `aws ec2 create-security-group --group-name web-sg --description "Web servers" --vpc-id vpc-xxx` |
| `aws ec2 describe-security-groups` | List SGs | `aws ec2 describe-security-groups --filters "Name=vpc-id,Values=vpc-xxx"` |
| `aws ec2 authorize-security-group-ingress` | Add inbound rule | `aws ec2 authorize-security-group-ingress --group-id sg-xxx --protocol tcp --port 80 --cidr 0.0.0.0/0` |
| `aws ec2 authorize-security-group-egress` | Add outbound rule | `aws ec2 authorize-security-group-egress --group-id sg-xxx --protocol tcp --port 443 --cidr 0.0.0.0/0` |
| `aws ec2 revoke-security-group-ingress` | Remove inbound rule | `aws ec2 revoke-security-group-ingress --group-id sg-xxx --protocol tcp --port 80 --cidr 0.0.0.0/0` |
| `aws ec2 delete-security-group` | Delete SG | `aws ec2 delete-security-group --group-id sg-xxx` |

## NAT Gateway

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ec2 create-nat-gateway` | Create NAT | `aws ec2 create-nat-gateway --subnet-id subnet-xxx --allocation-id eipalloc-xxx` |
| `aws ec2 describe-nat-gateways` | List NAT gateways | `aws ec2 describe-nat-gateways` |
| `aws ec2 delete-nat-gateway` | Delete NAT | `aws ec2 delete-nat-gateway --nat-gateway-id natgw-xxx` |

## Elastic IP

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ec2 allocate-address` | Create elastic IP | `aws ec2 allocate-address --domain vpc` |
| `aws ec2 describe-addresses` | List elastic IPs | `aws ec2 describe-addresses` |
| `aws ec2 release-address` | Release elastic IP | `aws ec2 release-address --allocation-id eipalloc-xxx` |

## CIDR Notation Reference

| CIDR | IP Range | Hosts | Use Case |
|------|----------|-------|----------|
| 10.0.0.0/16 | 10.0.0.0 - 10.0.255.255 | 65,536 | Large VPC |
| 10.0.0.0/24 | 10.0.0.0 - 10.0.0.255 | 256 | Standard subnet |
| 10.0.0.0/25 | 10.0.0.0 - 10.0.0.127 | 128 | Small subnet |
| 172.16.0.0/12 | 172.16.0.0 - 172.31.255.255 | 1M+ | Very large VPC |
| 192.168.0.0/16 | 192.168.0.0 - 192.168.255.255 | 65,536 | Private network |

## Common Port Numbers

| Port | Service | Protocol |
|------|---------|----------|
| 22 | SSH | TCP |
| 80 | HTTP | TCP |
| 443 | HTTPS | TCP |
| 3306 | MySQL | TCP |
| 5432 | PostgreSQL | TCP |
| 6379 | Redis | TCP |
| 27017 | MongoDB | TCP |
| -1 | All ICMP | ICMP |

## Security Group Rules Syntax

```bash
# Inbound rule - CIDR
aws ec2 authorize-security-group-ingress --group-id sg-xxx \
  --protocol tcp --port 80 --cidr 0.0.0.0/0

# Inbound rule - Security Group
aws ec2 authorize-security-group-ingress --group-id sg-xxx \
  --protocol tcp --port 3306 --source-group sg-yyy

# Outbound rule
aws ec2 authorize-security-group-egress --group-id sg-xxx \
  --protocol tcp --port 443 --cidr 0.0.0.0/0

# All traffic
--protocol -1 --from-port -1 --to-port -1 --cidr 0.0.0.0/0
```

## VPC Architecture Best Practices

| Design | Description |
|--------|-------------|
| **Public/Private Split** | Public subnets for web tier, private for app/db |
| **Multi-AZ** | Subnets in different availability zones for HA |
| **Layered Security** | SGs for web→app→db, each trusts previous layer |
| **NAT Gateway** | Private subnets access internet through NAT in public subnet |
| **VPC Flow Logs** | Monitor VPC traffic for troubleshooting |

## Troubleshooting Commands

| Issue | Command |
|-------|---------|
| Find resources in VPC | `aws ec2 describe-instances --filters "Name=vpc-id,Values=vpc-xxx"` |
| Check route table routes | `aws ec2 describe-route-tables --route-table-ids rtb-xxx` |
| Verify SG rules | `aws ec2 describe-security-groups --group-ids sg-xxx` |
| List all associations | `aws ec2 describe-route-tables --filters "Name=vpc-id,Values=vpc-xxx"` |

## Quick VPC Setup Script

```bash
# Variables
VPC_CIDR="10.0.0.0/16"
PUBLIC_SUBNET_CIDR="10.0.1.0/24"
PRIVATE_SUBNET_CIDR="10.0.2.0/24"

# Create VPC
VPC=$(aws ec2 create-vpc --cidr-block $VPC_CIDR --query 'Vpc.VpcId' --output text)

# Create IGW and attach
IGW=$(aws ec2 create-internet-gateway --query 'InternetGateway.InternetGatewayId' --output text)
aws ec2 attach-internet-gateway --igw-id $IGW --vpc-id $VPC

# Create public subnet
PUB_SUBNET=$(aws ec2 create-subnet --vpc-id $VPC --cidr-block $PUBLIC_SUBNET_CIDR \
  --query 'Subnet.SubnetId' --output text)

# Create private subnet
PRIV_SUBNET=$(aws ec2 create-subnet --vpc-id $VPC --cidr-block $PRIVATE_SUBNET_CIDR \
  --query 'Subnet.SubnetId' --output text)

# Add route to IGW
RT=$(aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC" \
  --query 'RouteTables[0].RouteTableId' --output text)
aws ec2 create-route --route-table-id $RT --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW

echo "VPC: $VPC, IGW: $IGW, Public: $PUB_SUBNET, Private: $PRIV_SUBNET"
```

---

**Next Module:** [03-compute-ec2](../03-compute-ec2/README.md)
