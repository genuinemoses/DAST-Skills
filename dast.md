# DAST — Full Dynamic Application Security Testing

Target: $ARGUMENTS

You are running a full DAST assessment. Execute every skill below against the target sequentially. Each skill is self-contained and runs to completion before the next starts. All findings are written to separate report files under the target folder.

---

## Setup

Normalize the target from $ARGUMENTS:
- TARGET = $ARGUMENTS
- TARGET_DOMAIN = domain only (strip scheme, path, port)
- REPORT_DIR = C:\Users\Harikrishna_Valugond\Claude\reports\{TARGET_DOMAIN}

Create REPORT_DIR. Print: "Starting full DAST run on {TARGET_DOMAIN}"

---

## Execution Order

Run each skill in sequence. For each, print: "[Running] {SKILL_NAME}..." before starting and "[Done] {SKILL_NAME}" after.

1.  SSRF       — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\ssrf.md
2.  XSS        — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\xss.md
3.  IDOR       — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\idor.md
4.  SQLi       — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\sqli.md
5.  SSTI       — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\ssti.md
6.  XXE        — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\xxe.md
7.  CMDi       — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\cmdi.md
8.  LFI        — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\lfi.md
9.  CSRF       — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\csrf.md
10. CORS       — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\cors.md
11. Open Redirect   — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\open-redirect.md
12. Auth Bypass     — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\auth-bypass.md
13. JWT             — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\jwt.md
14. OAuth           — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\oauth.md
15. 2FA Bypass      — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\2fa-bypass.md
16. Password Reset  — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\password-reset.md
17. BAC             — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\bac.md
18. Path Traversal  — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\path-traversal.md
19. File Upload     — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\file-upload.md
20. GraphQL         — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\graphql.md
21. Mass Assignment — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\mass-assignment.md
22. Race Condition  — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\race-condition.md
23. NoSQLi          — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\nosqli.md
24. CRLF            — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\crlf.md
25. Clickjacking    — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\clickjacking.md
26. CSP Bypass      — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\csp-bypass.md
27. Cloud Misconfig — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\cloud-misconfig.md
28. Deserialization — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\deserialization.md
29. PostMessage     — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\postmessage.md
30. Rate Limit Bypass — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\rate-limit-bypass.md
31. Info Disclosure — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\info-disclosure.md
32. Subdomain Takeover — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\subdomain-takeover.md
33. Account Takeover — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\account-takeover.md
34. HTTP Smuggling — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\http-smuggling.md
35. Business Logic — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\business-logic.md
36. WebSocket — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\websocket.md
37. Default Credentials — Read and execute: C:\Users\Harikrishna_Valugond\.claude\commands\default-credentials.md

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
