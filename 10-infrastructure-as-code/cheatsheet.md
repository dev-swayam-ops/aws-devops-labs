# Cheatsheet: Infrastructure as Code

Quick reference for CloudFormation and Terraform.

## CloudFormation Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `validate-template` | Check template syntax | `aws cloudformation validate-template --template-body file://template.yaml` |
| `create-stack` | Create new stack | `aws cloudformation create-stack --stack-name my-stack --template-body file://template.yaml` |
| `update-stack` | Update stack | `aws cloudformation update-stack --stack-name my-stack --template-body file://updated.yaml` |
| `delete-stack` | Delete stack | `aws cloudformation delete-stack --stack-name my-stack` |
| `describe-stacks` | Get stack details | `aws cloudformation describe-stacks --stack-name my-stack` |
| `list-stacks` | List all stacks | `aws cloudformation list-stacks` |
| `create-change-set` | Preview changes | `aws cloudformation create-change-set --stack-name my-stack --change-set-name cs1 --template-body file://template.yaml` |
| `execute-change-set` | Apply changes | `aws cloudformation execute-change-set --stack-name my-stack --change-set-name cs1` |
| `describe-stack-events` | View stack events | `aws cloudformation describe-stack-events --stack-name my-stack` |

## Terraform Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `terraform init` | Initialize directory | `terraform init` |
| `terraform plan` | Preview changes | `terraform plan` |
| `terraform apply` | Apply configuration | `terraform apply -auto-approve` |
| `terraform destroy` | Delete resources | `terraform destroy -auto-approve` |
| `terraform state list` | List resources | `terraform state list` |
| `terraform state show` | Show resource state | `terraform state show aws_s3_bucket.app` |
| `terraform refresh` | Sync state | `terraform refresh` |
| `terraform output` | Show outputs | `terraform output` |
| `terraform fmt` | Format code | `terraform fmt` |
| `terraform validate` | Check syntax | `terraform validate` |

## CloudFormation Template Structure

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Template description'

Parameters:
  ParameterName:
    Type: String
    Default: value
    Description: Parameter description

Resources:
  ResourceName:
    Type: AWS::Service::Resource
    Properties:
      Property1: Value1
      Property2: !Ref ParameterName

Outputs:
  OutputName:
    Value: !Ref ResourceName
    Description: Output description
```

## Terraform Configuration Structure

```hcl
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

resource "aws_s3_bucket" "example" {
  bucket = "my-bucket"
}

variable "bucket_name" {
  type    = string
  default = "my-bucket"
}

output "bucket_id" {
  value = aws_s3_bucket.example.id
}
```

## CloudFormation Intrinsic Functions

| Function | Purpose | Example |
|----------|---------|---------|
| `!Ref` | Reference resource/parameter | `!Ref BucketName` |
| `!GetAtt` | Get resource attribute | `!GetAtt Instance.PublicIp` |
| `!Sub` | String substitution | `!Sub 'arn:aws:s3:::${BucketName}'` |
| `!Join` | Join list with delimiter | `!Join ['-', [!Ref Name1, !Ref Name2]]` |
| `!Select` | Select from list | `!Select [0, !GetAZs '']` |
| `!If` | Conditional | `!If [CreateProd, large, small]` |

## Terraform Functions

| Function | Purpose | Example |
|----------|---------|---------|
| `var.` | Reference variable | `var.bucket_name` |
| `aws_resource.name.id` | Reference resource | `aws_vpc.main.id` |
| `jsonencode()` | Convert to JSON | `jsonencode({key = "value"})` |
| `file()` | Read file | `file("${path.module}/policy.json")` |
| `templatefile()` | Template file | `templatefile("${path.module}/template.tpl", {})` |

## CloudFormation Parameter Types

```yaml
Parameters:
  StringParam:
    Type: String
  NumberParam:
    Type: Number
  ListParam:
    Type: List<Number>
  KeyPairParam:
    Type: AWS::EC2::KeyPair::KeyName
  VpcParam:
    Type: AWS::EC2::VPC::Id
  SubnetParam:
    Type: AWS::EC2::Subnet::Id
```

## Terraform Variable Types

```hcl
variable "string_var" {
  type = string
}

variable "number_var" {
  type = number
}

variable "bool_var" {
  type = bool
}

variable "list_var" {
  type = list(string)
}

variable "map_var" {
  type = map(string)
}

variable "object_var" {
  type = object({
    name = string
    age  = number
  })
}
```

## Common CloudFormation Resources

```yaml
Resources:
  VPC:
    Type: AWS::EC2::VPC
  Subnet:
    Type: AWS::EC2::Subnet
  SecurityGroup:
    Type: AWS::EC2::SecurityGroup
  Instance:
    Type: AWS::EC2::Instance
  Bucket:
    Type: AWS::S3::Bucket
  RDSInstance:
    Type: AWS::RDS::DBInstance
  Lambda:
    Type: AWS::Lambda::Function
```

## Common Terraform Resources

```hcl
resource "aws_vpc" "main" { }
resource "aws_subnet" "main" { }
resource "aws_security_group" "main" { }
resource "aws_instance" "main" { }
resource "aws_s3_bucket" "main" { }
resource "aws_db_instance" "main" { }
resource "aws_lambda_function" "main" { }
```

## CloudFormation vs Terraform

| Feature | CloudFormation | Terraform |
|---------|---|---|
| Provider | AWS only | Multi-cloud |
| Language | YAML/JSON | HCL |
| State | Stack | State file |
| Syntax | Intrinsic functions | HCL functions |
| Modules | Nested stacks | Modules |
| Cost | Free | Free (CLI), Paid (Cloud) |

## IaC Best Practices

1. **Version control** - Store all code in git
2. **Parameters/Variables** - Use for flexibility
3. **Outputs** - Export important values
4. **Tags** - Tag all resources for tracking
5. **Modular** - Break into reusable components
6. **State management** - Keep state secure (S3 backend)
7. **Documentation** - Document parameters and usage
8. **Testing** - Validate templates/configs
9. **Approval** - Use change sets/plan reviews
10. **Cleanup** - Delete unused stacks/resources

## Troubleshooting

**Stack creation fails:**
```bash
# Check events
aws cloudformation describe-stack-events --stack-name stack-name

# Get stack status
aws cloudformation describe-stacks --stack-name stack-name --query 'Stacks[0].[StackStatus,StackStatusReason]'
```

**Terraform drift:**
```bash
# Detect manual changes
terraform plan

# Refresh state
terraform refresh

# Fix drift
terraform apply
```

**State file corruption:**
```bash
# Backup state
cp terraform.tfstate terraform.tfstate.backup

# Re-import resources
terraform import aws_s3_bucket.app my-bucket
```
