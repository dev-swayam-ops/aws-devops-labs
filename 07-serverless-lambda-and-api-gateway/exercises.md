# Exercises: Serverless - Lambda & API Gateway

Master serverless applications with Lambda and API Gateway.

## Exercise 1: Create Simple Lambda Function
**Difficulty:** ⭐ Easy

Deploy your first Lambda function.

**Tasks:**
1. Write Python function with handler
2. Create IAM execution role
3. Zip function code
4. Create Lambda function via CLI
5. Verify function created
6. Understand handler naming convention

**Success Criteria:** Function created and visible in Lambda console

---

## Exercise 2: Test Lambda Function Directly
**Difficulty:** ⭐ Easy

Invoke Lambda and understand responses.

**Tasks:**
1. Invoke function with simple payload
2. Invoke function with complex JSON payload
3. Check response in output file
4. View function logs in CloudWatch
5. Understand context object
6. Test with missing parameters

**Success Criteria:** Function invoked and returns correct response

---

## Exercise 3: Create REST API in API Gateway
**Difficulty:** ⭐⭐ Medium

Build HTTP API endpoint.

**Tasks:**
1. Create API Gateway REST API
2. Create resource (/users)
3. Create GET method
4. Create POST method
5. Test with curl before integration
6. View API structure in console

**Success Criteria:** API created with methods

---

## Exercise 4: Integrate Lambda with API Gateway
**Difficulty:** ⭐⭐ Medium

Connect Lambda to REST API.

**Tasks:**
1. Create Lambda function for API
2. Create integration between API method and Lambda
3. Grant API Gateway permission to invoke Lambda
4. Deploy API to stage (dev/prod)
5. Call API endpoint via curl
6. Troubleshoot 502 errors if any

**Success Criteria:** API successfully invokes Lambda

---

## Exercise 5: Query Parameters and Path Parameters
**Difficulty:** ⭐⭐ Medium

Extract parameters from API requests.

**Tasks:**
1. Create resource with path parameter: /users/{id}
2. Write Lambda to extract path parameter
3. Create query string parameter handling
4. Invoke API with query: ?name=Alice&age=30
5. Return parameters in response
6. Validate parameter types

**Success Criteria:** Parameters correctly extracted and returned

---

## Exercise 6: Environment Variables
**Difficulty:** ⭐⭐ Medium

Use environment variables in Lambda.

**Tasks:**
1. Create Lambda function
2. Set environment variables (DB_HOST, API_KEY, etc.)
3. Read variables in code: `os.environ.get('KEY')`
4. Deploy function
5. Update environment variable
6. Verify new value used

**Success Criteria:** Environment variables accessible in Lambda

---

## Exercise 7: Lambda Permissions and IAM
**Difficulty:** ⭐⭐ Medium

Grant Lambda proper permissions.

**Tasks:**
1. Create Lambda with basic execution role
2. Add policy for S3 access (read, write, list)
3. Add policy for DynamoDB access
4. Test with S3 operation
5. Create custom policy
6. Understand least privilege

**Success Criteria:** Lambda can access S3 and DynamoDB

---

## Exercise 8: Lambda Async Invocation
**Difficulty:** ⭐⭐ Medium

Invoke Lambda asynchronously.

**Tasks:**
1. Create Lambda function
2. Invoke with `--invocation-type Event` (async)
3. Function returns immediately, executes in background
4. Check CloudWatch logs for execution
5. Compare async vs sync response times
6. Setup Dead Letter Queue (DLQ) for failures

**Success Criteria:** Async invocation and execution confirmed in logs

---

## Exercise 9: API Gateway Deployment and Stages
**Difficulty:** ⭐⭐ Medium

Manage multiple API environments.

**Tasks:**
1. Create API with Lambda integration
2. Deploy to dev stage
3. Deploy to prod stage
4. Access API in both stages
5. Update function and redeploy
6. Understand stage variables

**Success Criteria:** Different stages accessible with different endpoints

---

## Exercise 10: Lambda Monitoring and Troubleshooting
**Difficulty:** ⭐⭐ Medium

Monitor function performance and debug issues.

**Tasks:**
1. Invoke Lambda multiple times
2. View metrics: Duration, Errors, Throttles
3. Check CloudWatch logs for errors
4. Increase timeout and retry
5. Monitor API Gateway request count
6. Set up CloudWatch alarm for errors

**Success Criteria:** Can monitor and debug Lambda execution

---

**Estimated Time:** 120 minutes  
**Difficulty Range:** Easy → Medium  
**Skills Tested:** Lambda, API Gateway, IAM, CloudWatch
