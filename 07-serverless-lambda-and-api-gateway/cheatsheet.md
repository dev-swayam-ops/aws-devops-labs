# Cheatsheet: Serverless - Lambda & API Gateway

Quick reference for Lambda and API Gateway operations.

## Lambda Function Management

| Command | Purpose | Example |
|---------|---------|---------|
| `aws lambda create-function` | Create function | `aws lambda create-function --function-name hello --runtime python3.11 --role ROLE_ARN --handler handler.main --zip-file fileb://function.zip` |
| `aws lambda list-functions` | List functions | `aws lambda list-functions` |
| `aws lambda get-function` | Get function details | `aws lambda get-function --function-name hello` |
| `aws lambda update-function-code` | Update code | `aws lambda update-function-code --function-name hello --zip-file fileb://new.zip` |
| `aws lambda update-function-configuration` | Update config | `aws lambda update-function-configuration --function-name hello --timeout 60 --memory-size 256` |
| `aws lambda delete-function` | Delete function | `aws lambda delete-function --function-name hello` |

## Lambda Invocation

| Command | Purpose | Example |
|---------|---------|---------|
| `aws lambda invoke` | Call function | `aws lambda invoke --function-name hello --payload '{}' output.json` |
| `aws lambda invoke (Event)` | Async invocation | `aws lambda invoke --function-name hello --invocation-type Event --payload '{}' output.json` |
| `aws lambda invoke (RequestResponse)` | Sync invocation | `aws lambda invoke --function-name hello --invocation-type RequestResponse --payload '{}' output.json` |

## Lambda Configuration

| Command | Purpose | Example |
|---------|---------|---------|
| `aws lambda put-function-concurrency` | Set concurrency limit | `aws lambda put-function-concurrency --function-name hello --reserved-concurrent-executions 100` |
| `aws lambda delete-function-concurrency` | Remove limit | `aws lambda delete-function-concurrency --function-name hello` |
| `aws lambda tag-resource` | Add tags | `aws lambda tag-resource --resource arn:aws:lambda:region:account:function:hello --tags env=prod` |
| `aws lambda get-function-configuration` | Get config | `aws lambda get-function-configuration --function-name hello` |

## Lambda Permissions

| Command | Purpose | Example |
|---------|---------|---------|
| `aws lambda add-permission` | Grant permission | `aws lambda add-permission --function-name hello --statement-id api-access --action lambda:InvokeFunction --principal apigateway.amazonaws.com` |
| `aws lambda remove-permission` | Remove permission | `aws lambda remove-permission --function-name hello --statement-id api-access` |
| `aws lambda get-policy` | View permissions | `aws lambda get-policy --function-name hello` |

## API Gateway REST API

| Command | Purpose | Example |
|---------|---------|---------|
| `aws apigateway create-rest-api` | Create API | `aws apigateway create-rest-api --name my-api --description "My API"` |
| `aws apigateway list-rest-apis` | List APIs | `aws apigateway list-rest-apis` |
| `aws apigateway get-rest-api` | Get API details | `aws apigateway get-rest-api --rest-api-id abc123` |
| `aws apigateway delete-rest-api` | Delete API | `aws apigateway delete-rest-api --rest-api-id abc123` |

## API Gateway Resources

| Command | Purpose | Example |
|---------|---------|---------|
| `aws apigateway get-resources` | List resources | `aws apigateway get-resources --rest-api-id abc123` |
| `aws apigateway create-resource` | Create resource | `aws apigateway create-resource --rest-api-id abc123 --parent-id xyz --path-part users` |
| `aws apigateway delete-resource` | Delete resource | `aws apigateway delete-resource --rest-api-id abc123 --resource-id xyz` |

## API Gateway Methods

| Command | Purpose | Example |
|---------|---------|---------|
| `aws apigateway put-method` | Create method | `aws apigateway put-method --rest-api-id abc123 --resource-id xyz --http-method GET --authorization-type NONE` |
| `aws apigateway get-method` | Get method | `aws apigateway get-method --rest-api-id abc123 --resource-id xyz --http-method GET` |
| `aws apigateway delete-method` | Delete method | `aws apigateway delete-method --rest-api-id abc123 --resource-id xyz --http-method GET` |

## API Gateway Integration

| Command | Purpose | Example |
|---------|---------|---------|
| `aws apigateway put-integration` | Create integration | `aws apigateway put-integration --rest-api-id abc123 --resource-id xyz --http-method GET --type AWS_PROXY --uri arn:aws:apigateway:region:lambda:path/...` |
| `aws apigateway get-integration` | Get integration | `aws apigateway get-integration --rest-api-id abc123 --resource-id xyz --http-method GET` |
| `aws apigateway delete-integration` | Delete integration | `aws apigateway delete-integration --rest-api-id abc123 --resource-id xyz --http-method GET` |

## API Gateway Deployment

| Command | Purpose | Example |
|---------|---------|---------|
| `aws apigateway create-deployment` | Deploy API | `aws apigateway create-deployment --rest-api-id abc123 --stage-name prod` |
| `aws apigateway get-deployment` | Get deployment | `aws apigateway get-deployment --rest-api-id abc123 --deployment-id deploy123` |
| `aws apigateway get-stage` | Get stage info | `aws apigateway get-stage --rest-api-id abc123 --stage-name prod` |
| `aws apigateway delete-stage` | Delete stage | `aws apigateway delete-stage --rest-api-id abc123 --stage-name dev` |

## Lambda Python Handler Examples

**Basic handler:**
```python
def lambda_handler(event, context):
    return {
        'statusCode': 200,
        'body': 'Hello World'
    }
```

**With parameters:**
```python
def lambda_handler(event, context):
    # Path parameters
    path_params = event.get('pathParameters') or {}
    user_id = path_params.get('id')
    
    # Query parameters
    query_params = event.get('queryStringParameters') or {}
    name = query_params.get('name')
    
    # Body
    body = event.get('body')
    
    return {
        'statusCode': 200,
        'body': f'Got {user_id}, {name}'
    }
```

**With AWS SDK:**
```python
import boto3

s3 = boto3.client('s3')
dynamodb = boto3.resource('dynamodb')

def lambda_handler(event, context):
    # S3
    s3.put_object(Bucket='bucket', Key='file.txt', Body='data')
    
    # DynamoDB
    table = dynamodb.Table('Users')
    table.put_item(Item={'id': '123', 'name': 'Alice'})
    
    return {'statusCode': 200}
```

## API Request Format

```json
{
  "resource": "/users/{id}",
  "path": "/users/123",
  "httpMethod": "GET",
  "headers": {
    "Accept": "application/json",
    "Content-Type": "application/json"
  },
  "queryStringParameters": {
    "name": "Alice",
    "age": "30"
  },
  "pathParameters": {
    "id": "123"
  },
  "body": "{\"data\": \"value\"}",
  "isBase64Encoded": false
}
```

## API Response Format

```json
{
  "statusCode": 200,
  "headers": {
    "Content-Type": "application/json"
  },
  "body": "{\"message\": \"Success\"}"
}
```

## Lambda Limits

| Limit | Value |
|-------|-------|
| Timeout | 15 minutes max |
| Memory | 128 MB - 10,240 MB |
| Disk space | 512 MB (/tmp) |
| Code size | 50 MB (zipped), 250 MB (unzipped) |
| Concurrent executions | 1,000 (account default) |
| Request/response size | 6 MB (sync), 256 KB (async) |

## Monitoring Metrics

```bash
# Duration
aws cloudwatch get-metric-statistics \
  --namespace AWS/Lambda \
  --metric-name Duration \
  --dimensions Name=FunctionName,Value=hello-world \
  --start-time 2024-01-15T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z \
  --period 300 \
  --statistics Average,Maximum

# Errors
aws cloudwatch get-metric-statistics \
  --namespace AWS/Lambda \
  --metric-name Errors \
  --dimensions Name=FunctionName,Value=hello-world \
  --start-time 2024-01-15T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z \
  --period 60 \
  --statistics Sum

# Throttles
aws cloudwatch get-metric-statistics \
  --namespace AWS/Lambda \
  --metric-name Throttles \
  --dimensions Name=FunctionName,Value=hello-world \
  --start-time 2024-01-15T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z \
  --period 60 \
  --statistics Sum
```

## CloudWatch Logs

```bash
# View logs
aws logs tail /aws/lambda/hello-world --follow

# Filter by error
aws logs filter-log-events \
  --log-group-name /aws/lambda/hello-world \
  --filter-pattern "ERROR"

# Get logs with timestamps
aws logs filter-log-events \
  --log-group-name /aws/lambda/hello-world \
  --start-time $(date -d '1 hour ago' +%s)000
```

## Common Issues

**502 Bad Gateway:**
- Check Lambda logs for errors
- Verify integration response mapping
- Ensure Lambda has permissions

**Timeout:**
- Increase timeout value (up to 900 seconds)
- Optimize code for performance
- Use provisioned concurrency for cold starts

**Permission Denied:**
- Check IAM role attached to Lambda
- Verify role has required policies
- Use least privilege principle

---

**Next:** [Databases](../08-databases/README.md)
