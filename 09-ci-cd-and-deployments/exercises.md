# Exercises: CI/CD and Deployments

Master continuous integration and deployment automation.

## Exercise 1: Create CodeCommit Repository
**Difficulty:** ⭐ Easy

Set up Git repository in AWS.

**Tasks:**
1. Create CodeCommit repository
2. Clone repository to local machine
3. Create application files
4. Commit and push code
5. View commit history
6. Create branch

**Success Criteria:** Code successfully pushed to CodeCommit

---

## Exercise 2: Create CodeBuild Project
**Difficulty:** ⭐ Easy

Set up build environment.

**Tasks:**
1. Create S3 bucket for artifacts
2. Create CodeBuild project
3. Create buildspec.yml
4. Start manual build
5. View build logs
6. Verify artifacts created

**Success Criteria:** Build completes successfully and creates artifacts

---

## Exercise 3: Configure Build Phases
**Difficulty:** ⭐⭐ Medium

Define build steps in buildspec.yml.

**Tasks:**
1. Create buildspec.yml with install phase
2. Add pre-build phase (dependencies)
3. Add build phase (compile, test)
4. Add post-build phase (package)
5. Define artifacts to save
6. Test build and verify output

**Success Criteria:** Build phases execute correctly

---

## Exercise 4: Create CodePipeline
**Difficulty:** ⭐⭐ Medium

Orchestrate CI/CD workflow.

**Tasks:**
1. Create CodePipeline with 3 stages
2. Configure Source stage (CodeCommit)
3. Configure Build stage (CodeBuild)
4. Configure Deploy stage (CodeDeploy)
5. Set up artifact bucket
6. Trigger pipeline manually

**Success Criteria:** Pipeline executes all 3 stages

---

## Exercise 5: CodePipeline Artifacts
**Difficulty:** ⭐⭐ Medium

Understand artifact passing between stages.

**Tasks:**
1. Create CodeBuild that outputs artifacts
2. Configure pipeline artifact store
3. Connect stages with artifact handoff
4. Build outputs to artifacts
5. Deploy consumes build artifacts
6. Verify artifact flow

**Success Criteria:** Artifacts pass between stages correctly

---

## Exercise 6: Create CodeDeploy Application
**Difficulty:** ⭐⭐ Medium

Set up deployment targets.

**Tasks:**
1. Create CodeDeploy application
2. Create deployment group with EC2 instances
3. Create appspec.yml
4. Define lifecycle event hooks
5. Deploy application revision
6. Verify deployment on EC2

**Success Criteria:** Application deployed to EC2 instances

---

## Exercise 7: AppSpec Configuration
**Difficulty:** ⭐⭐ Medium

Define deployment instructions.

**Tasks:**
1. Create appspec.yml with file mappings
2. Define hooks (install, start, stop, validate)
3. Define permissions and ownership
4. Add deployment scripts
5. Test appspec syntax
6. Verify deployment uses appspec

**Success Criteria:** Deployment follows appspec instructions

---

## Exercise 8: Pipeline Manual Approval
**Difficulty:** ⭐⭐ Medium

Add approval gates to pipeline.

**Tasks:**
1. Create pipeline with approval stage
2. Configure approval SNS notifications
3. Trigger pipeline
4. Approve stage transition
5. Continue to next stage
6. Understand approval use cases

**Success Criteria:** Approval gate works and pipeline continues after approval

---

## Exercise 9: Monitor Pipeline Execution
**Difficulty:** ⭐⭐ Medium

Track and debug pipeline runs.

**Tasks:**
1. Execute pipeline
2. View stage status in console
3. Check CodeBuild logs
4. Check CodeDeploy logs
5. View artifacts in S3
6. Troubleshoot failed stage

**Success Criteria:** Can identify and diagnose pipeline issues

---

## Exercise 10: End-to-End CI/CD Workflow
**Difficulty:** ⭐⭐ Medium

Complete pipeline from code to production.

**Tasks:**
1. Update code in CodeCommit
2. Commit code triggering pipeline
3. CodeBuild builds application
4. CodeDeploy deploys to EC2
5. Verify new version live
6. Understand full CI/CD flow

**Success Criteria:** Code change automatically deployed through full pipeline

---

**Estimated Time:** 120 minutes  
**Difficulty Range:** Easy → Medium  
**Skills Tested:** CodeCommit, CodeBuild, CodePipeline, CodeDeploy, CI/CD concepts
