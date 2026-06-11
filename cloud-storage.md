# OSINT — Cloud Storage Bucket Discovery

Target: $ARGUMENTS

Discover publicly accessible cloud storage buckets (S3, Firebase, GCP, Azure) associated with the target domain. All checks are unauthenticated HTTP requests — no direct target app interaction.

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

Generate bucket name wordlist by combining ORG_NAME with common suffixes:

```
{ORG_NAME}
{ORG_NAME}-backup
{ORG_NAME}-backups
{ORG_NAME}-dev
{ORG_NAME}-prod
{ORG_NAME}-staging
{ORG_NAME}-stage
{ORG_NAME}-assets
{ORG_NAME}-static
{ORG_NAME}-uploads
{ORG_NAME}-upload
{ORG_NAME}-files
{ORG_NAME}-data
{ORG_NAME}-media
{ORG_NAME}-images
{ORG_NAME}-img
{ORG_NAME}-logs
{ORG_NAME}-log
{ORG_NAME}-archive
{ORG_NAME}-config
{ORG_NAME}-public
{ORG_NAME}-private
{ORG_NAME}-internal
{ORG_NAME}-test
{ORG_NAME}-tmp
{ORG_NAME}-temp
{ORG_NAME}-cdn
{ORG_NAME}-storage
{ORG_NAME}-bucket
{ORG_NAME}-web
{ORG_NAME}-www
{ORG_NAME}-api
{ORG_NAME}-app
{ORG_NAME}assets
{ORG_NAME}static
{ORG_NAME}backup
```

---

## Phase 1 — AWS S3 Buckets

For each bucket name in the wordlist, test two URL patterns:

```bash
# Virtual-hosted style
curl -s -o /dev/null -w "%{http_code}" \
  "https://{BUCKET}.s3.amazonaws.com/"

# Path style
curl -s -o /dev/null -w "%{http_code}" \
  "https://s3.amazonaws.com/{BUCKET}"
```

**Interpret responses:**
- `200` — Public bucket, list directory contents
- `403` — Bucket exists but private (still a finding — note bucket name exists)
- `404` — Bucket does not exist
- `301/302` — Redirect to regional endpoint, follow and retest

For any `200` response, fetch full listing:
```bash
curl -s "https://{BUCKET}.s3.amazonaws.com/" | \
  grep -oE '<Key>[^<]+</Key>' | head -50
```

Flag any keys containing: `.env`, `.pem`, `.key`, `.ppk`, `backup`, `dump`, `config`, `password`, `secret`, `.sql`, `.tar`, `.zip`

---

## Phase 2 — Firebase Realtime Database

```bash
# Default project IDs to try
for NAME in {ORG_NAME} {ORG_NAME}-default-rtdb {ORG_NAME}-prod {ORG_NAME}-dev; do
  STATUS=$(curl -s -o /dev/null -w "%{http_code}" \
    "https://${NAME}.firebaseio.com/.json")
  echo "${NAME}: ${STATUS}"

  if [ "$STATUS" = "200" ]; then
    echo "[CRITICAL] Public Firebase DB: https://${NAME}.firebaseio.com/.json"
    curl -s "https://${NAME}.firebaseio.com/.json" | head -100
  fi
done
```

**Interpret responses:**
- `200` with JSON data — Critical: unauthenticated read access to database
- `200` with `null` — Database exists but empty/rules block reads
- `401` — Database exists, auth required (note it exists)
- `404` — Project not found

---

## Phase 3 — Google Cloud Storage

```bash
for NAME in {ORG_NAME} {ORG_NAME}-backup {ORG_NAME}-assets {ORG_NAME}-prod {ORG_NAME}-public; do
  STATUS=$(curl -s -o /dev/null -w "%{http_code}" \
    "https://storage.googleapis.com/${NAME}")
  echo "GCS ${NAME}: ${STATUS}"

  if [ "$STATUS" = "200" ]; then
    echo "[CRITICAL] Public GCS bucket: https://storage.googleapis.com/${NAME}"
    curl -s "https://storage.googleapis.com/${NAME}" | \
      grep -oE '<Key>[^<]+</Key>' | head -50
  fi

  # Also try HTTPS subdomain style
  STATUS2=$(curl -s -o /dev/null -w "%{http_code}" \
    "https://${NAME}.storage.googleapis.com/")
  if [ "$STATUS2" = "200" ]; then
    echo "[CRITICAL] Public GCS bucket (subdomain): https://${NAME}.storage.googleapis.com/"
  fi
done
```

---

## Phase 4 — Azure Blob Storage

```bash
for NAME in {ORG_NAME} {ORG_NAME}assets {ORG_NAME}storage {ORG_NAME}backup {ORG_NAME}prod; do
  # Check storage account exists (common containers: $web, images, assets, backup, data)
  for CONTAINER in '$web' images assets backup data uploads files static; do
    STATUS=$(curl -s -o /dev/null -w "%{http_code}" \
      "https://${NAME}.blob.core.windows.net/${CONTAINER}?restype=container&comp=list")
    echo "Azure ${NAME}/${CONTAINER}: ${STATUS}"

    if [ "$STATUS" = "200" ]; then
      echo "[CRITICAL] Public Azure container: https://${NAME}.blob.core.windows.net/${CONTAINER}"
      curl -s "https://${NAME}.blob.core.windows.net/${CONTAINER}?restype=container&comp=list" | \
        grep -oE '<Name>[^<]+</Name>' | head -50
    fi
  done
done
```

**Interpret responses:**
- `200` with XML listing — Critical: public container
- `403` — Container exists, private (note it)
- `404` — Does not exist

---

## Phase 5 — Additional Cloud Checks

```bash
# Alibaba Cloud OSS
curl -s -o /dev/null -w "%{http_code}" \
  "https://{ORG_NAME}.oss-cn-hangzhou.aliyuncs.com/"

# DigitalOcean Spaces
curl -s -o /dev/null -w "%{http_code}" \
  "https://{ORG_NAME}.nyc3.digitaloceanspaces.com/"
curl -s -o /dev/null -w "%{http_code}" \
  "https://{ORG_NAME}.ams3.digitaloceanspaces.com/"

# Backblaze B2
curl -s -o /dev/null -w "%{http_code}" \
  "https://f001.backblazeb2.com/file/{ORG_NAME}/"
```

---

## Reporting

Write `cloud-storage.md` to REPORT_DIR.

**For each public bucket/container found:**
- Provider (S3 / Firebase / GCP / Azure)
- Bucket URL
- Contents listing (top 20 files)
- Sensitive files identified
- Severity:
  - Critical — bucket public + contains credentials/PII/keys
  - High — bucket public + sensitive file types present (backups, SQL dumps, configs)
  - Medium — bucket public but only static assets
  - Low — bucket exists and is private (403) — confirming asset name for future use

**If nothing found:**
- Note: all bucket name variants returned 404 — no public cloud storage found
