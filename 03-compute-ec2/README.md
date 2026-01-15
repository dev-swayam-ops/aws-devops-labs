# Module 3: Compute - EC2

Launch and manage virtual servers with Amazon EC2 (Elastic Compute Cloud).

## What You'll Learn

- ✅ Understand EC2 instance types and sizing
- ✅ Launch EC2 instances from AMI (Amazon Machine Images)
- ✅ Configure instance security with key pairs
- ✅ Manage instance lifecycle (start, stop, terminate)
- ✅ Connect to instances via SSH
- ✅ Use Elastic IP addresses for static IPs
- ✅ Monitor instance status and metrics

## Prerequisites

- Completed Module 2: Networking and VPC
- VPC and security group created and ready
- Key pair for SSH access (from AWS console or CLI)
- Understanding of SSH and Linux basics

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| **EC2 Instance** | Virtual server running in AWS |
| **AMI** | Amazon Machine Image (OS + software template) |
| **Instance Type** | CPU, memory, storage specs (t2.micro, m5.large, etc.) |
| **Key Pair** | Public/private key for SSH access |
| **Elastic IP** | Static public IP address |
| **Instance State** | Running, stopped, terminated |
| **Security Group** | Firewall controlling traffic |

## Hands-on Lab: Launch EC2 Instance and Connect

### Step 1: Create Key Pair

```bash
# Create and download key pair
aws ec2 create-key-pair --key-name my-key --query 'KeyMaterial' \
  --output text > my-key.pem

# Set proper permissions
chmod 400 my-key.pem

# List key pairs
aws ec2 describe-key-pairs --query 'KeyPairs[*].[KeyName,KeyFingerprint]' \
  --output table
```

### Step 2: Get Latest Ubuntu AMI ID

```bash
# Find latest Ubuntu 22.04 LTS AMI
aws ec2 describe-images --owners canonical \
  --filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*" \
  --query 'sort_by(Images, &CreationDate)[-1].[ImageId,Name]' \
  --output text

export AMI_ID="ami-0c02fb55956c7d316"  # Example ID
```

### Step 3: Launch EC2 Instance

```bash
# Launch instance in VPC
aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type t2.micro \
  --key-name my-key \
  --security-group-ids sg-xxxxxxxx \
  --subnet-id subnet-xxxxxxxx \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web-server}]'

# Output:
# {
#     "Instances": [{
#         "InstanceId": "i-0123456789abcdef0",
#         "State": {"Name": "pending"},
#         "PublicIpAddress": "3.21.150.42"
#     }]
# }

export INSTANCE_ID="i-0123456789abcdef0"
```

### Step 4: Wait for Instance to Be Running

```bash
# Check instance state
aws ec2 describe-instances --instance-ids $INSTANCE_ID \
  --query 'Reservations[0].Instances[0].[InstanceId,State.Name,PublicIpAddress]' \
  --output table

# Wait for running status
aws ec2 wait instance-running --instance-ids $INSTANCE_ID

# Expected output:
# i-0123...  running  3.21.150.42
```

### Step 5: Get Instance Details

```bash
# Get public IP
PUBLIC_IP=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)

echo "Instance IP: $PUBLIC_IP"

# Get all instance details
aws ec2 describe-instances --instance-ids $INSTANCE_ID --output table
```

### Step 6: Connect via SSH

```bash
# SSH into instance (wait 30 seconds after running)
ssh -i my-key.pem ubuntu@$PUBLIC_IP

# Once connected:
# $ uname -a                    # OS info
# $ free -h                     # Memory info
# $ df -h                       # Disk info
# $ exit                        # Disconnect

# From local machine:
ssh -i my-key.pem ubuntu@3.21.150.42 'echo "Instance is ready!"'
```

### Step 7: Allocate Elastic IP (Optional)

```bash
# Allocate static IP
aws ec2 allocate-address --domain vpc

# Output:
# {
#     "PublicIp": "54.210.0.10",
#     "AllocationId": "eipalloc-0123456789abcdef0"
# }

# Associate with instance
aws ec2 associate-address --instance-id $INSTANCE_ID \
  --allocation-id eipalloc-0123456789abcdef0

# Verify
aws ec2 describe-addresses --allocation-ids eipalloc-0123456789abcdef0
```

### Step 8: Stop and Terminate

```bash
# Stop instance (can be restarted)
aws ec2 stop-instances --instance-ids $INSTANCE_ID

# Wait for stop
aws ec2 wait instance-stopped --instance-ids $INSTANCE_ID

# Start again
aws ec2 start-instances --instance-ids $INSTANCE_ID

# Terminate (cannot be restarted)
aws ec2 terminate-instances --instance-ids $INSTANCE_ID

# Verify termination
aws ec2 describe-instances --instance-ids $INSTANCE_ID \
  --query 'Reservations[0].Instances[0].State.Name' --output text
```

## Validation Checklist

- [ ] Key pair created and saved locally
- [ ] EC2 instance launched successfully
- [ ] Instance shows "running" state
- [ ] Can SSH into instance successfully
- [ ] Public IP is accessible
- [ ] Instance tags are applied
- [ ] Can retrieve instance details via CLI

## Cleanup

```bash
# Terminate instance
aws ec2 terminate-instances --instance-ids $INSTANCE_ID

# Wait for termination
aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID

# Release elastic IP (if allocated)
aws ec2 release-address --allocation-id eipalloc-xxx

# Delete key pair
aws ec2 delete-key-pair --key-name my-key
rm my-key.pem
```

## Common Mistakes

| Mistake | Solution |
|---------|----------|
| Can't connect via SSH | Check: security group allows port 22, right key permissions, instance is running |
| "Connection refused" | Instance may still be initializing, wait 30-60 seconds |
| Key permissions wrong | Run `chmod 400 my-key.pem` |
| Terminate instead of stop | Terminated instances cannot be restarted |
| Missing subnet/SG | Ensure VPC network setup complete before launching |

## Troubleshooting

### Issue: "Permission denied (publickey)"
```bash
# Wrong key file or permissions
chmod 400 my-key.pem          # Fix permissions
ssh -v -i my-key.pem ubuntu@IP  # Verbose to debug
```

### Issue: "Connection timed out"
```bash
# Security group doesn't allow SSH (port 22)
# Check security group inbound rules allow port 22 from your IP
aws ec2 describe-security-groups --group-ids sg-xxx

# Add SSH rule if missing
aws ec2 authorize-security-group-ingress --group-id sg-xxx \
  --protocol tcp --port 22 --cidr YOUR_IP/32
```

### Issue: Instance in "stopping" or "pending" state
```bash
# Instance is transitioning states
# Wait and check again
aws ec2 describe-instances --instance-ids i-xxx \
  --query 'Reservations[0].Instances[0].State.Name'
```

## Next Steps

- ✅ **Advanced EC2:** Auto Scaling Groups, Load Balancers, Monitoring
- ✅ **Module 4:** Storage - S3 buckets and EBS volumes
- ✅ **Module 5:** Containers - ECR and ECS
- ✅ **Optimization:** Instance cost, performance tuning

---

**Estimated Time:** 45 minutes  
**Difficulty Level:** Beginner → Intermediate  
**Cost Estimate:** Free tier eligible (t2.micro), ~$5-10/month for other instance types
