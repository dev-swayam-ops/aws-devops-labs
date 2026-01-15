# Cheatsheet: Setup and Prerequisites

Quick reference for AWS CLI commands used in Module 0.

## Core AWS CLI Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `aws --version` | Check AWS CLI version | `aws --version` |
| `aws configure` | Configure credentials and region | `aws configure` |
| `aws configure list` | List current configuration | `aws configure list` |
| `aws configure get region` | Get default region | `aws configure get region` |
| `aws sts get-caller-identity` | Get current AWS user/account info | `aws sts get-caller-identity` |
| `aws ec2 describe-regions` | List all AWS regions | `aws ec2 describe-regions --output table` |

## IAM Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `aws iam list-users` | List all IAM users | `aws iam list-users` |
| `aws iam get-user` | Get current user details | `aws iam get-user` |
| `aws iam list-attached-user-policies` | List user permissions | `aws iam list-attached-user-policies --user-name devops-admin` |
| `aws iam list-access-keys` | List access keys | `aws iam list-access-keys --user-name devops-admin` |

## S3 Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `aws s3 ls` | List all S3 buckets | `aws s3 ls` |
| `aws s3 mb` | Create S3 bucket | `aws s3 mb s3://my-bucket-name` |
| `aws s3 rb` | Delete S3 bucket | `aws s3 rb s3://my-bucket-name` |
| `aws s3 cp` | Copy file to S3 | `aws s3 cp file.txt s3://bucket/file.txt` |

## EC2 Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `aws ec2 describe-instances` | List EC2 instances | `aws ec2 describe-instances` |
| `aws ec2 describe-instance-types` | List instance types | `aws ec2 describe-instance-types --query "InstanceTypes[0:5]"` |
| `aws ec2 describe-regions` | List available regions | `aws ec2 describe-regions --output table` |

## Output Formatting

| Flag | Purpose | Example |
|------|---------|---------|
| `--output json` | JSON format (structured) | `aws sts get-caller-identity --output json` |
| `--output table` | Table format (human-readable) | `aws ec2 describe-regions --output table` |
| `--output text` | Text format (script-friendly) | `aws ec2 describe-regions --output text` |
| `--query` | Filter/extract fields | `aws ec2 describe-regions --query "Regions[].RegionName"` |

## Profile Management

| Command | Purpose | Example |
|---------|---------|---------|
| `aws configure --profile NAME` | Create/edit profile | `aws configure --profile devops-lab` |
| `command --profile NAME` | Use specific profile | `aws sts get-caller-identity --profile devops-lab` |
| `aws configure list` | List profiles | `aws configure list` |

## Configuration Files

| File | Purpose | Location |
|------|---------|----------|
| `config` | Region, output format, profiles | `~/.aws/config` |
| `credentials` | Access keys (SECRET!) | `~/.aws/credentials` |
| `.gitignore` | Git ignore file | Root of project |

## Common Query Patterns

| Query | Purpose | Example |
|-------|---------|---------|
| `Regions[].RegionName` | Extract region names | `--query "Regions[].RegionName"` |
| `InstanceTypes[0:5]` | Get first 5 items | `--query "InstanceTypes[0:5]"` |
| `[*].InstanceType` | Get all instance types | `--query "InstanceTypes[*].InstanceType"` |
| Filter by field | Find specific items | `--query "Regions[?RegionName=='us-east-1']"` |

## Credentials Security Checklist

| Item | Action | Command/Note |
|------|--------|--------|
| Store safely | Never commit to Git | Add `.aws/` to `.gitignore` |
| Rotate keys | Every 90 days recommended | `aws iam create-access-key --user-name USERNAME` |
| Monitor | Check for exposed keys | AWS sends email if key exposed |
| Environment | Never hardcode in code | Use profiles or IAM roles |
| Share | Never share credentials | Use IAM users for different people |

## Troubleshooting Quick Reference

| Error | Likely Cause | Fix |
|-------|-------------|-----|
| "Unable to locate credentials" | Credentials not configured | Run `aws configure` |
| "InvalidUserID.Malformed" | Wrong access key | Re-run `aws configure` |
| "is not authorized" | Insufficient permissions | Check IAM policy |
| "Invalid region" | Wrong region name | Use valid region like `us-east-1` |
| "command not found" | AWS CLI not installed | Install from `https://aws.amazon.com/cli/` |

## File Locations Reference

**macOS/Linux:**
- Config: `~/.aws/config`
- Credentials: `~/.aws/credentials`
- Home: `~/` (usually `/Users/username/`)

**Windows:**
- Config: `%USERPROFILE%\.aws\config`
- Credentials: `%USERPROFILE%\.aws\credentials`
- Home: `%USERPROFILE%` (usually `C:\Users\username\`)

## Useful Aliases to Create

```bash
# Add to ~/.bashrc or ~/.zshrc (macOS/Linux)
alias awsid='aws sts get-caller-identity'
alias awsregion='aws configure get region'
alias awsls='aws s3 ls'
alias awsprofile='aws configure list'

# Then reload: source ~/.bashrc
```

---

**Quick Start in 3 Steps:**
1. `aws configure` - Enter credentials
2. `aws sts get-caller-identity` - Verify setup
3. `aws s3 ls` - Test permissions

**Next Module:** [01-iam-and-security](../01-iam-and-security/README.md)
