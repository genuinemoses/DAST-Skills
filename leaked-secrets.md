# OSINT — Leaked Secrets Search

Target: $ARGUMENTS

Search public sources for secrets, credentials, and sensitive data leaked for the target domain. No direct interaction with the target — all searches are against third-party public indexes.

---

## Setup

Load configuration:
  Read config.json from the skill root (or ~/.claude/config.json).
  If missing or unreadable, use built-in defaults:
  - reportDir         = ~/Claude/reports
  - reportFormat      = md
  - subfolderByDomain = true

Set:
- SKILL_NAME    = "cloud-storage"
- TARGET_URL    = $ARGUMENTS
- TARGET_DOMAIN = domain only from $ARGUMENTS (strip scheme, path, port)
- ORG_NAME      = TARGET_DOMAIN with TLD stripped (e.g., `keragon.com` → `keragon`)
- REPORT_BASE   = config.reportDir
- REPORT_DIR    = subfolderByDomain ? {REPORT_BASE}/{TARGET_DOMAIN} : {REPORT_BASE}
- REPORT_FILE   = {REPORT_DIR}/{SKILL_NAME}.{config.reportFormat}

Ensure REPORT_DIR exists (create recursively if missing).
Echo the resolved REPORT_FILE path before writing.

---

## Phase 1 — GitHub Code Search

Search GitHub public repositories for secrets tied to the target.

```bash
# Search for domain in code (unauthenticated — 10 req/min limit)
curl -s "https://api.github.com/search/code?q={TARGET_DOMAIN}+password&type=code&per_page=10" \
  -H "Accept: application/vnd.github.v3+json"

curl -s "https://api.github.com/search/code?q={TARGET_DOMAIN}+api_key&type=code&per_page=10" \
  -H "Accept: application/vnd.github.v3+json"

curl -s "https://api.github.com/search/code?q={TARGET_DOMAIN}+secret&type=code&per_page=10" \
  -H "Accept: application/vnd.github.v3+json"

curl -s "https://api.github.com/search/code?q={TARGET_DOMAIN}+token&type=code&per_page=10" \
  -H "Accept: application/vnd.github.v3+json"

# Search repos by org name
curl -s "https://api.github.com/search/repositories?q={ORG_NAME}&per_page=10" \
  -H "Accept: application/vnd.github.v3+json"
```

If `GITHUB_TOKEN` env var is set, add `-H "Authorization: Bearer $GITHUB_TOKEN"` to each request for higher rate limits (30 req/min).

For each result: check `html_url`, `repository.full_name`, and `path`. Flag any file containing patterns: `password`, `secret`, `api_key`, `token`, `private_key`, `access_key`, `aws_`, `_secret`, `-----BEGIN`.

---

## Phase 2 — GitLab Public Search

```bash
# Search GitLab public snippets and blobs
curl -s "https://gitlab.com/search?search={TARGET_DOMAIN}&scope=blobs" \
  -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"

curl -s "https://gitlab.com/api/v4/search?scope=blobs&search={TARGET_DOMAIN}+password&per_page=10"
```

Flag any result with secret-looking content.

---

## Phase 3 — npm Registry Leak Search

Companies often publish internal tooling to npm with hardcoded URLs, API keys, or internal service references.

```bash
# Find packages associated with the org
curl -s "https://registry.npmjs.org/-/v1/search?text={ORG_NAME}&size=10"

# For each package found, fetch its latest package.json
# e.g. curl -s "https://registry.npmjs.org/{package-name}/latest"
```

In each `package.json` check: `scripts`, `config` fields, and any embedded URLs matching TARGET_DOMAIN. Check README for credential examples that might be real.

---

## Phase 4 — Pastebin / Gist / Public Paste Sites

Google dorks to find pastes (print these URLs — open manually if curl is blocked by Google):

```
site:pastebin.com "{TARGET_DOMAIN}"
site:gist.github.com "{TARGET_DOMAIN}" password
site:paste.ee "{TARGET_DOMAIN}"
site:hastebin.com "{TARGET_DOMAIN}"
```

Attempt curl with browser UA (may be blocked):
```bash
curl -s -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36" \
  "https://www.google.com/search?q=site:pastebin.com+%22{TARGET_DOMAIN}%22&num=10" | \
  grep -oE 'pastebin\.com/[a-zA-Z0-9]+'
```

For any paste URL found, fetch and check for API keys, passwords, connection strings.

---

## Phase 5 — Grep Patterns on Any Found Content

For all content retrieved in phases 1–4, scan for these patterns:
- `(?i)(api_key|apikey|api-key)\s*[:=]\s*["\']?[A-Za-z0-9\-_]{16,}`
- `(?i)(secret|password|passwd|pwd)\s*[:=]\s*["\']?\S{8,}`
- `(?i)(aws_access_key_id|aws_secret)\s*[:=]\s*[A-Z0-9\/+]{16,}`
- `(?i)bearer\s+[A-Za-z0-9\-_\.]{20,}`
- `(?i)(mongodb|mysql|postgres|redis):\/\/[^@\s]+:[^@\s]+@`
- `-----BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY-----`

---

## Reporting

If any secrets or sensitive data are found, write `leaked-secrets.md` to REPORT_DIR with:
- Source (GitHub repo URL / GitLab / npm package / paste URL)
- Secret type (API key / password / private key / connection string)
- Exact snippet (redact last 4 chars of secret value)
- Severity: Critical if credentials/private keys, High if API keys, Medium if internal URLs/config

If nothing found, write a brief `leaked-secrets.md` noting: sources checked, zero findings.
