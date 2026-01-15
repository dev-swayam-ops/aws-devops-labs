# Exercises: Storage

Master AWS storage by completing these practical exercises.

## Exercise 1: S3 Bucket Creation
**Difficulty:** ⭐ Easy

Create your first S3 bucket.

**Tasks:**
1. Create bucket with unique name (add timestamp)
2. Verify bucket creation
3. List all buckets
4. Get bucket details (region, creation date)
5. Understand bucket naming rules (lowercase, no underscores)

**Success Criteria:** Bucket created and visible in listing

---

## Exercise 2: Upload and Download Objects
**Difficulty:** ⭐ Easy

Manage files in S3.

**Tasks:**
1. Create 3 test files locally
2. Upload files to bucket (flat structure)
3. List all objects
4. Download one object to different name
5. Verify downloaded content matches original

**Success Criteria:** Can upload and download objects successfully

---

## Exercise 3: S3 Folder Structure
**Difficulty:** ⭐⭐ Medium

Organize objects with prefixes.

**Tasks:**
1. Create folder structure: documents/, images/, logs/
2. Upload files to each folder
3. List specific folder: `aws s3 ls s3://bucket/documents/`
4. Download from nested folder
5. Delete specific folder contents

**Success Criteria:** Can organize and manage objects in folders

---

## Exercise 4: Enable Versioning
**Difficulty:** ⭐⭐ Medium

Implement version control in S3.

**Tasks:**
1. Enable versioning on bucket
2. Upload file v1
3. Modify and upload v2
4. List all versions
5. Retrieve specific version ID
6. Restore previous version
7. Disable versioning (Suspended state)

**Success Criteria:** Can manage multiple versions

---

## Exercise 5: S3 Bucket Policies
**Difficulty:** ⭐⭐ Medium

Control access to bucket.

**Tasks:**
1. Create bucket policy allowing specific IAM user
2. Apply policy to bucket
3. Retrieve current policy
4. Block public access (intentionally)
5. Modify policy to deny all actions
6. Test denied access

**Success Criteria:** Understand bucket policies and ACLs

---

## Exercise 6: Lifecycle Policies
**Difficulty:** ⭐⭐ Medium

Automate object management.

**Tasks:**
1. Create lifecycle policy: delete objects after 30 days
2. Apply policy to bucket
3. Get policy details
4. Modify policy: archive to Glacier after 90 days
5. Test with older objects

**Success Criteria:** Can create and manage lifecycle policies

---

## Exercise 7: S3 Object Tags
**Difficulty:** ⭐⭐ Medium

Tag objects for organization.

**Tasks:**
1. Upload object with tags (Environment=Dev, Project=Test)
2. Upload object without tags
3. Add tags to existing object
4. List objects and retrieve tags
5. Create lifecycle rule based on tags
6. Delete objects with specific tag value

**Success Criteria:** Can tag and filter objects

---

## Exercise 8: S3 Encryption
**Difficulty:** ⭐⭐ Medium

Secure objects with encryption.

**Tasks:**
1. Enable default encryption on bucket (SSE-S3)
2. Upload object (auto-encrypted)
3. Check object encryption settings
4. Specify encryption on upload
5. Understand KMS encryption option

**Success Criteria:** Objects encrypted at rest

---

## Exercise 9: Cross-Region Replication (Optional)
**Difficulty:** ⭐⭐ Medium

Backup data to another region.

**Tasks:**
1. Create second bucket in different region
2. Enable versioning on source
3. Set up replication rule
4. Upload object to source
5. Verify replication to destination
6. Delete source object
7. Verify delete marker replicated

**Success Criteria:** Objects automatically replicated

---

## Exercise 10: S3 Performance and Optimization
**Difficulty:** ⭐⭐ Medium

Optimize S3 usage.

**Tasks:**
1. Understand S3 Request Rate (RPS limits)
2. Use multipart upload for large files
3. Enable CloudFront CDN for faster access
4. Configure Transfer Acceleration
5. Monitor S3 metrics in CloudWatch
6. Estimate costs using calculator

**Success Criteria:** Understand S3 optimization techniques

---

**Estimated Time:** 90 minutes  
**Difficulty Range:** Easy → Medium  
**Skills Tested:** Bucket management, objects, versioning, policies, optimization
