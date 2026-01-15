# Exercises: High Availability and Disaster Recovery

Master HA and DR design patterns for resilient applications.

## Exercise 1: Multi-AZ EC2 Deployment
**Difficulty:** ⭐ Easy

Deploy instances across availability zones.

**Tasks:**
1. Create subnets in 2 different AZs
2. Launch EC2 instance in each AZ
3. Tag instances appropriately
4. Verify instances in different AZs
5. Test SSH to both instances
6. Document AZ placement

**Success Criteria:** EC2 instances running in separate AZs

---

## Exercise 2: Configure Load Balancer
**Difficulty:** ⭐ Easy

Distribute traffic across instances.

**Tasks:**
1. Create Application Load Balancer
2. Configure in multiple AZs
3. Create target group
4. Register EC2 instances
5. Create listener rule
6. Test load balancer DNS

**Success Criteria:** Load balancer distributes traffic to instances

---

## Exercise 3: Application Load Balancer Rules
**Difficulty:** ⭐⭐ Medium

Configure advanced ALB routing.

**Tasks:**
1. Create multiple target groups
2. Configure path-based routing
3. Configure host-based routing
4. Add SSL/TLS listener
5. Set up redirects
6. Test routing rules

**Success Criteria:** ALB routes correctly based on rules

---

## Exercise 4: Auto Scaling Group Setup
**Difficulty:** ⭐⭐ Medium

Implement automatic scaling.

**Tasks:**
1. Create launch template
2. Create Auto Scaling group
3. Set min/max/desired capacity
4. Attach to load balancer
5. Configure health checks
6. Verify instances launched

**Success Criteria:** ASG automatically launches instances

---

## Exercise 5: Auto Scaling Policies
**Difficulty:** ⭐⭐ Medium

Scale based on metrics.

**Tasks:**
1. Create scaling policy (target tracking)
2. Configure CPU utilization metric
3. Set target threshold
4. Simulate high load
5. Monitor scaling activity
6. Verify scale-out and scale-in

**Success Criteria:** ASG scales up and down based on load

---

## Exercise 6: RDS Multi-AZ Configuration
**Difficulty:** ⭐⭐ Medium

Deploy resilient database.

**Tasks:**
1. Create RDS instance with Multi-AZ
2. Enable automated backups
3. Set backup retention
4. Create read replica
5. Test failover
6. Verify standby replica

**Success Criteria:** RDS Multi-AZ enabled with automatic failover

---

## Exercise 7: Database Backup and Recovery
**Difficulty:** ⭐⭐ Medium

Implement backup strategy.

**Tasks:**
1. Create manual snapshot
2. Create automated backups
3. Test restore from snapshot
4. Perform point-in-time restore
5. Verify restored data
6. Document recovery procedure

**Success Criteria:** Can restore database from backups

---

## Exercise 8: Route 53 Health Checks
**Difficulty:** ⭐⭐ Medium

Monitor health and enable failover.

**Tasks:**
1. Create Route 53 health check
2. Configure health check parameters
3. Create failover record
4. Configure primary and secondary
5. Test failover behavior
6. Monitor health check metrics

**Success Criteria:** Route 53 fails over to secondary on health check failure

---

## Exercise 9: Disaster Recovery Plan
**Difficulty:** ⭐⭐ Medium

Design disaster recovery strategy.

**Tasks:**
1. Define RTO requirements
2. Define RPO requirements
3. Document DR architecture
4. Create backup strategy
5. Plan failover procedures
6. Design monitoring and alerts

**Success Criteria:** Complete DR plan documented

---

## Exercise 10: DR Drill and Testing
**Difficulty:** ⭐⭐ Medium

Validate disaster recovery plan.

**Tasks:**
1. Execute failover procedures
2. Test backup restoration
3. Verify RTO and RPO
4. Document results
5. Identify gaps
6. Update DR plan

**Success Criteria:** DR procedures validated and working
