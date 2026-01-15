# Exercises: Infrastructure as Code

Master CloudFormation and Terraform for infrastructure automation.

## Exercise 1: Create S3 Bucket with CloudFormation
**Difficulty:** ⭐ Easy

Define and create S3 bucket using CloudFormation template.

**Tasks:**
1. Create CloudFormation YAML template
2. Define S3 bucket resource
3. Add parameters for bucket name
4. Add outputs for bucket details
5. Validate template
6. Create stack from template

**Success Criteria:** Stack creates successfully and S3 bucket is created

---

## Exercise 2: Create VPC with CloudFormation
**Difficulty:** ⭐ Easy

Build VPC infrastructure using CloudFormation.

**Tasks:**
1. Create VPC template
2. Add public subnet
3. Add Internet Gateway
4. Attach gateway to VPC
5. Create route table
6. Create stack and verify

**Success Criteria:** VPC with subnet and IGW created successfully

---

## Exercise 3: Add EC2 Instance to CloudFormation
**Difficulty:** ⭐⭐ Medium

Add compute resources to CloudFormation template.

**Tasks:**
1. Create EC2 instance resource
2. Define security group
3. Add key pair parameter
4. Configure network settings
5. Add outputs for instance details
6. Create stack and SSH to instance

**Success Criteria:** EC2 instance launches and is accessible

---

## Exercise 4: CloudFormation Stack Updates
**Difficulty:** ⭐⭐ Medium

Update existing CloudFormation stack.

**Tasks:**
1. Modify template (add tags, change parameters)
2. Create change set
3. Review changes before applying
4. Update stack
5. Monitor update events
6. Verify changes applied

**Success Criteria:** Stack updates without data loss

---

## Exercise 5: CloudFormation Stack Outputs
**Difficulty:** ⭐⭐ Medium

Export and use stack outputs.

**Tasks:**
1. Add multiple outputs to template
2. Create stack
3. Query outputs using CLI
4. Export outputs for other stacks
5. Create dependent stack using outputs
6. Verify cross-stack references

**Success Criteria:** Outputs accessible and used correctly

---

## Exercise 6: Terraform S3 Bucket Configuration
**Difficulty:** ⭐ Easy

Create infrastructure with Terraform.

**Tasks:**
1. Create main.tf file
2. Configure AWS provider
3. Create S3 bucket resource
4. Enable versioning
5. Initialize Terraform
6. Plan and apply configuration

**Success Criteria:** Terraform creates S3 bucket successfully

---

## Exercise 7: Terraform Variables and Outputs
**Difficulty:** ⭐⭐ Medium

Use variables and outputs in Terraform.

**Tasks:**
1. Create variables.tf with input variables
2. Create outputs.tf with output definitions
3. Reference variables in resources
4. Use terraform.tfvars for values
5. Apply configuration
6. View outputs

**Success Criteria:** Variables used and outputs displayed

---

## Exercise 8: Terraform State Management
**Difficulty:** ⭐⭐ Medium

Manage Terraform state files.

**Tasks:**
1. Initialize Terraform (creates state)
2. Apply configuration
3. Examine terraform.tfstate file
4. Make changes to resources
5. Run terraform refresh
6. View state file updates

**Success Criteria:** State file correctly tracks infrastructure

---

## Exercise 9: CloudFormation vs Terraform
**Difficulty:** ⭐⭐ Medium

Create same infrastructure with both tools.

**Tasks:**
1. Create CloudFormation template for VPC
2. Create Terraform config for VPC
3. Deploy both
4. Compare outputs and resources
5. Document differences
6. Tear down both

**Success Criteria:** Both create identical infrastructure

---

## Exercise 10: IaC Best Practices
**Difficulty:** ⭐⭐ Medium

Apply best practices to infrastructure code.

**Tasks:**
1. Add parameters/variables for flexibility
2. Use meaningful output values
3. Add resource tags for management
4. Organize code into modules
5. Version control infrastructure code
6. Document configuration

**Success Criteria:** Code is maintainable and reusable
