# Exercises: Networking and VPC

Master VPC and networking by completing these practical exercises.

## Exercise 1: VPC Creation
**Difficulty:** ⭐ Easy

Create a basic VPC and verify its properties.

**Tasks:**
1. Create VPC with CIDR 172.16.0.0/16
2. Note the VPC ID
3. List all VPCs and identify yours
4. Get detailed VPC information
5. Verify State is "available"

**Success Criteria:** VPC created and visible in listing

---

## Exercise 2: Internet Gateway Setup
**Difficulty:** ⭐ Easy

Create and attach an Internet Gateway.

**Tasks:**
1. Create Internet Gateway
2. Note the IGW ID
3. Attach IGW to VPC from Exercise 1
4. List Internet Gateways
5. Verify attachment status

**Success Criteria:** IGW attached to VPC

---

## Exercise 3: Create Subnets
**Difficulty:** ⭐⭐ Medium

Create multiple subnets in different availability zones.

**Tasks:**
1. Create public subnet: 172.16.1.0/24 in us-east-1a
2. Create public subnet: 172.16.2.0/24 in us-east-1b
3. Create private subnet: 172.16.10.0/24 in us-east-1a
4. List all subnets for VPC
5. Verify CIDR blocks and availability zones

**Success Criteria:** 3 subnets created with correct CIDR and AZs

---

## Exercise 4: Route Table Configuration
**Difficulty:** ⭐⭐ Medium

Configure route tables for public access.

**Tasks:**
1. Get VPC's main route table
2. Add route: 0.0.0.0/0 → Internet Gateway
3. Create new route table for private subnets
4. Associate public subnets with public route table
5. Associate private subnet with private route table
6. Verify routes in each table

**Success Criteria:** Public subnets have IGW route, private subnets don't

---

## Exercise 5: Security Group Creation
**Difficulty:** ⭐⭐ Medium

Create and configure security groups.

**Tasks:**
1. Create security group "web-sg" in VPC
2. Add ingress rule: HTTP (port 80) from 0.0.0.0/0
3. Add ingress rule: HTTPS (port 443) from 0.0.0.0/0
4. Add ingress rule: SSH (port 22) from 10.0.0.0/8
5. List security group rules
6. Verify all rules are in place

**Success Criteria:** Security group with 3 inbound rules

---

## Exercise 6: Modify Security Group Rules
**Difficulty:** ⭐⭐ Medium

Add and remove security group rules.

**Tasks:**
1. Add custom TCP rule (port 8080) from 172.16.0.0/16
2. Add ICMP rule for ping testing
3. List updated rules
4. Remove the ICMP rule
5. Revoke HTTP rule from specific CIDR
6. Verify final rules

**Success Criteria:** Can add/remove rules and see changes

---

## Exercise 7: Multiple Security Groups
**Difficulty:** ⭐⭐ Medium

Create security groups with different purposes.

**Tasks:**
1. Create "app-sg" for application servers
2. Create "db-sg" for database servers
3. In app-sg: Allow inbound from web-sg
4. In db-sg: Allow inbound from app-sg
5. Verify security group references
6. Understand security group chaining

**Success Criteria:** Security groups reference each other for layered security

---

## Exercise 8: Subnet Association
**Difficulty:** ⭐⭐ Medium

Understand subnet to route table association.

**Tasks:**
1. Create additional public subnet: 172.16.3.0/24
2. Create additional route table
3. Associate route table with new subnet
4. List subnet-to-route-table associations
5. Change association: move subnet to different route table
6. Verify the change

**Success Criteria:** Can associate subnets with different route tables

---

## Exercise 9: VPC Details Inspection
**Difficulty:** ⭐⭐ Medium

Deep inspection of VPC configuration.

**Tasks:**
1. Describe VPC attributes (DNS, DHCP)
2. List all route tables for VPC
3. Show all subnets with association IDs
4. List all Internet Gateways for VPC
5. Count total subnets and route tables
6. Document the complete network topology

**Success Criteria:** Can retrieve and understand complete VPC architecture

---

## Exercise 10: Cleanup and Deletion
**Difficulty:** ⭐⭐ Medium

Practice safe resource deletion.

**Tasks:**
1. Document all resources before deletion
2. Delete security groups (in correct order)
3. Detach Internet Gateway from VPC
4. Delete Internet Gateway
5. Delete all subnets
6. Delete route tables (except main)
7. Delete VPC
8. Verify all resources are gone

**Success Criteria:** VPC and all dependencies completely removed

---

## Quick Challenge

**Bonus:** Create a VPC with 4 subnets (2 public, 2 private) across 2 availability zones. Attach IGW to public route table only. Can you explain why this is a good design?

---

**Estimated Time:** 90 minutes  
**Difficulty Range:** Easy → Medium  
**Skills Tested:** VPC creation, subnets, routing, security groups
