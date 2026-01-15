# Solutions: Compute - EC2

Complete solutions for all EC2 exercises.

## Exercise 1: EC2 Instance Types

**Solution:**

```bash
# List instance types
aws ec2 describe-instance-types --query 'InstanceTypes[0:5]' --output table

# Find free tier eligible
aws ec2 describe-instance-types --filters "Name=free-tier-eligible,Values=true" \
  --query "InstanceTypes[*].[InstanceType,VCpuInfo.DefaultVCpus,MemoryInfo.SizeInMiB]" \
  --output table

# Output:
# t2.micro   1   1024
# t2.small   1   2048
# t3.micro   2   1024
```

```bash
# Get t2.micro details
aws ec2 describe-instance-types --instance-types t2.micro \
  --query 'InstanceTypes[0].[InstanceType,VCpuInfo,MemoryInfo,NetworkInfo]'
```

**Explanation:**  
Instance types follow pattern: family-size (t2.micro). Letters = family, number = generation. t = burstable, m = general, c = compute, r = memory.

---

## Exercise 2: Key Pair Management

**Solution:**

```bash
# Create key pair and save
aws ec2 create-key-pair --key-name my-lab-key \
  --query 'KeyMaterial' --output text > my-lab-key.pem

# Set permissions
chmod 400 my-lab-key.pem

# Verify permissions
ls -la my-lab-key.pem
# Output: -r--------  (read-only for user)

# List key pairs
aws ec2 describe-key-pairs

# Output:
# {
#     "KeyPairs": [
#         {
#             "KeyName": "my-lab-key",
#             "KeyFingerprint": "a1:b2:c3:d4:e5:f6:..."
#         }
#     ]
# }

# Try creating duplicate (will fail)
aws ec2 create-key-pair --key-name my-lab-key
# Output: InvalidKeyPair.Duplicate
```

**Explanation:**  
Key pairs must have restrictive permissions (400 = read-only). AWS prevents duplicate key names. Fingerprint identifies the key for validation.

---

## Exercise 3: Find and Verify AMI

**Solution:**

```bash
# Find Ubuntu 22.04 LTS
aws ec2 describe-images --owners canonical \
  --filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*" \
  --query 'sort_by(Images, &CreationDate)[-1].[ImageId,Name,RootDeviceName]' \
  --output text

# Output:
# ami-0c02fb6e4a1234567  ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-20240115-1234567  /dev/sda1

export AMI_ID="ami-0c02fb6e4a1234567"

# Verify AMI details
aws ec2 describe-images --image-ids $AMI_ID \
  --query 'Images[0].[ImageId,Name,RootDeviceType,RootDeviceName]'

# Compare with Amazon Linux 2
aws ec2 describe-images --owners amazon \
  --filters "Name=name,Values=amzn2-ami-hvm-*-x86_64-gp2" \
  --query 'sort_by(Images, &CreationDate)[-1].[ImageId,Name]' --output text
```

**Explanation:**  
AMI = Amazon Machine Image (template for instance). Canonical is official Ubuntu maintainer. Sort by CreationDate to get latest. Root device type (ebs vs instance-store) affects performance.

---

## Exercise 4: Launch Basic Instance

**Solution:**

```bash
# Variables
AMI_ID="ami-0c02fb6e4a1234567"
INSTANCE_TYPE="t2.micro"
KEY_NAME="my-lab-key"
SUBNET_ID="subnet-0abc123"
SG_ID="sg-0abc456"

# Launch instance
aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type $INSTANCE_TYPE \
  --key-name $KEY_NAME \
  --subnet-id $SUBNET_ID \
  --security-group-ids $SG_ID \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=my-web-server}]'

# Output:
# {
#     "Instances": [{
#         "InstanceId": "i-0123456789abcdef0",
#         "State": {"Name": "pending"},
#         "PublicIpAddress": "3.21.150.42"
#     }]
# }

export INSTANCE_ID="i-0123456789abcdef0"

# Wait for running state
aws ec2 wait instance-running --instance-ids $INSTANCE_ID

# Get public IP
aws ec2 describe-instances --instance-ids $INSTANCE_ID \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text
```

**Explanation:**  
`run-instances` launches EC2 instance. Takes time to reach "running" state. Tags help organize resources. `wait` command polls until state change.

---

## Exercise 5: Connect via SSH

**Solution:**

```bash
# Get instance IP
PUBLIC_IP=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)

# SSH into instance
ssh -i my-lab-key.pem ubuntu@$PUBLIC_IP

# Once connected ($ prompt means you're on instance):
$ uname -a
# Linux ip-10-0-1-100 5.15.0-1234-aws #1234-Ubuntu ...

$ free -h
# total   used  free
# 1.0Gi  150Mi  850Mi

$ df -h
# Filesystem     Size  Used Avail Use%  Mounted on
# /dev/xvda1     8.0G  1.0G  7.0G  12%  /

# Create test file
$ echo "test" > ~/test.txt

# Disconnect
$ exit
```

```bash
# From local machine (non-interactive)
ssh -i my-lab-key.pem ubuntu@$PUBLIC_IP 'echo "Instance ready!" && hostname'
# Output: Instance ready! followed by hostname
```

**Explanation:**  
SSH default user for Ubuntu AMI is "ubuntu". Instance assigns itself hostname like "ip-10-0-1-100". Memory ~1GB for t2.micro, disk 8GB default root volume.

---

## Exercise 6: Instance Lifecycle Management

**Solution:**

```bash
# Stop instance
aws ec2 stop-instances --instance-ids $INSTANCE_ID

# Output: Instance transitioning to stopped

# Wait for stopped
aws ec2 wait instance-stopped --instance-ids $INSTANCE_ID

# Get public IP (should still be same, except if dynamic)
STATIC_IP=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)

echo "IP after stop: $STATIC_IP"

# Start again
aws ec2 start-instances --instance-ids $INSTANCE_ID

# Wait for running
aws ec2 wait instance-running --instance-ids $INSTANCE_ID

# New public IP (might be different unless Elastic IP)
NEW_IP=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)

echo "IP after restart: $NEW_IP"

# SSH to verify
ssh -i my-lab-key.pem ubuntu@$NEW_IP 'echo "Still running!"'
```

**Explanation:**  
Stop = pause (preserves root volume, same charges apply). Start = resume. Terminate = delete (irreversible). Public IP can change after restart unless Elastic IP attached.

---

## Exercise 7: Allocate and Associate Elastic IP

**Solution:**

```bash
# Allocate Elastic IP
aws ec2 allocate-address --domain vpc

# Output:
# {
#     "PublicIp": "54.210.0.10",
#     "AllocationId": "eipalloc-0123456789abcdef0"
# }

export ALLOC_ID="eipalloc-0123456789abcdef0"
export ELASTIC_IP="54.210.0.10"

# Associate with instance
aws ec2 associate-address --instance-id $INSTANCE_ID \
  --allocation-id $ALLOC_ID

# Verify
aws ec2 describe-addresses --allocation-ids $ALLOC_ID

# Output:
# {
#     "Addresses": [{
#         "AllocationId": "eipalloc-...",
#         "PublicIp": "54.210.0.10",
#         "InstanceId": "i-0123...",
#         "AssociationId": "eipassoc-..."
#     }]
# }

# Stop and start - IP should remain same
aws ec2 stop-instances --instance-ids $INSTANCE_ID
aws ec2 wait instance-stopped --instance-ids $INSTANCE_ID
aws ec2 start-instances --instance-ids $INSTANCE_ID
aws ec2 wait instance-running --instance-ids $INSTANCE_ID

# Check IP (should be 54.210.0.10)
aws ec2 describe-instances --instance-ids $INSTANCE_ID \
  --query 'Reservations[0].Instances[0].PublicIpAddress'

# Disassociate
aws ec2 disassociate-address --association-id eipassoc-...

# Release
aws ec2 release-address --allocation-id $ALLOC_ID
```

**Explanation:**  
Elastic IP remains same across start/stop. Useful for DNS records pointing to static IPs. Charged when not in use. Use for long-running services.

---

## Exercise 8: Launch Multiple Instances

**Solution:**

```bash
# Launch 3 instances
aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type t2.micro \
  --key-name my-lab-key \
  --subnet-id $SUBNET_ID \
  --security-group-ids $SG_ID \
  --count 3 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web-servers}]'

# Extract instance IDs
INSTANCE_IDS=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=web-servers" \
  --query 'Reservations[0].Instances[*].InstanceId' --output text)

echo "Instances: $INSTANCE_IDS"

# Wait for all running
aws ec2 wait instance-running --instance-ids $INSTANCE_IDS

# Get all IPs
aws ec2 describe-instances --instance-ids $INSTANCE_IDS \
  --query 'Reservations[0].Instances[*].[InstanceId,PublicIpAddress]' --output table

# Terminate all
aws ec2 terminate-instances --instance-ids $INSTANCE_IDS

# Verify termination
aws ec2 describe-instances --instance-ids $INSTANCE_IDS \
  --query 'Reservations[0].Instances[*].[InstanceId,State.Name]'
```

**Explanation:**  
`--count 3` launches multiple instances in one command. All inherit same configuration. Tag helps identify related instances. `terminate-instances` deletes all at once.

---

## Exercise 9: Monitor Instance Metrics

**Solution:**

```bash
# Get instance status checks
aws ec2 describe-instance-status --instance-ids $INSTANCE_ID

# Output:
# {
#     "InstanceStatuses": [{
#         "InstanceId": "i-...",
#         "InstanceStatus": {"Status": "ok"},
#         "SystemStatus": {"Status": "ok"}
#     }]
# }

# Get CloudWatch metrics (CPU)
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=$INSTANCE_ID \
  --start-time $(date -u -d '10 minutes ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Average

# Generate load (on instance)
ssh -i my-lab-key.pem ubuntu@$PUBLIC_IP 'stress-ng --cpu 1 --timeout 60s'

# Monitor during load
watch -n 5 "aws ec2 describe-instance-status --instance-ids $INSTANCE_ID \
  --query 'InstanceStatuses[0].InstanceStatus.Status'"
```

**Explanation:**  
Instance status checks: green = healthy, red = failed. CloudWatch collects metrics every 5 minutes (300 sec period). Can view in console or via CLI.

---

## Exercise 10: Auto-Recovery Settings

**Solution:**

```bash
# Launch with detailed monitoring
aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type t2.micro \
  --key-name my-lab-key \
  --monitoring Enabled=true

# Get instance attributes
aws ec2 describe-instance-attribute --instance-id $INSTANCE_ID \
  --attribute sourceDestCheck

# Enable auto-recovery on system status failures
aws ec2 modify-instance-attribute --instance-id $INSTANCE_ID \
  --no-source-dest-check

# Create CloudWatch alarm for system status checks
aws cloudwatch put-metric-alarm \
  --alarm-name instance-system-check \
  --alarm-description "Alert on system status check failure" \
  --metric-name StatusCheckFailed_System \
  --namespace AWS/EC2 \
  --statistic Maximum \
  --period 300 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --dimensions Name=InstanceId,Value=$INSTANCE_ID

# Get alarm status
aws cloudwatch describe-alarms --alarm-names instance-system-check
```

**Explanation:**  
Detailed monitoring = 1-minute intervals (vs default 5-minute). System status checks monitor AWS infrastructure (beyond your control). Instance status checks monitor OS.

---

## Bonus Challenge: Install Apache Web Server

**Solution:**

```bash
# SSH into instance
ssh -i my-lab-key.pem ubuntu@$PUBLIC_IP

# Update packages and install Apache
$ sudo apt update
$ sudo apt install -y apache2

# Start Apache (usually auto-starts)
$ sudo systemctl start apache2

# Enable on boot
$ sudo systemctl enable apache2

# Verify running
$ sudo systemctl status apache2

# Exit SSH
$ exit
```

```bash
# From local machine, verify Apache is accessible
curl -s http://$PUBLIC_IP | head -20

# Or open in browser: http://PUBLIC_IP
# Should see "Apache2 Ubuntu Default Page"
```

**Explanation:**  
Security group must allow port 80 (HTTP). Apache config in `/etc/apache2/`. Default page at `/var/www/html/index.html`.

---

**Summary:**  
You now understand EC2 lifecycle, instance types, connectivity, and monitoring. Ready for storage and containers modules!
