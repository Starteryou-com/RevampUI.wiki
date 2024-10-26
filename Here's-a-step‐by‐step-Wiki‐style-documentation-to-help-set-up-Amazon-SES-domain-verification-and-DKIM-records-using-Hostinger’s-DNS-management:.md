# Configuring Amazon SES Domain Verification and DKIM Records on Hostinger

## Overview
This guide explains how to configure DNS settings on Hostinger to verify your domain with Amazon SES and set up DKIM records for email authentication. You may encounter some formatting issues with certain entries due to Hostinger's auto-adjustment of DNS record names.

### Prerequisites
- **Domain Registrar**: Hostinger
- **Amazon SES Account** with domain verification and DKIM setup instructions provided

---

## Steps for Configuring Amazon SES on Hostinger

### Step 1: Access Hostinger’s DNS Management
1. **Log in to your Hostinger account**.
2. Navigate to **DNS Zone Editor** for the domain you want to verify with Amazon SES.

### Step 2: Add Amazon SES TXT Record for Domain Verification
Amazon SES requires a TXT record to verify ownership of your domain.

1. In Hostinger’s DNS management:
   - **Type**: TXT
   - **Name**: Try entering `_amazonses` only (without `.starteryou.com`), as Hostinger may auto-append your domain name.
   - **TTL**: 300
   - **Value**: Paste the verification token provided by Amazon SES (e.g., `"60Ec1oIBN73LWMgg2HPx1+MO1LCOBdwOhEDgKcSdtOc="`).

2. **Save** the record.

   > **Note**: If Hostinger changes it to `starteryou.com._amazonses`, this could lead to verification failure. Contact Hostinger support and request assistance in adding `_amazonses.starteryou.com` directly if this issue occurs.

### Step 3: Add Amazon SES MX Record for Email Routing
1. In Hostinger’s DNS management:
   - **Type**: MX
   - **Name**: `starteryou.com` (your main domain)
   - **TTL**: 300
   - **Priority**: 10
   - **Value**: `inbound-smtp.us-east-1.amazonaws.com.`

2. **Save** the record.

### Step 4: Add CNAME Records for DKIM Authentication
Amazon SES provides three DKIM CNAME records. Add each of these in Hostinger as follows:

#### Example DKIM CNAME Record:
   - **Type**: CNAME
   - **Name**: Use only the prefix before `.starteryou.com` (e.g., `ma7wrklntetmj7wusmavvgmqp36awojj._domainkey`).
   - **TTL**: 300
   - **Value**: The full DKIM CNAME target provided by Amazon SES (e.g., `ma7wrklntetmj7wusmavvgmqp36awojj.dkim.amazonses.com`).

> **Note**: If Hostinger does not accept a specific DKIM record, contact support for assistance in adding it. Alternatively, try using another DNS provider if this limitation persists.

### Step 5: Add CNAME Record for Autodiscover (Optional)
If your email clients need autodiscover functionality, add this CNAME record:

1. **Type**: CNAME
2. **Name**: `autodiscover` (only this part; Hostinger will add `.starteryou.com` automatically).
3. **TTL**: 300
4. **Value**: `autodiscover.mail.us-east-1.awsapps.com`

---

### Final Steps
1. **Verify DNS Propagation**: Allow up to 24 hours for DNS changes to propagate.
2. **Check Amazon SES Console**: After propagation, go to your Amazon SES domain verification page to confirm if the domain is verified and DKIM is active.

---

### Troubleshooting
- **Name Formatting Issues**: If Hostinger modifies `_amazonses.starteryou.com` to `starteryou.com._amazonses`, contact their support.
- **Record Not Accepted**: If any DKIM or TXT records are not being accepted, Hostinger support may need to add these records manually.

--- 

By following this guide, your domain should be successfully verified with Amazon SES, enabling both domain ownership verification and DKIM for email authentication. If issues persist, consider using an external DNS provider, such as Cloudflare, which offers flexibility for complex DNS configurations. 