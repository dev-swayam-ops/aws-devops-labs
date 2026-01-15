# Solutions: Infrastructure as Code

Complete solutions for all exercises.

## Exercise 1: Create S3 Bucket with CloudFormation

**Solution:**

```bash
# Create template
cat > s3-template.yaml << 'EOF'
AWSTemplateFormatVersion: '2010-09-09'
Description: 'S3 bucket template'

Parameters:
  BucketName:
    Type: String
    Default: my-bucket
    Description: S3 bucket name

Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Ref BucketName

Outputs:
  BucketName:
    Value: !Ref MyBucket
  BucketArn:
    Value: !GetAtt MyBucket.Arn
EOF

# Validate
aws cloudformation validate-template --template-body file://s3-template.yaml

# Create stack
aws cloudformation create-stack \
  --stack-name my-s3-stack \
  --template-body file://s3-template.yaml \
  --parameters ParameterKey=BucketName,ParameterValue=my-unique-bucket

# View outputs
aws cloudformation describe-stacks \
  --stack-name my-s3-stack \
  --query 'Stacks[0].Outputs'
```

**Explanation:** Template creates S3 bucket with parameter for flexibility and outputs bucket name/ARN.

---

## Exercise 2: Create VPC with CloudFormation

**Solution:**

```bash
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

  IGW:
    Type: AWS::EC2::InternetGateway

  AttachIGW:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref MyVPC
      InternetGatewayId: !Ref IGW

Outputs:
  VpcId:
    Value: !Ref MyVPC
  SubnetId:
    Value: !Ref PublicSubnet
EOF

aws cloudformation create-stack \
  --stack-name my-vpc-stack \
  --template-body file://vpc-template.yaml
```

**Explanation:** Creates VPC, subnet, and Internet Gateway. Resources automatically linked using !Ref intrinsic function.

---

## Exercise 3: Add EC2 Instance to CloudFormation

**Solution:**

```bash
cat > ec2-template.yaml << 'EOF'
AWSTemplateFormatVersion: '2010-09-09'

Parameters:
  KeyName:
    Type: AWS::EC2::KeyPair::KeyName
    Description: EC2 Key Pair

Resources:
  SecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: SSH access
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0

  Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-0c55b159cbfafe1f0
      InstanceType: t2.micro
      KeyName: !Ref KeyName
      SecurityGroupIds:
        - !Ref SecurityGroup

Outputs:
  InstanceId:
    Value: !Ref Instance
  PublicIP:
    Value: !GetAtt Instance.PublicIp
EOF

aws cloudformation create-stack \
  --stack-name my-ec2-stack \
  --template-body file://ec2-template.yaml \
  --parameters ParameterKey=KeyName,ParameterValue=my-key
```

**Explanation:** Instance launches with security group allowing SSH. Uses GetAtt to retrieve public IP.

---

## Exercise 4: CloudFormation Stack Updates

**Solution:**

```bash
# Update template (add tags)
cat > updated-template.yaml << 'EOF'
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-updated-bucket
      Tags:
        - Key: Environment
          Value: Dev
        - Key: Owner
          Value: TeamA
EOF

# Create change set
aws cloudformation create-change-set \
  --stack-name my-s3-stack \
  --change-set-name update-1 \
  --template-body file://updated-template.yaml \
  --change-set-type UPDATE

# Review changes
aws cloudformation describe-change-set \
  --stack-name my-s3-stack \
  --change-set-name update-1

# Execute change set
aws cloudformation execute-change-set \
  --stack-name my-s3-stack \
  --change-set-name update-1
```

**Explanation:** Change sets preview modifications before applying. Safer than direct updates.

---

## Exercise 5: CloudFormation Stack Outputs

**Solution:**

```bash
# Create stack with exports
cat > output-template.yaml << 'EOF'
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  MyVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16

Outputs:
  VpcId:
    Value: !Ref MyVPC
    Export:
      Name: MyStackVpcId
EOF

aws cloudformation create-stack \
  --stack-name my-vpc-stack \
  --template-body file://output-template.yaml

# Query outputs
aws cloudformation describe-stacks \
  --stack-name my-vpc-stack \
  --query 'Stacks[0].Outputs'

# Use in another stack
aws cloudformation create-stack \
  --stack-name dependent-stack \
  --template-body file://dependent-template.yaml
```

**Explanation:** Export outputs for use in other stacks. Enables cross-stack references.

---

## Exercise 6: Terraform S3 Bucket Configuration

**Solution:**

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
EOF

# Initialize Terraform
terraform init

# Plan
terraform plan

# Apply
terraform apply -auto-approve

# View state
terraform state list
```

**Explanation:** Terraform manages state file tracking infrastructure. Init downloads provider plugins.

---

## Exercise 7: Terraform Variables and Outputs

**Solution:**

```bash
# Create variables.tf
cat > variables.tf << 'EOF'
variable "bucket_name" {
  type        = string
  description = "S3 bucket name"
  default     = "my-bucket"
}

variable "environment" {
  type    = string
  default = "dev"
}
EOF

# Create outputs.tf
cat > outputs.tf << 'EOF'
output "bucket_name" {
  value       = aws_s3_bucket.app_bucket.id
  description = "S3 bucket name"
}

output "bucket_arn" {
  value = aws_s3_bucket.app_bucket.arn
}
EOF

# Create terraform.tfvars
cat > terraform.tfvars << 'EOF'
bucket_name = "my-app-bucket"
environment = "production"
EOF

# Update main.tf to use variables
cat > main.tf << 'EOF'
resource "aws_s3_bucket" "app_bucket" {
  bucket = var.bucket_name

  tags = {
    Environment = var.environment
  }
}
EOF

terraform apply -auto-approve
```

**Explanation:** Variables parameterize configuration. Outputs expose values for use.

---

## Exercise 8: Terraform State Management

**Solution:**

```bash
# Initialize (creates state)
terraform init

# Apply configuration
terraform apply -auto-approve

# View state file
cat terraform.tfstate | grep -A 5 "resources"

# Refresh state
terraform refresh

# Check state consistency
terraform state list

# Show specific resource state
terraform state show aws_s3_bucket.app_bucket

# Make manual change to resource (simulate)
aws s3api put-bucket-versioning \
  --bucket my-tf-bucket \
  --versioning-configuration Status=Enabled

# Refresh to detect changes
terraform refresh

# Plan shows changes needed
terraform plan
```

**Explanation:** State file tracks resource IDs and attributes. Refresh syncs with AWS.

---

## Exercise 9: CloudFormation vs Terraform

**Solution:**

```bash
# CloudFormation VPC
aws cloudformation create-stack \
  --stack-name cf-vpc \
  --template-body file://vpc-template.yaml

# Terraform VPC
terraform apply -auto-approve

# Compare outputs
echo "CloudFormation:"
aws cloudformation describe-stacks \
  --stack-name cf-vpc \
  --query 'Stacks[0].Outputs'

echo "Terraform:"
terraform output
```

**Explanation:** Both create identical infrastructure but manage it differently. CF uses stacks, TF uses state files.

---

## Exercise 10: IaC Best Practices

**Solution:**

```bash
# Organize into modules
mkdir -p modules/vpc modules/ec2

# variables.tf with sensible defaults
cat > variables.tf << 'EOF'
variable "environment" {
  default = "dev"
}

variable "project_name" {
  default = "myapp"
}
EOF

# Add tags
resource "aws_s3_bucket" "app" {
  tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

# Version control
git init
git add .
git commit -m "Initial infrastructure"

# Document in README
cat > README.md << 'EOF'
# Infrastructure as Code
Create VPC and EC2 with Terraform
EOF
```

**Explanation:** Modular code, variables, tags, git, documentation make IaC maintainable.
