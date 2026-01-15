# Exercises: Route53 & CloudFront

Master DNS management and content delivery.

## Exercise 1: Create Hosted Zone
**Difficulty:** ⭐ Easy

Set up DNS hosting in Route53.

**Tasks:**
1. Create hosted zone for `myapp.local` domain
2. Note the nameserver addresses
3. List all hosted zones
4. Get hosted zone ID
5. Understand difference between public and private zones

**Success Criteria:** Hosted zone created with nameservers visible

---

## Exercise 2: Create DNS Records
**Difficulty:** ⭐ Easy

Add DNS records to hosted zone.

**Tasks:**
1. Create A record pointing to 192.0.2.1
2. Create CNAME record for www subdomain
3. Create MX record (mail.example.com)
4. Create TXT record (verification)
5. List all records in zone
6. Query record to verify

**Success Criteria:** All 4 record types created and queryable

---

## Exercise 3: Simple Routing Policy
**Difficulty:** ⭐ Easy

Implement basic DNS routing.

**Tasks:**
1. Create multiple A records with same name (simple routing)
2. Route53 returns all IPs
3. Understand client-side load balancing
4. Test with nslookup (returns random IP)
5. Delete records

**Success Criteria:** Simple routing returns multiple IPs

---

## Exercise 4: Weighted Routing Policy
**Difficulty:** ⭐⭐ Medium

Distribute traffic by weight.

**Tasks:**
1. Create weighted routing policy (2 records)
2. Set weights: 70% to 192.0.2.1, 30% to 192.0.2.2
3. Query multiple times to see distribution
4. Update weights (80/20)
5. Understand use case (A/B testing, gradual migration)

**Success Criteria:** Verify weighted distribution

---

## Exercise 5: Latency Routing Policy
**Difficulty:** ⭐⭐ Medium

Route based on lowest latency.

**Tasks:**
1. Create latency routing policy records
2. Specify same record in multiple regions
3. Route53 measures latency to each region
4. Route53 directs traffic to lowest latency endpoint
5. Understand use case (multi-region deployment)

**Success Criteria:** Records created in multiple regions

---

## Exercise 6: Failover Routing Policy
**Difficulty:** ⭐⭐ Medium

Implement automatic failover.

**Tasks:**
1. Create primary record
2. Create secondary failover record
3. Set up health check on primary
4. Route53 monitors health check
5. When unhealthy, traffic goes to secondary
6. Test by simulating failure

**Success Criteria:** Failover switches when primary is down

---

## Exercise 7: Create S3-backed CloudFront Distribution
**Difficulty:** ⭐⭐ Medium

Set up CDN for static content.

**Tasks:**
1. Create S3 bucket with content
2. Create CloudFront distribution
3. Set S3 bucket as origin
4. Configure cache behaviors
5. Deploy distribution (wait 5-10 minutes)
6. Verify content accessible via CloudFront domain

**Success Criteria:** Content served from CloudFront edge

---

## Exercise 8: Cache Invalidation
**Difficulty:** ⭐⭐ Medium

Update cached content on CDN.

**Tasks:**
1. Upload file to S3
2. Access via CloudFront (cached)
3. Update file in S3
4. Request still shows old version (cached)
5. Create invalidation for updated file
6. Wait for invalidation to complete
7. Verify new version served

**Success Criteria:** Cache invalidation works

---

## Exercise 9: CloudFront Alias in Route53
**Difficulty:** ⭐⭐ Medium

Map domain to CloudFront distribution.

**Tasks:**
1. Create CloudFront distribution
2. Create Route53 alias record
3. Point alias to CloudFront domain
4. Use correct CloudFront hosted zone ID
5. Test with domain name
6. Verify redirects to CloudFront

**Success Criteria:** Domain resolves to CloudFront

---

## Exercise 10: Multi-Origin CloudFront
**Difficulty:** ⭐⭐ Medium

Configure multiple backends.

**Tasks:**
1. Create distribution with 2 origins (S3, EC2)
2. Set cache behaviors (paths)
3. /api/* routes to EC2
4. /assets/* routes to S3
5. Test routing by accessing different paths
6. Verify cache headers differ by origin

**Success Criteria:** Routes correctly by path

---

**Estimated Time:** 120 minutes  
**Difficulty Range:** Easy → Medium  
**Skills Tested:** Route53, CloudFront, DNS, caching
