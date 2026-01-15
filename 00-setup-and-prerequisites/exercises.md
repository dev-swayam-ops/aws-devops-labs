# Exercises: Setup and Prerequisites

Complete the following exercises to reinforce your AWS setup knowledge.

## Exercise 1: AWS Account Verification
**Difficulty:** ⭐ Easy

Verify your AWS account is properly set up and you can access it via the Management Console.

**Tasks:**
1. Log in to AWS Management Console using your account email
2. Navigate to the **Dashboard** (home page)
3. Note your **AWS Account ID** (12-digit number, top-right)
4. Take a screenshot of the console showing your account ID

**Success Criteria:** You can access the AWS Console and identify your Account ID

---

## Exercise 2: AWS CLI Installation Verification
**Difficulty:** ⭐ Easy

Ensure AWS CLI is properly installed and accessible from your terminal.

**Tasks:**
1. Open terminal/PowerShell
2. Check AWS CLI version: `aws --version`
3. Verify you can access CLI help: `aws help`
4. List available AWS services: `aws help` (scroll and find service list)

**Success Criteria:** AWS CLI version is 2.x or higher

---

## Exercise 3: Credentials Configuration Check
**Difficulty:** ⭐ Easy

Verify your AWS credentials are correctly configured.

**Tasks:**
1. Run: `aws sts get-caller-identity`
2. Capture the output
3. Verify the Account ID matches your AWS console Account ID
4. Note the User ARN format

**Success Criteria:** Command returns your Account ID and User ARN without errors

---

## Exercise 4: AWS Region Configuration
**Difficulty:** ⭐⭐ Medium

Configure and test different AWS regions.

**Tasks:**
1. Check your default region: `aws configure get region`
2. List all available regions: `aws ec2 describe-regions --query "Regions[].RegionName"`
3. Set region to `eu-west-1` temporarily: `aws ec2 describe-regions --region eu-west-1`
4. Verify it worked without changing default

**Success Criteria:** Can list regions and run command in non-default region

---

## Exercise 5: S3 Bucket Listing
**Difficulty:** ⭐⭐ Medium

Test basic S3 access (AWS Simple Storage Service).

**Tasks:**
1. List all S3 buckets: `aws s3 ls`
2. If no buckets exist, that's normal (first time)
3. Create a test bucket: `aws s3 mb s3://my-test-bucket-$(date +%s)`
4. Verify bucket creation: `aws s3 ls`
5. Delete test bucket: `aws s3 rb s3://my-test-bucket-XXXXX`

**Success Criteria:** Can create, list, and delete S3 buckets

---

## Exercise 6: IAM User Inspection
**Difficulty:** ⭐⭐ Medium

Examine the IAM user you created for CLI access.

**Tasks:**
1. List all IAM users: `aws iam list-users`
2. Get details of current user: `aws iam get-user`
3. List policies attached to your user: `aws iam list-user-policies --user-name devops-admin`
4. Get inline policy details: `aws iam get-user-policy --user-name devops-admin --policy-name [policy-name]`

**Success Criteria:** Can retrieve IAM user details using AWS CLI

---

## Exercise 7: EC2 Instance Types Discovery
**Difficulty:** ⭐⭐ Medium

Explore available EC2 instance types.

**Tasks:**
1. List available instance types: `aws ec2 describe-instance-types --query "InstanceTypes[0:5].[InstanceType,VCpuInfo.DefaultVCpus,MemoryInfo.SizeInMiB]" --output table`
2. Find free tier eligible instances: `aws ec2 describe-instance-types --filters "Name=free-tier-eligible,Values=true"`
3. Identify the default free tier instance: `t2.micro` or `t3.micro`

**Success Criteria:** Understand available instance types and free tier options

---

## Exercise 8: AWS CLI Output Formats
**Difficulty:** ⭐⭐ Medium

Test different output formats for AWS CLI commands.

**Tasks:**
1. List regions in JSON format: `aws ec2 describe-regions --output json`
2. List regions in table format: `aws ec2 describe-regions --output table`
3. List regions in text format: `aws ec2 describe-regions --output text`
4. Query specific fields: `aws ec2 describe-regions --query "Regions[].RegionName" --output text`

**Success Criteria:** Understand JSON, table, and text output formats

---

## Exercise 9: AWS CLI Credentials Security
**Difficulty:** ⭐⭐ Medium

Practice secure credential management.

**Tasks:**
1. Check credentials file location: `cat ~/.aws/credentials` (macOS/Linux) or `type %USERPROFILE%\.aws\credentials` (Windows)
2. Verify credentials are not in plaintext (they are, but understand the risk)
3. Never store credentials in Git - verify `.gitignore` includes `.aws/` folder
4. Create `.gitignore` entry: `echo ".aws/" >> .gitignore`

**Success Criteria:** Understand credential storage and security practices

---

## Exercise 10: Create and Test AWS Profile
**Difficulty:** ⭐⭐ Medium

Create a named AWS CLI profile for organization.

**Tasks:**
1. Create a profile: `aws configure --profile devops-lab`
2. Enter same credentials (Access Key and Secret)
3. Set region to `us-west-2`
4. Test the new profile: `aws sts get-caller-identity --profile devops-lab`
5. List all profiles: `aws configure list`

**Success Criteria:** Can create and use AWS CLI profiles

---

## Quick Challenge

**Bonus:** Create an AWS CLI alias for frequently used commands. Add to your shell profile:
```bash
alias awsid='aws sts get-caller-identity'
alias awsregion='aws configure get region'
```

Test: `awsid` should return your Account ID without typing the full command.

---

**Estimated Time:** 60 minutes  
**Difficulty Range:** Easy → Medium  
**Skills Tested:** AWS CLI, credentials, regions, basic AWS concepts
