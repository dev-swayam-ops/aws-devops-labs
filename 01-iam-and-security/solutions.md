# Solutions: IAM and Security

Solutions and explanations for all IAM and Security exercises.

## Exercise 1: User Creation and Listing

**Solution:**

```bash
# Create three users
aws iam create-user --user-name alice
aws iam create-user --user-name bob
aws iam create-user --user-name charlie

# List all users
aws iam list-users

# Output:
# {
#     "Users": [
#         {
#             "UserName": "alice",
#             "Arn": "arn:aws:iam::123456789012:user/alice",
#             "CreateDate": "2024-01-15T10:30:00+00:00"
#         },
#         ...
#     ]
# }
```

```bash
# Get specific user details
aws iam get-user --user-name alice

# Output shows:
# - UserName: alice
# - Arn: full resource identifier
# - CreateDate: timestamp when user was created
```

**Explanation:**  
Each IAM user has a unique ARN (Amazon Resource Name) in format: `arn:aws:iam::ACCOUNT-ID:user/USERNAME`. The CreateDate shows when the user was created.

---

## Exercise 2: Group Management

**Solution:**

```bash
# Create groups
aws iam create-group --group-name developers
aws iam create-group --group-name qa-team
aws iam create-group --group-name admins

# List all groups
aws iam list-groups

# Add users to groups
aws iam add-user-to-group --group-name developers --user-name alice
aws iam add-user-to-group --group-name qa-team --user-name bob
aws iam add-user-to-group --group-name admins --user-name charlie

# List members of developers group
aws iam get-group --group-name developers

# Output:
# {
#     "Users": [
#         {"UserName": "alice", ...}
#     ],
#     "Group": {
#         "GroupName": "developers",
#         "Arn": "arn:aws:iam::123456789012:group/developers"
#     }
# }
```

```bash
# Get group details
aws iam get-group --group-name developers
aws iam get-group --group-name qa-team
aws iam get-group --group-name admins
```

**Explanation:**  
Groups simplify permission management. Instead of assigning policies to each user individually, you assign policies to groups. Users inherit permissions from their groups automatically.

---

## Exercise 3: Attach AWS Managed Policies

**Solution:**

```bash
# Attach managed policies to groups
aws iam attach-group-policy \
  --group-name developers \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

aws iam attach-group-policy \
  --group-name qa-team \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess

aws iam attach-group-policy \
  --group-name admins \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
```

```bash
# List attached policies for developers group
aws iam list-attached-group-policies --group-name developers

# Output:
# {
#     "AttachedPolicies": [
#         {
#             "PolicyName": "AmazonS3ReadOnlyAccess",
#             "PolicyArn": "arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess"
#         }
#     ]
# }
```

```bash
# View policy document
aws iam get-policy \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Get specific version (contains actual permissions)
aws iam get-policy-version \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess \
  --version-id v4
```

**Explanation:**  
AWS managed policies are pre-built by AWS. They're great for common use cases and automatically updated when services add new features. The ARN format for AWS managed policies is `arn:aws:iam::aws:policy/PolicyName`.

---

## Exercise 4: Generate Access Keys

**Solution:**

```bash
# Create access keys for alice
aws iam create-access-key --user-name alice

# Output:
# {
#     "AccessKey": {
#         "UserName": "alice",
#         "AccessKeyId": "AKIAIOSFODNN7EXAMPLE",
#         "SecretAccessKey": "wJalrXUtnFEMI/K7MDENG/bPxRfCgEXAMPLEKEY",
#         "Status": "Active",
#         "CreateDate": "2024-01-15T10:35:00+00:00"
#     }
# }
```

```bash
# Create access keys for bob
aws iam create-access-key --user-name bob

# List all access keys for alice
aws iam list-access-keys --user-name alice

# Output shows all keys including Status (Active/Inactive)
```

```bash
# List keys for bob
aws iam list-access-keys --user-name bob

# Output shows created keys with timestamps
```

**Explanation:**  
Access keys consist of two parts:
- **Access Key ID:** Public identifier (like username)
- **Secret Access Key:** Password-like (keep secret, never commit to Git!)

Each user can have max 2 active access keys (for rotation without downtime).

---

## Exercise 5: Create and Test AWS CLI Profiles

**Solution:**

```bash
# Configure alice's profile
aws configure --profile alice-dev
# Prompts:
# AWS Access Key ID: AKIAIOSFODNN7EXAMPLE
# AWS Secret Access Key: wJalrXUtnFEMI/K7MDENG/bPxRfCgEXAMPLEKEY
# Default region: us-east-1
# Output format: json

# Configure bob's profile
aws configure --profile bob-qa
# Repeat with bob's access keys
```

```bash
# Test alice's permissions (has S3ReadOnlyAccess)
aws s3 ls --profile alice-dev
# Output: Lists S3 buckets (works!)

# Test bob's permissions (has EC2ReadOnlyAccess)
aws ec2 describe-instances --profile bob-qa
# Output: Lists EC2 instances (works!)
```

```bash
# Alice tries S3 - works
aws s3 ls --profile alice-dev
# Success

# Bob tries S3 - fails (no permission)
aws s3 ls --profile bob-qa
# Output: An error occurred (AccessDenied) when calling the ListBuckets operation
```

**Explanation:**  
Profiles allow multiple AWS identities on same machine. The `--profile` flag selects which credentials to use. This demonstrates that permissions are enforced by AWS - bob can't access S3 even though he has AWS CLI configured.

---

## Exercise 6: Inline vs Managed Policies

**Solution:**

```bash
# Check managed policies on developers group
aws iam list-attached-group-policies --group-name developers

# Output shows: AmazonS3ReadOnlyAccess (managed policy)
```

```bash
# Create inline policy for alice (limited S3 access)
# First, create policy document
cat > s3-limited-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ]
    }
  ]
}
EOF
```

```bash
# Put inline policy on alice
aws iam put-user-policy \
  --user-name alice \
  --policy-name s3-limited-access \
  --policy-document file://s3-limited-policy.json
```

```bash
# List inline policies for alice
aws iam list-user-policies --user-name alice

# Output:
# {
#     "PolicyNames": ["s3-limited-access"]
# }
```

```bash
# Get inline policy document
aws iam get-user-policy \
  --user-name alice \
  --policy-name s3-limited-access

# Output shows the JSON policy document
```

**Explanation:**  
- **Managed Policies:** Standalone, reusable across users/groups/roles, AWS-maintained versions
- **Inline Policies:** Directly attached to one identity, deleted when identity deleted, custom or modified policies
- Use managed policies for standard permissions; use inline for special cases

---

## Exercise 7: Access Key Rotation

**Solution:**

```bash
# List current access keys for alice
aws iam list-access-keys --user-name alice

# Output shows old key (let's say AKIAIOSFODNN7EXAMPLE)
```

```bash
# Create new access key
aws iam create-access-key --user-name alice

# Output:
# {
#     "AccessKey": {
#         "AccessKeyId": "AKIAI234567890XAMPLE",
#         "SecretAccessKey": "wJalr...(new secret)...",
#         "Status": "Active"
#     }
# }
```

```bash
# Update alice's CLI profile with new key
aws configure --profile alice-dev
# Enter new Access Key ID and Secret

# Verify new key works
aws sts get-caller-identity --profile alice-dev

# Output should show alice successfully authenticated
```

```bash
# Update old key status to Inactive
aws iam update-access-key \
  --user-name alice \
  --access-key-id AKIAIOSFODNN7EXAMPLE \
  --status Inactive

# Delete old access key
aws iam delete-access-key \
  --user-name alice \
  --access-key-id AKIAIOSFODNN7EXAMPLE

# Verify only new key remains
aws iam list-access-keys --user-name alice
```

**Explanation:**  
Access key rotation is a security best practice:
1. Create new key
2. Update applications/profiles to use new key
3. Deactivate old key
4. Delete old key after verification

This prevents key leaks from causing permanent damage since you regularly replace them.

---

## Exercise 8: Get User Information

**Solution:**

```bash
# Get full user details
aws iam get-user --user-name bob

# Output:
# {
#     "User": {
#         "UserName": "bob",
#         "UserId": "AIDAI23K7SQXXXXXX",
#         "Arn": "arn:aws:iam::123456789012:user/bob",
#         "CreateDate": "2024-01-15T10:30:00+00:00"
#     }
# }
```

```bash
# List all groups bob belongs to
aws iam list-groups-for-user --user-name bob

# Output:
# {
#     "Groups": [
#         {
#             "GroupName": "qa-team",
#             "Arn": "arn:aws:iam::123456789012:group/qa-team"
#         }
#     ]
# }
```

```bash
# List attached policies for bob (via group membership)
aws iam list-attached-group-policies --group-name qa-team

# Output shows: AmazonEC2ReadOnlyAccess
```

```bash
# Get policy document for EC2ReadOnlyAccess
aws iam get-policy-version \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess \
  --version-id v12

# Output shows JSON with all allowed EC2 actions
```

```bash
# List inline policies for bob (usually none if using groups)
aws iam list-user-policies --user-name bob

# Output:
# {
#     "PolicyNames": []
# }
```

```bash
# Check access key age
aws iam list-access-keys --user-name bob

# Output shows CreateDate for each key
```

**Explanation:**  
To get complete picture of user permissions, you need to:
1. List groups user belongs to
2. List policies attached to those groups
3. List inline policies on user
4. Combine all permissions together

---

## Exercise 9: Create Role and Trust Relationship

**Solution:**

```bash
# Create trust policy document (who can assume this role)
cat > trust-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
```

```bash
# Create role with trust policy
aws iam create-role \
  --role-name ec2-admin-role \
  --assume-role-policy-document file://trust-policy.json

# Output:
# {
#     "Role": {
#         "RoleName": "ec2-admin-role",
#         "Arn": "arn:aws:iam::123456789012:role/ec2-admin-role",
#         "AssumeRolePolicyDocument": {...}
#     }
# }
```

```bash
# Attach AdministratorAccess policy to role
aws iam attach-role-policy \
  --role-name ec2-admin-role \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
```

```bash
# List all roles
aws iam list-roles

# Output shows ec2-admin-role and other roles
```

```bash
# Get role details
aws iam get-role --role-name ec2-admin-role

# Output shows RoleName, Arn, AssumeRolePolicyDocument (trust policy)
```

**Explanation:**  
**Roles vs Users:**
- **Users:** Long-term credentials, represent people/applications
- **Roles:** Temporary credentials, assume when needed, can be assumed by services or users

Roles have:
- **Trust Policy:** Who can assume the role
- **Permissions Policy:** What actions the role can perform

---

## Exercise 10: Least Privilege Practice

**Solution:**

```bash
# Create user and group
aws iam create-user --user-name intern
aws iam create-group --group-name interns
aws iam add-user-to-group --group-name interns --user-name intern

# Create custom limited policy
cat > intern-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeSecurityGroups"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::company-data"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::company-data/*"
    }
  ]
}
EOF
```

```bash
# Create custom managed policy
aws iam create-policy \
  --policy-name InternLimitedAccess \
  --policy-document file://intern-policy.json
```

```bash
# Attach to interns group
aws iam attach-group-policy \
  --group-name interns \
  --policy-arn arn:aws:iam::123456789012:policy/InternLimitedAccess
```

```bash
# Create access keys and test
aws iam create-access-key --user-name intern
aws configure --profile intern

# Test - this works (allowed)
aws ec2 describe-instances --profile intern

# Test - this fails (no DeleteInstance permission)
aws ec2 terminate-instances --instance-ids i-1234567890abcdef0 --profile intern
# Output: User: arn:aws:iam::123456789012:user/intern is not authorized...

# Test S3 - works
aws s3 ls s3://company-data --profile intern

# Test S3 write - fails (no PutObject permission)
aws s3 cp file.txt s3://company-data/file.txt --profile intern
# Output: AccessDenied
```

**Explanation:**  
Least privilege means:
- Grant only specific actions needed (not *)
- Target specific resources (not *)
- Deny powerful actions like Delete, Terminate, Drop unless necessary
- Review and restrict regularly

Benefits:
- Limits damage if credentials compromised
- Reduces accidental mistakes
- Security compliance requirement

---

## Bonus Challenge: Bucket-Specific S3 Access

**Solution:**

```bash
# Policy allowing access to only specific S3 bucket
cat > s3-bucket-specific.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::my-specific-bucket"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::my-specific-bucket/*"
    }
  ]
}
EOF
```

```bash
# Attach this policy to a user/group
# This user can access ONLY "my-specific-bucket", not other buckets
```

**Key Points:**
- `Resource: "arn:aws:s3:::bucket-name"` - for bucket operations (ListBucket)
- `Resource: "arn:aws:s3:::bucket-name/*"` - for object operations (Get/Put)
- Never use `*` for resource ARN if you want to restrict to one bucket

---

**Summary:**  
You now understand IAM fundamentals: users, groups, roles, policies, and least privilege. Ready for next modules!
