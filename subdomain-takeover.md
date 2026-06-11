# Subdomain Takeover

Target: $ARGUMENTS

Execute a full subdomain takeover assessment. Only confirmed vulnerable subdomains get reported.

---

## Phase 1 — Normalize Target & Resolve Output

Load configuration:
  Read config.json from the project root: ./.claude/config.json
  If missing or unreadable, use built-in defaults:
  - reportDir         = ./reports
  - reportFormat      = md
  - subfolderByDomain = true

Set:
- SKILL_NAME    = "subdomain-takeover"
- TARGET_URL    = $ARGUMENTS
- TARGET_DOMAIN = host extracted from TARGET_URL
- REPORT_BASE   = config.reportDir   # relative paths resolve against project root
- REPORT_DIR    = subfolderByDomain ? {REPORT_BASE}/{TARGET_DOMAIN} : {REPORT_BASE}
- REPORT_FILE   = {REPORT_DIR}/{SKILL_NAME}.{config.reportFormat}

Ensure REPORT_DIR exists (create recursively if missing).
Echo the resolved REPORT_FILE path before writing.

---

## Phase 2 — Discovery

Enumerate subdomains using available tools:
```bash
# Using subfinder (if available):
subfinder -d {TARGET_DOMAIN} -silent 2>/dev/null

# Using amass (if available):
amass enum -passive -d {TARGET_DOMAIN} 2>/dev/null

# Using crt.sh (no tools needed):
curl -s "https://crt.sh/?q=%.{TARGET_DOMAIN}&output=json" 2>/dev/null | \
  python3 -c "import sys,json; [print(e['name_value']) for e in json.load(sys.stdin)]" 2>/dev/null | \
  sort -u | grep -v "^\*"

# DNS brute force with common names:
for sub in www api dev staging prod admin mail ftp test beta app cdn assets static files images media upload support help docs status; do
  result=$(host $sub.{TARGET_DOMAIN} 2>/dev/null | grep "has address\|is an alias")
  [ -n "$result" ] && echo "$sub.{TARGET_DOMAIN}: $result"
done
```

---

## Phase 3 — Attack

For each subdomain discovered, check for takeover vulnerability:

### Step 1 — Check CNAME Chains
```bash
# For each subdomain, resolve CNAME:
host subdomain.target.com
dig CNAME subdomain.target.com +short
```

### Step 2 — Check for Dangling CNAMEs
If CNAME points to an external service:
```bash
# CNAME points to: something.github.io, *.s3.amazonaws.com, *.azurewebsites.net, etc.
# Check if that external service is claimed/active:
curl -s -o /dev/null -w "%{http_code}" https://subdomain.target.com
```

### Fingerprints for Common Takeover Services

**GitHub Pages:**
- CNAME points to: `*.github.io`
- Vulnerable response: `"There isn't a GitHub Pages site here."`

**AWS S3:**
- CNAME points to: `*.s3.amazonaws.com`
- Vulnerable response: `NoSuchBucket`

**Heroku:**
- CNAME points to: `*.herokudns.com`
- Vulnerable response: `No such app`

**Shopify:**
- Vulnerable response: `Sorry, this shop is currently unavailable.`

**Fastly:**
- Vulnerable response: `Fastly error: unknown domain`

**Ghost:**
- Vulnerable response: `The thing you were looking for is no longer here`

**Surge.sh:**
- Vulnerable response: `project not found`

**Tumblr:**
- Vulnerable response: `There's nothing here.`

**Azure:**
- CNAME points to: `*.azurewebsites.net`, `*.cloudapp.azure.com`
- Vulnerable response: `404 Web Site not found`

**ReadTheDocs:**
- Vulnerable response: `unknown to Read the Docs`

**Zendesk:**
- Vulnerable response: `Help Center Closed`

**UserVoice:**
- Vulnerable response: `This UserVoice subdomain is currently available!`

### Automated Check
```bash
# Check all subdomains for takeover fingerprints:
while read subdomain; do
  response=$(curl -s --max-time 5 "https://$subdomain" 2>/dev/null || curl -s --max-time 5 "http://$subdomain" 2>/dev/null)
  for fingerprint in "There isn't a GitHub Pages site here" "NoSuchBucket" "No such app" "unknown domain" "project not found" "404 Web Site not found" "Help Center Closed" "This UserVoice subdomain"; do
    if echo "$response" | grep -q "$fingerprint"; then
      echo "VULNERABLE: $subdomain — $fingerprint"
    fi
  done
done < /tmp/subdomains.txt
```

---

## Phase 4 — Confirm

Confirmed if:
- CNAME points to unclaimed external service
- Service returns a "not found / unclaimed" fingerprint
- You can register the endpoint on the external service

**Do NOT actually claim the subdomain.** Just confirm the vulnerability exists and document it.

---

## Phase 5 — Report

No confirmed findings: print "No confirmed Subdomain Takeover on {TARGET_DOMAIN}" and stop.

Write to REPORT_FILE:

```markdown
# Subdomain Takeover — {TARGET_DOMAIN}

**Date:** {today}
**Severity:** {H1 scale} | CVSS v3: {score} ({vector})

## Summary
{Subdomain, CNAME target, unclaimed service}

## Vulnerable Subdomain
{subdomain.target.com}

## Proof of Concept

### DNS Resolution
```bash
dig CNAME {subdomain.target.com} +short
# Returns: something.unclaimed-service.com.
```

### HTTP Response (Fingerprint)
```bash
curl -s https://{subdomain.target.com}
# Returns: "{takeover fingerprint}"
```

### CNAME Chain
```
{subdomain.target.com} → CNAME → {external-service.com} → [UNCLAIMED]
```

## Impact
{Concrete — "Attacker can register the unclaimed {service} endpoint, serve arbitrary content from {subdomain.target.com}, and conduct phishing, cookie theft, or CSP bypass under the trusted domain"}

## Severity Rationale
- H1 Scale: High
- CVSS v3: {vector} — Score: {score}

## Remediation
Remove the DNS CNAME record for {subdomain}. If the service is still needed, claim the endpoint on the external provider. Audit all CNAME records regularly.
```

---

## Phase 6 — Self-Update

Append new service fingerprints to C:\Users\Harikrishna_Valugond\.claude\commands\subdomain-takeover.md.
