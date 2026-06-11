# Info Disclosure — Sensitive Information Disclosure

Target: $ARGUMENTS

Execute a full information disclosure assessment. Only confirmed findings get reported.

---

## Phase 1 — Normalize Target & Resolve Output

Load configuration:
  Read config.json from the project root: ./.claude/config.json
  If missing or unreadable, use built-in defaults:
  - reportDir         = ./reports
  - reportFormat      = md
  - subfolderByDomain = true

Set:
- SKILL_NAME    = "info-disclosure"
- TARGET_URL    = $ARGUMENTS
- TARGET_DOMAIN = host extracted from TARGET_URL
- REPORT_BASE   = config.reportDir   # relative paths resolve against project root
- REPORT_DIR    = subfolderByDomain ? {REPORT_BASE}/{TARGET_DOMAIN} : {REPORT_BASE}
- REPORT_FILE   = {REPORT_DIR}/{SKILL_NAME}.{config.reportFormat}

Ensure REPORT_DIR exists (create recursively if missing).
Echo the resolved REPORT_FILE path before writing.

---

## Phase 2 & 3 — Discovery and Attack

### Sensitive Files
```bash
for file in .env .env.local .env.production .env.staging .env.backup \
  config.php config.yml config.json configuration.php \
  web.config appsettings.json \
  .git/config .git/HEAD \
  .htaccess .htpasswd \
  wp-config.php settings.py local_settings.py \
  database.yml database.json \
  credentials.json service-account.json \
  id_rsa id_rsa.pub authorized_keys \
  .aws/credentials \
  composer.json package.json Gemfile requirements.txt \
  server.key server.crt \
  phpinfo.php test.php info.php \
  robots.txt sitemap.xml \
  backup.zip backup.tar.gz backup.sql \
  dump.sql db.sql database.sql \
  swagger.json api-docs.json openapi.json; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "https://target.com/$file")
  if [ "$code" = "200" ]; then
    echo "FOUND: $file ($code)"
    curl -s "https://target.com/$file" | head -20
  fi
done
```

### Admin/Debug Panels
```bash
for path in /admin /administrator /admin.php /admin.html \
  /phpmyadmin /pma /mysql \
  /actuator /actuator/env /actuator/health /actuator/info /actuator/mappings /actuator/trace \
  /debug /debug/vars /debug/pprof \
  /console /h2-console /jmx-console /web-console \
  /api-docs /swagger-ui.html /swagger-ui /api/swagger.json \
  /_profiler /app_dev.php \
  /server-status /server-info \
  /graphiql /altair; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "https://target.com$path")
  if [ "$code" = "200" ] || [ "$code" = "401" ] || [ "$code" = "403" ]; then
    echo "$code: $path"
  fi
done
```

### Error Messages
Trigger errors to extract information:
```bash
# Send unexpected input types:
curl -s "https://target.com/api/user/abc" | grep -iE "error|exception|stack|trace|at line|sql|mysql|postgres"
curl -s -X POST "https://target.com/api/user" \
  -H "Content-Type: application/json" \
  -d '{"id": "not-a-number"}' | grep -iE "error|exception|stack trace"
```

### API Versioning (Older Versions May Leak Data)
```bash
for ver in v0 v1 v2 v3 v4 v5; do
  echo -n "/api/$ver/users: "
  curl -s -o /dev/null -w "%{http_code}" "https://target.com/api/$ver/users"
  echo
done
```

### JS Source Map Files
```bash
# Check for .map files exposing source code:
curl -s https://target.com/ | grep -oE '"[^"]+\.js"' | tr -d '"' | while read jsfile; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "https://target.com${jsfile}.map")
  [ "$code" = "200" ] && echo "SOURCE MAP: ${jsfile}.map"
done
```

### Git Exposed
```bash
curl -s "https://target.com/.git/HEAD"
curl -s "https://target.com/.git/config"
curl -s "https://target.com/.git/COMMIT_EDITMSG"
# If exposed, use git-dumper tool:
# git-dumper https://target.com/.git/ /tmp/git-dump
```

### Stack Trace / Debug Info in API
```bash
curl -s "https://target.com/api/nonexistent" -H "Accept: application/json"
curl -s "https://target.com/api/user/0" -H "Accept: application/json"
curl -s "https://target.com/api/user/-1" -H "Accept: application/json"
```

### Response Headers Info Leakage
```bash
curl -s -I https://target.com/ | grep -iE "server:|x-powered-by:|x-aspnet-version:|x-runtime:|x-generator:"
```

### Backup/Cache Files
```bash
for ext in .bak .old .orig .backup .copy .tmp .swp ~; do
  for file in index config settings; do
    code=$(curl -s -o /dev/null -w "%{http_code}" "https://target.com/$file$ext")
    [ "$code" = "200" ] && echo "FOUND: $file$ext"
  done
done
```

---

## Phase 4 — Confirm

Only report if sensitive data is actually exposed:
- API keys, passwords, secrets
- PII (user emails, names, addresses)
- Internal paths, server versions
- Source code
- Database credentials
- Internal IP addresses
- Git history

Not reportable: version numbers in non-sensitive context.

---

## Phase 5 — Report

No confirmed findings: print "No confirmed Information Disclosure on {TARGET_DOMAIN}" and stop.

Write to REPORT_FILE:

```markdown
# Information Disclosure — {TARGET_DOMAIN}

**Date:** {today}
**Severity:** {H1 scale} | CVSS v3: {score} ({vector})

## Summary
{What was found, where, what type of data}

## Vulnerable URL
{Full URL}

## Proof of Concept

### Curl Command
```bash
{exact curl command}
```

### Response Evidence
```
{first few lines of sensitive data — redact actual credentials}
```

## Data Types Exposed
{e.g., AWS credentials, database password, internal IP ranges, user PII}

## Impact
{Concrete impact based on data type}

## Severity Rationale
- H1 Scale: {rating}
- CVSS v3: {vector} — Score: {score}

## Remediation
{Remove exposed file / disable debug mode / add authentication / strip sensitive headers}
```

---

## Phase 6 — Self-Update

Append new confirmed disclosure paths/files to C:\Users\Harikrishna_Valugond\.claude\commands\info-disclosure.md.
