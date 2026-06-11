# Recon — Stack Fingerprinting

Target: $ARGUMENTS

Identify the technology stack, API type, auth mechanism, and infrastructure of the target. Output a STACK_PROFILE used by /dast to select only relevant skills.

---

## Phase 1 — Normalize Target & Resolve Output

Load configuration:
  Read config.json from the project root: ./.claude/config.json
  If missing or unreadable, use built-in defaults:
  - reportDir         = ./reports
  - reportFormat      = md
  - subfolderByDomain = true

Set:
- SKILL_NAME    = "recon"
- TARGET_URL    = $ARGUMENTS
- TARGET_DOMAIN = domain only from TARGET_URL (strip scheme, path, port)
- BASE_URL      = https://{TARGET_DOMAIN}
- REPORT_BASE   = config.reportDir   # relative paths resolve against project root
- REPORT_DIR    = subfolderByDomain ? {REPORT_BASE}/{TARGET_DOMAIN} : {REPORT_BASE}
- REPORT_FILE   = {REPORT_DIR}/{SKILL_NAME}.{config.reportFormat}

Ensure REPORT_DIR exists (create recursively if missing).
Echo the resolved REPORT_FILE path before writing.

---

## Phase 1 — HTTP Headers

```bash
curl -si "{BASE_URL}" | head -40
curl -si "{BASE_URL}/robots.txt"
```

Look for:
- `Server:` → Apache (PHP), nginx (various), IIS (.NET)
- `X-Powered-By:` → Express (Node.js), PHP/x.x, ASP.NET
- `Set-Cookie:` → PHPSESSID (PHP), JSESSIONID (Java), ASP.NET_SessionId (.NET), __session / __clerk (JWT-based)
- `X-Generator:` → Drupal, WordPress
- `Via:` / `X-Cache:` → CDN/proxy present (relevant for HTTP Smuggling)
- `Strict-Transport-Security` / `X-Frame-Options` → security posture

---

## Phase 2 — Common Endpoint Probing

Probe these paths and record HTTP status codes:

```bash
for PATH in \
  "/actuator/health" \
  "/actuator/env" \
  "/api/graphql" \
  "/graphql" \
  "/v1/graphql" \
  "/wp-json/wp/v2" \
  "/wp-login.php" \
  "/administrator" \
  "/xmlrpc.php" \
  "/api/v1" \
  "/api/v2" \
  "/.git/config" \
  "/.env" \
  "/swagger-ui.html" \
  "/swagger-ui/index.html" \
  "/api-docs" \
  "/openapi.json" \
  "/v2/api-docs" \
  "/console" \
  "/h2-console" \
  "/jenkins" \
  "/phpmyadmin" \
  "/adminer" \
  "/_ah/admin" \
  "/sidekiq" \
  "/rails/info" \
  "/metrics" \
  "/health" \
  "/status" \
  "/debug" \
  "/ws" \
  "/socket.io" \
  "/sockjs-node"; do
  STATUS=$(curl -sk -o /dev/null -w "%{http_code}" "{BASE_URL}${PATH}")
  echo "${STATUS} ${PATH}"
done
```

---

## Phase 3 — JS Framework Detection

```bash
curl -sk "{BASE_URL}" | grep -oiE \
  '(angular|react|vue|next\.js|nuxt|ember|backbone|jquery|webpack|vite|svelte)' | \
  sort -u

# Check script src tags for framework hints
curl -sk "{BASE_URL}" | grep -oE 'src="[^"]*\.(js)"' | head -20
```

---

## Phase 4 — API Type Detection

```bash
# GraphQL probe
curl -sk -X POST "{BASE_URL}/graphql" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ __typename }"}' | head -50

curl -sk -X POST "{BASE_URL}/v1/graphql" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ __typename }"}' | head -50

# REST API probe
curl -sk "{BASE_URL}/api/v1" | head -20
curl -sk "{BASE_URL}/api/v2" | head -20

# SOAP/XML probe
curl -sk -X POST "{BASE_URL}/service" \
  -H "Content-Type: text/xml" \
  -d '<?xml version="1.0"?><test/>' | head -20
```

---

## Phase 5 — Auth Mechanism Detection

```bash
# Check login page
curl -sk "{BASE_URL}/login" | grep -iE '(oauth|saml|sso|clerk|auth0|okta|cognito|firebase|jwt|bearer)' | head -10

# Check response headers for auth hints
curl -si "{BASE_URL}/api/v1/me" | grep -iE '(www-authenticate|authorization|bearer)'

# Check for OAuth endpoints
curl -sk "{BASE_URL}/.well-known/openid-configuration" | head -20
curl -sk "{BASE_URL}/.well-known/oauth-authorization-server" | head -20
```

---

## Phase 6 — WebSocket Detection

```bash
# Check for WS upgrade endpoints in page source
curl -sk "{BASE_URL}" | grep -iE '(websocket|ws://|wss://|socket\.io|sockjs)' | head -10

# Probe common WS paths
for WS_PATH in "/ws" "/socket" "/socket.io" "/sockjs" "/live" "/realtime" "/cable"; do
  STATUS=$(curl -sk -o /dev/null -w "%{http_code}" \
    -H "Upgrade: websocket" -H "Connection: Upgrade" \
    "{BASE_URL}${WS_PATH}")
  echo "WS ${STATUS} ${WS_PATH}"
done
```

---

## Output — STACK_PROFILE

After all phases, print a structured STACK_PROFILE:

```
===== STACK_PROFILE: {TARGET_DOMAIN} =====

LANGUAGE:      [Java | Node.js | PHP | Python | Ruby | .NET | Unknown]
FRAMEWORK:     [Spring Boot | Express | Laravel | Django | Rails | Unknown]
FRONTEND:      [Angular | React | Vue | Next.js | Static | Unknown]
API_TYPE:      [GraphQL | REST | SOAP | None detected]
AUTH:          [JWT/Clerk | OAuth | Session/Cookie | Basic | Unknown]
CMS:           [WordPress | Drupal | Joomla | None]
WEBSOCKET:     [Detected | Not detected]
PROXY_CDN:     [Cloudflare | AWS CloudFront | nginx proxy | None]
ACTUATOR:      [Exposed | Not found]
SWAGGER:       [Exposed | Not found]
ADMIN_PANEL:   [Found at /path | Not found]
```

Save this profile to `{REPORT_DIR}/stack-profile.txt`.

---

## Skill Recommendation

Based on the STACK_PROFILE, print the recommended skill subset:

**Always run (universal):**
CORS, IDOR, BAC, Rate Limit Bypass, Info Disclosure, Clickjacking, Open Redirect, Account Takeover, Subdomain Takeover, Auth Bypass, CSRF, Business Logic

**Conditional — include only if detected:**

| Condition | Add Skills |
|-----------|-----------|
| GraphQL detected | graphql, mass-assignment |
| JWT / OAuth auth | jwt, oauth, 2fa-bypass, password-reset |
| Java / Spring | ssrf, xxe, deserialization, ssti, sqli, file-upload, http-smuggling |
| Spring Actuator exposed | info-disclosure (actuator paths) |
| Node.js / Express | ssrf, ssti, nosqli, xss |
| PHP | sqli, lfi, cmdi, ssti, file-upload, xss |
| Python / Django | ssti, sqli, ssrf |
| .NET | deserialization, xxe, sqli |
| Ruby / Rails | ssti, sqli, mass-assignment |
| WebSocket detected | websocket |
| Admin panel found | default-credentials |
| WordPress | default-credentials, file-upload, sqli, xss |
| Swagger/OpenAPI exposed | ssrf, idor, bac (use spec to find endpoints) |
| Proxy/CDN detected | http-smuggling, csp-bypass |
| SOAP/XML | xxe |

Print final list:
```
===== RECOMMENDED SKILLS FOR {TARGET_DOMAIN} =====
Run: cors idor bac rate-limit-bypass info-disclosure clickjacking open-redirect account-takeover subdomain-takeover auth-bypass csrf business-logic [+ conditional skills]
Skip: [skills not relevant to detected stack]
Token savings vs full /dast: ~{N} skill files skipped
```
