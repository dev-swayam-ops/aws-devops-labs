# Exercises: IAM and Security

Master IAM by completing these practical exercises. Build on what you learned in the Hands-on Lab.

## Exercise 1: User Creation and Listing
**Difficulty:** ⭐ Easy

Create multiple IAM users and list them all.

**Tasks:**
1. Create three users: `alice`, `bob`, `charlie`
2. List all users and note their ARNs
3. Get details of one specific user
4. Find the user creation date

**Success Criteria:** All three users created and can be listed via CLI

---

## Exercise 2: Group Management
**Difficulty:** ⭐ Easy

Create groups and organize users.

**Tasks:**
1. Create groups: `developers`, `qa-team`, `admins`
2. List all groups
3. Add users to groups (alice → developers, bob → qa-team, charlie → admins)
4. List members of each group
5. Get group details including path

**Success Criteria:** Users properly organized in groups

---

## Exercise 3: Attach AWS Managed Policies
**Difficulty:** ⭐⭐ Medium

Grant permissions using AWS pre-built policies.

**Tasks:**
1. Attach `AmazonS3ReadOnlyAccess` to developers group
2. Attach `AmazonEC2ReadOnlyAccess` to qa-team group
3. Attach `AdministratorAccess` to admins group
4. List attached policies for each group
5. Verify by viewing policy details

**Success Criteria:** Policies attached to correct groups

---

## Exercise 4: Generate Access Keys
**Difficulty:** ⭐⭐ Medium

Create credentials for programmatic access.

**Tasks:**
1. Create access keys for `alice` (developer)
2. Note the Access Key ID and Secret
3. Create access keys for `bob` (QA)
4. List all access keys for both users
5. Identify any inactive keys

**Success Criteria:** Access keys created and listed successfully

---

## Exercise 5: Create and Test AWS CLI Profiles
**Difficulty:** ⭐⭐ Medium

Set up profiles for multiple users and test permissions.

**Tasks:**
1. Create profiles: `alice-dev` and `bob-qa` with their access keys
2. Test alice's profile: should work with S3 (has S3ReadOnlyAccess)
3. Test bob's profile: should work with EC2 (has EC2ReadOnlyAccess)
4. Try: `aws s3 ls --profile alice-dev` (should work)
5. Try: `aws s3 ls --profile bob-qa` (should fail - no S3 permission)

**Success Criteria:** Profiles work and permissions are enforced

---

## Exercise 6: Inline vs Managed Policies
**Difficulty:** ⭐⭐ Medium

Understand the difference between policy types.

**Tasks:**
1. Check attached policies on developers group (managed)
2. Create a custom inline policy for `alice` user with limited S3 access
3. List inline policies for alice
4. Get the inline policy document
5. Compare managed vs inline policies
6. Understand when to use each type

**Success Criteria:** Can create and retrieve both policy types

---

## Exercise 7: Access Key Rotation
**Difficulty:** ⭐⭐ Medium

Practice secure credential management.

**Tasks:**
1. List access keys for `alice`
2. Create a new access key for alice
3. Update alice's AWS CLI profile with new key
4. Verify new key works: `aws sts get-caller-identity --profile alice-dev`
5. Deactivate old access key
6. Delete old access key

**Success Criteria:** Successfully rotated keys without losing access

---

## Exercise 8: Get User Information
**Difficulty:** ⭐⭐ Medium

Inspect detailed user information and policies.

**Tasks:**
1. Get full user information for `bob`
2. List all groups `bob` belongs to
3. List attached policies for `bob` (via group)
4. Get the policy document for EC2ReadOnlyAccess
5. List inline policies for bob
6. Check creation date and access key age

**Success Criteria:** Can retrieve comprehensive user information

---

## Exercise 9: Create Role and Trust Relationship
**Difficulty:** ⭐⭐ Medium

Create an IAM role (different from users).

**Tasks:**
1. Create a role named `ec2-admin-role`
2. Set up trust relationship: allow EC2 service to assume role
3. Attach `AdministratorAccess` policy to role
4. List all roles
5. Get role details and trust policy
6. Understand difference between Role and User

**Success Criteria:** Role created with proper trust relationship

---

## Exercise 10: Least Privilege Practice
**Difficulty:** ⭐⭐ Medium

Apply the principle of least privilege.

**Tasks:**
1. Create new user: `intern`
2. Create group: `interns` 
3. Create a custom policy that allows ONLY:
   - List EC2 instances: `ec2:DescribeInstances`
   - List S3 buckets: `s3:ListBucket`
4. Attach custom policy to interns group
5. Add intern to interns group
6. Verify intern cannot delete resources (no DeleteInstance, DeleteBucket permissions)
7. Test: intern should succeed with Describe/List, fail with Delete

**Success Criteria:** Custom limited policy created and enforced

---

## Quick Challenge

**Bonus:** Create a policy that grants access to a specific S3 bucket only (not all buckets). Think about how to use resource ARNs in policies.

---

**Estimated Time:** 90 minutes  
**Difficulty Range:** Easy → Medium  
**Skills Tested:** User/Group/Role creation, policies, access control, credentials
