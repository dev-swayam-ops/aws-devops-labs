# Solutions: Route53 & CloudFront

Complete solutions for Route53 and CloudFront exercises.

## Exercise 1: Create Hosted Zone

**Solution:**

```bash
# Create hosted zone
aws route53 create-hosted-zone \
  --name myapp.local \
  --caller-reference $(date +%s) \
  --region us-east-1

# Output:
# {
#     "HostedZone": {
#         "Id": "/hostedzone/Z0123456789ABC",
#         "Name": "myapp.local.",
#         "CallerReference": "1705326600"
#     },
#     "NameServers": [
#         "ns-100.awsdns-12.com.",
#         "ns-200.awsdns-34.com.",
#         "ns-300.awsdns-56.com.",
#         "ns-400.awsdns-78.com."
#     ]
# }

export ZONE_ID="Z0123456789ABC"

# List all zones
aws route53 list-hosted-zones

# Get zone details
aws route53 get-hosted-zone --id $ZONE_ID
```

**Explanation:**  
Hosted zone manages all DNS records for domain. CallerReference ensures unique creation. Nameservers provided must be registered with domain registrar.

---

## Exercise 2: Create DNS Records

**Solution:**

```bash
# Create A record
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "api.myapp.local",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [{"Value": "192.0.2.1"}]
      }
    }]
  }'

# Create CNAME record
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "www.myapp.local",
        "Type": "CNAME",
        "TTL": 300,
        "ResourceRecords": [{"Value": "myapp.local"}]
      }
    }]
  }'

# Create MX record (mail)
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "myapp.local",
        "Type": "MX",
        "TTL": 300,
        "ResourceRecords": [{"Value": "10 mail.myapp.local"}]
      }
    }]
  }'

# Create TXT record (verification)
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "_verification.myapp.local",
        "Type": "TXT",
        "TTL": 300,
        "ResourceRecords": [{"Value": "\"v=spf1 include:aws.amazon.com ~all\""}]
      }
    }]
  }'

# List records
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID

# Query specific record
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID \
  --query "ResourceRecordSets[?Name=='api.myapp.local.']"
```

**Explanation:**  
A records map domain to IP. CNAME maps domain to another domain. TTL controls how long DNS resolvers cache. MX specifies mail servers.

---

## Exercise 3: Simple Routing Policy

**Solution:**

```bash
# Create first A record (simple routing)
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "app.myapp.local",
        "Type": "A",
        "TTL": 60,
        "ResourceRecords": [{"Value": "192.0.2.1"}]
      }
    }]
  }'

# Create second A record (same name, simple routing)
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "app.myapp.local",
        "Type": "A",
        "TTL": 60,
        "SetIdentifier": "AppServer2",
        "SimpleRoutingPolicy": {},
        "ResourceRecords": [{"Value": "192.0.2.2"}]
      }
    }]
  }'

# Query multiple times (random order)
for i in {1..5}; do
  nslookup app.myapp.local ns-100.awsdns-12.com
done

# Output shows random order of 192.0.2.1 and 192.0.2.2

# Clean up
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "DELETE",
      "ResourceRecordSet": {
        "Name": "app.myapp.local",
        "Type": "A",
        "TTL": 60,
        "ResourceRecords": [{"Value": "192.0.2.1"}, {"Value": "192.0.2.2"}]
      }
    }]
  }'
```

**Explanation:**  
Simple routing returns all IPs randomly. Client chooses which IP to connect. Used for basic round-robin without Route53 health checks.

---

## Exercise 4: Weighted Routing Policy

**Solution:**

```bash
# Create weighted record 70% weight
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "lb.myapp.local",
        "Type": "A",
        "TTL": 60,
        "SetIdentifier": "PrimaryServer",
        "Weight": 70,
        "ResourceRecords": [{"Value": "192.0.2.1"}]
      }
    }]
  }'

# Create weighted record 30% weight
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "lb.myapp.local",
        "Type": "A",
        "TTL": 60,
        "SetIdentifier": "SecondaryServer",
        "Weight": 30,
        "ResourceRecords": [{"Value": "192.0.2.2"}]
      }
    }]
  }'

# Test distribution (query 100 times, count responses)
for i in {1..100}; do
  nslookup lb.myapp.local | grep "Address:" | tail -1
done | sort | uniq -c

# Output:
# 70 192.0.2.1
# 30 192.0.2.2

# Update weights to 80/20
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "lb.myapp.local",
        "Type": "A",
        "TTL": 60,
        "SetIdentifier": "PrimaryServer",
        "Weight": 80,
        "ResourceRecords": [{"Value": "192.0.2.1"}]
      }
    }]
  }'
```

**Explanation:**  
Weighted routing distributes traffic by percentage. Useful for gradual migrations or A/B testing. Weights are relative (70/30 same as 7/3).

---

## Exercise 5: Latency Routing Policy

**Solution:**

```bash
# Create latency record in us-east-1
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "global.myapp.local",
        "Type": "A",
        "TTL": 60,
        "SetIdentifier": "USEastServer",
        "Region": "us-east-1",
        "ResourceRecords": [{"Value": "192.0.2.1"}]
      }
    }]
  }'

# Create latency record in eu-west-1
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "global.myapp.local",
        "Type": "A",
        "TTL": 60,
        "SetIdentifier": "EUWestServer",
        "Region": "eu-west-1",
        "ResourceRecords": [{"Value": "192.0.2.2"}]
      }
    }]
  }'

# Route53 measures latency and returns nearest server
# US client → 192.0.2.1
# EU client → 192.0.2.2

# List records
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID \
  --query "ResourceRecordSets[?Name=='global.myapp.local.']"
```

**Explanation:**  
Latency routing measures RTT to each region and returns lowest latency. Requires resources in multiple regions. Automatic failover if region unavailable.

---

## Exercise 6: Failover Routing Policy

**Solution:**

```bash
# Create health check
aws route53 create-health-check \
  --caller-reference $(date +%s) \
  --health-check-config IPAddress=192.0.2.1,Port=80,Type=HTTP

# Output:
# {
#     "HealthCheck": {
#         "Id": "abcd1234-1234-1234-1234-123456789012",
#         "HealthCheckConfig": {
#             "IPAddress": "192.0.2.1",
#             "Port": 80,
#             "Type": "HTTP"
#         }
#     }
# }

export HEALTH_CHECK_ID="abcd1234-1234-1234-1234-123456789012"

# Create primary failover record
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "failover.myapp.local",
        "Type": "A",
        "TTL": 60,
        "SetIdentifier": "PrimaryServer",
        "Failover": "PRIMARY",
        "HealthCheckId": "'$HEALTH_CHECK_ID'",
        "ResourceRecords": [{"Value": "192.0.2.1"}]
      }
    }]
  }'

# Create secondary failover record
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "failover.myapp.local",
        "Type": "A",
        "TTL": 60,
        "SetIdentifier": "SecondaryServer",
        "Failover": "SECONDARY",
        "ResourceRecords": [{"Value": "192.0.2.2"}]
      }
    }]
  }'

# Query returns primary (192.0.2.1) while healthy
nslookup failover.myapp.local
# Address: 192.0.2.1

# When primary fails health check, returns secondary
# Address: 192.0.2.2
```

**Explanation:**  
Failover routing requires PRIMARY and SECONDARY. Route53 monitors health check. When primary unhealthy, switches to secondary automatically.

---

## Exercise 7: CloudFront S3 Distribution

**Solution:**

```bash
# Create S3 bucket and upload content
aws s3 mb s3://myapp-cdn-bucket-$(date +%s)
aws s3 cp index.html s3://myapp-cdn-bucket-123456789/

# Create CloudFront distribution config
cat > distribution.json << 'EOF'
{
  "CallerReference": "cf-1",
  "Origins": {
    "Quantity": 1,
    "Items": [{
      "Id": "S3Origin",
      "DomainName": "myapp-cdn-bucket-123456789.s3.amazonaws.com",
      "S3OriginConfig": {"OriginAccessIdentity": ""}
    }]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "S3Origin",
    "ViewerProtocolPolicy": "allow-all",
    "TrustedSigners": {"Enabled": false, "Quantity": 0},
    "ForwardedValues": {"QueryString": false, "Cookies": {"Forward": "none"}},
    "MinTTL": 0,
    "DefaultTTL": 86400,
    "MaxTTL": 31536000
  },
  "Comment": "S3 CDN",
  "Enabled": true
}
EOF

# Create distribution
aws cloudfront create-distribution --distribution-config file://distribution.json

# Output shows Distribution ID and domain
export DIST_ID="ABCDEFG1234567"
export DIST_DOMAIN="d111111abcdef8.cloudfront.net"

# Wait for deployment
aws cloudfront wait distribution-deployed --id $DIST_ID

# Access content via CloudFront
curl https://$DIST_DOMAIN/index.html
```

**Explanation:**  
CloudFront caches S3 content at edge locations. Reduces latency and origin load. Domain provided automatically, custom domain via Route53 alias.

---

## Exercise 8: Cache Invalidation

**Solution:**

```bash
# Upload initial file
echo "Version 1" > index.html
aws s3 cp index.html s3://myapp-cdn-bucket-123456789/

# Access via CloudFront (cached)
curl -I https://d111111abcdef8.cloudfront.net/index.html
# X-Cache: Hit from cloudfront

# Update file
echo "Version 2" > index.html
aws s3 cp index.html s3://myapp-cdn-bucket-123456789/

# Still cached (old version)
curl https://d111111abcdef8.cloudfront.net/index.html
# Returns: Version 1

# Create invalidation
aws cloudfront create-invalidation \
  --distribution-id $DIST_ID \
  --paths "/index.html" "/*"

# Output shows invalidation ID
# Wait for completion
aws cloudfront wait invalidation-completed \
  --distribution-id $DIST_ID \
  --id ABCDEFG1234567

# Now returns new version
curl https://d111111abcdef8.cloudfront.net/index.html
# Returns: Version 2
```

**Explanation:**  
Invalidation clears cache. Patterns: "/" = specific file, "/*" = all files. Wildcards supported. Wait time 2-5 minutes. Charges apply for invalidations.

---

## Exercise 9: CloudFront Alias in Route53

**Solution:**

```bash
# Get CloudFront domain
export CF_DOMAIN="d111111abcdef8.cloudfront.net"
export CF_ZONE_ID="Z2FDTNDATAQYW2"  # Always this for CloudFront

# Create Route53 alias record
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "cdn.myapp.local",
        "Type": "A",
        "AliasTarget": {
          "HostedZoneId": "'$CF_ZONE_ID'",
          "DNSName": "'$CF_DOMAIN'",
          "EvaluateTargetHealth": false
        }
      }
    }]
  }'

# Test DNS resolution
nslookup cdn.myapp.local
# CNAME d111111abcdef8.cloudfront.net
# A 192.0.2.xx

# Access via domain
curl https://cdn.myapp.local/index.html
# Returns CloudFront-cached content
```

**Explanation:**  
Alias record maps domain to AWS resource. CloudFront zone ID always Z2FDTNDATAQYW2. No charges for alias queries.

---

## Exercise 10: Multi-Origin CloudFront

**Solution:**

```bash
# Create distribution with 2 origins
cat > multi-origin.json << 'EOF'
{
  "CallerReference": "cf-multi",
  "Origins": {
    "Quantity": 2,
    "Items": [
      {
        "Id": "S3Origin",
        "DomainName": "myapp-assets.s3.amazonaws.com",
        "S3OriginConfig": {}
      },
      {
        "Id": "ALBOrigin",
        "DomainName": "myalb-1234567.us-east-1.elb.amazonaws.com",
        "CustomOriginConfig": {
          "HTTPPort": 80,
          "OriginProtocolPolicy": "http-only"
        }
      }
    ]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "ALBOrigin",
    "ViewerProtocolPolicy": "allow-all",
    "TrustedSigners": {"Enabled": false, "Quantity": 0},
    "ForwardedValues": {"QueryString": false, "Cookies": {"Forward": "none"}},
    "MinTTL": 0,
    "DefaultTTL": 0,
    "MaxTTL": 0
  },
  "CacheBehaviors": [
    {
      "PathPattern": "/assets/*",
      "TargetOriginId": "S3Origin",
      "ViewerProtocolPolicy": "allow-all",
      "TrustedSigners": {"Enabled": false, "Quantity": 0},
      "ForwardedValues": {"QueryString": false, "Cookies": {"Forward": "none"}},
      "MinTTL": 0,
      "DefaultTTL": 86400,
      "MaxTTL": 31536000
    }
  ],
  "Comment": "Multi-origin CDN",
  "Enabled": true
}
EOF

# Create distribution
aws cloudfront create-distribution --distribution-config file://multi-origin.json

# Test routing
curl https://d111111abcdef8.cloudfront.net/api/users
# Routes to ALB

curl https://d111111abcdef8.cloudfront.net/assets/style.css
# Routes to S3, cached 24 hours
```

**Explanation:**  
Cache behaviors match path patterns to origins. /assets/* → S3 (long cache). /api/* → ALB (no cache). Allows different cache policies per origin.

---

**Summary:**  
Master Route53 DNS and CloudFront CDN for reliable, fast content delivery worldwide!
