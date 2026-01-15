# Infrastructure as Code

Learn Infrastructure as Code with AWS CloudFormation and Terraform.

## What You'll Learn

- IaC concepts and benefits
- AWS CloudFormation - JSON/YAML templates
- Terraform - HCL configuration
- Managing EC2, S3, VPC with code
- Stack updates and rollbacks
- Best practices for IaC

**Estimated Time:** 90 minutes

## Prerequisites

- AWS account with CLI configured
- Basic VPC, EC2, S3 knowledge
- Text editor or IDE
- Git basics

## Key Concepts

### Infrastructure as Code
**Define Infrastructure in Code** - Version control and automate infrastructure.

- **Template:** Infrastructure definition (JSON/YAML for CloudFormation, HCL for Terraform)
- **Stack:** Collection of AWS resources defined in template
- **Change Set:** Preview changes before applying
- **State File:** Terraform tracks infrastructure state
- **Idempotent:** Running again produces same result

### CloudFormation
**AWS Native IaC** - Define resources in JSON/YAML templates.

- **Template:** YAML/JSON file describing resources
- **Parameters:** Input values for templates
- **Outputs:** Values returned after stack creation
- **Resources:** AWS services to create (EC2, S3, VPC)
- **Metadata:** Configuration instructions

### Terraform
**Multi-Cloud IaC** - Define infrastructure in HCL.

- **Configuration:** .tf files with resource definitions
- **Provider:** AWS, Azure, GCP, etc.
- **Variables:** Input values
- **Outputs:** Expose infrastructure details
- **State:** Track resource management

## Hands-on Lab

### Step 1: Create CloudFormation Template (15 minutes)

```bash
# Create S3 bucket template
cat > s3-template.yaml << 'EOF'
AWSTemplateFormatVersion: '2010-09-09'
Description: 'S3 bucket for application'

Parameters:
  BucketName:
    Type: String
    Default: my-app-bucket
    Description: Name of S3 bucket

Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Ref BucketName
      VersioningConfiguration:
        Status: Enabled

Outputs:
  BucketName:
    Value: !Ref MyBucket
    Description: S3 bucket name
  BucketArn:
    Value: !GetAtt MyBucket.Arn
    Description: S3 bucket ARN
EOF

# Validate template
aws cloudformation validate-template --template-body file://s3-template.yaml

# Output shows:
# {
#     "Description": "S3 bucket for application",
#     "Parameters": [...]
# }
```

### Step 2: Create CloudFormation Stack (15 minutes)

```bash
# Create stack
aws cloudformation create-stack \
  --stack-name my-app-stack \
  --template-body file://s3-template.yaml \
  --parameters ParameterKey=BucketName,ParameterValue=my-app-bucket-unique

# Output shows:
# {
#     "StackId": "arn:aws:cloudformation:us-east-1:123456789012:stack/my-app-stack/12345678"
# }

# List stacks
aws cloudformation list-stacks \
  --query 'StackSummaries[?StackStatus==`CREATE_COMPLETE`]'

# Get stack details
aws cloudformation describe-stacks --stack-name my-app-stack
```

### Step 3: Create VPC with CloudFormation (20 minutes)

```bash
# Create VPC template
cat > vpc-template.yaml << 'EOF'
AWSTemplateFormatVersion: '2010-09-09'
Description: 'VPC with public subnet'

Resources:
  MyVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16

  PublicSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref MyVPC
      CidrBlock: 10.0.1.0/24
      AvailabilityZone: us-east-1a

  InternetGateway:
    Type: AWS::EC2::InternetGateway

  AttachGateway:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref MyVPC
      InternetGatewayId: !Ref InternetGateway

Outputs:
  VpcId:
    Value: !Ref MyVPC
  SubnetId:
    Value: !Ref PublicSubnet
EOF

# Create stack
aws cloudformation create-stack \
  --stack-name my-vpc-stack \
  --template-body file://vpc-template.yaml
```

### Step 4: Terraform Configuration (20 minutes)

```bash
# Create main.tf
cat > main.tf << 'EOF'
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "app_bucket" {
  bucket = "my-tf-bucket-unique"
}

resource "aws_s3_bucket_versioning" "bucket_versioning" {
  bucket = aws_s3_bucket.app_bucket.id
  versioning_configuration {
    status = "Enabled"
  }
}

output "bucket_name" {
  value       = aws_s3_bucket.app_bucket.id
  description = "S3 bucket name"
}
EOF

# Initialize Terraform
terraform init

# Plan changes
terraform plan

# Apply configuration
terraform apply -auto-approve

# Output shows created resources and outputs
```

### Step 5: Update and Destroy (20 minutes)

```bash
# Update CloudFormation stack
aws cloudformation update-stack \
  --stack-name my-app-stack \
  --template-body file://s3-template.yaml \
  --parameters ParameterKey=BucketName,ParameterValue=my-updated-bucket

# View stack events
aws cloudformation describe-stack-events --stack-name my-app-stack

# Destroy Terraform infrastructure
terraform destroy -auto-approve

# Output shows resources destroyed
```

## Validation

```bash
# List CloudFormation stacks
aws cloudformation list-stacks --query 'StackSummaries[?StackStatus==`CREATE_COMPLETE`]'

# Verify bucket created
aws s3 ls

# Verify VPC created
aws ec2 describe-vpcs --query 'Vpcs[*].[VpcId,CidrBlock]'
```

## Cleanup

```bash
# Delete CloudFormation stacks
aws cloudformation delete-stack --stack-name my-app-stack
aws cloudformation delete-stack --stack-name my-vpc-stack

# Wait for stacks to delete
aws cloudformation wait stack-delete-complete --stack-name my-app-stack

# Terraform cleanup
terraform destroy -auto-approve

# Remove local files
rm *.tf *.tfstate* .terraform -rf
```

## Common Mistakes

1. **Hard-coded values** - Use parameters/variables instead
2. **Circular dependencies** - Templates have implicit ordering issues
3. **Missing IAM permissions** - CloudFormation needs access to services
4. **State file not tracked** - Terraform state should be in remote storage (S3)
5. **Manual resource changes** - Infrastructure should only change via code
6. **Template too large** - Split into multiple stacks/modules

## Troubleshooting

**CloudFormation stack creation fails:**
```bash
# Check stack events for errors
aws cloudformation describe-stack-events \
  --stack-name my-app-stack \
  --query 'StackEvents[?ResourceStatus==`CREATE_FAILED`]'

# Get stack status
aws cloudformation describe-stacks \
  --stack-name my-app-stack \
  --query 'Stacks[0].[StackStatus,StackStatusReason]'
```

**Terraform plan shows unexpected changes:**
```bash
# Refresh state
terraform refresh

# View detailed plan
terraform plan -out=plan.tfplan
terraform show plan.tfplan
```

**Stack rollback:**
```bash
# CloudFormation auto-rollsback on failure
# To manually rollback, delete and recreate

# For Terraform, revert changes
git diff
terraform plan
terraform apply
```

## Next Steps

- [Monitoring and Observability](../11-monitoring-and-observability/README.md)
- [Logging and Auditing](../12-logging-and-auditing/README.md)
- Advanced: Terraform modules, CloudFormation macros, cross-stack references

---

**Time to complete:** 90 minutes  
**Difficulty:** Beginner → Intermediate
