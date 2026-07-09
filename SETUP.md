# Quick Setup Commands

## Via Dashboard
1. dash.cloudflare.com → Domain → Email → Email Routing → Get Started
2. Routing Rules → Add address → masukkan alamat tujuan Gmail
3. Catch-all → Edit → Forward to Gmail

## Via API (single domain)
```bash
CF_TOKEN="your-token"
DOMAIN="yourdomain.com"
GMAIL="your@gmail.com"

# Get Zone ID
ZONE_ID=$(curl -s "https://api.cloudflare.com/client/v4/zones?name=$DOMAIN" \
  -H "Authorization: Bearer $CF_TOKEN" | jq -r '.result[0].id')

# Add MX + SPF
curl -s -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
  -H "Authorization: Bearer $CF_TOKEN" -H "Content-Type: application/json" \
  -d '{"type":"MX","name":"@","content":"route1.mx.cloudflare.net","priority":44,"proxied":false}'

# Enable catch-all
curl -s -X PUT "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/email/routing/rules/catch_all" \
  -H "Authorization: Bearer $CF_TOKEN" -H "Content-Type: application/json" \
  -d "{\"actions\":[{\"type\":\"forward\",\"value\":[\"$GMAIL\"]}],\"matchers\":[{\"type\":\"all\"}],\"enabled\":true}"

# Verify
dig +short $DOMAIN MX
```
