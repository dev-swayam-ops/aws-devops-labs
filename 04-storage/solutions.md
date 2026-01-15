# Solutions: Storage

Complete solutions for all storage exercises.

## Exercise 1: S3 Bucket Creation

**Solution:**

```bash
# Create bucket with timestamp for uniqueness
BUCKET_NAME="my-bucket-$(date +%s)"
aws s3 mb s3://$BUCKET_NAME

# Output:
# make_bucket: my-bucket-1705326600

# Verify creation
aws s3 ls

# Output:
# 2024-01-15 10:30:00 my-bucket-1705326600

# Get bucket details
aws s3api head-bucket --bucket $BUCKET_NAME
aws s3api get-bucket-location --bucket $BUCKET_NAME

# Output shows region: us-east-1
```

**Explanation:**  
S3 bucket names are globally unique. Must be lowercase, no underscores. Timestamps ensure uniqueness.

---

## Exercise 2: Upload and Download Objects

**Solution:**

```bash
# Create test files
echo "File 1 content" > file1.txt
echo "File 2 content" > file2.txt
echo "File 3 content" > file3.txt

# Upload files
aws s3 cp file1.txt s3://$BUCKET_NAME/
aws s3 cp file2.txt s3://$BUCKET_NAME/
aws s3 cp file3.txt s3://$BUCKET_NAME/

# Output:
# upload: ./file1.txt to s3://my-bucket-1705326600/file1.txt

# List objects
aws s3 ls s3://$BUCKET_NAME/

# Output:
# 2024-01-15 10:35:00         14 file1.txt
# 2024-01-15 10:35:10         14 file2.txt

# Download to different name
aws s3 cp s3://$BUCKET_NAME/file1.txt ./downloaded-file1.txt

# Verify content
diff file1.txt downloaded-file1.txt
# No output = files match
```

**Explanation:**  
`s3 cp` is same as Unix `cp`. Use for simple file transfer. `--recursive` for directories.

---

## Exercise 3: S3 Folder Structure

**Solution:**

```bash
# Upload to folders (prefixes)
aws s3 cp document.pdf s3://$BUCKET_NAME/documents/
aws s3 cp image.jpg s3://$BUCKET_NAME/images/
aws s3 cp app.log s3://$BUCKET_NAME/logs/

# List specific folder
aws s3 ls s3://$BUCKET_NAME/documents/

# Output:
# 2024-01-15 10:35:00    12345 document.pdf

# List all with recursive
aws s3 ls s3://$BUCKET_NAME/ --recursive

# Output shows all files with paths

# Download from folder
aws s3 cp s3://$BUCKET_NAME/documents/document.pdf ./

# Delete folder contents
aws s3 rm s3://$BUCKET_NAME/logs/ --recursive

# Verify deletion
aws s3 ls s3://$BUCKET_NAME/logs/
# (empty listing)
```

**Explanation:**  
S3 doesn't have real folders - just object keys with "/" in name. "documents/file.txt" is key with prefix "documents/".

---

## Exercise 4: Enable Versioning

**Solution:**

```bash
# Enable versioning
aws s3api put-bucket-versioning --bucket $BUCKET_NAME \
  --versioning-configuration Status=Enabled

# Check status
aws s3api get-bucket-versioning --bucket $BUCKET_NAME

# Output:
# {
#     "Status": "Enabled"
# }

# Upload file v1
echo "Version 1" > test.txt
aws s3 cp test.txt s3://$BUCKET_NAME/

# Upload v2
echo "Version 2" > test.txt
aws s3 cp test.txt s3://$BUCKET_NAME/

# List all versions
aws s3api list-object-versions --bucket $BUCKET_NAME

# Output shows Version IDs for each version

# Get version ID from output
VERSION_ID_1="abc123def456..."
VERSION_ID_2="xyz789uvw012..."

# Download specific version
aws s3api get-object --bucket $BUCKET_NAME --key test.txt \
  --version-id $VERSION_ID_1 ./test-v1.txt

# Verify content
cat test-v1.txt
# Output: Version 1

# Suspend versioning
aws s3api put-bucket-versioning --bucket $BUCKET_NAME \
  --versioning-configuration Status=Suspended
```

**Explanation:**  
Versioning keeps all versions. Delete creates "delete marker" (not permanent). Requires manual deletion of versions.

---

## Exercise 5: S3 Bucket Policies

**Solution:**

```bash
# Create policy for specific user
cat > bucket-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:user/alice"
      },
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::BUCKET_NAME",
        "arn:aws:s3:::BUCKET_NAME/*"
      ]
    }
  ]
}
EOF

# Replace bucket name
sed -i "s/BUCKET_NAME/$BUCKET_NAME/g" bucket-policy.json

# Apply policy
aws s3api put-bucket-policy --bucket $BUCKET_NAME \
  --policy file://bucket-policy.json

# Retrieve policy
aws s3api get-bucket-policy --bucket $BUCKET_NAME

# Block public access
aws s3api put-public-access-block --bucket $BUCKET_NAME \
  --public-access-block-configuration \
  "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# Deny all actions policy
cat > deny-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::BUCKET_NAME",
        "arn:aws:s3:::BUCKET_NAME/*"
      ]
    }
  ]
}
EOF

# Apply deny policy
aws s3api put-bucket-policy --bucket $BUCKET_NAME \
  --policy file://deny-policy.json
```

**Explanation:**  
Bucket policies control access. Principal = who (AWS users, accounts, services). Action = what (s3:GetObject, s3:PutObject).

---

## Exercise 6: Lifecycle Policies

**Solution:**

```bash
# Create lifecycle policy
cat > lifecycle.json << 'EOF'
{
  "Rules": [
    {
      "ID": "DeleteAfter30Days",
      "Status": "Enabled",
      "Expiration": {
        "Days": 30
      }
    },
    {
      "ID": "ArchiveAfter90Days",
      "Status": "Enabled",
      "Transitions": [
        {
          "Days": 90,
          "StorageClass": "GLACIER"
        }
      ]
    }
  ]
}
EOF

# Apply policy
aws s3api put-bucket-lifecycle-configuration --bucket $BUCKET_NAME \
  --lifecycle-configuration file://lifecycle.json

# Retrieve policy
aws s3api get-bucket-lifecycle-configuration --bucket $BUCKET_NAME

# Output shows rules with Days and StorageClass

# Modify policy (add prefix filter)
cat > lifecycle-filtered.json << 'EOF'
{
  "Rules": [
    {
      "ID": "DeleteLogsAfter7Days",
      "Status": "Enabled",
      "Filter": {
        "Prefix": "logs/"
      },
      "Expiration": {
        "Days": 7
      }
    }
  ]
}
EOF
```

**Explanation:**  
Lifecycle rules automate object management. Expiration = delete. Transition = move to cheaper storage (Glacier, DeepArchive).

---

## Exercise 7: S3 Object Tags

**Solution:**

```bash
# Upload with tags
aws s3api put-object --bucket $BUCKET_NAME --key myfile.txt \
  --body myfile.txt \
  --tagging 'TagSet=[{Key=Environment,Value=Dev},{Key=Project,Value=Test}]'

# Upload without tags
echo "Untagged" > untagged.txt
aws s3 cp untagged.txt s3://$BUCKET_NAME/

# Add tags to existing object
aws s3api put-object-tagging --bucket $BUCKET_NAME --key untagged.txt \
  --tagging 'TagSet=[{Key=Environment,Value=Prod}]'

# Get object tags
aws s3api get-object-tagging --bucket $BUCKET_NAME --key myfile.txt

# Output:
# {
#     "TagSet": [
#         {"Key": "Environment", "Value": "Dev"},
#         {"Key": "Project", "Value": "Test"}
#     ]
# }

# Create lifecycle rule based on tags
cat > lifecycle-tags.json << 'EOF'
{
  "Rules": [
    {
      "ID": "DeleteDevAfter30Days",
      "Status": "Enabled",
      "Filter": {
        "Tags": [
          {
            "Key": "Environment",
            "Value": "Dev"
          }
        ]
      },
      "Expiration": {
        "Days": 30
      }
    }
  ]
}
EOF

# Apply tag-based lifecycle
aws s3api put-bucket-lifecycle-configuration --bucket $BUCKET_NAME \
  --lifecycle-configuration file://lifecycle-tags.json
```

**Explanation:**  
Tags enable automation and cost tracking. Lifecycle rules can target specific tags (e.g., auto-delete Dev objects).

---

## Exercise 8: S3 Encryption

**Solution:**

```bash
# Enable default encryption (SSE-S3)
aws s3api put-bucket-encryption --bucket $BUCKET_NAME \
  --server-side-encryption-configuration '{
    "Rules": [
      {
        "ApplyServerSideEncryptionByDefault": {
          "SSEAlgorithm": "AES256"
        }
      }
    ]
  }'

# Verify encryption
aws s3api get-bucket-encryption --bucket $BUCKET_NAME

# Upload object (auto-encrypted)
aws s3 cp test.txt s3://$BUCKET_NAME/

# Check object encryption
aws s3api head-object --bucket $BUCKET_NAME --key test.txt

# Output shows ServerSideEncryption: AES256

# Specify encryption on upload
aws s3api put-object --bucket $BUCKET_NAME --key secure.txt \
  --body test.txt \
  --server-side-encryption AES256

# KMS encryption
aws s3api put-bucket-encryption --bucket $BUCKET_NAME \
  --server-side-encryption-configuration '{
    "Rules": [
      {
        "ApplyServerSideEncryptionByDefault": {
          "SSEAlgorithm": "aws:kms",
          "KMSMasterKeyID": "arn:aws:kms:us-east-1:123456789012:key/12345678-1234-1234-1234-123456789012"
        }
      }
    ]
  }'
```

**Explanation:**  
SSE-S3 = AWS managed encryption. SSE-KMS = customer managed keys (more control, costs extra). All objects encrypted in transit and at rest.

---

## Exercise 9: Cross-Region Replication

**Solution:**

```bash
# Enable versioning on source bucket
aws s3api put-bucket-versioning --bucket $BUCKET_NAME \
  --versioning-configuration Status=Enabled

# Create destination bucket in different region
DEST_BUCKET="my-backup-$(date +%s)"
aws s3api create-bucket --bucket $DEST_BUCKET \
  --region us-west-2 \
  --create-bucket-configuration LocationConstraint=us-west-2

# Enable versioning on destination
aws s3api put-bucket-versioning --bucket $DEST_BUCKET \
  --versioning-configuration Status=Enabled

# Create replication rule
cat > replication.json << 'EOF'
{
  "Role": "arn:aws:iam::123456789012:role/s3-replication",
  "Rules": [
    {
      "Status": "Enabled",
      "Priority": 1,
      "Filter": {"Prefix": ""},
      "Destination": {
        "Bucket": "arn:aws:s3:::DEST_BUCKET",
        "ReplicationTime": {
          "Status": "Enabled",
          "Time": {
            "Minutes": 15
          }
        }
      }
    }
  ]
}
EOF

# Note: Requires IAM role for replication
# Set up role first via console or IAM CLI

# Apply replication
aws s3api put-bucket-replication --bucket $BUCKET_NAME \
  --replication-configuration file://replication.json

# Upload object
echo "Replicate me" > replicate.txt
aws s3 cp replicate.txt s3://$BUCKET_NAME/

# Verify in destination (wait 15 minutes)
aws s3 ls s3://$DEST_BUCKET/
```

**Explanation:**  
CRR = Cross-Region Replication. Requires IAM role and versioning. Useful for compliance, disaster recovery, reduced latency.

---

## Exercise 10: S3 Performance and Optimization

**Solution:**

```bash
# Check request rate limits (no command, research)
# S3 now supports high request rates (3,500 PUT/POST/DELETE per second)
# Pre-2024: 100 requests per second per key

# Multipart upload for large files
# Create large file
dd if=/dev/zero of=largefile.bin bs=1M count=100

# Upload with multipart
aws s3 cp largefile.bin s3://$BUCKET_NAME/ \
  --sse AES256

# List in-progress uploads
aws s3api list-multipart-uploads --bucket $BUCKET_NAME

# CloudFront setup (console or CLI)
# aws cloudfront create-distribution ...

# Transfer Acceleration
aws s3api put-bucket-accelerate-configuration --bucket $BUCKET_NAME \
  --accelerate-configuration Status=Enabled

# Test acceleration endpoint
# Use: bucket-name.s3-accelerate.amazonaws.com

# Monitor metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/S3 \
  --metric-name NumberOfObjects \
  --dimensions Name=BucketName,Value=$BUCKET_NAME Name=StorageType,Value=AllStorageTypes \
  --start-time $(date -u -d '1 day ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 86400

# Cost estimation: https://calculator.aws/
```

**Explanation:**  
S3 automatically optimizes for high request rates. Multipart for large files improves reliability. Transfer Acceleration uses CloudFront edge locations.

---

**Summary:**  
You now understand S3 objects, versioning, policies, and optimization. Ready for containers and databases!
