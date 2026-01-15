# Cheatsheet: Databases - RDS & DynamoDB

Quick reference for AWS database operations.

## RDS Instance Management

| Command | Purpose | Example |
|---------|---------|---------|
| `aws rds create-db-instance` | Create DB instance | `aws rds create-db-instance --db-instance-identifier mydb --engine mysql --db-instance-class db.t3.micro --master-username admin --master-user-password pass123` |
| `aws rds describe-db-instances` | List instances | `aws rds describe-db-instances` |
| `aws rds modify-db-instance` | Update instance config | `aws rds modify-db-instance --db-instance-identifier mydb --allocated-storage 100 --apply-immediately` |
| `aws rds delete-db-instance` | Delete instance | `aws rds delete-db-instance --db-instance-identifier mydb --skip-final-snapshot` |
| `aws rds reboot-db-instance` | Restart instance | `aws rds reboot-db-instance --db-instance-identifier mydb` |

## RDS Snapshots and Backups

| Command | Purpose | Example |
|---------|---------|---------|
| `aws rds create-db-snapshot` | Create manual snapshot | `aws rds create-db-snapshot --db-instance-identifier mydb --db-snapshot-identifier mydb-backup-001` |
| `aws rds describe-db-snapshots` | List snapshots | `aws rds describe-db-snapshots --db-instance-identifier mydb` |
| `aws rds delete-db-snapshot` | Delete snapshot | `aws rds delete-db-snapshot --db-snapshot-identifier mydb-backup-001` |
| `aws rds restore-db-instance-from-db-snapshot` | Restore from snapshot | `aws rds restore-db-instance-from-db-snapshot --db-instance-identifier mydb-restored --db-snapshot-identifier mydb-backup-001` |
| `aws rds describe-db-instances --query 'DBInstances[0].LatestRestorableTime'` | Latest restore time | Gets last point-in-time restore available |

## RDS Parameter Groups

| Command | Purpose | Example |
|---------|---------|---------|
| `aws rds create-db-parameter-group` | Create param group | `aws rds create-db-parameter-group --db-parameter-group-name myparams --db-parameter-group-family mysql8.0 --description "My params"` |
| `aws rds describe-db-parameter-groups` | List param groups | `aws rds describe-db-parameter-groups` |
| `aws rds modify-db-parameter-group` | Update parameters | `aws rds modify-db-parameter-group --db-parameter-group-name myparams --parameters ParameterName=max_connections,ParameterValue=500` |
| `aws rds delete-db-parameter-group` | Delete param group | `aws rds delete-db-parameter-group --db-parameter-group-name myparams` |

## RDS Read Replicas

| Command | Purpose | Example |
|---------|---------|---------|
| `aws rds create-db-instance-read-replica` | Create read replica | `aws rds create-db-instance-read-replica --db-instance-identifier mydb-replica --source-db-instance-identifier mydb` |
| `aws rds promote-read-replica` | Promote replica to standalone | `aws rds promote-read-replica --db-instance-identifier mydb-replica` |

## DynamoDB Table Management

| Command | Purpose | Example |
|---------|---------|---------|
| `aws dynamodb create-table` | Create table | `aws dynamodb create-table --table-name Users --attribute-definitions AttributeName=UserId,AttributeType=S --key-schema AttributeName=UserId,KeyType=HASH --billing-mode PAY_PER_REQUEST` |
| `aws dynamodb list-tables` | List tables | `aws dynamodb list-tables` |
| `aws dynamodb describe-table` | Get table details | `aws dynamodb describe-table --table-name Users` |
| `aws dynamodb delete-table` | Delete table | `aws dynamodb delete-table --table-name Users` |
| `aws dynamodb update-table` | Modify table | `aws dynamodb update-table --table-name Users --billing-mode PROVISIONED --provisioned-throughput ReadCapacityUnits=10,WriteCapacityUnits=10` |

## DynamoDB Items

| Command | Purpose | Example |
|---------|---------|---------|
| `aws dynamodb put-item` | Insert/overwrite item | `aws dynamodb put-item --table-name Users --item '{"UserId":{"S":"user1"},"Name":{"S":"Alice"}}'` |
| `aws dynamodb get-item` | Retrieve item | `aws dynamodb get-item --table-name Users --key '{"UserId":{"S":"user1"}}'` |
| `aws dynamodb update-item` | Update item attributes | `aws dynamodb update-item --table-name Users --key '{"UserId":{"S":"user1"}}' --update-expression 'SET #n = :n' --expression-attribute-names '{"#n":"Name"}' --expression-attribute-values '{":n":{"S":"Bob"}}'` |
| `aws dynamodb delete-item` | Delete item | `aws dynamodb delete-item --table-name Users --key '{"UserId":{"S":"user1"}}'` |

## DynamoDB Query and Scan

| Command | Purpose | Example |
|---------|---------|---------|
| `aws dynamodb query` | Query by partition key | `aws dynamodb query --table-name Users --key-condition-expression 'UserId = :id' --expression-attribute-values '{":id":{"S":"user1"}}'` |
| `aws dynamodb scan` | Scan entire table | `aws dynamodb scan --table-name Users` |
| `aws dynamodb scan --filter-expression` | Scan with filter | `aws dynamodb scan --table-name Users --filter-expression 'Age > :age' --expression-attribute-values '{":age":{"N":"30"}}'` |

## DynamoDB Indexes

| Command | Purpose | Example |
|---------|---------|---------|
| `aws dynamodb update-table (add GSI)` | Add Global Secondary Index | Modify table JSON to include GlobalSecondaryIndexUpdates |
| `aws dynamodb update-time-to-live` | Enable TTL | `aws dynamodb update-time-to-live --table-name Users --time-to-live-specification AttributeName=ExpiresAt,Enabled=true` |

## DynamoDB Backups

| Command | Purpose | Example |
|---------|---------|---------|
| `aws dynamodb create-backup` | Create backup | `aws dynamodb create-backup --table-name Users --backup-name users-backup-001` |
| `aws dynamodb list-backups` | List backups | `aws dynamodb list-backups` |
| `aws dynamodb restore-table-from-backup` | Restore from backup | `aws dynamodb restore-table-from-backup --target-table-name Users-restored --backup-arn arn:aws:dynamodb:region:account:table/Users/backup/...` |

## CloudWatch Monitoring

| Command | Purpose | Example |
|---------|---------|---------|
| `aws cloudwatch get-metric-statistics` | Get metrics | `aws cloudwatch get-metric-statistics --namespace AWS/RDS --metric-name CPUUtilization --dimensions Name=DBInstanceIdentifier,Value=mydb --start-time 2024-01-15T00:00:00Z --end-time 2024-01-15T23:59:59Z --period 300 --statistics Average` |
| `aws cloudwatch put-metric-alarm` | Create alarm | `aws cloudwatch put-metric-alarm --alarm-name rds-cpu-high --metric-name CPUUtilization --namespace AWS/RDS --threshold 80 --comparison-operator GreaterThanThreshold` |

## RDS Engines

| Engine | Best For | Limits |
|--------|----------|--------|
| MySQL | Open source, web apps | Limited to AWS optimizations |
| PostgreSQL | Advanced features, JSON | More resources needed |
| MariaDB | MySQL alternative | Same limitations as MySQL |
| SQL Server | Enterprise apps | License costs |
| Oracle | Legacy systems | Enterprise licensing |

## DynamoDB Item Data Types

| Type | Example | Usage |
|------|---------|-------|
| S | `{"S": "Hello"}` | String |
| N | `{"N": "123"}` | Number (always string in API) |
| B | `{"B": "aGVsbG8="}` | Binary (base64) |
| SS | `{"SS": ["a", "b"]}` | String set |
| NS | `{"NS": ["1", "2"]}` | Number set |
| BS | `{"BS": [...]}` | Binary set |
| M | `{"M": {"a": {"S": "b"}}}` | Map (nested) |
| L | `{"L": [{"S": "a"}]}` | List (ordered) |
| NULL | `{"NULL": true}` | Null value |
| BOOL | `{"BOOL": true}` | Boolean |

## Connection Strings

**MySQL:**
```bash
mysql -h mydb.c9akciq32.us-east-1.rds.amazonaws.com -u admin -p
```

**PostgreSQL:**
```bash
psql -h mydb.c9akciq32.us-east-1.rds.amazonaws.com -U postgres -d testdb
```

## Common RDS Issues

```bash
# Can't connect
# Solution: Check security group allows port 3306/5432
aws ec2 describe-security-groups --group-ids sg-xxx

# High CPU
# Solution: Check slow queries, optimize indexes
aws rds describe-db-instances --db-instance-identifier mydb \
  --query 'DBInstances[0].DBInstanceStatus'

# Storage full
# Solution: Increase allocated storage
aws rds modify-db-instance --db-instance-identifier mydb \
  --allocated-storage 100 --apply-immediately
```

## DynamoDB Billing

| Item | Cost Factor |
|------|-------------|
| Read Capacity Unit | 1 unit = 1 strongly consistent read/sec (4KB) |
| Write Capacity Unit | 1 unit = 1 write/sec (1KB) |
| Storage | Per GB per month |
| Pay-per-request | Fixed per read/write (good for variable load) |
| Provisioned | Pay for capacity (good for predictable load) |

---

**Next:** [CI/CD and Deployments](../09-ci-cd-and-deployments/README.md)
