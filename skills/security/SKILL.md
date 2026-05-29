---
name: security
description: Security audit - OWASP Top 10, STRIDE threat modeling, dependency scan, secrets archaeology. Use for "security audit", "vulnerability scan", "pentest review".
invoke: /security
argument-hint: "mode (quick|full) [target]"
---

# Security Audit Skill

> Адаптировано из gstack `/cso`. Упрощено для YAKKI.

## When to Use

- Security audit request
- Before deploy to production
- After adding authentication/authorization
- When handling sensitive data
- Dependency updates
- Code review with security focus

## Quick Reference

```bash
/security quick     # 5-минутный скан: secrets, deps, obvious issues
/security full      # Полный аудит: OWASP, STRIDE, supply chain
```

---

## Quick Mode (5 минут)

### 1. Secrets Archaeology

```bash
# Hardcoded secrets
rg -i "(password|secret|api_key|token|credential)" --type-add 'config:*.{json,yaml,yml,toml,env,properties}' -t config .
rg -i "Bearer\s+[A-Za-z0-9\-_]+" .
rg "(ghp_|gho_|github_pat_)[A-Za-z0-9_]+" .

# .env files in repo
find . -name ".env*" -not -path "./.git/*" 2>/dev/null

# Git history secrets (последние 50 коммитов)
git log -p -50 --all -S "password" --diff-filter=A 2>/dev/null | head -100
```

### 2. Dependency Vulnerabilities

```bash
# Node.js
npm audit --json 2>/dev/null | head -50

# Rust
cargo audit 2>/dev/null | head -50

# Python
pip-audit 2>/dev/null | head -50
```

### 3. Obvious Issues

```bash
# SQL injection patterns
rg "execute\(.*\+.*\)" --type py --type js --type ts
rg "query\(.*\$\{" --type ts --type js

# Eval/exec dangers
rg "eval\(" --type py --type js --type ts
rg "exec\(" --type py

# Hardcoded URLs with credentials
rg "https?://[^:]+:[^@]+@" .
```

### 4. Multi-Agent Secret Leaks (P0 - committee fix)

```bash
# Agent logs leaking secrets
rg -i "(Bearer|sk-|token=|password=|api_key=).*" *.log *.txt REPORTS/*.md 2>/dev/null

# Debug output with secrets
rg -i "println!.*secret\|token\|password" yakki-intel/src/ --type rust
rg "console\.log.*token\|password\|secret" yakki-chat/ yakki-react/ --type ts
```

### Quick Report Format

```
SECURITY QUICK SCAN
═══════════════════
Date: YYYY-MM-DD
Target: <directory>

SECRETS: [CLEAN | N found]
DEPS:    [CLEAN | N vulnerabilities]
CODE:    [CLEAN | N issues]

Action items:
- [ ] ...
```

---

## Full Mode (30-60 минут)

### Phase 1: Infrastructure Audit

#### Secrets Management
- [ ] No hardcoded credentials in code
- [ ] `.env` files in `.gitignore`
- [ ] Secrets rotated after exposure
- [ ] Environment-specific configs separated

#### Dependency Supply Chain
- [ ] Lock files committed (package-lock.json, Cargo.lock)
- [ ] No `*` versions in dependencies
- [ ] Direct dependencies audited
- [ ] Transitive dependencies reviewed

#### CI/CD Security
- [ ] Secrets via environment, not files
- [ ] No secrets in logs
- [ ] Build artifacts signed/verified
- [ ] Least-privilege access

### Phase 2: OWASP Top 10 (2021)

| # | Category | Check |
|---|----------|-------|
| A01 | Broken Access Control | Auth on all sensitive endpoints? Role checks? |
| A02 | Cryptographic Failures | TLS everywhere? Passwords hashed (bcrypt/argon2)? |
| A03 | Injection | Parameterized queries? Input validation? |
| A04 | Insecure Design | Threat model exists? Security requirements? |
| A05 | Security Misconfiguration | Default creds removed? Error messages safe? |
| A06 | Vulnerable Components | Dependencies updated? Known CVEs? |
| A07 | Auth Failures | Rate limiting? MFA? Session management? |
| A08 | Data Integrity | Input validation? Deserialization safe? |
| A09 | Logging Failures | Security events logged? No sensitive data in logs? |
| A10 | SSRF | URL validation? Allowlists? |

### Phase 3: STRIDE Threat Model

| Threat | Question | Mitigation |
|--------|----------|------------|
| **S**poofing | Can attacker impersonate user/system? | Strong auth, MFA |
| **T**ampering | Can data be modified in transit/rest? | Integrity checks, signing |
| **R**epudiation | Can actions be denied? | Audit logs, timestamps |
| **I**nformation Disclosure | Can secrets leak? | Encryption, access control |
| **D**enial of Service | Can system be overwhelmed? | Rate limiting, quotas |
| **E**levation of Privilege | Can user gain more access? | Least privilege, RBAC |

### Phase 4: YAKKI-Specific Checks

> **Note:** Committee-reviewed patterns (P0 fixes applied)

#### Android (yakkiedu, ugoos-tv)

```bash
# Token/session storage fallback (FIXED - committee P0)
rg -i "getSharedPreferences.*(auth|user|session|token)" yakkiedu/ ugoos-tv/ --type kt
rg "EncryptedSharedPreferences|_fallback" yakkiedu/ ugoos-tv/ --type kt

# Exported components and risky permissions
rg 'android:exported="true"' yakkiedu/app/src/main/AndroidManifest.xml ugoos-tv/app/src/main/AndroidManifest.xml
rg "READ_EXTERNAL_STORAGE|WRITE_EXTERNAL_STORAGE|RECORD_AUDIO" yakkiedu/ ugoos-tv/ -g AndroidManifest.xml

# WebView hardening
rg "setJavaScriptEnabled\(true\)" yakkiedu/ ugoos-tv/ --type kt
rg "addJavascriptInterface|allowFileAccess" yakkiedu/ ugoos-tv/ --type kt

# Logging sensitive data
rg "Log\.[dwie].*password\|token\|secret" yakkiedu/ ugoos-tv/ --type kt -i
```

#### Server (yakki-intel) — Axum Framework

```bash
# Panic on HTTP request payload (FIXED - committee P0)
rg "Json<.*>.*unwrap\(\)|Query<.*>.*unwrap\(\)|Path<.*>.*unwrap\(\)" yakki-intel/src/ --type rust

# SQL injection via format!
rg "format!\(.*SELECT.*\{\}|query\(&format!" yakki-intel/src/ --type rust

# JWT deep checks (ADDED - committee P1)
rg -n "jsonwebtoken|Claims|EncodingKey|DecodingKey|Validation|exp|refresh" yakki-intel/src --type rust
rg -n "teacher_id|student_id|learner_id|user_id" yakki-intel/src/ --type rust

# Axum route inventory
rg -n "\.route\(|\.nest\(" yakki-intel/src/main.rs
rg -n "Extension<|State<|TypedHeader|Authorization|Claims" yakki-intel/src --type rust

# CORS / exposed debug routes
rg "CorsLayer|allow_origin\(Any\)|/api/debug|/api/admin" yakki-intel/src/main.rs
```

#### Chat Server (yakki-chat) — TypeScript

```bash
# Auth and trusted-network bypass (ADDED - committee P1)
rg -n "YAKKI_CHAT_SECRET|checkAuth|isTrustedIp|Authorization|Bearer" yakki-chat/server/src --type ts

# File upload validation
rg -n "handleImage|handleFile|writeFileSync|path\.join|mimeType|sizeKb" yakki-chat/server/src --type ts

# WebSocket injection
rg "socket\.on\(|io\.on\(" yakki-chat/server/src --type ts -A5
```

#### React (yakki-react)

```bash
# XSS via dangerouslySetInnerHTML
rg "dangerouslySetInnerHTML" yakki-react/ --type ts --type tsx

# Browser-side tokens
rg "sessionStorage|localStorage.*token\|password\|secret" yakki-react/ -i --type ts
rg "NEXT_PUBLIC" yakki-react/ --type ts
```

### Phase 5: EdTech Compliance (ADDED - committee P1)

> **YAKKI handles student PII** (names, ages, lesson progress) — COPPA/GDPR relevant

#### GDPR / COPPA Checklist

- [ ] Student data deletion endpoint exists (Right to be Forgotten)
- [ ] Analytics (Firebase) doesn't log exact student inputs
- [ ] Age verification or parental consent flow documented
- [ ] Data retention policy documented
- [ ] Cross-border data transfer compliant (EU students)
- [ ] Privacy policy accessible in-app

#### Data Isolation

```bash
# Multi-tenant data isolation
rg -n "teacher_id|student_id|learner_id|WHERE.*id" yakki-intel/src/*handlers*.rs

# Missing tenant context in queries
rg "SELECT.*FROM" yakki-intel/src/ --type rust | grep -v "WHERE"
```

---

### Full Report Format

```
SECURITY AUDIT REPORT
═════════════════════════════════════════
Date: YYYY-MM-DD
Target: <project>
Mode: FULL
Auditor: Claude + /security skill

EXECUTIVE SUMMARY
─────────────────
Critical: N
High: N
Medium: N
Low: N
Info: N

FINDINGS
────────

### [CRITICAL] Finding Title
**Location:** file:line
**Description:** What's wrong
**Impact:** What could happen
**Remediation:** How to fix
**Evidence:** Code/logs showing issue

### [HIGH] ...

OWASP COVERAGE
──────────────
| Category | Status | Notes |
|----------|--------|-------|
| A01 | ✓/✗/⚠ | ... |
...

STRIDE ANALYSIS
───────────────
| Threat | Risk | Mitigations |
|--------|------|-------------|
| Spoofing | Low/Med/High | ... |
...

RECOMMENDATIONS
───────────────
1. [IMMEDIATE] ...
2. [SHORT-TERM] ...
3. [LONG-TERM] ...

NEXT STEPS
──────────
- [ ] Fix critical findings
- [ ] Schedule follow-up audit
- [ ] Update dependencies
```

---

## Severity Levels

| Level | Definition | SLA |
|-------|------------|-----|
| **CRITICAL** | Active exploitation possible, data breach imminent, **Student PII exposure** | Fix NOW |
| **HIGH** | Exploitable with some effort, **Teacher lesson plans exposure**, unencrypted PII | Fix this sprint |
| **MEDIUM** | Requires specific conditions, moderate impact | Fix next sprint |
| **LOW** | Theoretical risk, minimal impact | Backlog |
| **INFO** | Best practice recommendation | Nice to have |

> **EdTech note:** Student PII (names, ages, progress) defaults to HIGH. Teacher lesson plans and student assignments default to HIGH.

---

## Common Fixes

### Hardcoded Secret Found
```bash
# 1. Rotate the secret immediately
# 2. Move to environment variable
# 3. Add to .gitignore
# 4. Clean git history if needed:
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch <file>" \
  --prune-empty --tag-name-filter cat -- --all
```

### SQL Injection
```rust
// Before (vulnerable)
let query = format!("SELECT * FROM users WHERE id = {}", user_input);

// After (safe)
sqlx::query("SELECT * FROM users WHERE id = $1")
    .bind(user_input)
    .fetch_one(&pool)
    .await?
```

### XSS Prevention
```typescript
// Before (vulnerable)
<div dangerouslySetInnerHTML={{__html: userInput}} />

// After (safe)
import DOMPurify from 'dompurify';
<div dangerouslySetInnerHTML={{__html: DOMPurify.sanitize(userInput)}} />
```

---

## Integration with /committee

Для критичных findings запускай комитетный аудит:

```bash
/committee security-audit path/to/sensitive/code
```
