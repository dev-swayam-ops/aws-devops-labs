# Module 0: Setup and Prerequisites

Welcome to the AWS DevOps Labs! This module prepares your environment for the entire learning journey.

## What You'll Learn

- ✅ Create and configure an AWS account
- ✅ Install and configure AWS CLI
- ✅ Set up necessary credentials securely
- ✅ Verify your development environment
- ✅ Understand basic AWS concepts and navigation
- ✅ Install essential DevOps tools (Git, Docker, kubectl basics)

## Prerequisites

- A computer with internet connection (Windows, macOS, or Linux)
- Administrative access to install software
- 30 minutes of free time
- Email address for AWS account creation

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| **AWS Account** | Your container in AWS where you create resources |
| **AWS CLI** | Command-line tool to interact with AWS services |
| **Access Keys** | Credentials (Access Key ID + Secret) to authenticate via CLI |
| **Region** | Geographic location where AWS resources are deployed |
| **Availability Zone** | Isolated data center within a region |

## Hands-on Lab: Setting Up AWS CLI and Credentials

### Step 1: Create AWS Account (If needed)

1. Visit [AWS Free Tier](https://aws.amazon.com/free)
2. Click **Create a Free Account**
3. Provide email, password, and account name
4. Choose **Personal** account type
5. Add payment method (no charges for free tier)
6. Complete identity verification

### Step 2: Create IAM User for CLI Access

```bash
# Log in to AWS Management Console
# Navigate to: Services > IAM > Users > Create User

# User name: devops-admin
# Select: Provide user access to AWS Management Console (optional)
# Select: Attach Policies > Search "AdministratorAccess" (for labs only)
```

### Step 3: Generate Access Keys

1. Log in as the IAM user created above
2. Click on your username (top-right)
3. Select **Security credentials**
4. Scroll to **Access keys** section
5. Click **Create access key**
6. Choose **Command Line Interface (CLI)**
7. Accept and create
8. **Download the .csv file and save securely**

### Step 4: Install AWS CLI

**On Windows (PowerShell as Administrator):**
```powershell
# Install AWS CLI v2
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi

# Verify installation
aws --version
# Expected output: aws-cli/2.x.x ...
```

**On macOS:**
```bash
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /
aws --version
```

**On Linux:**
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

### Step 5: Configure AWS CLI

```bash
# Run configuration
aws configure

# Enter values when prompted:
# AWS Access Key ID: [from downloaded CSV]
# AWS Secret Access Key: [from downloaded CSV]
# Default region name: us-east-1
# Default output format: json
```

**Files created:**
- `~/.aws/config` - Region and output settings
- `~/.aws/credentials` - Access keys (KEEP SECURE!)

### Step 6: Verify Setup

```bash
# Check AWS identity
aws sts get-caller-identity

# Expected output:
# {
#     "UserId": "AIDAI...",
#     "Account": "123456789012",
#     "Arn": "arn:aws:iam::123456789012:user/devops-admin"
# }
```

```bash
# List AWS regions
aws ec2 describe-regions --query "Regions[].RegionName" --output table

# Expected output:
# ┌──────────────────────┐
# │ RegionName           │
# ├──────────────────────┤
# │ eu-north-1          │
# │ ap-south-1          │
# │ eu-west-1           │
# └──────────────────────┘
```

## Validation Checklist

- [ ] AWS CLI installed (`aws --version` works)
- [ ] AWS credentials configured (`aws sts get-caller-identity` returns your account)
- [ ] Default region set to `us-east-1`
- [ ] Can list S3 buckets (`aws s3 ls`)
- [ ] No errors when running AWS commands

## Cleanup

```bash
# Remove AWS credentials (if needed)
rm ~/.aws/credentials
rm ~/.aws/config

# Or reconfigure
aws configure
```

**Note:** Keep your AWS credentials secure. Never commit them to Git!

## Common Mistakes

| Mistake | Solution |
|---------|----------|
| "Unable to locate credentials" | Run `aws configure` or check `~/.aws/credentials` exists |
| "User: arn:aws:iam::... is not authorized" | Ensure IAM user has proper permissions (use AdministratorAccess for labs) |
| "Invalid region" | Use valid region name like `us-east-1`, `us-west-2`, `eu-west-1` |
| Mixed up Access Key and Secret Key | Use the .csv file you downloaded during key creation |

## Troubleshooting

### Issue: `aws: command not found`
```bash
# AWS CLI not installed
# Reinstall: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

# Check PATH (if manual installation)
echo $PATH
# Ensure /usr/local/bin is in PATH
```

### Issue: "Invalid AWS Access Key ID" 
```bash
# Wrong credentials configured
aws configure
# Re-enter Access Key ID and Secret from your .csv file

# Verify credentials file
cat ~/.aws/credentials
```

### Issue: "operation requires: ec2:DescribeRegions"
```bash
# Insufficient permissions
# Check IAM policy attached to user (should have AdministratorAccess or EC2FullAccess)
```

## Next Steps

- ✅ **Module 1:** IAM and Security - Deep dive into users, roles, and policies
- ✅ **Module 2:** Networking - Create VPCs and subnets
- ✅ **Module 3:** Compute - Launch and manage EC2 instances
- ✅ **Module 4:** Storage - Work with S3 buckets

---

**Estimated Time:** 30 minutes  
**Difficulty Level:** Beginner  
**Cost Estimate:** Free (within AWS Free Tier)
