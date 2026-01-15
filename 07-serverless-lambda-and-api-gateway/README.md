# Serverless - Lambda & API Gateway

Learn serverless computing with AWS Lambda and REST APIs with API Gateway.

## What You'll Learn

- Lambda functions (creating, deploying, testing, monitoring)
- Lambda invocation models (synchronous, asynchronous, event-driven)
- IAM roles and permissions for Lambda
- API Gateway (REST API creation, integration, deployment)
- Lambda triggers and event sources
- Serverless application architecture

**Estimated Time:** 90 minutes

## Prerequisites

- AWS account with CLI configured
- Basic Python or Node.js knowledge
- IAM and VPC concepts
- REST API basics

## Key Concepts

### Lambda
**Serverless Compute** - Run code without managing servers.

- **Function:** Unit of deployment (code + runtime + configuration)
- **Runtime:** Language execution environment (Python, Node.js, Java, Go, etc.)
- **Handler:** Entry point function that processes events
- **Role:** IAM role defining permissions for Lambda
- **Trigger:** Event source that invokes Lambda (API Gateway, S3, SQS, etc.)
- **Concurrency:** Maximum simultaneous function executions

### API Gateway
**REST API Service** - Create HTTP APIs that invoke backend services.

- **API:** HTTP endpoint accessible via URL
- **Resource:** Path in API (/users, /posts, etc.)
- **Method:** HTTP verb (GET, POST, PUT, DELETE)
- **Integration:** Connection to backend (Lambda, HTTP, AWS service)
- **Stage:** API version (dev, prod, test)
- **Model:** Request/response schema validation

## Hands-on Lab

### Step 1: Create Lambda Function (10 minutes)

```bash
# Create function code
cat > lambda_function.py << 'EOF'
def lambda_handler(event, context):
    """
    Simple Lambda handler that returns a greeting.
    event: Input event (API Gateway, direct invocation, etc.)
    context: Lambda runtime information
    """
    name = event.get('name', 'World')
    return {
        'statusCode': 200,
        'body': f'Hello, {name}!'
    }
EOF

# Create function role
aws iam create-role \
  --role-name lambda-execution-role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "lambda.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# Attach basic execution policy
aws iam attach-role-policy \
  --role-name lambda-execution-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

# Zip function
zip function.zip lambda_function.py

# Create Lambda function
aws lambda create-function \
  --function-name my-greeting-function \
  --runtime python3.11 \
  --role arn:aws:iam::123456789012:role/lambda-execution-role \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://function.zip

# Output shows function ARN and configuration
export FUNCTION_ARN="arn:aws:lambda:us-east-1:123456789012:function:my-greeting-function"
```

### Step 2: Test Lambda Function (5 minutes)

```bash
# Invoke function with payload
aws lambda invoke \
  --function-name my-greeting-function \
  --payload '{"name": "Alice"}' \
  response.json

# View response
cat response.json
# Output: {"statusCode": 200, "body": "Hello, Alice!"}

# Check logs in CloudWatch
aws logs tail /aws/lambda/my-greeting-function --follow
```

### Step 3: Create API Gateway REST API (15 minutes)

```bash
# Create API
aws apigateway create-rest-api \
  --name my-greeting-api \
  --description "Greeting API with Lambda"

# Output shows API ID
export API_ID="abc123def456"

# Get root resource ID
aws apigateway get-resources --rest-api-id $API_ID \
  --query 'items[0].id' --output text
export ROOT_ID="xyz789"

# Create /hello resource
aws apigateway create-resource \
  --rest-api-id $API_ID \
  --parent-id $ROOT_ID \
  --path-part hello

# Output shows resource ID
export RESOURCE_ID="resource123"

# Create GET method
aws apigateway put-method \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method GET \
  --authorization-type NONE

# Integrate with Lambda
aws apigateway put-integration \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method GET \
  --type AWS_PROXY \
  --integration-http-method POST \
  --uri arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/$FUNCTION_ARN/invocations

# Grant API Gateway permission to invoke Lambda
aws lambda add-permission \
  --function-name my-greeting-function \
  --statement-id apigateway-access \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:us-east-1:123456789012:$API_ID/*/*"

# Deploy API to stage
aws apigateway create-deployment \
  --rest-api-id $API_ID \
  --stage-name prod

# Get API endpoint
export API_ENDPOINT="https://$API_ID.execute-api.us-east-1.amazonaws.com/prod"
```

### Step 4: Test API (5 minutes)

```bash
# Call API via curl
curl "$API_ENDPOINT/hello?name=Bob"
# Output: {"statusCode": 200, "body": "Hello, Bob!"}

# Test with POST
curl -X POST "$API_ENDPOINT/hello" \
  -H "Content-Type: application/json" \
  -d '{"name": "Charlie"}'
```

### Step 5: Monitor and Cleanup (10 minutes)

```bash
# View Lambda metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/Lambda \
  --metric-name Duration \
  --dimensions Name=FunctionName,Value=my-greeting-function \
  --start-time 2024-01-15T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z \
  --period 300 \
  --statistics Average,Maximum

# Delete resources
aws apigateway delete-rest-api --rest-api-id $API_ID
aws lambda delete-function --function-name my-greeting-function
aws iam delete-role-policy --role-name lambda-execution-role --policy-name service-role
aws iam delete-role --role-name lambda-execution-role
```

## Validation

```bash
# Verify function works
aws lambda invoke --function-name my-greeting-function \
  --payload '{}' output.json

# Verify API accessible
curl -I https://abc123.execute-api.us-east-1.amazonaws.com/prod/hello
# Should return 200 OK
```

## Cleanup

```bash
# Delete API Gateway
aws apigateway delete-rest-api --rest-api-id $API_ID

# Delete Lambda function
aws lambda delete-function --function-name my-greeting-function

# Delete IAM role (remove attached policies first)
aws iam detach-role-policy \
  --role-name lambda-execution-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name lambda-execution-role
```

## Common Mistakes

1. **Missing lambda:InvokeFunction permission** - API Gateway can't call Lambda
2. **IAM role not attached** - Lambda can't execute or write logs
3. **Incorrect handler syntax** - Must be `filename.function_name`
4. **Timeout errors** - Default 3 seconds, may be too short for some operations
5. **Cold starts slow** - First invocation takes longer, provisioned concurrency helps
6. **Forgetting to deploy API** - Changes only live after deployment

## Troubleshooting

**Lambda timeout:**
```bash
# Check timeout setting
aws lambda get-function-configuration --function-name my-greeting-function \
  --query 'Timeout'

# Update timeout (max 15 minutes)
aws lambda update-function-configuration \
  --function-name my-greeting-function \
  --timeout 60
```

**API Gateway 502 Bad Gateway:**
```bash
# Check Lambda logs
aws logs tail /aws/lambda/my-greeting-function --follow

# Verify integration response
aws apigateway get-integration \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method GET
```

**Cold start latency:**
```bash
# View duration metric
aws cloudwatch get-metric-statistics \
  --namespace AWS/Lambda \
  --metric-name Duration \
  --dimensions Name=FunctionName,Value=my-greeting-function \
  --start-time 2024-01-15T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z \
  --period 60 \
  --statistics Average

# Solution: Use provisioned concurrency or optimize code
```

## Next Steps

- [Databases](../08-databases/README.md)
- [CI/CD and Deployments](../09-ci-cd-and-deployments/README.md)
- Advanced: Step Functions, Lambda Layers, Async invocation, Event filtering

---

**Time to complete:** 90 minutes  
**Difficulty:** Beginner → Intermediate
