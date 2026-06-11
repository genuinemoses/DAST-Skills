# Clickjacking — UI Redressing / Clickjacking

Target: $ARGUMENTS

Execute a full clickjacking assessment. Only confirmed findings get reported.

---

## Phase 1 — Normalize Target & Resolve Output

Load configuration:
  Read config.json from the project root: ./.claude/config.json
  If missing or unreadable, use built-in defaults:
  - reportDir         = ./reports
  - reportFormat      = md
  - subfolderByDomain = true

Set:
- SKILL_NAME    = "clickjacking"
- TARGET_URL    = $ARGUMENTS
- TARGET_DOMAIN = host extracted from TARGET_URL
- REPORT_BASE   = config.reportDir   # relative paths resolve against project root
- REPORT_DIR    = subfolderByDomain ? {REPORT_BASE}/{TARGET_DOMAIN} : {REPORT_BASE}
- REPORT_FILE   = {REPORT_DIR}/{SKILL_NAME}.{config.reportFormat}

Ensure REPORT_DIR exists (create recursively if missing).
Echo the resolved REPORT_FILE path before writing.

---

## Phase 2 — Discovery

Check all sensitive pages that perform state-changing actions:
- Account settings (change email, password, 2FA toggle)
- Payment / purchase pages
- Delete account page
- Admin actions
- OAuth authorization pages
- Data export pages

---

## Phase 3 — Attack

### Test 1 — X-Frame-Options Header Check
```bash
curl -s -I https://target.com/ | grep -i "x-frame-options\|content-security-policy"
curl -s -I https://target.com/account/settings | grep -i "x-frame-options\|content-security-policy"
curl -s -I https://target.com/payment | grep -i "x-frame-options\|content-security-policy"
```

Vulnerable if:
- `X-Frame-Options` header is missing
- OR `X-Frame-Options: ALLOWALL`
- OR CSP has no `frame-ancestors` directive

### Test 2 — CSP frame-ancestors Check
```bash
curl -s -I https://target.com/ | grep -i "content-security-policy"
# Look for frame-ancestors in CSP value
# If absent = potentially frameable
```

### Test 3 — Actual Framing Test
Create a local HTML file and test if the page can be embedded:
```html
<html>
<body>
<iframe src="https://target.com/account/settings" width="800" height="600"></iframe>
</body>
</html>
```
Note: This requires browser testing. Use curl to confirm headers first, then mark as requires-browser-verification.

### Test 4 — Sensitive Endpoints Without Protection
```bash
for path in / /account /settings /payment /admin /delete /profile /transfer /2fa /security; do
  header=$(curl -s -I "https://target.com$path" 2>/dev/null | grep -i "x-frame-options\|frame-ancestors")
  if [ -z "$header" ]; then
    echo "NO PROTECTION: $path"
  else
    echo "Protected: $path — $header"
  fi
done
```

---

## Phase 4 — Confirm

Confirmed if:
- Sensitive state-changing page returns 200
- No `X-Frame-Options` header present
- No `frame-ancestors` in CSP
- Page actually loads in iframe (requires browser verification — note this in report)

Only report if the frameable page allows a meaningful malicious action (not just static pages).

---

## Phase 5 — Report

No confirmed findings: print "No confirmed Clickjacking on {TARGET_DOMAIN}" and stop.

Write to REPORT_FILE:

```markdown
# Clickjacking — {TARGET_DOMAIN}

**Date:** {today}
**Severity:** {H1 scale} | CVSS v3: {score} ({vector})

## Summary
{Which page is frameable, what action attacker can trick user into performing}

## Vulnerable Page
{URL}

## Proof of Concept

### Header Check
```bash
curl -s -I "{url}" | grep -i "x-frame-options\|content-security-policy"
# Output: (empty — no framing protection)
```

### Raw HTTP Response Headers
```
HTTP/2 200
content-type: text/html
[X-Frame-Options header absent]
[CSP frame-ancestors absent]
```

### PoC HTML
```html
<!DOCTYPE html>
<html>
<head><title>Clickjacking PoC</title></head>
<body>
<style>
  iframe { opacity: 0.1; position: absolute; top: 0; left: 0; }
  button { position: absolute; top: {y}px; left: {x}px; z-index: 1; }
</style>
<button>Click here to claim your prize!</button>
<iframe src="{vulnerable_url}" width="800" height="600"></iframe>
</body>
</html>
```

## Impact
{Concrete — "Attacker can trick a logged-in user into changing their email address by overlaying the email change form with a fake 'click here' button, enabling account takeover via password reset to the new email"}

## Severity Rationale
- H1 Scale: {rating}
- CVSS v3: {vector} — Score: {score}

## Remediation
Add `X-Frame-Options: DENY` or `Content-Security-Policy: frame-ancestors 'none'` to all responses. The CSP directive is preferred as it supersedes X-Frame-Options.
```

---

## Phase 6 — Self-Update

Append new confirmed frameable endpoint patterns to C:\Users\Harikrishna_Valugond\.claude\commands\clickjacking.md.
