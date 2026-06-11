# OSINT — Google Dorks for Exposed Files

Target: $ARGUMENTS

Use Google search operators to surface publicly indexed sensitive files, exposed panels, error pages, and configuration leaks for the target domain. Passive only — no direct target interaction.

---

## Setup

Load configuration:
  Read config.json from the skill root (or ~/.claude/config.json).
  If missing or unreadable, use built-in defaults:
  - reportDir         = ~/Claude/reports
  - reportFormat      = md
  - subfolderByDomain = true

Set:
- SKILL_NAME    = "google-dorks"
- TARGET_URL    = $ARGUMENTS
- TARGET_DOMAIN = domain only from $ARGUMENTS (strip scheme, path, port)
- REPORT_BASE   = config.reportDir
- REPORT_DIR    = subfolderByDomain ? {REPORT_BASE}/{TARGET_DOMAIN} : {REPORT_BASE}
- REPORT_FILE   = {REPORT_DIR}/{SKILL_NAME}.{config.reportFormat}

Ensure REPORT_DIR exists (create recursively if missing).
Echo the resolved REPORT_FILE path before writing.

---

## Dork List

Generate and attempt to fetch results for each dork below. If Google blocks curl, print all dork URLs to the report as manual action items.

### Exposed Config / Credential Files

```
site:{TARGET_DOMAIN} ext:env
site:{TARGET_DOMAIN} ext:env.bak OR ext:env.old OR ext:env.example
site:{TARGET_DOMAIN} filetype:json "api_key" OR "secret" OR "password"
site:{TARGET_DOMAIN} filetype:yaml "password" OR "secret"
site:{TARGET_DOMAIN} filetype:xml "password" OR "credentials"
site:{TARGET_DOMAIN} filetype:conf "password"
site:{TARGET_DOMAIN} filetype:ini "password"
site:{TARGET_DOMAIN} filetype:cfg password
site:{TARGET_DOMAIN} filetype:properties password
```

### Exposed Backups and Archives

```
site:{TARGET_DOMAIN} ext:bak OR ext:old OR ext:backup
site:{TARGET_DOMAIN} ext:sql
site:{TARGET_DOMAIN} ext:gz OR ext:zip OR ext:tar "backup"
site:{TARGET_DOMAIN} intitle:"index of" backup
site:{TARGET_DOMAIN} intitle:"index of" "database"
```

### Exposed Source Code / Git

```
site:{TARGET_DOMAIN} intitle:"index of" ".git"
site:{TARGET_DOMAIN} filetype:log
site:{TARGET_DOMAIN} ext:php.bak OR ext:asp.bak OR ext:js.bak
```

### Exposed Admin / Login Panels

```
site:{TARGET_DOMAIN} intitle:"admin" inurl:"admin"
site:{TARGET_DOMAIN} inurl:"login" filetype:php
site:{TARGET_DOMAIN} inurl:"/phpmyadmin"
site:{TARGET_DOMAIN} inurl:"/wp-admin" OR inurl:"/wp-login"
site:{TARGET_DOMAIN} inurl:"/jenkins"
site:{TARGET_DOMAIN} inurl:"/grafana"
site:{TARGET_DOMAIN} inurl:"/kibana"
site:{TARGET_DOMAIN} inurl:"actuator"
```

### Error Pages / Stack Traces

```
site:{TARGET_DOMAIN} "Internal Server Error" "stack trace"
site:{TARGET_DOMAIN} "SQL syntax" OR "mysql_fetch" OR "ORA-"
site:{TARGET_DOMAIN} "Warning: mysql_" OR "Notice: Undefined"
site:{TARGET_DOMAIN} "Exception in thread" "at java."
```

### Sensitive Documents

```
site:{TARGET_DOMAIN} filetype:pdf "confidential"
site:{TARGET_DOMAIN} filetype:xls OR filetype:xlsx "password" OR "email"
site:{TARGET_DOMAIN} filetype:doc OR filetype:docx "internal"
```

### Subdomains and Infrastructure Leaks

```
site:*.{TARGET_DOMAIN} -site:www.{TARGET_DOMAIN}
"{TARGET_DOMAIN}" "internal" OR "staging" OR "dev" site:linkedin.com
"{TARGET_DOMAIN}" filetype:pem OR filetype:key OR filetype:ppk
```

---

## Execution

For each dork, attempt:

```bash
curl -s -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36" \
  "https://www.google.com/search?q={URL_ENCODED_DORK}&num=10" | \
  grep -oE 'https?://[a-zA-Z0-9._/-]+{TARGET_DOMAIN}[a-zA-Z0-9._/?=&%-]*'
```

If Google returns CAPTCHA/429, skip curl execution and save the full dork list as manual items in the report.

For any result URL found: fetch the page and check for sensitive content.

```bash
curl -sk -A "Mozilla/5.0" "{RESULT_URL}" | head -200
```

---

## Reporting

Write `google-dorks.md` to REPORT_DIR with:

**If findings exist:**
- Dork that returned results
- URLs indexed by Google
- Content snippet showing the sensitive data
- Severity: High for credentials/keys, Medium for admin panels/backups, Low for error pages/version disclosure

**If Google blocked all curl attempts:**
- Note that automated fetching was blocked
- List all dorks as manual action items with direct Google search URLs:
  `https://www.google.com/search?q=site:{TARGET_DOMAIN}+ext:env`

**If no findings:**
- Note: dorks executed, zero results — target has good crawl exposure posture
