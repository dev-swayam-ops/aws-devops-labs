# Databases - RDS & DynamoDB

Learn AWS database services: RDS for relational databases and DynamoDB for NoSQL.

## What You'll Learn

- RDS (Relational Database Service) - MySQL, PostgreSQL, MariaDB, SQL Server, Oracle
- Database instances, snapshots, and backups
- DynamoDB - NoSQL key-value and document database
- DynamoDB tables, items, and queries
- Database security, encryption, and backups
- Monitoring and scaling strategies

**Estimated Time:** 90 minutes

## Prerequisites

- AWS account with CLI configured
- Basic SQL knowledge (SELECT, INSERT, UPDATE)
- Basic database concepts (tables, schemas, indexes)
- EC2 or security group knowledge

## Key Concepts

### RDS
**Relational Database Service** - Managed SQL databases in AWS.

- **DB Instance:** Database server running in AWS (MySQL, PostgreSQL, etc.)
- **DB Cluster:** Multiple instances (read replicas, multi-AZ)
- **Snapshot:** Point-in-time backup of database
- **Parameter Group:** Configuration settings for DB instances
- **Security Group:** Firewall rules for database access
- **Multi-AZ:** Synchronous replication to another availability zone

### DynamoDB
**NoSQL Database Service** - Fast, flexible NoSQL database.

- **Table:** Collection of items (like a spreadsheet)
- **Item:** Single record with attributes (like a row)
- **Attribute:** Data field (like a column)
- **Primary Key:** Unique identifier (Partition + Sort key)
- **Read/Write Capacity:** Throughput units for operations
- **Index:** Global Secondary Index for alternative queries

## Hands-on Lab

### Step 1: Create RDS MySQL Instance (20 minutes)

```bash
# Create RDS MySQL instance
aws rds create-db-instance \
  --db-instance-identifier mydb \
  --db-instance-class db.t3.micro \
  --engine mysql \
  --master-username admin \
  --master-user-password MyPassword123! \
  --allocated-storage 20 \
  --storage-type gp2 \
  --publicly-accessible true \
  --backup-retention-period 7

# Output shows:
# {
#     "DBInstance": {
#         "DBInstanceIdentifier": "mydb",
#         "Engine": "mysql",
#         "DBInstanceStatus": "creating"
#     }
# }

export DB_INSTANCE="mydb"

# Wait for instance to be available (2-5 minutes)
aws rds describe-db-instances --db-instance-identifier $DB_INSTANCE \
  --query 'DBInstances[0].DBInstanceStatus'
# Output: "available"

# Get endpoint
aws rds describe-db-instances --db-instance-identifier $DB_INSTANCE \
  --query 'DBInstances[0].Endpoint.Address' --output text
# Output: mydb.c9akciq32.us-east-1.rds.amazonaws.com
```

### Step 2: Connect to RDS Database (10 minutes)

```bash
# Install MySQL client (if not installed)
# On Windows: choco install mysql
# On Mac: brew install mysql-client
# On Linux: sudo apt-get install mysql-client

export DB_HOST="mydb.c9akciq32.us-east-1.rds.amazonaws.com"
export DB_USER="admin"
export DB_PASS="MyPassword123!"

# Connect to database
mysql -h $DB_HOST -u $DB_USER -p$DB_PASS

# Inside MySQL:
# Create database
CREATE DATABASE testdb;

# Use database
USE testdb;

# Create table
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(100),
  age INT
);

# Insert data
INSERT INTO users (name, email, age) VALUES ('Alice', 'alice@example.com', 30);
INSERT INTO users (name, email, age) VALUES ('Bob', 'bob@example.com', 25);

# Query data
SELECT * FROM users;

# Output:
# +----+-------+---------------------+-----+
# | id | name  | email               | age |
# +----+-------+---------------------+-----+
# |  1 | Alice | alice@example.com   |  30 |
# |  2 | Bob   | bob@example.com     |  25 |
# +----+-------+---------------------+-----+

# Exit MySQL
EXIT;
```

### Step 3: Create DynamoDB Table (10 minutes)

```bash
# Create DynamoDB table
aws dynamodb create-table \
  --table-name Users \
  --attribute-definitions \
    AttributeName=UserId,AttributeType=S \
    AttributeName=CreatedAt,AttributeType=N \
  --key-schema \
    AttributeName=UserId,KeyType=HASH \
    AttributeName=CreatedAt,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST

# Output shows table created
# Table status: CREATING → ACTIVE

# Wait for table to be active
aws dynamodb wait table-exists --table-name Users

# Put item into table
aws dynamodb put-item \
  --table-name Users \
  --item '{
    "UserId": {"S": "user123"},
    "CreatedAt": {"N": "1705326600"},
    "Name": {"S": "Alice"},
    "Email": {"S": "alice@example.com"}
  }'

# Query item
aws dynamodb get-item \
  --table-name Users \
  --key '{
    "UserId": {"S": "user123"},
    "CreatedAt": {"N": "1705326600"}
  }'

# Output shows the item retrieved
```

### Step 4: RDS Snapshots and Backup (15 minutes)

```bash
# Create snapshot (backup) of RDS instance
aws rds create-db-snapshot \
  --db-instance-identifier mydb \
  --db-snapshot-identifier mydb-snapshot-001

# List snapshots
aws rds describe-db-snapshots --db-instance-identifier mydb

# Output shows snapshot with status: creating → available

# Check automatic backups are enabled
aws rds describe-db-instances \
  --db-instance-identifier mydb \
  --query 'DBInstances[0].BackupRetentionPeriod'
# Output: 7 (days)
```

### Step 5: Monitor and Cleanup (15 minutes)

```bash
# View RDS metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS \
  --metric-name CPUUtilization \
  --dimensions Name=DBInstanceIdentifier,Value=mydb \
  --start-time 2024-01-15T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z \
  --period 300 \
  --statistics Average

# Delete DynamoDB table
aws dynamodb delete-table --table-name Users

# Delete RDS snapshot
aws rds delete-db-snapshot --db-snapshot-identifier mydb-snapshot-001

# Delete RDS instance (skip final snapshot)
aws rds delete-db-instance \
  --db-instance-identifier mydb \
  --skip-final-snapshot
```

## Validation

```bash
# Verify RDS instance
aws rds describe-db-instances --db-instance-identifier mydb

# Verify DynamoDB table
aws dynamodb describe-table --table-name Users

# Test database connection
mysql -h $DB_HOST -u $DB_USER -p$DB_PASS -e "SELECT 1;"
```

## Cleanup

```bash
# Delete DynamoDB table
aws dynamodb delete-table --table-name Users

# Delete RDS instance
aws rds delete-db-instance \
  --db-instance-identifier mydb \
  --skip-final-snapshot

# Delete snapshots
aws rds delete-db-snapshot --db-snapshot-identifier mydb-snapshot-001
```

## Common Mistakes

1. **Public access without security group rules** - Instance unreachable from your IP
2. **Weak database password** - Should be 8+ chars with uppercase, lowercase, numbers, symbols
3. **No backups configured** - Data loss without snapshots or backups
4. **High provisioned capacity in DynamoDB** - Unnecessary costs
5. **No encryption enabled** - Data at rest not protected
6. **Forgetting DB parameter group** - Can't customize database settings

## Troubleshooting

**Can't connect to RDS:**
```bash
# Check security group allows inbound on port 3306
aws ec2 describe-security-groups --group-ids sg-xxx

# Check instance is publicly accessible
aws rds describe-db-instances --db-instance-identifier mydb \
  --query 'DBInstances[0].PubliclyAccessible'

# Verify endpoint is correct
aws rds describe-db-instances --db-instance-identifier mydb \
  --query 'DBInstances[0].Endpoint.Address'
```

**DynamoDB item not found:**
```bash
# Verify primary key used correctly
# Partition key (HASH) is required
# Sort key (RANGE) required if used in table definition

# Scan table to see all items
aws dynamodb scan --table-name Users
```

**High database CPU:**
```bash
# Check slow queries
# Enable Enhanced Monitoring
aws rds modify-db-instance \
  --db-instance-identifier mydb \
  --enable-cloudwatch-logs-exports error,general,slowquery
```

## Next Steps

- [CI/CD and Deployments](../09-ci-cd-and-deployments/README.md)
- [Monitoring and Observability](../11-monitoring-and-observability/README.md)
- Advanced: Database replication, read replicas, Aurora serverless

---

**Time to complete:** 90 minutes  
**Difficulty:** Beginner → Intermediate
