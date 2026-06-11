# DAST Skills

A collection of autonomous Dynamic Application Security Testing (DAST) skills for Claude Code. Each skill covers a specific vulnerability class end-to-end — discovery, exploitation, confirmation, and report generation.

## Setup
 
### Configuration

Report output is controlled by a project-level config file.

Edit .claude/config.json and add the following lines to suit your project as shown below:

```json
{
  "reportDir": "./reports",
  "reportFormat": "md",
  "subfolderByDomain": true
}
```

### Options

| Key | Type | Default | Description |
| :-- | :-- | :-- | :-- |
| reportDir | string | ./reports | Where reports are written (relative to project root). |
| reportFormat | string | md | Report file extension/format. |
| subfolderByDomain | boolean | true | Create a per-target subfolder under reportDir. |


##### Notes
- .claude/config.json is git-ignored — it's local to your machine.
- Skill command files remain global at ~/.claude/commands (%USERPROFILE%\.claude\commands on Windows) and are shared across all projects.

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

| Skill | Command | Phase | Description |
|-------|---------|-------|-------------|
| Master DAST | `/dast` | — | Recon → OSINT → active skills (only relevant to detected stack) |
| **Recon** | `/recon` | 0 | Stack fingerprinting — detects language, framework, API type, auth, WS; outputs STACK_PROFILE + skill recommendations |
| **OSINT — Leaked Secrets** | `/leaked-secrets` | 1 | GitHub, GitLab, npm, Pastebin — secrets leaked for the target |
| **OSINT — Google Dorks** | `/google-dorks` | 0 | Exposed .env, configs, backups, admin panels via Google search operators |
| **OSINT — Cloud Storage** | `/cloud-storage` | 0 | S3, Firebase, GCP Storage, Azure blob — public bucket discovery |
| SSRF | `/ssrf` | 1 | Server-Side Request Forgery |
| XSS | `/xss` | 1 | Reflected, Stored, DOM-based XSS |
| IDOR | `/idor` | 1 | Insecure Direct Object Reference |
| SQLi | `/sqli` | 1 | SQL Injection (Error, Union, Blind, Time-based) |
| SSTI | `/ssti` | 1 | Server-Side Template Injection |
| XXE | `/xxe` | 1 | XML External Entity Injection |
| CMDi | `/cmdi` | 1 | OS Command Injection |
| LFI | `/lfi` | 1 | Local File Inclusion / Path Traversal |
| CSRF | `/csrf` | 1 | Cross-Site Request Forgery |
| CORS | `/cors` | 1 | CORS Misconfiguration |
| Open Redirect | `/open-redirect` | 1 | Open Redirect |
| Auth Bypass | `/auth-bypass` | 1 | Authentication Bypass |
| JWT | `/jwt` | 1 | JWT Vulnerabilities |
| OAuth | `/oauth` | 1 | OAuth 2.0 Misconfiguration |
| 2FA Bypass | `/2fa-bypass` | 1 | Two-Factor Authentication Bypass |
| Password Reset | `/password-reset` | 1 | Password Reset Flow Vulnerabilities |
| BAC | `/bac` | 1 | Broken Access Control / Privilege Escalation |
| Path Traversal | `/path-traversal` | 1 | Directory / Path Traversal |
| File Upload | `/file-upload` | 1 | Unrestricted File Upload |
| GraphQL | `/graphql` | 1 | GraphQL Security Assessment |
| Mass Assignment | `/mass-assignment` | 1 | Mass Assignment / Parameter Pollution |
| Race Condition | `/race-condition` | 1 | Race Condition / TOCTOU |
| NoSQLi | `/nosqli` | 1 | NoSQL Injection |
| CRLF | `/crlf` | 1 | CRLF Injection / HTTP Response Splitting |
| Clickjacking | `/clickjacking` | 1 | UI Redressing / Clickjacking |
| CSP Bypass | `/csp-bypass` | 1 | Content Security Policy Bypass |
| Cloud Misconfig | `/cloud-misconfig` | 1 | Cloud Storage & Service Misconfiguration |
| Deserialization | `/deserialization` | 1 | Insecure Deserialization |
| PostMessage | `/postmessage` | 1 | Insecure postMessage Communication |
| Rate Limit Bypass | `/rate-limit-bypass` | 1 | Rate Limiting Bypass |
| Info Disclosure | `/info-disclosure` | 1 | Sensitive Information Disclosure |
| Subdomain Takeover | `/subdomain-takeover` | 1 | Subdomain Takeover |
| Account Takeover | `/account-takeover` | 1 | Full ATO Attack Chains |
| HTTP Smuggling | `/http-smuggling` | 1 | CL.TE, TE.CL, TE.TE, H2.CL Request Smuggling |
| Business Logic | `/business-logic` | 1 | Negative values, workflow bypass, price manipulation, race (WSTG-BUSL) |
| WebSocket | `/websocket` | 1 | CSWH, auth bypass, injection, IDOR via WS channels |
| Default Credentials | `/default-credentials` | 1 | Vendor defaults across admin panels, DBs, and services |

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
