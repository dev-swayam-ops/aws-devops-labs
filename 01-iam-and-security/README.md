# Module 1: IAM and Security

Master AWS Identity and Access Management to control who can access your resources and what they can do.

## What You'll Learn

- ✅ IAM Users, Groups, and Roles - the foundation of AWS access control
- ✅ Policies and Permissions - granting precise access
- ✅ Multi-Factor Authentication (MFA) - securing user accounts
- ✅ Access Keys and Credential Management - API access safely
- ✅ Security best practices - least privilege principle
- ✅ Cross-account access - sharing resources securely

## Prerequisites

- Completed Module 0: Setup and Prerequisites
- AWS account with AdministratorAccess (for this lab)
- AWS CLI configured and working
- Basic understanding of JSON format

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| **IAM User** | Person who needs AWS access (like developers, admins) |
| **IAM Group** | Collection of users with same permissions |
| **IAM Role** | Identity with permissions that services/users assume |
| **Policy** | Document defining what actions are allowed/denied |
| **Principal** | Entity (user, role, service) requesting access |
| **ARN** | Amazon Resource Name - unique identifier for AWS resources |
| **MFA** | Multi-Factor Authentication - second verification method |
| **Least Privilege** | Grant minimum permissions needed |

## Hands-on Lab: Create User, Group, and Apply Policies

### Step 1: Create an IAM User

```bash
# Create a new IAM user named 'developer'
aws iam create-user --user-name developer

# Output:
# {
#     "User": {
#         "UserName": "developer",
#         "UserId": "AIDAI...",
#         "Arn": "arn:aws:iam::123456789012:user/developer",
#         "CreateDate": "2024-01-15T10:30:00+00:00"
#     }
# }
```

### Step 2: Create an IAM Group

```bash
# Create a group for developers
aws iam create-group --group-name developers

# List groups
aws iam list-groups

# Output shows newly created group
```

### Step 3: Add User to Group

```bash
# Add developer user to developers group
aws iam add-user-to-group --group-name developers --user-name developer

# Verify membership
aws iam get-group --group-name developers

# Output shows developer in the group
```

### Step 4: Attach Policy to Group

```bash
# Attach managed policy to group (EC2 read-only access)
aws iam attach-group-policy \
  --group-name developers \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess

# Verify policy attachment
aws iam list-attached-group-policies --group-name developers

# Output:
# {
#     "AttachedPolicies": [
#         {
#             "PolicyName": "AmazonEC2ReadOnlyAccess",
#             "PolicyArn": "arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess"
#         }
#     ]
# }
```

### Step 5: Create Access Keys for User

```bash
# Generate access keys for the developer user
aws iam create-access-key --user-name developer

# Output:
# {
#     "AccessKey": {
#         "UserName": "developer",
#         "AccessKeyId": "AKIA...",
#         "SecretAccessKey": "wJalr...",
#         "Status": "Active",
#         "CreateDate": "2024-01-15T10:35:00+00:00"
#     }
# }
```

### Step 6: Enable MFA for User

```bash
# First, list available MFA devices (none yet)
aws iam list-mfa-devices --user-name developer

# Note: MFA setup requires interactive console access
# Must use AWS Management Console for full MFA setup
```

### Step 7: Test Permissions

```bash
# Create a profile for the new developer user
aws configure --profile developer
# Enter: Access Key ID and Secret from step 5
# Region: us-east-1
# Output: json

# Test permissions - this should work (EC2 read access)
aws ec2 describe-instances --profile developer

# This should fail - no S3 permissions
aws s3 ls --profile developer
# Output: An error occurred (AccessDenied) when calling the ListBuckets operation
```

### Step 8: Verify and Cleanup

```bash
# Check all IAM users
aws iam list-users

# Get policies for user via group
aws iam list-attached-group-policies --group-name developers

# Remove user from group
aws iam remove-user-from-group --group-name developers --user-name developer

# Deactivate access keys
aws iam update-access-key --user-name developer --access-key-id AKIA... --status Inactive

# Delete access keys
aws iam delete-access-key --user-name developer --access-key-id AKIA...

# Delete user
aws iam delete-user --user-name developer

# Delete group
aws iam delete-group --group-name developers
```

## Validation Checklist

- [ ] Can create IAM users (`aws iam create-user`)
- [ ] Can create and manage groups (`aws iam create-group`)
- [ ] Can attach policies to groups
- [ ] Can generate access keys
- [ ] Can test user permissions with CLI profile
- [ ] Understand difference between Users, Groups, and Roles
- [ ] Know how to restrict permissions (Least Privilege)

## Cleanup

```bash
# Clean up all created resources
aws iam deactivate-mfa-device --user-name developer --serial-number arn:aws:iam::ACCOUNT:mfa/developer || true
aws iam delete-access-key --user-name developer --access-key-id AKIA... || true
aws iam remove-user-from-group --group-name developers --user-name developer || true
aws iam delete-user --user-name developer || true
aws iam detach-group-policy --group-name developers --policy-arn arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess || true
aws iam delete-group --group-name developers || true
```

## Common Mistakes

| Mistake | Solution |
|---------|----------|
| User cannot access resource | Check group/role policies are attached |
| "AccessDenied" error | User/role lacks required permissions - add policy |
| Access key not working | Check status (Active/Inactive) and rotation |
| Lost access key | Delete old one, create new access key |
| Too many permissions granted | Review policies, use least privilege |
| No MFA enabled | Enable MFA in console or use `enable-mfa-device` |

## Troubleshooting

### Issue: "User: arn:aws:iam::... is not authorized"
```bash
# Check policies attached to user/group/role
aws iam list-attached-user-policies --user-name USERNAME

# Check inline policies
aws iam list-user-policies --user-name USERNAME

# Get policy document
aws iam get-user-policy --user-name USERNAME --policy-name POLICY-NAME
```

### Issue: "NoCredentialsError" with profile
```bash
# Verify profile exists and has credentials
aws configure list --profile PROFILE-NAME

# Check credentials file
cat ~/.aws/credentials

# Reconfigure if needed
aws configure --profile PROFILE-NAME
```

### Issue: Cannot create policy
```bash
# Use trusted AWS managed policies for testing
# List available managed policies
aws iam list-policies --scope AWS

# For custom policies, ensure valid JSON format
# Validate JSON online or use: aws iam validate-custom-policy
```

## Next Steps

- ✅ **Module 2:** Networking - Create VPCs and subnets
- ✅ **Module 3:** Compute - Launch and manage EC2 instances
- ✅ **Module 4:** Storage - Work with S3 buckets
- ✅ **Advanced:** Create custom IAM policies with specific permissions

---

**Estimated Time:** 45 minutes  
**Difficulty Level:** Beginner → Intermediate  
**Cost Estimate:** Free (within AWS Free Tier)
