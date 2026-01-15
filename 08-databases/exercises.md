# Exercises: Databases - RDS & DynamoDB

Master relational and NoSQL databases on AWS.

## Exercise 1: Create RDS MySQL Instance
**Difficulty:** ⭐ Easy

Deploy your first managed database.

**Tasks:**
1. Create RDS MySQL instance (db.t3.micro)
2. Set master username and password
3. Enable automatic backups (7 days)
4. Enable public accessibility
5. Wait for instance to be available
6. Get endpoint address

**Success Criteria:** Instance shows "available" status

---

## Exercise 2: Connect and Query RDS Database
**Difficulty:** ⭐ Easy

Connect to RDS and perform basic SQL operations.

**Tasks:**
1. Create security group rule to allow port 3306
2. Install MySQL client
3. Connect to RDS endpoint
4. Create database: `testdb`
5. Create table with 3+ columns
6. Insert 3 rows of data
7. Run SELECT query

**Success Criteria:** Successfully query data from RDS

---

## Exercise 3: RDS Snapshots and Backups
**Difficulty:** ⭐ Easy

Backup and restore databases.

**Tasks:**
1. Create manual snapshot of RDS instance
2. List all snapshots
3. Check snapshot size and status
4. Verify automatic backups enabled
5. Check backup retention period
6. Understand point-in-time restore

**Success Criteria:** Manual snapshot created and visible

---

## Exercise 4: RDS Parameter Groups
**Difficulty:** ⭐⭐ Medium

Customize database configuration.

**Tasks:**
1. Create custom parameter group
2. Modify parameters (max_connections, slow_query_log)
3. Attach parameter group to DB instance
4. Reboot instance to apply changes
5. Verify parameters applied
6. Understand parameter family compatibility

**Success Criteria:** Custom parameters applied to instance

---

## Exercise 5: RDS Read Replicas
**Difficulty:** ⭐⭐ Medium

Scale read operations across regions.

**Tasks:**
1. Create primary RDS instance
2. Create read replica in same region
3. Verify replica is in sync
4. Create read replica in different region
5. Test read from replica endpoint
6. Understand eventual consistency

**Success Criteria:** Read replicas created and readable

---

## Exercise 6: Create DynamoDB Table
**Difficulty:** ⭐ Easy

Set up NoSQL database table.

**Tasks:**
1. Create DynamoDB table with partition key (HASH)
2. Add sort key (RANGE)
3. Set billing mode (PAY_PER_REQUEST or PROVISIONED)
4. Enable TTL (time-to-live)
5. List tables
6. Describe table details

**Success Criteria:** Table created and active

---

## Exercise 7: DynamoDB Put and Get Items
**Difficulty:** ⭐⭐ Medium

Insert and retrieve items from DynamoDB.

**Tasks:**
1. Put item with multiple attributes
2. Put item with nested attributes
3. Get item by partition key
4. Get item by partition and sort key
5. Try to get non-existent item
6. Understand item structure (JSON)

**Success Criteria:** Items successfully stored and retrieved

---

## Exercise 8: DynamoDB Query and Scan
**Difficulty:** ⭐⭐ Medium

Query and filter DynamoDB data.

**Tasks:**
1. Query items by partition key
2. Query with sort key condition
3. Scan entire table
4. Filter scan results
5. Limit results and paginate
6. Understand query vs scan differences

**Success Criteria:** Query and scan operations return expected results

---

## Exercise 9: DynamoDB Global Secondary Index
**Difficulty:** ⭐⭐ Medium

Query tables by alternative keys.

**Tasks:**
1. Create table with partition key
2. Add Global Secondary Index (GSI)
3. Put items
4. Query table by partition key
5. Query GSI by different key
6. Understand projection options (KEYS_ONLY, INCLUDE, ALL)

**Success Criteria:** GSI queries return correct items

---

## Exercise 10: Database Monitoring and Performance
**Difficulty:** ⭐⭐ Medium

Monitor and optimize database performance.

**Tasks:**
1. Enable Enhanced Monitoring on RDS
2. View CloudWatch metrics for RDS
3. Check DynamoDB consumed capacity
4. Set up CloudWatch alarms
5. Monitor CPU, connections, write units
6. Understand slow query logs

**Success Criteria:** Can view and interpret database metrics

---

**Estimated Time:** 120 minutes  
**Difficulty Range:** Easy → Medium  
**Skills Tested:** RDS, DynamoDB, SQL, database design, monitoring
