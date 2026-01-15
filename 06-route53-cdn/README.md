# Route53 & CloudFront - DNS & CDN

Learn DNS management with Route53 and content delivery with CloudFront.

## What You'll Learn

- Route53 hosted zones and DNS records (A, AAAA, CNAME, MX, TXT)
- DNS routing policies (Simple, Weighted, Latency, Failover)
- CloudFront distributions and edge locations
- Cache invalidation and performance optimization
- Domain registration and delegation
- Health checks and DNS failover

**Estimated Time:** 90 minutes

## Prerequisites

- AWS account with CLI configured
- Basic DNS concepts (A, CNAME, TTL)
- EC2 or S3 resources for backend
- Domain name (optional, can use Route53 test domain)

## Key Concepts

### Route53
**DNS Service** - Route53 translates domain names to IP addresses.

- **Hosted Zone:** Container for DNS records for a domain
- **DNS Record:** Maps domain/subdomain to IP or resource
- **Alias Record:** AWS-specific, points to AWS resources without extra charges
- **Routing Policy:** Determines how Route53 responds to queries (Simple, Weighted, Latency, Failover, etc.)
- **Health Check:** Monitors if resources are healthy before routing traffic

### CloudFront
**Content Delivery Network (CDN)** - Distributes content from edge locations globally.

- **Distribution:** Configured CDN delivery network
- **Edge Location:** Server that caches and serves content
- **Origin:** Backend server (S3, EC2, ALB, custom)
- **Cache:** Stores content at edges to reduce latency
- **Invalidation:** Clears cache to serve updated content
- **Behaviors:** Rules for caching and forwarding requests

## Hands-on Lab

### Step 1: Create Route53 Hosted Zone (5 minutes)

```bash
# Create hosted zone for domain
aws route53 create-hosted-zone \
  --name example-devops.com \
  --caller-reference $(date +%s) \
  --region us-east-1

# Output:
# {
#     "HostedZone": {
#         "Id": "/hostedzone/Z1234567890ABC",
#         "Name": "example-devops.com.",
#         "CallerReference": "1705326600"
#     },
#     "NameServers": [
#         "ns-123.awsdns-45.com.",
#         "ns-678.awsdns-90.com.",
#         ...
#     ]
# }

export ZONE_ID="Z1234567890ABC"
```

### Step 2: Create DNS Records (10 minutes)

```bash
# Create A record (points to IP)
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "api.example-devops.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [{"Value": "192.0.2.1"}]
      }
    }]
  }'

# Create CNAME record (alias to another domain)
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "www.example-devops.com",
        "Type": "CNAME",
        "TTL": 300,
        "ResourceRecords": [{"Value": "example-devops.com"}]
      }
    }]
  }'

# Verify records
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID
```

### Step 3: Create CloudFront Distribution (15 minutes)

```bash
# Create distribution config
cat > distribution.json << 'EOF'
{
  "CallerReference": "my-cdn-1",
  "Origins": {
    "Quantity": 1,
    "Items": [
      {
        "Id": "myS3Origin",
        "DomainName": "mybucket.s3.amazonaws.com",
        "S3OriginConfig": {
          "OriginAccessIdentity": ""
        }
      }
    ]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "myS3Origin",
    "ViewerProtocolPolicy": "redirect-to-https",
    "TrustedSigners": {
      "Enabled": false,
      "Quantity": 0
    },
    "ForwardedValues": {
      "QueryString": false,
      "Cookies": {
        "Forward": "none"
      }
    },
    "MinTTL": 0,
    "DefaultTTL": 86400,
    "MaxTTL": 31536000
  },
  "Comment": "My first CDN distribution",
  "Enabled": true
}
EOF

# Create distribution
aws cloudfront create-distribution --distribution-config file://distribution.json

# Output shows:
# {
#     "Distribution": {
#         "Id": "ABCDEFG1234567",
#         "DomainName": "d111111abcdef8.cloudfront.net",
#         "Status": "InProgress"
#     }
# }

export DISTRIBUTION_ID="ABCDEFG1234567"

# Wait for deployment (5-10 minutes)
aws cloudfront wait distribution-deployed --id $DISTRIBUTION_ID
```

### Step 4: Map Domain to CloudFront (5 minutes)

```bash
# Create alias record pointing to CloudFront
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "example-devops.com",
        "Type": "A",
        "AliasTarget": {
          "HostedZoneId": "Z2FDTNDATAQYW2",
          "DNSName": "d111111abcdef8.cloudfront.net",
          "EvaluateTargetHealth": false
        }
      }
    }]
  }'

# Verify with dig (requires dig command)
dig example-devops.com +short
# Output: CNAME d111111abcdef8.cloudfront.net
# A xxx.xxx.xxx.xxx
```

### Step 5: Test Cache & Invalidate (10 minutes)

```bash
# Access through CloudFront
curl -I https://d111111abcdef8.cloudfront.net/index.html

# View cache headers
# X-Cache: Hit from cloudfront (cached)
# X-Cache: Miss from cloudfront (first request)

# Invalidate cache (clear specific files)
aws cloudfront create-invalidation \
  --distribution-id $DISTRIBUTION_ID \
  --paths "/*"

# Output shows invalidation is in progress
# Wait for completion
aws cloudfront wait invalidation-completed \
  --distribution-id $DISTRIBUTION_ID \
  --id ABCDEFG1234567
```

## Validation

```bash
# Test DNS resolution
nslookup example-devops.com
# Should return CloudFront IP

# Check CloudFront cache
curl -I https://d111111abcdef8.cloudfront.net/
# Look for "X-Cache: Hit from cloudfront"

# Verify hosted zone
aws route53 get-hosted-zone --id $ZONE_ID
```

## Cleanup

```bash
# Delete CloudFront distribution (must be disabled first)
aws cloudfront update-distribution-config \
  --id $DISTRIBUTION_ID \
  --distribution-config file://distribution.json  # with Enabled: false

aws cloudfront delete-distribution --id $DISTRIBUTION_ID

# Delete Route53 records
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch file://delete-records.json

# Delete hosted zone
aws route53 delete-hosted-zone --id $ZONE_ID
```

## Common Mistakes

1. **Forgetting to disable distribution before deletion** - CloudFront requires distributions to be disabled first
2. **Wrong CloudFront zone ID in alias** - Always use Z2FDTNDATAQYW2 for CloudFront in Route53
3. **Not waiting for propagation** - DNS changes can take 5-10 minutes
4. **High TTL values** - Set low TTL (300s) during testing, high (86400s) in production
5. **Cache not invalidating** - Invalidation takes 2-5 minutes, check status with wait command

## Troubleshooting

**DNS not resolving:**
```bash
# Test nameserver
nslookup example-devops.com ns-123.awsdns-45.com

# Check SOA record
dig example-devops.com SOA +short
```

**CloudFront returning 403:**
- Check S3 bucket policy allows CloudFront access
- Verify Origin Access Identity configured

**Cache not updating:**
```bash
# Check cache settings
aws cloudfront get-distribution-config --id $DISTRIBUTION_ID

# Increase cache TTL for testing
# Set DefaultTTL to 0 for no caching
```

**Route53 query returning SERVFAIL:**
- Verify nameserver records are correct
- Check hosted zone delegation
- Ensure record syntax is valid

## Next Steps

- [Monitoring & Observability](../11-monitoring-and-observability/README.md)
- [Logging & Auditing](../12-logging-and-auditing/README.md)
- Advanced: Set up WAF for CloudFront, geo-restriction policies, Lambda@Edge

---

**Time to complete:** 90 minutes  
**Difficulty:** Beginner → Intermediate
