# Cheatsheet: Route53 & CloudFront

Quick reference for DNS and CDN operations.

## Route53 Hosted Zone

| Command | Purpose | Example |
|---------|---------|---------|
| `aws route53 create-hosted-zone` | Create hosted zone | `aws route53 create-hosted-zone --name example.com --caller-reference $(date +%s)` |
| `aws route53 list-hosted-zones` | List all zones | `aws route53 list-hosted-zones` |
| `aws route53 get-hosted-zone` | Get zone details | `aws route53 get-hosted-zone --id Z1234567890ABC` |
| `aws route53 delete-hosted-zone` | Delete zone | `aws route53 delete-hosted-zone --id Z1234567890ABC` |

## Route53 DNS Records

| Command | Purpose | Example |
|---------|---------|---------|
| `aws route53 change-resource-record-sets` | Create/update/delete records | `aws route53 change-resource-record-sets --hosted-zone-id ZONE_ID --change-batch file://batch.json` |
| `aws route53 list-resource-record-sets` | List records | `aws route53 list-resource-record-sets --hosted-zone-id ZONE_ID` |
| `aws route53 get-change` | Check change status | `aws route53 get-change --id /change/CHANGEID` |

## Route53 Routing Policies

| Policy | Use Case | Example |
|--------|----------|---------|
| Simple | Single resource | One A record per name |
| Weighted | Traffic distribution | 70/30 split between servers |
| Latency | Route to nearest region | Global multi-region apps |
| Failover | High availability | PRIMARY/SECONDARY with health checks |
| Geolocation | Route by location | Different content per country |
| Multivalue | Multiple random | Up to 8 random IPs |

## Route53 Health Checks

| Command | Purpose | Example |
|---------|---------|---------|
| `aws route53 create-health-check` | Create health check | `aws route53 create-health-check --caller-reference $(date +%s) --health-check-config IPAddress=192.0.2.1,Port=80,Type=HTTP` |
| `aws route53 list-health-checks` | List health checks | `aws route53 list-health-checks` |
| `aws route53 get-health-check` | Get health status | `aws route53 get-health-check --health-check-id HCID` |
| `aws route53 delete-health-check` | Delete health check | `aws route53 delete-health-check --health-check-id HCID` |

## CloudFront Distribution

| Command | Purpose | Example |
|---------|---------|---------|
| `aws cloudfront create-distribution` | Create distribution | `aws cloudfront create-distribution --distribution-config file://config.json` |
| `aws cloudfront list-distributions` | List distributions | `aws cloudfront list-distributions` |
| `aws cloudfront get-distribution` | Get distribution details | `aws cloudfront get-distribution --id EDFDVBD6EXAMPLE` |
| `aws cloudfront delete-distribution` | Delete distribution | `aws cloudfront delete-distribution --id EDFDVBD6EXAMPLE` (must disable first) |
| `aws cloudfront update-distribution` | Update distribution | `aws cloudfront update-distribution --id EDFDVBD6EXAMPLE --distribution-config file://config.json` |

## CloudFront Cache

| Command | Purpose | Example |
|---------|---------|---------|
| `aws cloudfront create-invalidation` | Invalidate cache | `aws cloudfront create-invalidation --distribution-id DISTID --paths "/*"` |
| `aws cloudfront list-invalidations` | List invalidations | `aws cloudfront list-invalidations --distribution-id DISTID` |
| `aws cloudfront get-invalidation` | Get invalidation status | `aws cloudfront get-invalidation --distribution-id DISTID --id INVALIDID` |
| `aws cloudfront wait distribution-deployed` | Wait for deployment | `aws cloudfront wait distribution-deployed --id DISTID` |

## Route53 Batch JSON Examples

**A Record:**
```json
{
  "Changes": [{
    "Action": "CREATE",
    "ResourceRecordSet": {
      "Name": "example.com",
      "Type": "A",
      "TTL": 300,
      "ResourceRecords": [{"Value": "192.0.2.1"}]
    }
  }]
}
```

**CNAME Record:**
```json
{
  "Changes": [{
    "Action": "CREATE",
    "ResourceRecordSet": {
      "Name": "www.example.com",
      "Type": "CNAME",
      "TTL": 300,
      "ResourceRecords": [{"Value": "example.com"}]
    }
  }]
}
```

**MX Record:**
```json
{
  "Changes": [{
    "Action": "CREATE",
    "ResourceRecordSet": {
      "Name": "example.com",
      "Type": "MX",
      "TTL": 300,
      "ResourceRecords": [{"Value": "10 mail.example.com"}]
    }
  }]
}
```

**Weighted Routing:**
```json
{
  "Changes": [{
    "Action": "CREATE",
    "ResourceRecordSet": {
      "Name": "lb.example.com",
      "Type": "A",
      "TTL": 60,
      "SetIdentifier": "Server1",
      "Weight": 70,
      "ResourceRecords": [{"Value": "192.0.2.1"}]
    }
  }]
}
```

**Failover Routing:**
```json
{
  "Changes": [{
    "Action": "CREATE",
    "ResourceRecordSet": {
      "Name": "app.example.com",
      "Type": "A",
      "TTL": 60,
      "SetIdentifier": "Primary",
      "Failover": "PRIMARY",
      "HealthCheckId": "HCID",
      "ResourceRecords": [{"Value": "192.0.2.1"}]
    }
  }]
}
```

**Alias to CloudFront:**
```json
{
  "Changes": [{
    "Action": "CREATE",
    "ResourceRecordSet": {
      "Name": "cdn.example.com",
      "Type": "A",
      "AliasTarget": {
        "HostedZoneId": "Z2FDTNDATAQYW2",
        "DNSName": "d111111abcdef8.cloudfront.net",
        "EvaluateTargetHealth": false
      }
    }
  }]
}
```

## CloudFront Distribution Config (Minimal)

```json
{
  "CallerReference": "unique-id",
  "Origins": {
    "Quantity": 1,
    "Items": [{
      "Id": "myOrigin",
      "DomainName": "mybucket.s3.amazonaws.com",
      "S3OriginConfig": {}
    }]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "myOrigin",
    "ViewerProtocolPolicy": "allow-all",
    "TrustedSigners": {"Enabled": false, "Quantity": 0},
    "ForwardedValues": {
      "QueryString": false,
      "Cookies": {"Forward": "none"}
    },
    "MinTTL": 0,
    "DefaultTTL": 86400,
    "MaxTTL": 31536000
  },
  "Comment": "My CDN",
  "Enabled": true
}
```

## DNS Query Commands

```bash
# Query A record
nslookup example.com
dig example.com A +short

# Query with specific nameserver
nslookup example.com ns-123.awsdns-45.com

# Query all record types
dig example.com ANY +short

# Query MX records
dig example.com MX +short

# Query with Route53 nameservers
dig @ns-123.awsdns-45.com example.com
```

## CloudFront Headers

```bash
# Check cache status
curl -I https://d111111abcdef8.cloudfront.net/file.html

# Look for:
# X-Cache: Hit from cloudfront (cached)
# X-Cache: Miss from cloudfront (first request)
# Age: 3600 (seconds cached)
```

## TTL Best Practices

| TTL Value | Use Case |
|-----------|----------|
| 60-300 | Testing, frequent changes |
| 3600 | Normal production |
| 86400 (1 day) | Stable records |
| 604800 (1 week) | Very stable records |

## CloudFront Zone IDs

| Service | Zone ID |
|---------|---------|
| CloudFront | Z2FDTNDATAQYW2 |
| ALB | Varies by region |
| S3 Website | Varies by region |

## Common Issues & Fixes

```bash
# DNS not resolving
# Solution: Verify nameservers registered with domain registrar
dig NS example.com

# CloudFront cache not updating
# Solution: Create invalidation
aws cloudfront create-invalidation --distribution-id DISTID --paths "/*"

# High latency
# Solution: Check TTL (lower = more queries but fresher), use latency routing

# S3 403 error through CloudFront
# Solution: Add S3 bucket policy allowing CloudFront access
```

---

**Next:** [Serverless - Lambda & API Gateway](../07-serverless-lambda-and-api-gateway/README.md)
