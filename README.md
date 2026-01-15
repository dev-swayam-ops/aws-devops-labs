# AWS DevOps Labs - Complete Learning Curriculum

A comprehensive, hands-on learning path for mastering AWS DevOps from fundamentals to advanced production deployments. Build real-world skills through practical exercises, detailed solutions, and command references.

## 🎯 What You'll Master

By completing this curriculum, you'll be able to:

- **Design & Deploy** scalable, secure AWS infrastructure
- **Automate Everything** with Infrastructure as Code (CloudFormation, Terraform)
- **Build CI/CD Pipelines** using CodePipeline, CodeBuild, and CodeDeploy
- **Containerize Applications** with Docker, ECS, and ECR
- **Manage Databases** with RDS, Aurora, and DynamoDB
- **Monitor & Troubleshoot** with CloudWatch, X-Ray, and CloudTrail
- **Implement Security** with IAM, encryption, and compliance
- **Design for Scale** with Auto Scaling, load balancing, and Multi-AZ deployments
- **Plan Disaster Recovery** with backups, failover, and multi-region strategies
- **Optimize Costs** while maintaining performance and reliability

## 📚 Curriculum Overview

This curriculum includes **15 comprehensive modules** with **60 total files** covering AWS DevOps best practices. Each module follows this structure:

- **README.md** - Complete learning guide with hands-on lab (90-120 minutes)
- **exercises.md** - 10 progressive exercises (Easy → Medium difficulty)
- **solutions.md** - Full solutions with AWS CLI commands and explanations
- **cheatsheet.md** - Quick reference for commands and best practices

### Module Breakdown

#### Foundation (Modules 0-3)
Establish your AWS knowledge base and security fundamentals.

| Module | Topic | Key Focus | Labs |
|--------|-------|-----------|------|
| **00** | **Setup & Prerequisites** | AWS CLI, IAM basics, region selection | Account setup, credential configuration |
| **01** | **IAM & Security** | Identity management, access control | Users, roles, policies, MFA |
| **02** | **Networking VPC** | Virtual networks, subnets, routing | VPC creation, security groups, NACLs |
| **03** | **Compute EC2** | Virtual machines, instances, AMIs | Instance deployment, key pairs, tags |

#### Core Services (Modules 4-9)
Master essential AWS services for DevOps.

| Module | Topic | Key Focus | Labs |
|--------|-------|-----------|------|
| **04** | **Storage** | S3, EBS, snapshots | Bucket creation, versioning, lifecycle policies |
| **05** | **Containers ECS & ECR** | Docker, container orchestration | Image registry, task definitions, services |
| **06** | **Route53 & CDN** | DNS, content distribution | Domain management, CloudFront, health checks |
| **07** | **Serverless Lambda** | Serverless computing, API Gateway | Function deployment, triggers, scaling |
| **08** | **Databases** | RDS, DynamoDB, backups | Multi-AZ setup, replication, recovery |
| **09** | **CI/CD & Deployments** | Pipelines, automation | CodePipeline, CodeBuild, CodeDeploy |

#### Advanced Topics (Modules 10-15)
Implement enterprise-grade DevOps practices.

| Module | Topic | Key Focus | Labs |
|--------|-------|-----------|------|
| **10** | **Infrastructure as Code** | CloudFormation, Terraform | Template creation, stack management |
| **11** | **Monitoring & Observability** | CloudWatch, dashboards, alarms | Metrics, logs, custom dashboards |
| **12** | **Logging & Auditing** | CloudTrail, VPC Flow Logs | Event tracking, compliance, analysis |
| **13** | **Cost Optimization** | Billing, Reserved Instances, tagging | Cost analysis, waste reduction |
| **14** | **High Availability & DR** | Multi-AZ, failover, backups | RTO/RPO, disaster recovery planning |
| **15** | **AWS DevOps Projects** | Capstone, real-world integration | Complete DevOps project deployment |

## 🚀 Getting Started

### Prerequisites

- **AWS Account** - [Create one free](https://aws.amazon.com/free)
- **AWS CLI** - [Install and configure](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- **Basic Linux/Bash** - Comfortable with terminal commands
- **Git** - For version control (recommended)
- **Text Editor** - VS Code, Vim, or similar

### Quick Setup

1. **Clone this repository:**
   ```bash
   git clone https://github.com/yourusername/aws-devops-labs.git
   cd aws-devops-labs
   ```

2. **Configure AWS CLI:**
   ```bash
   aws configure
   # Enter your AWS Access Key ID
   # Enter your AWS Secret Access Key
   # Select your default region (us-east-1 recommended)
   ```

3. **Verify setup:**
   ```bash
   aws sts get-caller-identity
   # Should show your AWS account info
   ```

4. **Start with Module 00:**
   ```bash
   cd 00-setup-and-prerequisites
   cat README.md
   ```

## 📖 How to Use This Curriculum

### For Each Module:

1. **Read README.md**
   - Understand concepts and theory
   - Follow the hands-on lab step-by-step
   - Expected output helps you validate progress

2. **Try Exercises**
   - Start with easy exercises (⭐)
   - Progress to medium exercises (⭐⭐)
   - Challenge yourself without peeking at solutions

3. **Review Solutions**
   - Compare your approach with provided solutions
   - Understand command options and flags
   - Learn best practices and explanations

4. **Use Cheatsheet**
   - Quick reference during labs
   - Command syntax and examples
   - Troubleshooting tips

### Learning Path Recommendations

**Beginner (2-3 months):**
- Complete Modules 0-8 sequentially
- Focus on understanding fundamentals
- Do all exercises, use solutions as reference
- ~2 hours per module

**Intermediate (1-2 months):**
- Start with Modules 9-11
- Assume knowledge from Foundation modules
- Implement projects using learned concepts
- ~2.5 hours per module

**Advanced (2-3 weeks):**
- Focus on Modules 12-15
- Design real-world solutions
- Optimize for cost and performance
- ~2 hours per module

## 💡 Key Features

### 📋 Hands-On Labs
Every module includes a complete, step-by-step lab with:
- Clear objectives and expected outcomes
- AWS CLI commands with explanations
- Expected output to validate progress
- Real-world scenarios

### ✅ Progressive Exercises
10 exercises per module progressing from:
- **Easy (⭐)** - Basic concepts and single-service tasks
- **Medium (⭐⭐)** - Multi-service integration and troubleshooting

### 📝 Complete Solutions
Every exercise has:
- Full AWS CLI command examples
- Line-by-line explanations
- Architecture diagrams (concepts)
- Common pitfalls and fixes

### 🔖 Quick Reference Cheatsheets
Essential information in tables:
- Command syntax and examples
- Service-specific best practices
- Troubleshooting checklist
- Performance metrics and limits

## 🛠️ Technology Stack

| Category | Tools |
|----------|-------|
| **Cloud Provider** | Amazon Web Services (AWS) |
| **Infrastructure** | EC2, VPC, EBS, S3 |
| **Containers** | Docker, ECR, ECS |
| **Databases** | RDS (MySQL/PostgreSQL), DynamoDB |
| **CI/CD** | CodePipeline, CodeBuild, CodeDeploy |
| **IaC** | CloudFormation, Terraform |
| **Monitoring** | CloudWatch, X-Ray, CloudTrail |
| **Serverless** | Lambda, API Gateway |
| **Networking** | Route53, CloudFront, ALB/NLB |

## 📊 Lab Statistics

- **Total Modules:** 15
- **Total Exercises:** 150 (10 per module)
- **Total Labs:** 15 (1 per module, 90-120 min each)
- **Total CLI Commands:** 500+
- **Estimated Hours:** 40-50 hours of hands-on learning
- **Cloud Cost:** ~$10-30/month for hands-on labs

## ⚠️ Important Notes

### Cost Management

- **Always cleanup** resources after labs using provided cleanup commands
- **Monitor spending** via AWS Billing Dashboard
- **Use AWS Free Tier** where applicable
- **Set billing alarms** to avoid surprises

### Best Practices

- Create **test environments** separate from production
- Use **descriptive naming** for all resources
- **Tag everything** for cost tracking
- **Document changes** in version control
- **Test backups** and recovery procedures regularly

### AWS Account Security

- Never commit **AWS credentials** to Git
- Use **IAM roles** instead of access keys where possible
- Enable **MFA** on your root account
- Create **separate IAM users** for different purposes
- Regularly **rotate credentials**

## 🎓 Module Dependencies

```
00-Setup & Prerequisites
    ↓
01-IAM → 02-VPC → 03-EC2 → 04-Storage
    ↓                            ↓
05-Containers → 06-Route53 → 09-CI/CD → 10-IaC
    ↓                                      ↓
07-Lambda → 08-Databases → 11-Monitoring
    ↓                              ↓
    └─→ 12-Logging → 13-Cost → 14-HA/DR → 15-Capstone
```

*Each module builds on previous knowledge, but you can reference specific modules as needed.*

## 📞 Common Questions

**Q: Do I need prior AWS experience?**
A: No! This curriculum starts from zero. We recommend completing Module 0 first.

**Q: How long does the complete curriculum take?**
A: ~40-50 hours for hands-on labs. Adjust based on your pace and experience level.

**Q: Can I skip modules?**
A: Not recommended for beginners. Each module builds on previous concepts. Intermediate learners can skip to Module 9.

**Q: Will I have costs running these labs?**
A: Yes, but minimal (~$10-30/month). Always cleanup resources after labs.

**Q: Can I use regions other than us-east-1?**
A: Yes, but update commands accordingly. Some services may have different pricing by region.

**Q: Are the exercises answers unique to AWS CLI?**
A: Solutions primarily use AWS CLI for consistency, but you can use AWS Console or SDKs.

**Q: Can I contribute improvements?**
A: Yes! Please submit pull requests with corrections, improvements, or new exercises.

## 📚 Additional Resources

### AWS Documentation
- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS CLI Reference](https://docs.aws.amazon.com/cli/latest/reference/)
- [AWS Best Practices](https://aws.amazon.com/architecture/best-practices/)

### Free Training
- [AWS Skill Builder](https://skillbuilder.aws.com/) (formerly A Cloud Guru)
- [AWS Workshops](https://workshops.aws.amazon.com/)
- [AWS YouTube Channel](https://www.youtube.com/user/AmazonWebServices)

### Certifications
After completing this curriculum, you'll be ready for:
- **AWS Certified Cloud Practitioner**
- **AWS Certified Solutions Architect – Associate**
- **AWS Certified Developer – Associate**
- **AWS Certified DevOps Engineer – Professional**

## 🚦 Getting Help

### Troubleshooting Steps

1. **Check module README** - Common mistakes section usually has your issue
2. **Review cheatsheet** - Command syntax or service limits
3. **Check AWS Console** - Verify resource creation and status
4. **Review CloudWatch Logs** - Application or service error messages
5. **Search AWS Documentation** - Detailed API and service information

### Common Issues

| Issue | Solution |
|-------|----------|
| AWS CLI not found | Install AWS CLI from docs.aws.amazon.com |
| Access Denied errors | Check IAM permissions in Module 01 |
| Resource already exists | Use descriptive names with timestamps |
| High bills | Cleanup resources immediately after labs |
| Commands not working | Check AWS region matches your setup |

## 📋 Completion Checklist

Use this checklist to track your progress:

```
Foundation:
☐ Module 00 - Setup & Prerequisites
☐ Module 01 - IAM & Security
☐ Module 02 - Networking VPC
☐ Module 03 - Compute EC2

Core Services:
☐ Module 04 - Storage
☐ Module 05 - Containers ECS & ECR
☐ Module 06 - Route53 & CDN
☐ Module 07 - Serverless Lambda
☐ Module 08 - Databases
☐ Module 09 - CI/CD & Deployments

Advanced Topics:
☐ Module 10 - Infrastructure as Code
☐ Module 11 - Monitoring & Observability
☐ Module 12 - Logging & Auditing
☐ Module 13 - Cost Optimization
☐ Module 14 - High Availability & DR
☐ Module 15 - AWS DevOps Projects (Capstone)
```

## 📄 License

This curriculum is provided as-is for educational purposes. AWS is a trademark of Amazon Web Services, Inc.

## 🤝 Contributing

Found an issue or want to improve the curriculum? We welcome:
- Error corrections
- Clarity improvements
- New exercises or solutions
- Additional resources or tips

Please submit issues and pull requests to improve this learning resource for everyone.

## 🎉 Next Steps

Ready to start? Begin with **Module 00 - Setup & Prerequisites**:

```bash
cd 00-setup-and-prerequisites
cat README.md
```

---

**Last Updated:** January 2026
**Modules:** 15 | **Exercises:** 150 | **Labs:** 15 | **Commands:** 500+

Happy learning! 🚀
