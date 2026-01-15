# Cheatsheet: CI/CD and Deployments

Quick reference for AWS CodePipeline, CodeBuild, and CodeDeploy.

## CodeCommit

| Command | Purpose | Example |
|---------|---------|---------|
| `aws codecommit create-repository` | Create repository | `aws codecommit create-repository --repository-name my-app --description "App repo"` |
| `aws codecommit list-repositories` | List repositories | `aws codecommit list-repositories` |
| `aws codecommit delete-repository` | Delete repository | `aws codecommit delete-repository --repository-name my-app` |
| `git clone` | Clone repository | `git clone https://git-codecommit.us-east-1.amazonaws.com/v1/repos/my-app` |
| `git push` | Push commits | `git push origin master` |

## CodeBuild

| Command | Purpose | Example |
|---------|---------|---------|
| `aws codebuild create-project` | Create build project | `aws codebuild create-project --name my-build --source type=CODECOMMIT,location=URL --artifacts type=S3,location=bucket` |
| `aws codebuild start-build` | Start build | `aws codebuild start-build --project-name my-build` |
| `aws codebuild batch-get-builds` | Get build details | `aws codebuild batch-get-builds --ids BUILD_ID` |
| `aws codebuild list-projects` | List projects | `aws codebuild list-projects` |
| `aws codebuild delete-project` | Delete project | `aws codebuild delete-project --name my-build` |

## CodePipeline

| Command | Purpose | Example |
|---------|---------|---------|
| `aws codepipeline create-pipeline` | Create pipeline | `aws codepipeline create-pipeline --cli-input-json file://pipeline.json` |
| `aws codepipeline get-pipeline` | Get pipeline config | `aws codepipeline get-pipeline --name my-pipeline` |
| `aws codepipeline get-pipeline-state` | Get execution status | `aws codepipeline get-pipeline-state --name my-pipeline` |
| `aws codepipeline start-pipeline-execution` | Trigger pipeline | `aws codepipeline start-pipeline-execution --pipeline-name my-pipeline` |
| `aws codepipeline list-pipeline-executions` | List executions | `aws codepipeline list-pipeline-executions --pipeline-name my-pipeline` |
| `aws codepipeline delete-pipeline` | Delete pipeline | `aws codepipeline delete-pipeline --name my-pipeline` |
| `aws codepipeline put-approval-result` | Approve stage | `aws codepipeline put-approval-result --pipeline-name my-pipeline --stage-name Approval --action-name ManualApproval --result status=Approved` |

## CodeDeploy

| Command | Purpose | Example |
|---------|---------|---------|
| `aws deploy create-app` | Create application | `aws deploy create-app --application-name my-app` |
| `aws deploy create-deployment-group` | Create deployment group | `aws deploy create-deployment-group --application-name my-app --deployment-group-name prod` |
| `aws deploy create-deployment` | Create deployment | `aws deploy create-deployment --application-name my-app --deployment-group-name prod --s3-location s3://bucket/app.zip` |
| `aws deploy get-deployment` | Get deployment status | `aws deploy get-deployment --deployment-id d-XXXXXXXXXX` |
| `aws deploy list-deployments` | List deployments | `aws deploy list-deployments --application-name my-app` |
| `aws deploy delete-app` | Delete application | `aws deploy delete-app --application-name my-app` |

## Buildspec.yml Example

```yaml
version: 0.2

phases:
  install:
    commands:
      - echo "Installing dependencies..."
      - apt-get update
  
  pre_build:
    commands:
      - echo "Pre-build phase..."
      - npm install
  
  build:
    commands:
      - echo "Building..."
      - npm run build
  
  post_build:
    commands:
      - echo "Post-build phase..."

artifacts:
  files:
    - index.html
    - src/**/*
  name: BuildArtifact

cache:
  paths:
    - '/root/.npm/**/*'
```

## AppSpec.yml Example

```yaml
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
  ApplicationStop:
    - Location: scripts/stop.sh
      Timeout: 300
  BeforeInstall:
    - Location: scripts/before-install.sh
  AfterInstall:
    - Location: scripts/after-install.sh
  ApplicationStart:
    - Location: scripts/start.sh
      Timeout: 300
  ValidateService:
    - Location: scripts/validate.sh
      Timeout: 300
```

## Pipeline JSON Structure

```json
{
  "pipeline": {
    "name": "my-pipeline",
    "roleArn": "arn:aws:iam::123456789012:role/codepipeline-role",
    "artifactStore": {
      "type": "S3",
      "location": "my-artifacts-bucket"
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
```

## CodeBuild Environment Variables

| Variable | Purpose | Example |
|----------|---------|---------|
| `$CODEBUILD_BUILD_ID` | Build ID | `my-build:12345678...` |
| `$CODEBUILD_BUILD_NUMBER` | Build number | `1` |
| `$CODEBUILD_SOURCE_REPO_URL` | Repository URL | `https://git-codecommit...` |
| `$CODEBUILD_INITIATOR` | Who triggered build | `arn:aws:iam::...` |
| `$CODEBUILD_RESOLVED_SOURCE_VERSION` | Commit hash | `abc123def456...` |

## Deployment Configs

| Config | Behavior | Use Case |
|--------|----------|----------|
| AllAtOnce | Deploy to all at once | Dev/test |
| HalfAtATime | Deploy to 50% | Blue-green |
| OneAtATime | Deploy one by one | Production |
| Custom | Custom percentage | Canary deployments |

## Common Issues

```bash
# Build fails - check logs
aws logs tail /aws/codebuild/PROJECT_NAME --follow

# Pipeline doesn't trigger - verify repo and branch
aws codepipeline get-pipeline --name PIPELINE_NAME

# Deployment fails - check CodeDeploy agent
ssh ec2-instance
sudo tail -f /var/log/codedeploy-agent/codedeploy-agent.log

# Can't find artifact - verify S3 bucket and permissions
aws s3 ls s3://ARTIFACT_BUCKET --recursive
```

## Git Commands for CI/CD

```bash
# Clone repository
git clone REPO_URL

# Create branch
git checkout -b feature-branch

# Commit changes
git add .
git commit -m "Feature description"

# Push to trigger pipeline
git push origin master

# View commit history
git log --oneline

# Reset to previous commit
git reset --hard HEAD~1
```

## IAM Policies

**CodeBuild minimum:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:*"],
      "Resource": "arn:aws:s3:::*"
    },
    {
      "Effect": "Allow",
      "Action": ["logs:*"],
      "Resource": "arn:aws:logs:*:*:*"
    }
  ]
}
```

**CodePipeline minimum:**
```json
{
  "Effect": "Allow",
  "Action": [
    "s3:*",
    "codebuild:BatchGetBuilds",
    "codebuild:BatchGetProjects",
    "codedeploy:CreateDeployment",
    "codedeploy:GetDeployment"
  ],
  "Resource": "*"
}
```

---

**Next:** [Infrastructure as Code](../10-infrastructure-as-code/README.md)
