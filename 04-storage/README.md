# Module 4: Storage

Master AWS storage services: S3 for object storage, EBS for block storage, and EFS for file storage.

## What You'll Learn

- ✅ Create and manage S3 buckets
- ✅ Upload, download, and manage S3 objects
- ✅ Configure S3 bucket policies and access control
- ✅ Enable versioning and lifecycle policies
- ✅ Create and attach EBS volumes to EC2
- ✅ Create EBS snapshots for backups
- ✅ Understand storage classes and cost optimization

## Prerequisites

- Completed Module 3: Compute - EC2
- AWS CLI configured and working
- Understanding of file systems and storage concepts
- EC2 instance running (for EBS exercises)

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| **S3** | Object storage (files, images, backups) - unlimited scale |
| **Bucket** | Container for S3 objects, must have unique name globally |
| **Object** | File stored in S3 with key (path/name) |
| **EBS** | Block storage (volumes), attach to EC2 instances |
| **Snapshot** | Point-in-time backup of EBS volume |
| **Versioning** | Keep multiple versions of objects (rollback capability) |
| **Lifecycle** | Automatic policy to move/delete objects based on age |

## Hands-on Lab: S3 Bucket Creation and Object Management

### Step 1: Create S3 Bucket

```bash
# Create bucket with unique name
aws s3 mb s3://my-lab-bucket-$(date +%s)

# Output:
# make_bucket: my-lab-bucket-1705326600

export BUCKET_NAME="my-lab-bucket-1705326600"

# Verify creation
aws s3 ls

# Output:
# 2024-01-15 10:30:00 my-lab-bucket-1705326600
```

### Step 2: Upload Objects to Bucket

```bash
# Create test files
echo "Hello from S3" > test.txt
echo "DevOps is fun" > devops.txt

# Upload files
aws s3 cp test.txt s3://$BUCKET_NAME/
aws s3 cp devops.txt s3://$BUCKET_NAME/documents/

# Output:
# upload: ./test.txt to s3://my-lab-bucket-1705326600/test.txt
# upload: ./devops.txt to s3://my-lab-bucket-1705326600/documents/devops.txt
```

### Step 3: List Objects in Bucket

```bash
# List all objects
aws s3 ls s3://$BUCKET_NAME/ --recursive

# Output:
# 2024-01-15 10:35:00         13 test.txt
# 2024-01-15 10:35:30         14 documents/devops.txt
```

### Step 4: Download Objects

```bash
# Download file
aws s3 cp s3://$BUCKET_NAME/test.txt ./downloaded-test.txt

# Output:
# download: s3://my-lab-bucket-1705326600/test.txt to ./downloaded-test.txt

# Verify content
cat ./downloaded-test.txt
# Output: Hello from S3
```

### Step 5: Enable Versioning

```bash
# Enable versioning on bucket
aws s3api put-bucket-versioning --bucket $BUCKET_NAME \
  --versioning-configuration Status=Enabled

# Check versioning status
aws s3api get-bucket-versioning --bucket $BUCKET_NAME

# Output:
# {
#     "Status": "Enabled"
# }
```

### Step 6: Modify and Upload Object

```bash
# Modify file
echo "Updated content" > test.txt

# Re-upload (creates new version)
aws s3 cp test.txt s3://$BUCKET_NAME/

# List all versions
aws s3api list-object-versions --bucket $BUCKET_NAME

# Output shows Version IDs for each version
```

### Step 7: Configure Bucket Policy (Make Public - Optional)

```bash
# Create bucket policy allowing public read
cat > bucket-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::BUCKET_NAME/*"
    }
  ]
}
EOF

# Replace BUCKET_NAME with your actual bucket
sed -i "s/BUCKET_NAME/$BUCKET_NAME/g" bucket-policy.json

# Apply policy
aws s3api put-bucket-policy --bucket $BUCKET_NAME \
  --policy file://bucket-policy.json

# Note: This makes objects public - use carefully in production!
```

### Step 8: Cleanup

```bash
# List all objects
aws s3 ls s3://$BUCKET_NAME/ --recursive

# Delete all objects (required before deleting bucket)
aws s3 rm s3://$BUCKET_NAME/ --recursive

# Delete bucket
aws s3 rb s3://$BUCKET_NAME/

# Verify deletion
aws s3 ls
```

## Validation Checklist

- [ ] S3 bucket created successfully
- [ ] Objects uploaded to bucket
- [ ] Can list bucket contents via CLI
- [ ] Can download objects
- [ ] Versioning enabled
- [ ] Multiple versions exist after re-upload
- [ ] Bucket deleted cleanly

## Cleanup

```bash
# Delete all versions (if versioning enabled)
aws s3api list-object-versions --bucket $BUCKET_NAME \
  --output=json --query='Versions[*].[Key,VersionId]' \
  | jq -r '.[] | "--key \(.[0]) --version-id \(.[1])"' \
  | xargs -I {} aws s3api delete-object --bucket $BUCKET_NAME {}

# Empty bucket
aws s3 rm s3://$BUCKET_NAME/ --recursive

# Delete bucket
aws s3 rb s3://$BUCKET_NAME/
```

## Common Mistakes

| Mistake | Solution |
|---------|----------|
| Bucket name not unique | S3 bucket names are globally unique, add timestamp or random suffix |
| "Access Denied" on public access | Check bucket policy or object ACL |
| Can't delete bucket | Objects must be deleted first, or use `--force` with s3 rm |
| Objects not visible | Check if versioning/encryption is preventing listing |
| High storage costs | Use Lifecycle policies to move old objects to Glacier |

## Troubleshooting

### Issue: "BucketAlreadyExists"
```bash
# Bucket name already taken globally
# Solution: Use different bucket name with unique suffix
aws s3 mb s3://my-unique-bucket-$(date +%s%N)
```

### Issue: "AccessDenied" when listing bucket
```bash
# Check bucket policy
aws s3api get-bucket-policy --bucket $BUCKET_NAME

# Check your IAM permissions
aws iam list-user-policies --user-name USERNAME
```

### Issue: Objects not deleted when using "rm"
```bash
# Use --recursive flag
aws s3 rm s3://$BUCKET_NAME/ --recursive

# Or use more forceful approach
aws s3api delete-object --bucket $BUCKET_NAME --key object-key
```

## Next Steps

- ✅ **Advanced S3:** Lifecycle policies, replication, CloudFront
- ✅ **EBS:** Create volumes, snapshots, restore from snapshots
- ✅ **Module 5:** Containers - ECR and ECS
- ✅ **Module 6:** Databases - RDS and DynamoDB

---

**Estimated Time:** 45 minutes  
**Difficulty Level:** Beginner → Intermediate  
**Cost Estimate:** Free tier eligible (5GB storage free)
