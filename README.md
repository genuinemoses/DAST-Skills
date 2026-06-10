# DAST Skills

A collection of autonomous Dynamic Application Security Testing (DAST) skills for Claude Code. Each skill covers a specific vulnerability class end-to-end — discovery, exploitation, confirmation, and report generation.

## Usage

Place all `.md` files in your Claude Code global commands directory:
- **Mac/Linux:** `~/.claude/commands/`
- **Windows:** `C:\Users\<you>\.claude\commands\`

Then invoke any skill from Claude Code:

```
/ssrf https://target.com
/xss https://target.com
/sqli https://target.com
/dast https://target.com        ← runs all skills
```

## Skills

| Skill | Command | Description |
|-------|---------|-------------|
| Master DAST | `/dast` | Runs all skills sequentially |
| SSRF | `/ssrf` | Server-Side Request Forgery |
| XSS | `/xss` | Reflected, Stored, DOM-based XSS |
| IDOR | `/idor` | Insecure Direct Object Reference |
| SQLi | `/sqli` | SQL Injection (Error, Union, Blind, Time-based) |
| SSTI | `/ssti` | Server-Side Template Injection |
| XXE | `/xxe` | XML External Entity Injection |
| CMDi | `/cmdi` | OS Command Injection |
| LFI | `/lfi` | Local File Inclusion / Path Traversal |
| CSRF | `/csrf` | Cross-Site Request Forgery |
| CORS | `/cors` | CORS Misconfiguration |
| Open Redirect | `/open-redirect` | Open Redirect |
| Auth Bypass | `/auth-bypass` | Authentication Bypass |
| JWT | `/jwt` | JWT Vulnerabilities |
| OAuth | `/oauth` | OAuth 2.0 Misconfiguration |
| 2FA Bypass | `/2fa-bypass` | Two-Factor Authentication Bypass |
| Password Reset | `/password-reset` | Password Reset Flow Vulnerabilities |
| BAC | `/bac` | Broken Access Control / Privilege Escalation |
| Path Traversal | `/path-traversal` | Directory / Path Traversal |
| File Upload | `/file-upload` | Unrestricted File Upload |
| GraphQL | `/graphql` | GraphQL Security Assessment |
| Mass Assignment | `/mass-assignment` | Mass Assignment / Parameter Pollution |
| Race Condition | `/race-condition` | Race Condition / TOCTOU |
| NoSQLi | `/nosqli` | NoSQL Injection |
| CRLF | `/crlf` | CRLF Injection / HTTP Response Splitting |
| Clickjacking | `/clickjacking` | UI Redressing / Clickjacking |
| CSP Bypass | `/csp-bypass` | Content Security Policy Bypass |
| Cloud Misconfig | `/cloud-misconfig` | Cloud Storage & Service Misconfiguration |
| Deserialization | `/deserialization` | Insecure Deserialization |
| PostMessage | `/postmessage` | Insecure postMessage Communication |
| Rate Limit Bypass | `/rate-limit-bypass` | Rate Limiting Bypass |
| Info Disclosure | `/info-disclosure` | Sensitive Information Disclosure |
| Subdomain Takeover | `/subdomain-takeover` | Subdomain Takeover |
| Account Takeover | `/account-takeover` | Full ATO Attack Chains |
| HTTP Smuggling | `/http-smuggling` | CL.TE, TE.CL, TE.TE, H2.CL Request Smuggling |
| Business Logic | `/business-logic` | Negative values, workflow bypass, price manipulation, race (WSTG-BUSL) |
| WebSocket | `/websocket` | CSWH, auth bypass, injection, IDOR via WS channels |
| Default Credentials | `/default-credentials` | Vendor defaults across admin panels, DBs, and services |

## How Each Skill Works

1. **Input** — accepts a target URL or domain
2. **Discovery** — autonomously finds injection points, parameters, and attack surface
3. **Attack** — runs all known payloads for the vulnerability class
4. **Confirm** — only proceeds to report if exploitation is confirmed
5. **Report** — writes a structured bug bounty report to `reports/{target}/{skill}.md`
6. **Self-Update** — if a new technique confirms a finding not in the skill, it appends it automatically

## Output

Each confirmed finding generates a separate report:
```
reports/
└── target.com/
    ├── ssrf.md
    ├── xss.md
    ├── sqli.md
    └── ...
```

Reports include:
- Severity (CVSS v3 score + HackerOne scale)
- Proof of Concept (URL, curl command, raw HTTP request)
- Concrete impact statement
- Remediation guidance

No theoretical findings. No screenshots. POC or it didn't happen.

## Requirements

- [Claude Code](https://claude.ai/code) CLI
- `curl` (available by default on most systems)
- For blind/OOB testing: [interactsh-client](https://github.com/projectdiscovery/interactsh) or Burp Collaborator URL

## License

MIT
