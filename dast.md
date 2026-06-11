# DAST — Full Dynamic Application Security Testing

Target: $ARGUMENTS

You are running a full DAST assessment. Start with recon to fingerprint the stack, then execute only the skills relevant to what was detected. Skip skills that don't apply to the detected stack — this saves tokens and avoids noise. All findings are written to separate report files under the target folder.

---

## Setup

Load configuration:
  Read config.json from the project root: ./.claude/config.json
  If missing or unreadable, use built-in defaults:
  - reportDir         = ./reports
  - reportFormat      = md
  - subfolderByDomain = true
  - SKILL_NAME        = "dast"

Resolve paths:
-  REPORT_BASE  = config.reportDir
    (relative paths resolve against the project root)
-  COMMANDS_DIR = {USER_HOME}/.claude/commands   # global, shared across projects where USER_HOME = $HOME (Unix/macOS) or %USERPROFILE% (Windows)

Normalize the target from $ARGUMENTS:
- TARGET = $ARGUMENTS
- TARGET_DOMAIN = domain only (strip scheme, path, port)
- REPORT_DIR = subfolderByDomain ? {REPORT_BASE}/{TARGET_DOMAIN} : {REPORT_BASE}

Create REPORT_DIR. Print: "Starting full DAST run on {TARGET_DOMAIN}"

---

## Execution Order

### Step 0 — Recon (Required First)

Read and execute: {COMMANDS_DIR}/recon.md

This produces a STACK_PROFILE saved to `{REPORT_DIR}/stack-profile.txt`. Read it.

After recon, use the skill selection table in recon.md to decide which Phase 1 and Phase 2 skills to run. Print the list of skills you will run and the ones you will skip before proceeding.

---

Run each selected skill in sequence. For each, print: "[Running] {SKILL_NAME}..." before starting and "[Done] {SKILL_NAME}" after. For skipped skills, print: "[Skipped] {SKILL_NAME} — not relevant to detected stack"

### Phase 1 — OSINT (Passive)

1.  Leaked Secrets  — Read and execute: {COMMANDS_DIR}/leaked-secrets.md
2.  Google Dorks    — Read and execute: {COMMANDS_DIR}/google-dorks.md
3.  Cloud Storage   — Read and execute: {COMMANDS_DIR}/cloud-storage.md

### Phase 1 — Active DAST

4.  SSRF              — Read and execute: {COMMANDS_DIR}/ssrf.md
5.  XSS               — Read and execute: {COMMANDS_DIR}/xss.md
6.  IDOR              — Read and execute: {COMMANDS_DIR}/idor.md
7.  SQLi              — Read and execute: {COMMANDS_DIR}/sqli.md
8.  SSTI              — Read and execute: {COMMANDS_DIR}/ssti.md
9.  XXE               — Read and execute: {COMMANDS_DIR}/xxe.md
10. CMDi              — Read and execute: {COMMANDS_DIR}/cmdi.md
11. LFI               — Read and execute: {COMMANDS_DIR}/lfi.md
12. CSRF              — Read and execute: {COMMANDS_DIR}/csrf.md
13. CORS              — Read and execute: {COMMANDS_DIR}/cors.md
14. Open Redirect     — Read and execute: {COMMANDS_DIR}/open-redirect.md
15. Auth Bypass       — Read and execute: {COMMANDS_DIR}/auth-bypass.md
16. JWT               — Read and execute: {COMMANDS_DIR}/jwt.md
17. OAuth             — Read and execute: {COMMANDS_DIR}/oauth.md
18. 2FA Bypass        — Read and execute: {COMMANDS_DIR}/2fa-bypass.md
19. Password Reset    — Read and execute: {COMMANDS_DIR}/password-reset.md
20. BAC               — Read and execute: {COMMANDS_DIR}/bac.md
21. Path Traversal    — Read and execute: {COMMANDS_DIR}/path-traversal.md
22. File Upload       — Read and execute: {COMMANDS_DIR}/file-upload.md
23. GraphQL           — Read and execute: {COMMANDS_DIR}/graphql.md
24. Mass Assignment   — Read and execute: {COMMANDS_DIR}/mass-assignment.md
25. Race Condition    — Read and execute: {COMMANDS_DIR}/race-condition.md
26. NoSQLi            — Read and execute: {COMMANDS_DIR}/nosqli.md
27. CRLF              — Read and execute: {COMMANDS_DIR}/crlf.md
28. Clickjacking      — Read and execute: {COMMANDS_DIR}/clickjacking.md
29. CSP Bypass        — Read and execute: {COMMANDS_DIR}/csp-bypass.md
30. Cloud Misconfig   — Read and execute: {COMMANDS_DIR}/cloud-misconfig.md
31. Deserialization   — Read and execute: {COMMANDS_DIR}/deserialization.md
32. PostMessage       — Read and execute: {COMMANDS_DIR}/postmessage.md
33. Rate Limit Bypass — Read and execute: {COMMANDS_DIR}/rate-limit-bypass.md
34. Info Disclosure   — Read and execute: {COMMANDS_DIR}/info-disclosure.md
35. Subdomain Takeover — Read and execute: {COMMANDS_DIR}/subdomain-takeover.md
36. Account Takeover  — Read and execute: {COMMANDS_DIR}/account-takeover.md
37. HTTP Smuggling    — Read and execute: {COMMANDS_DIR}/http-smuggling.md
38. Business Logic    — Read and execute: {COMMANDS_DIR}/business-logic.md
39. WebSocket         — Read and execute: {COMMANDS_DIR}/websocket.md
40. Default Credentials — Read and execute: {COMMANDS_DIR}/default-credentials.md

---

## Final Summary

After all skills complete, print a summary table:
