# Solutions: CI/CD and Deployments

Complete solutions for CI/CD exercises.

## Exercise 1: Create CodeCommit Repository

**Solution:**

```bash
# Create repository
aws codecommit create-repository \
  --repository-name my-app \
  --description "My application"

# Output shows repository details

export REPO_NAME="my-app"
export REPO_URL="https://git-codecommit.us-east-1.amazonaws.com/v1/repos/my-app"

# Configure Git credentials (AWS CodeCommit)
# Follow AWS docs for HTTPS Git credentials

# Clone repository
git clone $REPO_URL
cd my-app

# Create application file
echo "Hello World" > README.md

# Create initial commit
git add README.md
git commit -m "Initial commit"

# Push to repository
git push origin master

# Output shows:
# Counting objects: 3, done.
# To https://git-codecommit...
# [new branch]      master -> master

# View commit history
git log --oneline

# Create branch
git checkout -b develop
git push origin develop
```

**Explanation:**  
CodeCommit is AWS's Git service. HTTPS requires Git credentials. Branches allow parallel development. Commits trigger pipeline.

---

## Exercise 2: Create CodeBuild Project

**Solution:**

```bash
# Create S3 bucket for artifacts
aws s3 mb s3://my-codebuild-artifacts-$(date +%s)

# Create IAM role for CodeBuild
aws iam create-role \
  --role-name codebuild-role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "codebuild.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# Attach policies
aws iam attach-role-policy \
  --role-name codebuild-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess

# Create CodeBuild project
aws codebuild create-project \
  --name my-build \
  --source type=CODECOMMIT,location=https://git-codecommit.us-east-1.amazonaws.com/v1/repos/my-app \
  --artifacts type=S3,location=my-codebuild-artifacts-1705326600 \
  --environment type=LINUX_CONTAINER,image=aws/codebuild/standard:5.0,computeType=BUILD_GENERAL1_SMALL \
  --service-role arn:aws:iam::123456789012:role/codebuild-role

# Start build
BUILD_ID=$(aws codebuild start-build --project-name my-build \
  --query 'build.id' --output text)

# Wait for build
aws codebuild batch-get-builds --ids $BUILD_ID \
  --query 'builds[0].buildStatus'

# View build logs
aws logs tail /aws/codebuild/my-build --follow

# List artifacts
aws s3 ls s3://my-codebuild-artifacts-1705326600
```

**Explanation:**  
CodeBuild requires IAM role with S3 access. Standard:5.0 image includes common build tools (git, Maven, npm). Build ID tracks specific execution.

---

## Exercise 3: Build Phases

**Solution:**

```bash
# Create buildspec.yml
cat > buildspec.yml << 'EOF'
version: 0.2

phases:
  install:
    commands:
      - echo "Installing dependencies..."
      - apt-get update -y
      - apt-get install -y curl
  
  pre_build:
    commands:
      - echo "Running pre-build tasks..."
      - echo "Node version:" && node --version
  
  build:
    commands:
      - echo "Building application..."
      - echo "<h1>Hello CI/CD</h1>" > index.html
      - ls -la
  
  post_build:
    commands:
      - echo "Running post-build tasks..."
      - echo "Build completed at $(date)"

artifacts:
  files:
    - index.html
    - README.md
  name: BuildArtifact

cache:
  paths:
    - '/root/.npm/**/*'
EOF

# Commit buildspec.yml
git add buildspec.yml
git commit -m "Add buildspec.yml"
git push origin master

# Start build
aws codebuild start-build --project-name my-build

# Check build output
aws codebuild batch-get-builds --ids BUILD_ID \
  --query 'builds[0].[buildStatus,logs.groupName,logs.streamName]'

# View logs
aws logs tail /aws/codebuild/my-build --follow
```

**Explanation:**  
Buildspec.yml defines build process. Phases: install (dependencies), pre_build (setup), build (compile), post_build (package). Artifacts defined at end.

---

## Exercise 4: Create CodePipeline

**Solution:**

```bash
# Create S3 bucket for pipeline artifacts
aws s3 mb s3://my-pipeline-artifacts-$(date +%s)

# Create pipeline role
aws iam create-role \
  --role-name codepipeline-role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "codepipeline.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# Attach policies
aws iam attach-role-policy \
  --role-name codepipeline-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess

aws iam attach-role-policy \
  --role-name codepipeline-role \
  --policy-arn arn:aws:iam::aws:policy/AWSCodeBuildAdminAccess

# Create pipeline JSON
cat > pipeline.json << 'EOF'
{
  "pipeline": {
    "name": "my-pipeline",
    "roleArn": "arn:aws:iam::123456789012:role/codepipeline-role",
    "artifactStore": {
      "type": "S3",
      "location": "my-pipeline-artifacts-1705326600"
    },
    "stages": [
      {
        "name": "Source",
        "actions": [{
          "name": "SourceAction",
          "actionTypeId": {
            "category": "Source",
            "owner": "AWS",
            "provider": "CodeCommit",
            "version": "1"
          },
          "configuration": {
            "RepositoryName": "my-app",
            "BranchName": "master"
          },
          "outputArtifacts": [{"name": "SourceOutput"}]
        }]
      },
      {
        "name": "Build",
        "actions": [{
          "name": "BuildAction",
          "actionTypeId": {
            "category": "Build",
            "owner": "AWS",
            "provider": "CodeBuild",
            "version": "1"
          },
          "configuration": {"ProjectName": "my-build"},
          "inputArtifacts": [{"name": "SourceOutput"}],
          "outputArtifacts": [{"name": "BuildOutput"}]
        }]
      }
    ]
  }
}
EOF

# Create pipeline
aws codepipeline create-pipeline --cli-input-json file://pipeline.json

# Get pipeline state
aws codepipeline get-pipeline-state --name my-pipeline

# Manually trigger pipeline
aws codepipeline start-pipeline-execution --name my-pipeline
```

**Explanation:**  
Pipeline orchestrates stages. Each action has input/output artifacts. Source outputs to Build, Build processes it. Pipeline status tracks execution.

---

## Exercise 5: Artifact Passing

**Solution:**

```bash
# Pipeline automatically handles artifact passing
# Source stage output: SourceOutput artifact
# Build stage: consumes SourceOutput, produces BuildOutput
# Deploy stage: consumes BuildOutput

# Verify artifact bucket
aws s3 ls s3://my-pipeline-artifacts-1705326600/ --recursive

# Output shows:
# BuildOutput/
# SourceOutput/

# Download artifact to inspect
aws s3 cp s3://my-pipeline-artifacts-1705326600/BuildOutput/index.html . 

# View artifact
cat index.html
# <h1>Hello CI/CD</h1>
```

**Explanation:**  
Artifacts stored in S3. Each stage gets input artifacts, produces output artifacts. Names must match between stages.

---

## Exercise 6: CodeDeploy Application

**Solution:**

```bash
# Create CodeDeploy application
aws deploy create-app --application-name my-app

# Create deployment group
aws deploy create-deployment-group \
  --application-name my-app \
  --deployment-group-name production \
  --service-role-arn arn:aws:iam::123456789012:role/codedeploy-role \
  --deployment-config-name CodeDeployDefault.AllAtOnce \
  --ec2-tag-filters Key=Environment,Value=prod,Type=KEY_AND_VALUE

# Verify deployment group
aws deploy get-deployment-group \
  --application-name my-app \
  --deployment-group-name production

# Create deployment
aws deploy create-deployment \
  --application-name my-app \
  --deployment-group-name production \
  --s3-location s3://bucket/app.zip \
  --deployment-config-name CodeDeployDefault.AllAtOnce

# Get deployment status
aws deploy get-deployment --deployment-id d-XXXXXXXXXX \
  --query 'deploymentInfo.[status,targetInstances.healthy]'
```

**Explanation:**  
Deployment group targets EC2 instances by tag. CodeDeploy agent must run on EC2. Deployment config: AllAtOnce (all at once), OneAtATime, HalfAtATime.

---

## Exercise 7: AppSpec Configuration

**Solution:**

```bash
# Create appspec.yml
cat > appspec.yml << 'EOF'
version: 0.0

Resources:
  - TargetService:
      Type: AWS::EC2::Instance
      Properties:
        Tags:
          - Key: Environment
            Value: prod

Files:
  - source: /
    destination: /var/www/html

Hooks:
  ApplicationStart:
    - Location: scripts/start.sh
      Timeout: 300
  ApplicationStop:
    - Location: scripts/stop.sh
      Timeout: 300
  ValidateService:
    - Location: scripts/validate.sh
      Timeout: 300
EOF

# Create scripts directory
mkdir -p scripts

# Create start script
cat > scripts/start.sh << 'EOF'
#!/bin/bash
cd /var/www/html
echo "Server started at $(date)" > status.txt
EOF

chmod +x scripts/start.sh

# Commit appspec
git add appspec.yml scripts/
git commit -m "Add appspec and deployment scripts"
git push origin master

# Verify appspec exists
cat appspec.yml
```

**Explanation:**  
AppSpec defines deployment. Hooks execute at lifecycle events. Files specify source/destination. Scripts run on EC2 during deployment.

---

## Exercise 8: Approval Gate

**Solution:**

```bash
# Update pipeline with approval stage
cat > pipeline-with-approval.json << 'EOF'
{
  "pipeline": {
    "name": "my-pipeline",
    "stages": [
      { "name": "Source", "actions": [...] },
      { "name": "Build", "actions": [...] },
      {
        "name": "Approval",
        "actions": [{
          "name": "ManualApproval",
          "actionTypeId": {
            "category": "Approval",
            "owner": "AWS",
            "provider": "Manual",
            "version": "1"
          },
          "configuration": {
            "CustomData": "Please review build before deploying to production"
          }
        }]
      },
      { "name": "Deploy", "actions": [...] }
    ]
  }
}
EOF

# Update pipeline
aws codepipeline update-pipeline --cli-input-json file://pipeline-with-approval.json

# Get approval details
aws codepipeline get-pipeline-state --name my-pipeline \
  --query 'stageStates[?stageName==`Approval`]'

# Put approval result (approve)
aws codepipeline put-approval-result \
  --pipeline-name my-pipeline \
  --stage-name Approval \
  --action-name ManualApproval \
  --result status=Approved,summary="Approved for production"
```

**Explanation:**  
Approval gate pauses pipeline. Manual approver must approve before continuing. SNS notifies approvers. Used for production deployments.

---

## Exercise 9: Monitor Execution

**Solution:**

```bash
# Get pipeline execution history
aws codepipeline list-pipeline-executions --pipeline-name my-pipeline \
  --query 'pipelineExecutionSummaries[*].[pipelineExecutionId,status,startTime]'

# Get current execution status
aws codepipeline get-pipeline-state --name my-pipeline

# Output shows each stage and action status

# View CodeBuild logs
BUILD_LOG=$(aws codepipeline get-pipeline-state --name my-pipeline \
  --query 'stageStates[1].actionStates[0].latestExecution.externalExecutionUrl' --output text)

# View CodeDeploy events
DEPLOYMENT_ID=$(aws codepipeline get-pipeline-state --name my-pipeline \
  --query 'stageStates[2].actionStates[0].latestExecution.externalExecutionId' --output text)

aws deploy get-deployment --deployment-id $DEPLOYMENT_ID \
  --query 'deploymentInfo.[status,creator,createTime]'
```

**Explanation:**  
Pipeline state shows stage and action status. External execution URLs link to CodeBuild and CodeDeploy. Logs available in CloudWatch.

---

## Exercise 10: End-to-End Workflow

**Solution:**

```bash
# Make code change
cat > index.html << 'EOF'
<h1>Hello CI/CD v2</h1>
<p>Automatically deployed via pipeline</p>
EOF

# Commit change
git add index.html
git commit -m "Update app version"
git push origin master

# Output shows:
# CodePipeline detects commit
# Source stage: Fetch new code
# Build stage: Compile and package
# Deploy stage: Deploy to EC2

# Monitor pipeline
aws codepipeline get-pipeline-state --name my-pipeline \
  --query 'stageStates[*].[stageName,latestExecution.status]'

# Output:
# Source   | Succeeded
# Build    | Succeeded
# Approval | InProgress
# Deploy   | NotStarted

# Approve deployment
aws codepipeline put-approval-result \
  --pipeline-name my-pipeline \
  --stage-name Approval \
  --action-name ManualApproval \
  --result status=Approved

# Deploy continues...
# Verify on EC2: curl http://ec2-instance/
# Shows: Hello CI/CD v2
```

**Explanation:**  
Push to CodeCommit triggers pipeline. Pipeline automatically builds and deploys. No manual build commands needed. Full automation from commit to production.

---

**Summary:**  
Master CI/CD automation with AWS. Deploy confidently with automated testing and approval gates!
