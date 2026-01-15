# CI/CD and Deployments

Learn continuous integration and deployment with AWS CodePipeline, CodeBuild, and CodeDeploy.

## What You'll Learn

- CI/CD concepts and benefits
- AWS CodePipeline - orchestration
- AWS CodeBuild - building and testing
- AWS CodeDeploy - deployment automation
- GitHub/CodeCommit integration
- Infrastructure as Code deployment

**Estimated Time:** 90 minutes

## Prerequisites

- AWS account with CLI configured
- GitHub or CodeCommit repository knowledge
- Basic application deployment concepts
- EC2 and IAM knowledge

## Key Concepts

### CodePipeline
**CI/CD Orchestration** - Automate build and deployment stages.

- **Pipeline:** Workflow from source to deployment
- **Stage:** Group of actions (Source, Build, Deploy)
- **Action:** Specific task (checkout code, build, test, deploy)
- **Artifact:** Output from one stage to next (built code)
- **Transition:** Movement between stages

### CodeBuild
**Build Service** - Compile and test code.

- **Project:** Build configuration
- **Build:** Single execution of project
- **Build Spec:** Steps in buildspec.yml (install, pre-build, build, post-build)
- **Environment:** Docker image for build (Linux, Windows)
- **Cache:** Speed up builds by caching dependencies

### CodeDeploy
**Deployment Service** - Automate application deployment.

- **Application:** Deployment target definition
- **Deployment Group:** Set of EC2 instances
- **Deployment Config:** How many instances at a time
- **AppSpec:** Deployment instructions (appspec.yml)
- **Lifecycle Events:** Hooks for deployment stages

## Hands-on Lab

### Step 1: Create CodeCommit Repository (10 minutes)

```bash
# Create CodeCommit repository
aws codecommit create-repository \
  --repository-name my-app \
  --description "My application"

# Output shows:
# {
#     "repositoryMetadata": {
#         "repositoryName": "my-app",
#         "repositoryArn": "arn:aws:codecommit:us-east-1:123456789012:my-app",
#         "cloneUrlHttp": "https://git-codecommit.us-east-1.amazonaws.com/v1/repos/my-app"
#     }
# }

export REPO_URL="https://git-codecommit.us-east-1.amazonaws.com/v1/repos/my-app"

# Clone repository
git clone $REPO_URL
cd my-app

# Create application files
cat > index.html << 'EOF'
<h1>Hello from CI/CD</h1>
EOF

cat > buildspec.yml << 'EOF'
version: 0.2
phases:
  build:
    commands:
      - echo "Building application..."
      - ls -la
artifacts:
  files:
    - index.html
EOF

# Commit and push
git add .
git commit -m "Initial commit"
git push origin master
```

### Step 2: Create CodeBuild Project (15 minutes)

```bash
# Create CodeBuild project
aws codebuild create-project \
  --name my-build \
  --source type=CODECOMMIT,location=$REPO_URL \
  --artifacts type=S3,location=my-build-artifacts \
  --environment type=LINUX_CONTAINER,image=aws/codebuild/standard:5.0,computeType=BUILD_GENERAL1_SMALL \
  --service-role arn:aws:iam::123456789012:role/codebuild-role

# Output shows project created

# List projects
aws codebuild list-projects

# Start build
aws codebuild start-build --project-name my-build

# Output shows:
# {
#     "build": {
#         "id": "my-build:12345678-1234-1234-1234-123456789012",
#         "buildStatus": "IN_PROGRESS"
#     }
# }

# Wait for build to complete
aws codebuild batch-get-builds --ids "my-build:12345678-1234-1234-1234-123456789012"
```

### Step 3: Create CodePipeline (20 minutes)

```bash
# Create S3 bucket for artifacts
aws s3 mb s3://my-pipeline-artifacts-$(date +%s)

export ARTIFACT_BUCKET="my-pipeline-artifacts-1705326600"

# Create pipeline role (IAM)
aws iam create-role \
  --role-name codepipeline-role \
  --assume-role-policy-document '{...}'

# Create CodePipeline
aws codepipeline create-pipeline \
  --cli-input-json '{
    "pipeline": {
      "name": "my-pipeline",
      "roleArn": "arn:aws:iam::123456789012:role/codepipeline-role",
      "artifactStore": {
        "type": "S3",
        "location": "'$ARTIFACT_BUCKET'"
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
            "configuration": {
              "ProjectName": "my-build"
            },
            "inputArtifacts": [{"name": "SourceOutput"}],
            "outputArtifacts": [{"name": "BuildOutput"}]
          }]
        },
        {
          "name": "Deploy",
          "actions": [{
            "name": "DeployAction",
            "actionTypeId": {
              "category": "Deploy",
              "owner": "AWS",
              "provider": "CodeDeploy",
              "version": "1"
            },
            "configuration": {
              "ApplicationName": "my-app",
              "DeploymentGroupName": "production"
            },
            "inputArtifacts": [{"name": "BuildOutput"}]
          }]
        }
      ]
    }
  }'

# List pipelines
aws codepipeline list-pipelines

# Get pipeline state
aws codepipeline get-pipeline-state --name my-pipeline
```

### Step 4: Create CodeDeploy Application (15 minutes)

```bash
# Create CodeDeploy application
aws deploy create-app \
  --application-name my-app

# Create deployment group
aws deploy create-deployment-group \
  --application-name my-app \
  --deployment-group-name production \
  --deployment-config-name CodeDeployDefault.AllAtOnce \
  --ec2-tag-filters "Key=Environment,Value=prod,Type=KEY_AND_VALUE"

# Create appspec.yml in repository
cat > appspec.yml << 'EOF'
version: 0.0
Resources:
  - TargetService:
      Type: AWS::EC2::Instance
      Properties:
        Tags:
          - Key: Environment
            Value: prod
Hooks:
  BeforeInstall:
    - Location: scripts/install.sh
  AfterInstall:
    - Location: scripts/start.sh
EOF

# Verify deployment group
aws deploy get-deployment-group \
  --application-name my-app \
  --deployment-group-name production
```

### Step 5: Monitor Pipeline Execution (10 minutes)

```bash
# Get pipeline execution history
aws codepipeline list-pipeline-executions --pipeline-name my-pipeline

# Get detailed execution status
aws codepipeline get-pipeline-state --name my-pipeline

# Output shows each stage status (Succeeded, InProgress, Failed)

# View CodeBuild logs
aws logs tail /aws/codebuild/my-build --follow

# View CodeDeploy events
aws deploy describe-deployment --deployment-id d-XXXXXXXXXX
```

## Validation

```bash
# Verify pipeline executes successfully
aws codepipeline get-pipeline-state --name my-pipeline \
  --query 'stageStates[*].[stageName,latestExecution.status]'

# Verify CodeDeploy deployment
aws deploy get-deployment --deployment-id d-XXXXXXXXXX \
  --query 'deploymentInfo.[status,targetInstances]'
```

## Cleanup

```bash
# Delete pipeline
aws codepipeline delete-pipeline --name my-pipeline

# Delete CodeBuild project
aws codebuild delete-project --name my-build

# Delete CodeDeploy application
aws deploy delete-app --application-name my-app

# Delete CodeCommit repository
aws codecommit delete-repository --repository-name my-app

# Delete S3 artifacts
aws s3 rb s3://$ARTIFACT_BUCKET --force
```

## Common Mistakes

1. **Missing IAM permissions** - Roles need CodeBuild, CodeDeploy, CodeCommit access
2. **Incorrect buildspec.yml** - Build steps won't execute
3. **AppSpec not in repository** - CodeDeploy can't find deployment instructions
4. **Artifact mismatch** - Stage output name doesn't match next stage input
5. **EC2 instances missing** - CodeDeploy needs target instances in deployment group
6. **CodeDeploy agent not running** - Deployment fails without agent on EC2

## Troubleshooting

**Pipeline stage fails:**
```bash
# Check stage action details
aws codepipeline get-pipeline --name my-pipeline

# View action execution details
aws codepipeline get-pipeline-state --name my-pipeline
```

**CodeBuild fails:**
```bash
# Check build logs
aws codebuild batch-get-builds --ids BUILD_ID --query 'builds[0].logs'

# View detailed logs
aws logs tail /aws/codebuild/my-build --follow
```

**CodeDeploy fails:**
```bash
# Check deployment status
aws deploy get-deployment --deployment-id DEPLOY_ID

# View instance logs
ssh -i key.pem ec2-user@instance
tail -f /var/log/codedeploy-agent/codedeploy-agent.log
```

## Next Steps

- [Infrastructure as Code](../10-infrastructure-as-code/README.md)
- [Monitoring and Observability](../11-monitoring-and-observability/README.md)
- Advanced: Blue-green deployments, canary deployments, approval actions

---

**Time to complete:** 90 minutes  
**Difficulty:** Beginner → Intermediate
