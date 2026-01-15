# Cheatsheet: Compute - EC2

Quick reference for EC2 commands and concepts.

## Instance Lifecycle

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ec2 run-instances` | Launch instance | `aws ec2 run-instances --image-id ami-xxx --instance-type t2.micro --key-name my-key` |
| `aws ec2 describe-instances` | List instances | `aws ec2 describe-instances` |
| `aws ec2 start-instances` | Start stopped instance | `aws ec2 start-instances --instance-ids i-xxx` |
| `aws ec2 stop-instances` | Stop running instance | `aws ec2 stop-instances --instance-ids i-xxx` |
| `aws ec2 terminate-instances` | Delete instance | `aws ec2 terminate-instances --instance-ids i-xxx` |
| `aws ec2 reboot-instances` | Restart instance | `aws ec2 reboot-instances --instance-ids i-xxx` |
| `aws ec2 modify-instance-attribute` | Change instance settings | `aws ec2 modify-instance-attribute --instance-id i-xxx --instance-type "{\"Value\": \"t2.small\"}"` |

## Instance Status & Details

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ec2 describe-instances` | Get instance details | `aws ec2 describe-instances --instance-ids i-xxx --output table` |
| `aws ec2 describe-instance-status` | Check system/instance status | `aws ec2 describe-instance-status --instance-ids i-xxx` |
| `aws ec2 get-console-output` | View instance console | `aws ec2 get-console-output --instance-id i-xxx` |
| `aws ec2 describe-instance-attribute` | Get instance attributes | `aws ec2 describe-instance-attribute --instance-id i-xxx --attribute sourceDestCheck` |
| `aws ec2 wait instance-running` | Wait for running state | `aws ec2 wait instance-running --instance-ids i-xxx` |
| `aws ec2 wait instance-stopped` | Wait for stopped state | `aws ec2 wait instance-stopped --instance-ids i-xxx` |

## Key Pairs

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ec2 create-key-pair` | Create key pair | `aws ec2 create-key-pair --key-name my-key` |
| `aws ec2 describe-key-pairs` | List key pairs | `aws ec2 describe-key-pairs` |
| `aws ec2 delete-key-pair` | Delete key pair | `aws ec2 delete-key-pair --key-name my-key` |
| `aws ec2 import-key-pair` | Import public key | `aws ec2 import-key-pair --key-name my-key --public-key-material file://key.pub` |

## Elastic IP Addresses

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ec2 allocate-address` | Create Elastic IP | `aws ec2 allocate-address --domain vpc` |
| `aws ec2 describe-addresses` | List Elastic IPs | `aws ec2 describe-addresses` |
| `aws ec2 associate-address` | Attach IP to instance | `aws ec2 associate-address --instance-id i-xxx --allocation-id eipalloc-xxx` |
| `aws ec2 disassociate-address` | Detach IP from instance | `aws ec2 disassociate-address --association-id eipassoc-xxx` |
| `aws ec2 release-address` | Delete Elastic IP | `aws ec2 release-address --allocation-id eipalloc-xxx` |

## AMI (Amazon Machine Images)

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ec2 describe-images` | List available AMIs | `aws ec2 describe-images --owners canonical` |
| `aws ec2 create-image` | Create AMI from instance | `aws ec2 create-image --instance-id i-xxx --name my-ami` |
| `aws ec2 describe-image-attribute` | Get AMI details | `aws ec2 describe-image-attribute --image-id ami-xxx --attribute rootDeviceName` |
| `aws ec2 deregister-image` | Delete AMI | `aws ec2 deregister-image --image-id ami-xxx` |

## Tagging & Filtering

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ec2 create-tags` | Add tags to resource | `aws ec2 create-tags --resources i-xxx --tags Key=Name,Value=web-server` |
| `aws ec2 describe-instances --filters` | Filter instances | `aws ec2 describe-instances --filters "Name=tag:Name,Values=web-server"` |
| `aws ec2 describe-tags` | List all tags | `aws ec2 describe-tags --filters "Name=resource-id,Values=i-xxx"` |

## Instance Types Reference

| Type | Use Case | vCPU/Memory |
|------|----------|------------|
| t2.micro | Burstable, free tier | 1 vCPU / 1GB |
| t2.small | Burstable, light workloads | 1 vCPU / 2GB |
| t3.medium | Burstable, moderate workloads | 2 vCPU / 4GB |
| m5.large | General purpose | 2 vCPU / 8GB |
| m5.xlarge | General purpose | 4 vCPU / 16GB |
| c5.large | Compute optimized | 2 vCPU / 4GB |
| c5.xlarge | Compute optimized | 4 vCPU / 8GB |
| r5.large | Memory optimized | 2 vCPU / 16GB |
| r5.xlarge | Memory optimized | 4 vCPU / 32GB |

## Common AMI Search Patterns

| Purpose | Command |
|---------|---------|
| Ubuntu 22.04 LTS | `aws ec2 describe-images --owners canonical --filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"` |
| Amazon Linux 2 | `aws ec2 describe-images --owners amazon --filters "Name=name,Values=amzn2-ami-hvm-*-x86_64-gp2"` |
| Windows Server 2022 | `aws ec2 describe-images --owners amazon --filters "Name=name,Values=Windows_Server-2022-English-Core-*"` |
| Latest by date | Add: `--query 'sort_by(Images, &CreationDate)[-1]'` |

## SSH Connection Examples

```bash
# Basic SSH connection
ssh -i my-key.pem ubuntu@PUBLIC_IP

# SSH with verbose output (debug)
ssh -v -i my-key.pem ubuntu@PUBLIC_IP

# Run single command
ssh -i my-key.pem ubuntu@PUBLIC_IP 'uptime'

# Copy file from instance
scp -i my-key.pem ubuntu@PUBLIC_IP:/path/file.txt .

# Copy file to instance
scp -i my-key.pem file.txt ubuntu@PUBLIC_IP:/tmp/

# SSH tunneling (port forward)
ssh -i my-key.pem -L 3306:db-instance:3306 ubuntu@PUBLIC_IP
```

## CloudWatch Metrics

| Command | Purpose | Example |
|---------|---------|---------|
| `aws cloudwatch get-metric-statistics` | Get metric data | `aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=i-xxx` |
| `aws cloudwatch put-metric-alarm` | Create alarm | `aws cloudwatch put-metric-alarm --alarm-name cpu-high --metric-name CPUUtilization --dimensions Name=InstanceId,Value=i-xxx` |
| `aws cloudwatch describe-alarms` | List alarms | `aws cloudwatch describe-alarms` |

## Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| "Permission denied (publickey)" | Check: key file permissions (chmod 400), correct user (ubuntu for Ubuntu AMI) |
| "Connection timed out" | Check: Security group allows port 22, instance is running, public IP is correct |
| "No space left on device" | Delete old logs: `sudo journalctl --vacuum=2w` or expand EBS volume |
| Instance won't start | Check: EBS volume availability, insufficient capacity for instance type in AZ |
| High costs | Stop unused instances, use t2.micro for free tier, terminate completed work |

## Quick Launch Template

```bash
#!/bin/bash

# Get latest Ubuntu AMI
AMI=$(aws ec2 describe-images --owners canonical \
  --filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*" \
  --query 'sort_by(Images, &CreationDate)[-1].ImageId' --output text)

# Launch instance
aws ec2 run-instances \
  --image-id $AMI \
  --instance-type t2.micro \
  --key-name my-key \
  --security-group-ids sg-xxxxxxxx \
  --subnet-id subnet-xxxxxxxx \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web-server}]'
```

## Default SSH Users by AMI

| AMI | Username |
|-----|----------|
| Ubuntu | ubuntu |
| Amazon Linux 2 | ec2-user |
| Red Hat Enterprise Linux | ec2-user |
| CentOS | centos |
| Debian | admin |
| Windows | Administrator |

---

**Next Module:** [04-storage](../04-storage/README.md)
