# Solutions: Databases - RDS & DynamoDB

Complete solutions for database exercises.

## Exercise 1: Create RDS MySQL Instance

**Solution:**

```bash
# Create RDS instance
aws rds create-db-instance \
  --db-instance-identifier mydb \
  --db-instance-class db.t3.micro \
  --engine mysql \
  --engine-version 8.0 \
  --master-username admin \
  --master-user-password MyPassword123! \
  --allocated-storage 20 \
  --storage-type gp2 \
  --publicly-accessible true \
  --backup-retention-period 7 \
  --region us-east-1

# Output shows DB instance being created

# Wait for instance to be available
aws rds wait db-instance-available --db-instance-identifier mydb

# Get instance details
aws rds describe-db-instances --db-instance-identifier mydb

# Get endpoint
aws rds describe-db-instances --db-instance-identifier mydb \
  --query 'DBInstances[0].Endpoint.Address' --output text
# Output: mydb.c9akciq32.us-east-1.rds.amazonaws.com
```

**Explanation:**  
db.t3.micro = burstable instance, good for testing. Backup retention ensures 7-day restore window. Publicly accessible allows external connections.

---

## Exercise 2: Connect and Query RDS

**Solution:**

```bash
# Create security group rule
aws ec2 authorize-security-group-ingress \
  --group-id sg-xxxxxxxx \
  --protocol tcp \
  --port 3306 \
  --cidr 0.0.0.0/0

# Get endpoint
export DB_HOST="mydb.c9akciq32.us-east-1.rds.amazonaws.com"
export DB_USER="admin"
export DB_PASS="MyPassword123!"

# Connect to MySQL
mysql -h $DB_HOST -u $DB_USER -p$DB_PASS

# Inside MySQL:
CREATE DATABASE testdb;
USE testdb;

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(100),
  age INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO users (name, email, age) VALUES 
  ('Alice', 'alice@example.com', 30),
  ('Bob', 'bob@example.com', 25),
  ('Charlie', 'charlie@example.com', 28);

SELECT * FROM users;
# Output shows 3 rows

SELECT * FROM users WHERE age > 26;
# Output shows Alice and Charlie

EXIT;
```

**Explanation:**  
Security group rule allows inbound on port 3306. MySQL client connects to RDS endpoint. CREATE TABLE defines schema. INSERT adds data. SELECT queries data.

---

## Exercise 3: RDS Snapshots

**Solution:**

```bash
# Create manual snapshot
aws rds create-db-snapshot \
  --db-instance-identifier mydb \
  --db-snapshot-identifier mydb-backup-001

# Output shows snapshot being created

# List snapshots
aws rds describe-db-snapshots --db-instance-identifier mydb

# Output shows snapshot details:
# {
#     "DBSnapshots": [
#         {
#             "DBSnapshotIdentifier": "mydb-backup-001",
#             "DBInstanceIdentifier": "mydb",
#             "SnapshotCreateTime": "2024-01-15T10:30:00",
#             "AllocatedStorage": 20,
#             "Status": "available"
#         }
#     ]
# }

# Check backup retention
aws rds describe-db-instances --db-instance-identifier mydb \
  --query 'DBInstances[0].BackupRetentionPeriod'
# Output: 7 (days)

# Automatic backups stored for last 7 days
```

**Explanation:**  
Manual snapshots persist indefinitely. Automatic backups retained for backup retention period. Can restore from any snapshot using create-db-instance-from-db-snapshot.

---

## Exercise 4: RDS Parameter Groups

**Solution:**

```bash
# Create custom parameter group
aws rds create-db-parameter-group \
  --db-parameter-group-name mydb-params \
  --db-parameter-group-family mysql8.0 \
  --description "Custom MySQL parameters"

# Modify parameter
aws rds modify-db-parameter-group \
  --db-parameter-group-name mydb-params \
  --parameters "ParameterName=max_connections,ParameterValue=500,ApplyMethod=pending-reboot"

# Apply parameter group to instance
aws rds modify-db-instance \
  --db-instance-identifier mydb \
  --db-parameter-group-name mydb-params \
  --apply-immediately

# Reboot to apply changes
aws rds reboot-db-instance --db-instance-identifier mydb

# Verify applied parameters
aws rds describe-db-parameters \
  --db-parameter-group-name mydb-params \
  --query 'Parameters[?ParameterName==`max_connections`]'

# Output shows ParameterValue: 500
```

**Explanation:**  
Parameter groups control database settings. ApplyMethod: pending-reboot requires reboot. ApplyMethod: immediate applies without reboot (if supported). Family must match engine version.

---

## Exercise 5: RDS Read Replicas

**Solution:**

```bash
# Create read replica in same region
aws rds create-db-instance-read-replica \
  --db-instance-identifier mydb-replica-1 \
  --source-db-instance-identifier mydb

# Output shows replica being created
# Replica replicates from primary asynchronously

# Create read replica in different region
aws rds create-db-instance-read-replica \
  --db-instance-identifier mydb-replica-2 \
  --source-db-instance-identifier mydb \
  --region eu-west-1

# List replicas
aws rds describe-db-instances --db-instance-identifier mydb-replica-1

# Get replica endpoint
aws rds describe-db-instances --db-instance-identifier mydb-replica-1 \
  --query 'DBInstances[0].Endpoint.Address' --output text

# Connect to replica (read-only)
mysql -h mydb-replica-1.xxx.us-east-1.rds.amazonaws.com -u admin -p$DB_PASS

# SELECT works, INSERT/UPDATE fails (read-only)
SELECT * FROM testdb.users;
# Works!

INSERT INTO users VALUES (99, 'Test', 'test@example.com', 99);
# Error: Cannot modify a read-only database
```

**Explanation:**  
Read replicas replicate asynchronously. Same region for HA, different region for DR. Replicas can be promoted to standalone instances. Cross-region replicas have slight replication lag.

---

## Exercise 6: Create DynamoDB Table

**Solution:**

```bash
# Create table with partition key and sort key
aws dynamodb create-table \
  --table-name Products \
  --attribute-definitions \
    AttributeName=ProductId,AttributeType=S \
    AttributeName=CreatedAt,AttributeType=N \
  --key-schema \
    AttributeName=ProductId,KeyType=HASH \
    AttributeName=CreatedAt,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST

# Output shows table being created

# Wait for table
aws dynamodb wait table-exists --table-name Products

# List tables
aws dynamodb list-tables

# Output: ["Products"]

# Describe table
aws dynamodb describe-table --table-name Products

# Output shows:
# {
#     "Table": {
#         "TableName": "Products",
#         "TableStatus": "ACTIVE",
#         "ItemCount": 0,
#         "TableArn": "arn:aws:dynamodb:us-east-1:123456789012:table/Products"
#     }
# }

# Enable TTL
aws dynamodb update-time-to-live \
  --table-name Products \
  --time-to-live-specification AttributeName=ExpiresAt,Enabled=true
```

**Explanation:**  
HASH key = partition key (required). RANGE key = sort key (optional). PAY_PER_REQUEST = pay per request, PROVISIONED = pay for capacity. TTL auto-deletes items after timestamp.

---

## Exercise 7: DynamoDB Put and Get

**Solution:**

```bash
# Put simple item
aws dynamodb put-item \
  --table-name Products \
  --item '{
    "ProductId": {"S": "PROD-001"},
    "CreatedAt": {"N": "1705326600"},
    "Name": {"S": "Laptop"},
    "Price": {"N": "1200"}
  }'

# Put item with nested attributes
aws dynamodb put-item \
  --table-name Products \
  --item '{
    "ProductId": {"S": "PROD-002"},
    "CreatedAt": {"N": "1705326700"},
    "Name": {"S": "Mouse"},
    "Price": {"N": "25"},
    "Specs": {
      "M": {
        "Color": {"S": "Black"},
        "Wireless": {"BOOL": true}
      }
    }
  }'

# Get item by partition key only
aws dynamodb get-item \
  --table-name Products \
  --key '{
    "ProductId": {"S": "PROD-001"},
    "CreatedAt": {"N": "1705326600"}
  }'

# Output shows item retrieved

# Try to get non-existent item
aws dynamodb get-item \
  --table-name Products \
  --key '{
    "ProductId": {"S": "PROD-999"},
    "CreatedAt": {"N": "9999999999"}
  }'

# Output: {} (empty, item not found)
```

**Explanation:**  
Put-item creates or overwrites item. Keys required: partition key + sort key. Item = map of attributes. Types: S (string), N (number), M (map), L (list), BOOL (boolean).

---

## Exercise 8: DynamoDB Query and Scan

**Solution:**

```bash
# Query items by partition key
aws dynamodb query \
  --table-name Products \
  --key-condition-expression "ProductId = :id" \
  --expression-attribute-values '{
    ":id": {"S": "PROD-001"}
  }'

# Output shows items with ProductId = PROD-001

# Query with sort key condition
aws dynamodb query \
  --table-name Products \
  --key-condition-expression "ProductId = :id AND CreatedAt > :time" \
  --expression-attribute-values '{
    ":id": {"S": "PROD-001"},
    ":time": {"N": "1705000000"}
  }'

# Scan entire table
aws dynamodb scan --table-name Products

# Output shows all items in table

# Scan with filter
aws dynamodb scan \
  --table-name Products \
  --filter-expression "Price < :p" \
  --expression-attribute-values '{
    ":p": {"N": "100"}
  }'

# Output shows items with Price < 100

# Scan with limit
aws dynamodb scan \
  --table-name Products \
  --limit 10
```

**Explanation:**  
Query = fast, uses key condition (requires partition key). Scan = slow, checks all items. Query efficient, scan expensive for large tables. Filter applied after query/scan.

---

## Exercise 9: DynamoDB Global Secondary Index

**Solution:**

```bash
# Create table with GSI
aws dynamodb create-table \
  --table-name Orders \
  --attribute-definitions \
    AttributeName=OrderId,AttributeType=S \
    AttributeName=CustomerId,AttributeType=S \
    AttributeName=OrderDate,AttributeType=N \
  --key-schema \
    AttributeName=OrderId,KeyType=HASH \
  --global-secondary-indexes '[
    {
      "IndexName": "CustomerIdIndex",
      "KeySchema": [
        {"AttributeName": "CustomerId", "KeyType": "HASH"},
        {"AttributeName": "OrderDate", "KeyType": "RANGE"}
      ],
      "Projection": {"ProjectionType": "ALL"},
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 5,
        "WriteCapacityUnits": 5
      }
    }
  ]' \
  --billing-mode PROVISIONED \
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5

# Put items
aws dynamodb put-item \
  --table-name Orders \
  --item '{
    "OrderId": {"S": "ORD-001"},
    "CustomerId": {"S": "CUST-123"},
    "OrderDate": {"N": "1705326600"},
    "Amount": {"N": "500"}
  }'

# Query by primary key
aws dynamodb query \
  --table-name Orders \
  --key-condition-expression "OrderId = :id" \
  --expression-attribute-values '{":id": {"S": "ORD-001"}}'

# Query GSI by CustomerId
aws dynamodb query \
  --table-name Orders \
  --index-name CustomerIdIndex \
  --key-condition-expression "CustomerId = :cid" \
  --expression-attribute-values '{":cid": {"S": "CUST-123"}}'

# Output shows all orders by customer
```

**Explanation:**  
GSI allows querying by different key. ProjectionType: KEYS_ONLY (keys only), INCLUDE (specific), ALL (all attributes). GSI has separate provisioned capacity.

---

## Exercise 10: Database Monitoring

**Solution:**

```bash
# Enable Enhanced Monitoring on RDS
aws rds modify-db-instance \
  --db-instance-identifier mydb \
  --enable-iam-database-authentication \
  --monitoring-interval 60

# View RDS metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS \
  --metric-name CPUUtilization \
  --dimensions Name=DBInstanceIdentifier,Value=mydb \
  --start-time 2024-01-15T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z \
  --period 300 \
  --statistics Average,Maximum

# View database connections
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS \
  --metric-name DatabaseConnections \
  --dimensions Name=DBInstanceIdentifier,Value=mydb \
  --start-time 2024-01-15T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z \
  --period 300 \
  --statistics Average

# Check DynamoDB consumed capacity
aws cloudwatch get-metric-statistics \
  --namespace AWS/DynamoDB \
  --metric-name ConsumedWriteCapacityUnits \
  --dimensions Name=TableName,Value=Products \
  --start-time 2024-01-15T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z \
  --period 60 \
  --statistics Sum

# Create alarm for high CPU
aws cloudwatch put-metric-alarm \
  --alarm-name rds-high-cpu \
  --metric-name CPUUtilization \
  --namespace AWS/RDS \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --dimensions Name=DBInstanceIdentifier,Value=mydb
```

**Explanation:**  
CloudWatch tracks CPU, memory, connections, I/O. Enhanced Monitoring provides OS-level metrics. Alarms trigger on thresholds. DynamoDB metrics show read/write capacity usage.

---

**Summary:**  
Master RDS and DynamoDB for production-grade database applications!
