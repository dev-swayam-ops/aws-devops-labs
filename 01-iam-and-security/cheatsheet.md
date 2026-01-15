# Cheatsheet: IAM and Security

Quick reference for IAM commands and concepts.

## User Management

| Command | Purpose | Example |
|---------|---------|---------|
| `aws iam create-user` | Create new IAM user | `aws iam create-user --user-name alice` |
| `aws iam list-users` | List all users | `aws iam list-users` |
| `aws iam get-user` | Get user details | `aws iam get-user --user-name alice` |
| `aws iam delete-user` | Delete user | `aws iam delete-user --user-name alice` |
| `aws iam list-groups-for-user` | List user's groups | `aws iam list-groups-for-user --user-name alice` |

## Group Management

| Command | Purpose | Example |
|---------|---------|---------|
| `aws iam create-group` | Create group | `aws iam create-group --group-name developers` |
| `aws iam list-groups` | List all groups | `aws iam list-groups` |
| `aws iam get-group` | List group members | `aws iam get-group --group-name developers` |
| `aws iam add-user-to-group` | Add user to group | `aws iam add-user-to-group --group-name developers --user-name alice` |
| `aws iam remove-user-from-group` | Remove user from group | `aws iam remove-user-from-group --group-name developers --user-name alice` |
| `aws iam delete-group` | Delete group | `aws iam delete-group --group-name developers` |

## Policy Attachment (Managed)

| Command | Purpose | Example |
|---------|---------|---------|
| `aws iam attach-user-policy` | Attach to user | `aws iam attach-user-policy --user-name alice --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess` |
| `aws iam attach-group-policy` | Attach to group | `aws iam attach-group-policy --group-name developers --policy-arn arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess` |
| `aws iam attach-role-policy` | Attach to role | `aws iam attach-role-policy --role-name ec2-role --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess` |
| `aws iam detach-user-policy` | Detach from user | `aws iam detach-user-policy --user-name alice --policy-arn ARN` |
| `aws iam list-attached-user-policies` | List user policies | `aws iam list-attached-user-policies --user-name alice` |
| `aws iam list-attached-group-policies` | List group policies | `aws iam list-attached-group-policies --group-name developers` |

## Inline Policies

| Command | Purpose | Example |
|---------|---------|---------|
| `aws iam put-user-policy` | Create/update user inline policy | `aws iam put-user-policy --user-name alice --policy-name custom --policy-document file://policy.json` |
| `aws iam list-user-policies` | List user inline policies | `aws iam list-user-policies --user-name alice` |
| `aws iam get-user-policy` | Get inline policy document | `aws iam get-user-policy --user-name alice --policy-name custom` |
| `aws iam delete-user-policy` | Delete inline policy | `aws iam delete-user-policy --user-name alice --policy-name custom` |

## Access Keys

| Command | Purpose | Example |
|---------|---------|---------|
| `aws iam create-access-key` | Generate new access key | `aws iam create-access-key --user-name alice` |
| `aws iam list-access-keys` | List user's access keys | `aws iam list-access-keys --user-name alice` |
| `aws iam update-access-key` | Activate/deactivate key | `aws iam update-access-key --user-name alice --access-key-id AKIA... --status Inactive` |
| `aws iam delete-access-key` | Delete access key | `aws iam delete-access-key --user-name alice --access-key-id AKIA...` |

## Role Management

| Command | Purpose | Example |
|---------|---------|---------|
| `aws iam create-role` | Create role with trust policy | `aws iam create-role --role-name ec2-role --assume-role-policy-document file://trust.json` |
| `aws iam list-roles` | List all roles | `aws iam list-roles` |
| `aws iam get-role` | Get role details | `aws iam get-role --role-name ec2-role` |
| `aws iam delete-role` | Delete role | `aws iam delete-role --role-name ec2-role` |
| `aws iam get-role-policy` | Get role inline policy | `aws iam get-role-policy --role-name ec2-role --policy-name policy-name` |

## Policy Information

| Command | Purpose | Example |
|---------|---------|---------|
| `aws iam list-policies` | List all policies | `aws iam list-policies --scope AWS` |
| `aws iam get-policy` | Get policy metadata | `aws iam get-policy --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess` |
| `aws iam get-policy-version` | Get policy document | `aws iam get-policy-version --policy-arn ARN --version-id v4` |
| `aws iam create-policy` | Create custom managed policy | `aws iam create-policy --policy-name custom --policy-document file://policy.json` |

## Policy Document Structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": ["arn:aws:s3:::bucket-name", "arn:aws:s3:::bucket-name/*"]
    }
  ]
}
```

## Trust Policy (for Roles)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {"Service": "ec2.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Common AWS Managed Policies

| Policy Name | What It Allows |
|-------------|-------|
| `AdministratorAccess` | Everything (use for testing only!) |
| `ReadOnlyAccess` | View all resources (no modifications) |
| `AmazonS3FullAccess` | All S3 operations |
| `AmazonS3ReadOnlyAccess` | S3 read-only (GetObject, ListBucket) |
| `AmazonEC2FullAccess` | All EC2 operations |
| `AmazonEC2ReadOnlyAccess` | EC2 read-only (Describe) |
| `PowerUserAccess` | Everything except user/group management |
| `IAMReadOnlyAccess` | View IAM without modification |

## ARN Format

```
arn:aws:iam::ACCOUNT-ID:user/USERNAME
arn:aws:iam::ACCOUNT-ID:group/GROUPNAME
arn:aws:iam::ACCOUNT-ID:role/ROLENAME
arn:aws:iam::aws:policy/PolicyName          (AWS managed)
arn:aws:iam::ACCOUNT-ID:policy/PolicyName   (Customer managed)
arn:aws:s3:::bucket-name
arn:aws:s3:::bucket-name/*
arn:aws:ec2:region:account-id:instance/instance-id
```

## Security Best Practices

| Practice | Command/Action |
|----------|--------|
| Rotate access keys | Create new key, update applications, delete old |
| Enable MFA | Use AWS Console (CLI doesn't fully support) |
| Use roles not users for services | Create role for EC2, Lambda, etc. |
| Apply least privilege | Grant only needed actions and resources |
| Use groups for users | Easier to manage permissions |
| Audit regularly | `aws iam get-credential-report` |
| Delete inactive keys | `aws iam list-access-keys` then delete |

## Troubleshooting

| Error | Cause | Solution |
|-------|-------|----------|
| "is not authorized" | Missing permission | Check attached policies and resource ARN |
| "AccessDenied" | No Allow statement | Add policy with required Action and Resource |
| Policy not working | Syntax error | Validate JSON and check conditions |
| Can't delete user | User has resources | Delete access keys, remove from groups first |
| Can't delete group | Group not empty | Remove all users first |

## Key Terms

| Term | Meaning |
|------|---------|
| **Principal** | AWS user, role, or service making request |
| **Action** | Specific API call (e.g., s3:GetObject) |
| **Resource** | AWS resource (specified by ARN) |
| **Effect** | Allow or Deny |
| **Condition** | Optional requirement (IP, time, etc.) |
| **Assume** | Take on a role's permissions temporarily |
| **Managed Policy** | Standalone policy reusable across identities |
| **Inline Policy** | Policy directly attached to one identity |

## CLI Profile Management

```bash
# Configure profile
aws configure --profile PROFILE-NAME

# List profiles
aws configure list

# Use profile in command
aws s3 ls --profile PROFILE-NAME

# Set default profile
export AWS_PROFILE=PROFILE-NAME
```

---

**Quick Start:**
1. `aws iam create-user --user-name NAME` - Create user
2. `aws iam create-group --group-name GROUP` - Create group
3. `aws iam add-user-to-group ...` - Add user to group
4. `aws iam attach-group-policy ...` - Grant permissions
5. `aws iam create-access-key --user-name NAME` - Create credentials
6. `aws configure --profile NAME` - Set up CLI profile

**Next Module:** [02-networking-vpc](../02-networking-vpc/README.md)
