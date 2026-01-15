# Exercises: Compute - EC2

Master EC2 by completing these practical exercises. Build on the hands-on lab.

## Exercise 1: EC2 Instance Types
**Difficulty:** ⭐ Easy

Explore and understand EC2 instance types.

**Tasks:**
1. List available instance types: `aws ec2 describe-instance-types`
2. Find free tier eligible instances (t2.micro, t3.micro)
3. Compare instance specs: vCPU, memory, network bandwidth
4. Research instance naming: t2, m5, c5 (what do they mean?)
5. Find current pricing for t2.micro in us-east-1

**Success Criteria:** Understand instance type naming and can find t2.micro specs

---

## Exercise 2: Key Pair Management
**Difficulty:** ⭐ Easy

Create and manage SSH key pairs.

**Tasks:**
1. Create key pair: `my-lab-key`
2. Save private key to secure location
3. Set correct permissions: `chmod 400`
4. List all key pairs
5. Get key fingerprint
6. Attempt to create duplicate (should fail)

**Success Criteria:** Key pair created with proper permissions

---

## Exercise 3: Find and Verify AMI
**Difficulty:** ⭐⭐ Medium

Locate the right AMI for instance launch.

**Tasks:**
1. Search for Ubuntu 22.04 LTS AMI
2. Find latest version (by creation date)
3. Note the AMI ID and name
4. Verify it's from Canonical (official Ubuntu)
5. Check: Root volume size, architecture (x86_64)
6. Compare with Amazon Linux 2 AMI

**Success Criteria:** Can find and identify correct AMI

---

## Exercise 4: Launch Basic Instance
**Difficulty:** ⭐⭐ Medium

Launch your first EC2 instance.

**Tasks:**
1. Launch t2.micro instance with:
   - Ubuntu AMI
   - My-lab-key key pair
   - Public subnet (from Module 2)
   - Web security group (port 80, 443, 22 allowed)
2. Name the instance: "my-web-server"
3. Wait for running state
4. Note the public IP
5. Verify instance appears in console

**Success Criteria:** Instance running with public IP assigned

---

## Exercise 5: Connect via SSH
**Difficulty:** ⭐⭐ Medium

Establish SSH connection to instance.

**Tasks:**
1. SSH into instance: `ssh -i my-lab-key.pem ubuntu@PUBLIC_IP`
2. Check OS: `uname -a`
3. Check memory: `free -h`
4. Check disk: `df -h`
5. Create test file: `echo "test" > ~/test.txt`
6. Disconnect: `exit`

**Success Criteria:** Can SSH in, run commands, and disconnect

---

## Exercise 6: Instance Lifecycle Management
**Difficulty:** ⭐⭐ Medium

Manage instance states.

**Tasks:**
1. Stop instance: `aws ec2 stop-instances`
2. Wait for stopped state
3. Verify public IP remains (Elastic behavior)
4. Start instance again
5. Wait for running state
6. Verify can SSH in again
7. Note: public IP might change after restart (unless Elastic IP)

**Success Criteria:** Can stop and start instance, understand state transitions

---

## Exercise 7: Allocate and Associate Elastic IP
**Difficulty:** ⭐⭐ Medium

Use static IP addresses.

**Tasks:**
1. Allocate new Elastic IP address
2. Note allocation ID
3. Associate with running instance
4. Verify new public IP is static
5. Stop and start instance
6. Verify IP doesn't change
7. Disassociate Elastic IP
8. Release the address

**Success Criteria:** Understand Elastic IP benefits

---

## Exercise 8: Launch Multiple Instances
**Difficulty:** ⭐⭐ Medium

Launch instances with scripts.

**Tasks:**
1. Launch 3 instances in batch
2. Use instance count: `--count 3`
3. Tag them: web-1, web-2, web-3
4. List all 3 instances
5. Get all public IPs
6. Connect to each one to verify
7. Terminate all 3

**Success Criteria:** Can launch and manage multiple instances

---

## Exercise 9: Monitor Instance Metrics
**Difficulty:** ⭐⭐ Medium

Monitor instance performance.

**Tasks:**
1. Launch instance and let it run 5 minutes
2. Get instance status checks: `describe-instance-status`
3. Check CPU utilization from CloudWatch
4. Generate load: `stress-ng` or `dd` command
5. Monitor during load generation
6. Document baseline vs load metrics

**Success Criteria:** Can retrieve and understand instance metrics

---

## Exercise 10: Advanced: Auto-Recovery Settings
**Difficulty:** ⭐⭐ Medium

Configure instance recovery options.

**Tasks:**
1. Launch instance with detailed monitoring
2. Check instance attribute: `describe-instance-attribute`
3. Set: auto-recovery on system status check failures
4. Create CloudWatch alarm for status checks
5. Understand alarm states and actions
6. Configure SNS notification (optional)

**Success Criteria:** Understand instance health monitoring and recovery

---

## Quick Challenge

**Bonus:** Launch an instance, install Apache web server on it:
```bash
sudo apt update && sudo apt install -y apache2
# Then access via: http://PUBLIC_IP
# See the Apache welcome page
```

---

**Estimated Time:** 120 minutes  
**Difficulty Range:** Easy → Medium  
**Skills Tested:** Key pairs, instance launch, SSH, lifecycle, monitoring
