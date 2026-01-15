# Solutions: Setup and Prerequisites

## Exercise 1: AWS Account Verification

**Solution:**

1. Go to [AWS Console](https://console.aws.amazon.com)
2. Sign in with your email and password
3. Click on your account name (top-right) → select "Account"
4. You'll see "AWS Account ID: 123456789012" (your actual account ID)

**Explanation:**  
Your AWS Account ID is a unique 12-digit number that identifies your AWS account. You'll use this in ARNs (Amazon Resource Names) and resource sharing.

---

## Exercise 2: AWS CLI Installation Verification

**Solution:**

```bash
# Check version
aws --version
# Output: aws-cli/2.13.29 Python/3.11.6 Windows/10.0.22621
```

```bash
# Verify installation path
which aws           # macOS/Linux
where aws           # Windows PowerShell
# Output: /usr/local/bin/aws (or similar)
```

**Explanation:**  
The `--version` flag shows AWS CLI is installed. AWS CLI v2 is recommended (v1 is deprecated). The `where`/`which` command shows installation location.

---

## Exercise 3: Credentials Configuration Check

**Solution:**

```bash
# Get caller identity
aws sts get-caller-identity

# Output:
# {
#     "UserId": "AIDAI23K7SQXXXXXX",
#     "Account": "123456789012",
#     "Arn": "arn:aws:iam::123456789012:user/devops-admin"
# }
```

**Explanation:**  
- **UserId:** Unique identifier for the IAM user
- **Account:** Your AWS Account ID (same as Exercise 1)
- **Arn:** Full resource name in format `arn:aws:iam::ACCOUNT-ID:user/USERNAME`

This command proves credentials are configured correctly and working.

---

## Exercise 4: AWS Region Configuration

**Solution:**

```bash
# Check current default region
aws configure get region
# Output: us-east-1
```

```bash
# List all regions
aws ec2 describe-regions --query "Regions[].RegionName" --output text

# Output:
# eu-north-1 ap-south-1 eu-west-1 eu-west-2 eu-west-3 ...
```

```bash
# Use different region in single command
aws ec2 describe-regions --region eu-west-1 --query "Regions[0]" --output table

# Output:
# │ Endpoint           │ OptInStatus │ RegionName │
# ├────────────────────┼─────────────┼────────────┤
# │ ec2.eu-west-1...  │ opt-in-not-required │ eu-west-1 │
```

**Explanation:**  
- `--query` filters JSON output to show only specific fields
- `--output text` shows plain text (easier to parse)
- `--region` flag temporarily uses different region without changing default
- Region doesn't change because we didn't run `aws configure`

---

## Exercise 5: S3 Bucket Listing

**Solution:**

```bash
# List buckets
aws s3 ls
# Output: (empty if first time)
```

```bash
# Create unique bucket (bucket names must be globally unique)
aws s3 mb s3://my-test-bucket-1705326600

# Output: make_bucket: my-test-bucket-1705326600
```

```bash
# Verify creation
aws s3 ls

# Output:
# 2024-01-15 10:30:00 my-test-bucket-1705326600
```

```bash
# Delete bucket
aws s3 rb s3://my-test-bucket-1705326600

# Output: remove_bucket: my-test-bucket-1705326600
```

**Explanation:**  
- `s3 ls` lists all S3 buckets
- `s3 mb` = "make bucket" (creates new bucket)
- Bucket names are globally unique across all AWS accounts
- `s3 rb` = "remove bucket" (deletes empty bucket)
- If bucket not empty: `aws s3 rb s3://name --force` (deletes all contents)

---

## Exercise 6: IAM User Inspection

**Solution:**

```bash
# List all IAM users
aws iam list-users

# Output:
# {
#     "Users": [
#         {
#             "UserName": "devops-admin",
#             "UserId": "AIDAI23K7SQXXXXXX",
#             "Arn": "arn:aws:iam::123456789012:user/devops-admin",
#             "CreateDate": "2024-01-15T10:00:00+00:00"
#         }
#     ]
# }
```

```bash
# Get current user details
aws iam get-user

# Output:
# {
#     "User": {
#         "UserName": "devops-admin",
#         "Arn": "arn:aws:iam::123456789012:user/devops-admin",
#         ...
#     }
# }
```

```bash
# List attached policies
aws iam list-attached-user-policies --user-name devops-admin

# Output:
# {
#     "AttachedPolicies": [
#         {
#             "PolicyName": "AdministratorAccess",
#             "PolicyArn": "arn:aws:iam::aws:policy/AdministratorAccess"
#         }
#     ]
# }
```

**Explanation:**  
- `list-users` shows all users in account
- `get-user` shows authenticated user details
- `list-attached-user-policies` shows permissions assigned to user
- AdministratorAccess is a managed policy that grants all AWS permissions

---

## Exercise 7: EC2 Instance Types Discovery

**Solution:**

```bash
# List 5 instance types with details
aws ec2 describe-instance-types --query \
  "InstanceTypes[0:5].[InstanceType,VCpuInfo.DefaultVCpus,MemoryInfo.SizeInMiB]" \
  --output table

# Output:
# ┌─────────────┬──────────────────┬──────────────┐
# │ InstanceType│ DefaultVCpus     │ SizeInMiB    │
# ├─────────────┼──────────────────┼──────────────┤
# │ a1.medium   │ 1                │ 2048         │
# │ a1.large    │ 2                │ 4096         │
# │ a1.xlarge   │ 4                │ 8192         │
# │ a1.2xlarge  │ 8                │ 16384        │
# │ a1.metal    │ 16               │ 32768        │
# └─────────────┴──────────────────┴──────────────┘
```

```bash
# Find free tier eligible instances
aws ec2 describe-instance-types --filters "Name=free-tier-eligible,Values=true" \
  --query "InstanceTypes[*].InstanceType" --output text

# Output:
# t2.micro t2.small t2.medium t3.micro t3.small t3.medium
```

**Explanation:**  
- EC2 instances vary in CPU, memory, and price
- `t2.micro` and `t3.micro` are free tier eligible (1 year free)
- `t` = burstable instances (good for low-traffic workloads)
- VCpu = virtual CPU cores, SizeInMiB = memory in MB

---

## Exercise 8: AWS CLI Output Formats

**Solution:**

**JSON Format:**
```bash
aws ec2 describe-regions --output json --query "Regions[0]"

# Output:
# {
#     "Endpoint": "ec2.eu-north-1.amazonaws.com",
#     "RegionName": "eu-north-1",
#     "OptInStatus": "opt-in-not-required"
# }
```

**Table Format:**
```bash
aws ec2 describe-regions --output table --query "Regions[0:3]"

# Output:
# ┌───────────────────────────┬────────────┬──────────────────────┐
# │ Endpoint                  │ OptInStatus│ RegionName           │
# ├───────────────────────────┼────────────┼──────────────────────┤
# │ ec2.eu-north-1...        │ opt-in...  │ eu-north-1          │
# │ ec2.ap-south-1...        │ opt-in...  │ ap-south-1          │
# │ ec2.eu-west-1...         │ opt-in...  │ eu-west-1           │
# └───────────────────────────┴────────────┴──────────────────────┘
```

**Text Format:**
```bash
aws ec2 describe-regions --output text --query "Regions[].RegionName"

# Output:
# eu-north-1  ap-south-1  eu-west-1  eu-west-2
```

**Explanation:**  
- **JSON:** Structured, programmatically parseable
- **Table:** Human-readable with formatted columns
- **Text:** Tab-separated, easy to parse in shell scripts
- `--query` extracts specific fields from JSON response

---

## Exercise 9: AWS CLI Credentials Security

**Solution:**

```bash
# View credentials (macOS/Linux)
cat ~/.aws/credentials

# Output:
# [default]
# aws_access_key_id = AKIA23K7SQXXXXXX
# aws_secret_access_key = wJalrXUtnFEMI/K7MDENG/bPxRfCgEXAMPLEKEY

# Output (Windows):
type %USERPROFILE%\.aws\credentials
```

```bash
# Create .gitignore
echo ".aws/" >> .gitignore
echo ".env" >> .gitignore
echo "*.pem" >> .gitignore

# Verify
cat .gitignore

# Output:
# .aws/
# .env
# *.pem
```

**Explanation:**  
- Credentials file is **plain text** - this is normal
- File permissions are restrictive (read-only for user)
- Never commit to Git - use `.gitignore`
- AWS monitors for exposed keys and disables them automatically

---

## Exercise 10: Create and Test AWS Profile

**Solution:**

```bash
# Create new profile
aws configure --profile devops-lab
# When prompted:
# AWS Access Key ID [None]: AKIA23K7SQXXXXXX
# AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfCgEXAMPLEKEY
# Default region name [None]: us-west-2
# Default output format [None]: json
```

```bash
# Test profile
aws sts get-caller-identity --profile devops-lab

# Output:
# {
#     "UserId": "AIDAI23K7SQXXXXXX",
#     "Account": "123456789012",
#     "Arn": "arn:aws:iam::123456789012:user/devops-admin"
# }
```

```bash
# List all configured profiles
aws configure list

# Output:
#       Name                    Value             Type    Location
#       ----                    -----             ----    --------
#   profile                devops-lab           manual  (config)
#  access_key     ****23K7SQXXXXXX shared-credentials-file
#  secret_key     ****CgEXAMPLEKEY shared-credentials-file
#      region              us-west-2              config  ~/.aws/config
```

```bash
# Verify profile is saved
cat ~/.aws/config

# Output:
# [devops-lab]
# region = us-west-2
# output = json
```

**Explanation:**  
- Profiles allow multiple AWS credentials on same machine
- `--profile` flag specifies which profile to use
- Useful for multiple AWS accounts or different roles
- Profiles stored in `~/.aws/config` and `~/.aws/credentials`

---

## Bonus Challenge: Shell Aliases

**Solution:**

**For macOS/Linux (add to ~/.bashrc or ~/.zshrc):**
```bash
alias awsid='aws sts get-caller-identity'
alias awsregion='aws configure get region'
alias awsprofile='aws configure list'

# Reload shell
source ~/.bashrc
# or
source ~/.zshrc
```

**For Windows PowerShell (add to $PROFILE):**
```powershell
# Open PowerShell Profile
if (!(Test-Path -Path $PROFILE)) {
  New-Item -ItemType File -Path $PROFILE -Force
}

# Edit profile
notepad $PROFILE

# Add these lines:
function awsid { aws sts get-caller-identity }
function awsregion { aws configure get region }
function awsprofile { aws configure list }
```

```bash
# Test alias
awsid

# Output:
# {
#     "UserId": "AIDAI23K7SQXXXXXX",
#     "Account": "123456789012",
#     "Arn": "arn:aws:iam::123456789012:user/devops-admin"
# }
```

**Explanation:**  
- Aliases create shortcuts for frequently used commands
- Save typing and reduce errors
- Shell aliases stored in shell profile files
- PowerShell functions are different from bash aliases

---

**Summary:**  
You've now verified AWS setup, tested CLI functionality, explored configurations, and learned security best practices. Ready for Module 1: IAM and Security!
