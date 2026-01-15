# Cheatsheet: Storage

Quick reference for S3 and storage commands.

## S3 Bucket Management

| Command | Purpose | Example |
|---------|---------|---------|
| `aws s3 mb` | Create bucket | `aws s3 mb s3://my-bucket-name` |
| `aws s3 ls` | List all buckets | `aws s3 ls` |
| `aws s3 rb` | Delete bucket | `aws s3 rb s3://my-bucket-name` |
| `aws s3api head-bucket` | Check bucket exists | `aws s3api head-bucket --bucket my-bucket` |
| `aws s3api get-bucket-location` | Get bucket region | `aws s3api get-bucket-location --bucket my-bucket` |

## S3 Object Operations

| Command | Purpose | Example |
|---------|---------|---------|
| `aws s3 cp` | Copy file to/from S3 | `aws s3 cp file.txt s3://bucket/` |
| `aws s3 rm` | Delete object | `aws s3 rm s3://bucket/file.txt` |
| `aws s3 ls` | List bucket contents | `aws s3 ls s3://bucket/ --recursive` |
| `aws s3 sync` | Sync directories | `aws s3 sync ./local s3://bucket/` |
| `aws s3api put-object` | Upload with metadata | `aws s3api put-object --bucket bucket --key file.txt --body file.txt` |
| `aws s3api get-object` | Download object | `aws s3api get-object --bucket bucket --key file.txt output.txt` |
| `aws s3api delete-object` | Delete object | `aws s3api delete-object --bucket bucket --key file.txt` |

## S3 Versioning

| Command | Purpose | Example |
|---------|---------|---------|
| `aws s3api put-bucket-versioning` | Enable versioning | `aws s3api put-bucket-versioning --bucket bucket --versioning-configuration Status=Enabled` |
| `aws s3api get-bucket-versioning` | Check status | `aws s3api get-bucket-versioning --bucket bucket` |
| `aws s3api list-object-versions` | List all versions | `aws s3api list-object-versions --bucket bucket` |
| `aws s3api delete-object` | Delete specific version | `aws s3api delete-object --bucket bucket --key file --version-id abc123` |

## S3 Policies & ACLs

| Command | Purpose | Example |
|---------|---------|---------|
| `aws s3api put-bucket-policy` | Set bucket policy | `aws s3api put-bucket-policy --bucket bucket --policy file://policy.json` |
| `aws s3api get-bucket-policy` | Get bucket policy | `aws s3api get-bucket-policy --bucket bucket` |
| `aws s3api put-public-access-block` | Block public access | `aws s3api put-public-access-block --bucket bucket --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true` |
| `aws s3api put-object-acl` | Set object ACL | `aws s3api put-object-acl --bucket bucket --key file.txt --acl public-read` |

## S3 Encryption

| Command | Purpose | Example |
|---------|---------|---------|
| `aws s3api put-bucket-encryption` | Enable encryption | `aws s3api put-bucket-encryption --bucket bucket --server-side-encryption-configuration file://config.json` |
| `aws s3api get-bucket-encryption` | Get encryption config | `aws s3api get-bucket-encryption --bucket bucket` |
| `aws s3api head-object` | Check object encryption | `aws s3api head-object --bucket bucket --key file.txt` |

## S3 Lifecycle & Tagging

| Command | Purpose | Example |
|---------|---------|---------|
| `aws s3api put-bucket-lifecycle-configuration` | Set lifecycle | `aws s3api put-bucket-lifecycle-configuration --bucket bucket --lifecycle-configuration file://config.json` |
| `aws s3api get-bucket-lifecycle-configuration` | Get lifecycle | `aws s3api get-bucket-lifecycle-configuration --bucket bucket` |
| `aws s3api put-object-tagging` | Tag object | `aws s3api put-object-tagging --bucket bucket --key file --tagging TagSet=[{Key=Env,Value=Dev}]` |
| `aws s3api get-object-tagging` | Get object tags | `aws s3api get-object-tagging --bucket bucket --key file` |

## S3 Multipart Upload

| Command | Purpose | Example |
|---------|---------|---------|
| `aws s3api list-multipart-uploads` | List uploads | `aws s3api list-multipart-uploads --bucket bucket` |
| `aws s3api abort-multipart-upload` | Cancel upload | `aws s3api abort-multipart-upload --bucket bucket --key file --upload-id upload-id` |

## S3 Replication

| Command | Purpose | Example |
|---------|---------|---------|
| `aws s3api put-bucket-replication` | Set replication | `aws s3api put-bucket-replication --bucket bucket --replication-configuration file://config.json` |
| `aws s3api get-bucket-replication` | Get replication | `aws s3api get-bucket-replication --bucket bucket` |

## Lifecycle Rule Examples

**Delete after 30 days:**
```json
{
  "Rules": [
    {
      "ID": "DeleteAfter30",
      "Status": "Enabled",
      "Expiration": {"Days": 30}
    }
  ]
}
```

**Archive to Glacier after 90 days:**
```json
{
  "Rules": [
    {
      "ID": "ArchiveAfter90",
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
```

## S3 Storage Classes

| Class | Use Case | Cost |
|-------|----------|------|
| Standard | Frequent access | High |
| Intelligent-Tiering | Unknown patterns | Auto-optimized |
| Standard-IA | Infrequent access | Medium |
| Glacier | Archive (retrieval in hours) | Low |
| Deep Archive | Long-term archive (12+ hours) | Lowest |

## Common Bucket Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::123456789012:user/alice"},
      "Action": "s3:*",
      "Resource": ["arn:aws:s3:::bucket", "arn:aws:s3:::bucket/*"]
    }
  ]
}
```

## Quick Commands

```bash
# Upload with specific content type
aws s3 cp file.txt s3://bucket/ --content-type text/plain

# Download with progress
aws s3 cp s3://bucket/file.txt . --sse AES256

# Sync (two-way)
aws s3 sync ./local s3://bucket/ --delete

# List with size
aws s3 ls s3://bucket/ --recursive --summarize

# Estimate bucket size
aws s3api list-objects-v2 --bucket bucket \
  --query "Contents[].Size" | jq add
```

---

**Next Module:** [05-containers-ecs-and-ecr](../05-containers-ecs-and-ecr/README.md)
