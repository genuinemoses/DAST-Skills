# DAST — Full Dynamic Application Security Testing

Target: $ARGUMENTS

You are running a full DAST assessment. Start with recon to fingerprint the stack, then execute only the skills relevant to what was detected. Skip skills that don't apply to the detected stack — this saves tokens and avoids noise. All findings are written to separate report files under the target folder.

---

## Setup

Normalize the target from $ARGUMENTS:
- TARGET = $ARGUMENTS
- TARGET_DOMAIN = domain only (strip scheme, path, port)
- REPORT_DIR = C:\Users\Harikrishna_Valugond\Claude\reports\{TARGET_DOMAIN}

Create REPORT_DIR. Print: "Starting full DAST run on {TARGET_DOMAIN}"

---

## Execution Order

### Step 0 — Recon (Required First)

Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\recon.md

This produces a STACK_PROFILE saved to `{REPORT_DIR}/stack-profile.txt`. Read it.

After recon, use the skill selection table in recon.md to decide which Phase 1 and Phase 2 skills to run. Print the list of skills you will run and the ones you will skip before proceeding.

---

Run each selected skill in sequence. For each, print: "[Running] {SKILL_NAME}..." before starting and "[Done] {SKILL_NAME}" after. For skipped skills, print: "[Skipped] {SKILL_NAME} — not relevant to detected stack"

### Phase 1 — OSINT (Passive)

1.  Leaked Secrets  — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\leaked-secrets.md
2.  Google Dorks    — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\google-dorks.md
3.  Cloud Storage   — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\cloud-storage.md

### Phase 1 — Active DAST

4.  SSRF              — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\ssrf.md
5.  XSS               — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\xss.md
6.  IDOR              — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\idor.md
7.  SQLi              — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\sqli.md
8.  SSTI              — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\ssti.md
9.  XXE               — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\xxe.md
10. CMDi              — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\cmdi.md
11. LFI               — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\lfi.md
12. CSRF              — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\csrf.md
13. CORS              — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\cors.md
14. Open Redirect     — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\open-redirect.md
15. Auth Bypass       — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\auth-bypass.md
16. JWT               — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\jwt.md
17. OAuth             — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\oauth.md
18. 2FA Bypass        — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\2fa-bypass.md
19. Password Reset    — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\password-reset.md
20. BAC               — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\bac.md
21. Path Traversal    — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\path-traversal.md
22. File Upload       — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\file-upload.md
23. GraphQL           — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\graphql.md
24. Mass Assignment   — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\mass-assignment.md
25. Race Condition    — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\race-condition.md
26. NoSQLi            — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\nosqli.md
27. CRLF              — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\crlf.md
28. Clickjacking      — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\clickjacking.md
29. CSP Bypass        — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\csp-bypass.md
30. Cloud Misconfig   — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\cloud-misconfig.md
31. Deserialization   — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\deserialization.md
32. PostMessage       — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\postmessage.md
33. Rate Limit Bypass — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\rate-limit-bypass.md
34. Info Disclosure   — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\info-disclosure.md
35. Subdomain Takeover — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\subdomain-takeover.md
36. Account Takeover  — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\account-takeover.md
37. HTTP Smuggling    — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\http-smuggling.md
38. Business Logic    — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\business-logic.md
39. WebSocket         — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\websocket.md
40. Default Credentials — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\default-credentials.md

---

## Final Summary

After all skills complete, print a summary table:

```
===== DAST Summary: {TARGET_DOMAIN} =====

| Skill              | Result         | Report File         |
|--------------------|----------------|---------------------|
| SSRF               | FOUND / Clean  | reports/.../ssrf.md |
| XSS                | FOUND / Clean  | ...                 |
...

Total findings: {N}
Reports saved to: {REPORT_DIR}
```

If any skill file is missing (not yet built), skip it and note "[Skill not yet available]" in the summary.
