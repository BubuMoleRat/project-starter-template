# E2E Security Checklist

> **Type**: Agent-driven security audit guide
> **Scope**: Entire codebase (not Epic-scoped)
> **Frequency**: Pre-release, quarterly, or after major feature additions

---

## Purpose

This document guides a coding agent through a comprehensive, end-to-end security audit of the entire codebase. Unlike the per-Epic SecOps agent (which audits changes from a single Epic), this checklist covers the **full application surface area**.

It is designed to be **evergreen** — it describes *what to check* and *how to discover it*, not specific file paths.

---

## How to Run This Audit

1. **Read this entire document** before starting.
2. **Read `docs/living/SYSTEM_CONTEXT.md`** to understand the current tech stack.
3. **Explore the codebase** for each audit domain below.
4. **Check each item** and record findings with: Domain, Severity, Component, Finding, Recommendation.
5. **Produce the output report** using the format at the bottom.

---

## Audit Domains

### 1. Security Headers & Transport
- CSP, X-Frame-Options, X-Content-Type-Options, HSTS, Referrer-Policy
- HTTPS enforced, cookies have httpOnly + Secure + SameSite

### 2. Authentication
- Brute-force protection on login/signup
- Generic error messages (no user enumeration)
- Session tokens in HTTP-only cookies, not localStorage

### 3. Authorization & Access Control
- Protected routes have middleware/server-side auth
- Access control on all database tables
- No IDOR, no vertical/horizontal escalation
- Mass assignment protection (allowlisted fields only)

### 4. Input Validation
- Server-side validation before all DB operations
- Character limits, enum constraints, URL protocol validation
- Validation schemas match database types

### 5. Injection Prevention
- No raw SQL or string interpolation in queries
- No dangerouslySetInnerHTML with user content
- No eval/exec with user input

### 6. CSRF
- State changes use POST/PUT/PATCH/DELETE only
- SameSite cookies, framework CSRF protection active

### 7. Secrets & Data Exposure
- No hardcoded secrets, no secrets in public env vars
- Generic error messages, no stack traces to client
- No sensitive data in logs or URL params

### 8. Client-Side Security
- Framework auto-escaping for rendered content
- Dynamic href/src validated (no javascript: protocol)
- No sensitive data in localStorage/sessionStorage

### 9. API & Endpoint Security
- Rate limiting on public endpoints
- Dev/debug endpoints disabled in production
- CORS policy is restrictive

### 10. Database Security
- Access control on every table
- Admin client used only in protected contexts
- Cascade deletes are intentional

### 11. Dependency & Supply Chain
- Audit clean, no hallucinated packages
- Lock file committed, auto-updates configured

### 12. Error Handling & Monitoring
- Production error tracking configured
- Generic user-facing errors, detailed server-side logs
- No console.log of sensitive data

### 13. Infrastructure & Deployment
- HTTPS enforced, env vars in deployment platform
- Preview deploys don't expose production secrets
- Database not publicly accessible without auth

---

## Output Format

```markdown
# E2E Security Audit -- [DATE]

> **Auditor**: [Agent name/model]
> **Codebase state**: [git commit hash]

## Executive Summary
PASS: [N] | WARN: [N] | FAIL: [N] | REVIEW NEEDED: [N]

## Domain Status
| # | Domain | Status | Findings |
|---|--------|--------|----------|

## Detailed Findings
### [SEVERITY]: [Finding Title]
- **Domain**: [1-13]
- **Component**: [file:line]
- **Finding**: [What was found]
- **Recommendation**: [How to fix]

## Recommendations
### Immediate (Critical/High)
### Before Next Release (Medium)
### Technical Debt (Low)
```
