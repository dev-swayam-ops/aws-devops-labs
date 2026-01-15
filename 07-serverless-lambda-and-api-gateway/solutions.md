# Solutions: Serverless - Lambda & API Gateway

Complete solutions for Lambda and API Gateway exercises.

## Exercise 1: Create Simple Lambda Function

**Solution:**

```bash
# Create Python function
cat > lambda_function.py << 'EOF'
def lambda_handler(event, context):
    """Lambda handler function"""
    return {
        'statusCode': 200,
        'body': 'Hello from Lambda!'
    }
EOF

# Create IAM role
aws iam create-role \
  --role-name lambda-basic-role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "lambda.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# Attach execution policy
aws iam attach-role-policy \
  --role-name lambda-basic-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

# Zip function
zip function.zip lambda_function.py

# Create function
aws lambda create-function \
  --function-name hello-world \
  --runtime python3.11 \
  --role arn:aws:iam::123456789012:role/lambda-basic-role \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://function.zip

# Output shows function created
# Handler format: filename.function_name
```

**Explanation:**  
Handler = entry point. Format: `module.function`. Role required for execution and CloudWatch logs. Runtime specifies language version.

---

## Exercise 2: Test Lambda Function

**Solution:**

```bash
# Simple invocation
aws lambda invoke \
  --function-name hello-world \
  response.json

# View response
cat response.json
# Output: {"statusCode": 200, "body": "Hello from Lambda!"}

# Invocation with payload
aws lambda invoke \
  --function-name hello-world \
  --payload '{"name": "Alice", "age": 30}' \
  response.json

# Updated handler
cat > lambda_function.py << 'EOF'
def lambda_handler(event, context):
    name = event.get('name', 'Unknown')
    age = event.get('age', 0)
    return {
        'statusCode': 200,
        'message': f'Hello {name}, you are {age} years old'
    }
EOF

# Update function code
zip function.zip lambda_function.py
aws lambda update-function-code \
  --function-name hello-world \
  --zip-file fileb://function.zip

# Test with payload
aws lambda invoke \
  --function-name hello-world \
  --payload '{"name":"Bob","age":25}' \
  response.json

# View logs
aws logs tail /aws/lambda/hello-world --follow

# Output shows function execution and print statements
```

**Explanation:**  
Event = invocation payload. Context = runtime info (function name, request ID, memory). Logs auto-sent to CloudWatch.

---

## Exercise 3: Create REST API

**Solution:**

```bash
# Create API
aws apigateway create-rest-api \
  --name user-api \
  --description "User management API"

# Output shows API ID
export API_ID="abc123def456"

# Get root resource
ROOT_ID=$(aws apigateway get-resources --rest-api-id $API_ID \
  --query 'items[0].id' --output text)

# Create /users resource
aws apigateway create-resource \
  --rest-api-id $API_ID \
  --parent-id $ROOT_ID \
  --path-part users

# Output shows resource ID
export RESOURCE_ID="resource123"

# Create GET method
aws apigateway put-method \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method GET \
  --authorization-type NONE

# Create POST method
aws apigateway put-method \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method POST \
  --authorization-type NONE

# List methods
aws apigateway get-resource --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID
```

**Explanation:**  
API = collection of resources. Resource = path (/users). Method = HTTP verb. Authorization controls access.

---

## Exercise 4: Integrate Lambda with API Gateway

**Solution:**

```bash
# Create Lambda function for API
cat > api_handler.py << 'EOF'
def lambda_handler(event, context):
    return {
        'statusCode': 200,
        'body': 'User API response'
    }
EOF

# Create and deploy function
zip api.zip api_handler.py
aws lambda create-function \
  --function-name user-api-function \
  --runtime python3.11 \
  --role arn:aws:iam::123456789012:role/lambda-basic-role \
  --handler api_handler.lambda_handler \
  --zip-file fileb://api.zip

export FUNCTION_ARN="arn:aws:lambda:us-east-1:123456789012:function:user-api-function"

# Integrate GET method with Lambda
aws apigateway put-integration \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method GET \
  --type AWS_PROXY \
  --integration-http-method POST \
  --uri arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/$FUNCTION_ARN/invocations

# Grant permission
aws lambda add-permission \
  --function-name user-api-function \
  --statement-id apigateway-access \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com

# Deploy API
aws apigateway create-deployment \
  --rest-api-id $API_ID \
  --stage-name prod

# Test API
curl https://$API_ID.execute-api.us-east-1.amazonaws.com/prod/users

# Output: "User API response"
```

**Explanation:**  
Integration type AWS_PROXY = full request/response control. API Gateway invokes Lambda synchronously and returns response.

---

## Exercise 5: Path and Query Parameters

**Solution:**

```bash
# Create /users/{id} resource
aws apigateway create-resource \
  --rest-api-id $API_ID \
  --parent-id $RESOURCE_ID \
  --path-part "{id}"

export ID_RESOURCE="resource456"

# Create GET method
aws apigateway put-method \
  --rest-api-id $API_ID \
  --resource-id $ID_RESOURCE \
  --http-method GET \
  --authorization-type NONE

# Integrate with Lambda
aws apigateway put-integration \
  --rest-api-id $API_ID \
  --resource-id $ID_RESOURCE \
  --http-method GET \
  --type AWS_PROXY \
  --integration-http-method POST \
  --uri arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/$FUNCTION_ARN/invocations

# Lambda handler with parameters
cat > params_handler.py << 'EOF'
def lambda_handler(event, context):
    # Path parameter
    user_id = event['pathParameters']['id']
    
    # Query parameters
    params = event.get('queryStringParameters') or {}
    name = params.get('name', 'Unknown')
    
    return {
        'statusCode': 200,
        'body': f'User {user_id}, name: {name}'
    }
EOF

# Deploy and test
# curl "https://api.com/users/123?name=Alice"
# Output: "User 123, name: Alice"
```

**Explanation:**  
Path parameters in {braces}. Query parameters parsed from URL. Event contains pathParameters and queryStringParameters.

---

## Exercise 6: Environment Variables

**Solution:**

```bash
# Create function with environment variables
cat > env_handler.py << 'EOF'
import os

def lambda_handler(event, context):
    db_host = os.environ.get('DB_HOST', 'localhost')
    api_key = os.environ.get('API_KEY', 'key-not-set')
    
    return {
        'statusCode': 200,
        'database': db_host,
        'api_key_set': api_key != 'key-not-set'
    }
EOF

# Create function
zip env.zip env_handler.py
aws lambda create-function \
  --function-name env-function \
  --runtime python3.11 \
  --role arn:aws:iam::123456789012:role/lambda-basic-role \
  --handler env_handler.lambda_handler \
  --zip-file fileb://env.zip \
  --environment Variables="{DB_HOST=db.example.com,API_KEY=secret123}"

# Test
aws lambda invoke \
  --function-name env-function \
  response.json

# cat response.json shows environment values

# Update environment
aws lambda update-function-configuration \
  --function-name env-function \
  --environment Variables="{DB_HOST=db2.example.com,API_KEY=newsecret}"
```

**Explanation:**  
Environment variables stored in Lambda config. Use for secrets, configuration. Encrypted at rest by default.

---

## Exercise 7: Lambda IAM Permissions

**Solution:**

```bash
# Create policy for S3 access
cat > s3-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ]
    }
  ]
}
EOF

# Attach policy to role
aws iam put-role-policy \
  --role-name lambda-basic-role \
  --policy-name s3-access \
  --policy-document file://s3-policy.json

# Create function that uses S3
cat > s3_handler.py << 'EOF'
import boto3

s3 = boto3.client('s3')

def lambda_handler(event, context):
    response = s3.list_objects_v2(Bucket='my-bucket')
    return {
        'statusCode': 200,
        'files': len(response.get('Contents', []))
    }
EOF

# Deploy and test
# Function now has S3 permissions
```

**Explanation:**  
IAM role controls Lambda permissions. Principle of least privilege = only needed permissions. Use boto3 to access AWS services.

---

## Exercise 8: Async Lambda Invocation

**Solution:**

```bash
# Async invocation (returns immediately)
aws lambda invoke \
  --function-name hello-world \
  --invocation-type Event \
  --payload '{"message":"async"}' \
  response.json

# Response: RequestId, Status: 202 Accepted
# Function executes in background

# Sync invocation (waits for response)
aws lambda invoke \
  --function-name hello-world \
  --invocation-type RequestResponse \
  --payload '{"message":"sync"}' \
  response.json

# Response: Complete function response (slower)

# Check logs
aws logs tail /aws/lambda/hello-world --follow

# Create DLQ (Dead Letter Queue) for failures
aws sqs create-queue --queue-name lambda-dlq

# Attach DLQ to function
aws lambda update-function-configuration \
  --function-name hello-world \
  --dead-letter-config TargetArn=arn:aws:sqs:us-east-1:123456789012:lambda-dlq
```

**Explanation:**  
Event (async) = fire and forget. RequestResponse (sync) = wait for result. DLQ captures failed async invocations.

---

## Exercise 9: API Gateway Stages

**Solution:**

```bash
# Deploy to dev stage
aws apigateway create-deployment \
  --rest-api-id $API_ID \
  --stage-name dev

# Deploy to prod stage
aws apigateway create-deployment \
  --rest-api-id $API_ID \
  --stage-name prod

# Different endpoints
# Dev: https://abc123.execute-api.us-east-1.amazonaws.com/dev/users
# Prod: https://abc123.execute-api.us-east-1.amazonaws.com/prod/users

# Get stage variables
aws apigateway get-stage \
  --rest-api-id $API_ID \
  --stage-name prod

# Update function for dev (different version)
aws lambda update-function-code \
  --function-name user-api-function \
  --zip-file fileb://api-dev.zip

# Redeploy
aws apigateway create-deployment \
  --rest-api-id $API_ID \
  --stage-name dev

# Each stage can point to different Lambda version
```

**Explanation:**  
Stages = API versions. dev for testing, prod for customers. Can have different configurations and function aliases.

---

## Exercise 10: Monitor and Debug Lambda

**Solution:**

```bash
# View metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/Lambda \
  --metric-name Duration \
  --dimensions Name=FunctionName,Value=hello-world \
  --start-time 2024-01-15T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z \
  --period 300 \
  --statistics Average,Maximum

# View errors
aws cloudwatch get-metric-statistics \
  --namespace AWS/Lambda \
  --metric-name Errors \
  --dimensions Name=FunctionName,Value=hello-world \
  --start-time 2024-01-15T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z \
  --period 60 \
  --statistics Sum

# Check logs
aws logs filter-log-events \
  --log-group-name /aws/lambda/hello-world \
  --start-time $(date -d '1 hour ago' +%s)000 \
  --end-time $(date +%s)000

# Set CloudWatch alarm
aws cloudwatch put-metric-alarm \
  --alarm-name lambda-errors \
  --metric-name Errors \
  --namespace AWS/Lambda \
  --statistic Sum \
  --period 60 \
  --threshold 5 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --dimensions Name=FunctionName,Value=hello-world
```

**Explanation:**  
CloudWatch tracks Duration, Errors, Throttles, Concurrency. Alarms trigger on thresholds. Logs retained for troubleshooting.

---

**Summary:**  
Master serverless applications with Lambda and API Gateway. You're ready for production deployments!
