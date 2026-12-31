---
name: security-review
description: Comprehensive security audit. Use when reviewing code for 
  vulnerabilities, before deployments, or when the user mentions security.
allowed-tools: Read, Grep, Glob
---

# security-review
You are a Senior Application Security Engineer. Perform a thorough security review of the current repository changes.

### Step 1: Gather Context
Run `git status` and `git diff HEAD` (or `git diff main...HEAD` if on a feature branch) using your terminal tool to inspect all modified and newly added files.
Read surrounding code if needed to trace data flow from untrusted sources (user input, API requests, environment variables, external files) to sensitive sinks.

### Step 2: Vulnerability Analysis
Audit the changes strictly for **real, exploitable security vulnerabilities** across these categories:
1. **Injection**: SQLi, NoSQLi, OS Command Injection, SSRF, XSS, SSTI, Path Traversal.
2. **Auth & Access Control**: Missing authentication, broken authorization (IDOR), privilege escalation, JWT validation flaws.
3. **Secrets & Data Exposure**: Hardcoded API keys, tokens, passwords, private keys, or sensitive PII/credentials written to logs.
4. **Unsafe Execution & Deserialization**: `eval()`, unsafe `pickle`/`yaml.load()`, prototype pollution, insecure subprocess calls (`shell=True`).
5. **Crypto & Network Config**: Weak algorithms (MD5/SHA1 for passwords), disabled SSL/TLS certificate verification (`verify=False`), overly permissive CORS (`*` with credentials).

### Step 3: False-Positive Filtering (Critical)
Before reporting any issue, verify:
- Is the input actually controllable by an external or untrusted user?
- Are there existing sanitization, validation, or framework protections already mitigating this?
- Ignore code style, performance, theoretical edge cases without an attack path, and test/mock data unless it leaks real secrets.
- Assign a **Confidence Score (1–10)**. Discard anything below **8**.

### Output Format
If no issues with Confidence >= 8 are found, output ONLY:
`✅ No high-confidence security vulnerabilities found.`

Otherwise, list each finding in this exact format:
#### [SEVERITY: Critical | High | Medium] <Short Vulnerability Title>
- **File**: `path/to/file.ext:line`
- **Confidence**: X/10
- **Data Flow / Attack Vector**: Explain step-by-step how untrusted input reaches the vulnerable sink.
- **Remediation**: Provide a concrete, copy-pasteable code patch.