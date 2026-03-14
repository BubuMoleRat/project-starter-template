# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

<!-- FILL IN AFTER RUNNING /setup -->
**[Project Name]** — [One-line description]

## 5-Agent Workflow System

This project uses a **structured 5-Agent pipeline** for feature development. Each agent has a specialized role and operates sequentially with formal hand-offs.

### Agent Pipeline

```
USER REQUEST
     |
+--------------------------------------------------------------+
| 01 ARCHITECT -> 02 BUILDER -> 03 QA -> 04 SECOPS -> 05 LIBRARIAN |
+--------------------------------------------------------------+
     |
DEPLOYMENT READY
```

### Agent Roles & Triggers

| Agent | Role | Trigger Phrases |
|-------|------|-----------------|
| **01_architect** | Feature exploration, requirements gathering, implementation planning | "I have an idea", "Plan X", "Design architecture for Y" |
| **02_builder** | Code execution, plan auditing, construction | "Build it", "Start coding", after Architect completes |
| **03_qa_engineer** | Testing, validation, bug reporting | "Run tests", "Verify this", "QA check", after Builder completes |
| **04_secops** | Security audits, vulnerability scanning, compliance | "Security audit", "Vulnerability check", after QA passes |
| **05_librarian** | Documentation updates, knowledge management | "Update the docs", after SecOps passes |

### Key Principles

1. **Sequential Hand-offs**: Each agent explicitly asks permission before summoning the next
2. **Artifacts-First**: All decisions documented in markdown for traceability
3. **Self-Correcting Builder**: Can autonomously fix syntax errors without permission
4. **Constraint Reuse**: Architect must prefer existing UI components before adding new ones
5. **Living Doc Ownership**: Builder *appends* new features/issues to living docs. Librarian *verifies and corrects* all living docs against the codebase
6. **Context Loading**: All agents should read `docs/living/SYSTEM_CONTEXT.md` and `docs/living/PRODUCT_ROADMAP.md` before starting work

## Commands

<!-- FILL IN AFTER STACK IS INSTALLED -->
```bash
# npm run dev          # Start development server
# npm run build        # Production build
# npm run lint         # Linter
# npm run test         # Test runner
```

## Architecture

### Tech Stack
<!-- FILL IN AFTER RUNNING /setup -->

### Core Data Model
<!-- FILL IN AFTER RUNNING /setup -->

### Directory Structure

```
{project}/
+-- .agent/               # Multi-provider workflow agents (5-Agent pipeline)
|   +-- skills/           # Agent definitions (Architect -> Librarian)
+-- .claude/              # Claude Code configuration
|   +-- skills/           # Claude Code slash commands
+-- docs/
|   +-- living/           # Living documents (continuously updated)
|   |   +-- _changelogs/  # Archived changelogs
|   +-- epics/            # Pipeline artifacts grouped by Epic
|   |   +-- _archive/     # Completed epic folders
|   +-- architecture/     # Architecture Decision Records (ADRs)
+-- project_mgmt/         # Vision, brief, strategic docs
+-- src/                  # Application source code
```

### Security

**Security Coding Standards — all agents MUST follow these when writing code:**

*Input & Validation:*
- Every server action and API route MUST validate input with a schema (Zod, etc.) BEFORE any database operation
- Never pass raw request body to `.insert()` or `.update()` — only validated, allowlisted fields
- All text fields MUST have max character limits in validation schemas
- Constrained fields (status, type, rating) MUST use enums — never accept freeform strings
- URL fields MUST validate protocol is `http://` or `https://` only — block `javascript:`, `data:`, `file:`

*Database:*
- Never write raw SQL or use string interpolation to build queries — always use parameterised methods
- Every new table MUST have appropriate access control (RLS, middleware, or equivalent)
- Admin/service-role clients MUST only be used in protected contexts — never in user-facing request handlers

*Authentication & Authorization:*
- Admin routes MUST be covered by auth middleware
- Server actions that mutate data MUST verify the user is authenticated and authorised
- Never store tokens or session data in `localStorage` or `sessionStorage` — use HTTP-only cookies

*Client-Side Rendering:*
- Never use `dangerouslySetInnerHTML` (or equivalent) with user-controlled or database-sourced content
- Dynamic `href` and `src` attributes MUST be validated — no `javascript:` or `data:` protocols

*Secrets & Errors:*
- Never hardcode API keys, tokens, or credentials in source files
- Public environment variables MUST only contain genuinely public data — never service keys
- Error responses to users MUST be generic — never expose stack traces, SQL errors, or internal paths
- No `console.log` of sensitive data (credentials, tokens, PII) in production code

## Documentation

### Living Documents (Source of Truth)

Agents should read these **first** when starting any task:

| Document | Nickname | Location |
|----------|----------|----------|
| `SYSTEM_CONTEXT.md` | "The Now" | `docs/living/` — Tech stack, implemented features, known issues |
| `PRODUCT_ROADMAP.md` | "The Next" | `docs/living/` — Active backlog with phased tasks |
| `BACKLOG.md` | "The Someday" | `docs/living/` — Bugs, tech debt, deferred features, ideas |
| `DESIGN_SYSTEM.md` | "The Look" | `docs/living/` — Design tokens, component guidelines |
| `API.md` | "The Interface" | `docs/living/` — API route documentation |

**Rules:**
- Living docs describe **what is deployed**, not what is planned
- **Builder** appends new features/issues to SYSTEM_CONTEXT after each build
- **Librarian** verifies and corrects all living docs against the codebase
- Changelogs are archived in `docs/living/_changelogs/`

## Conventions

- **Commits:** Conventional commits format required
- **UI Components:** Prefer existing components before creating new ones
- **Agent Workflow:** For significant features, follow the 5-Agent pipeline (Architect -> Builder -> QA -> SecOps -> Librarian)
- **Backlog Capture:** Any bug, feature idea, or deferred item discovered during an epic that is OUT OF SCOPE must be appended to `docs/living/BACKLOG.md` before the epic closes
- **CLAUDE.md as Brain:** This file is the project's institutional memory. The **Builder** and **Librarian** agents must proactively update it:
  - **Builder:** After QA test results, check if any bug/fix reveals a reusable pattern — if so, add it to Lessons Learned
  - **Librarian:** During doc-rot scan, verify all Lessons Learned entries are still accurate. Remove or update any that are outdated

### Lessons Learned (Agent Pitfalls)

> Patterns discovered during pipeline execution. All agents MUST follow these to avoid repeating past mistakes.

<!-- Lessons will accumulate here as the project progresses. Format:
1. **Short title.** Description of the pattern or pitfall. *(BUG/OBS/SEC ID, Epic N)*
-->

## Maintenance & Security

### Quarterly Security Audit

Run these tasks every 3 months (or before major releases):

- [ ] Review environment variable usage — remove unused, verify no secrets in public vars
- [ ] Check git history for accidentally committed secrets: `git log --all --full-history -- .env*`
- [ ] Verify access control policies (RLS, middleware, etc.)
- [ ] Scan dependencies: `npm audit` (or equivalent)
- [ ] Review rate limiting thresholds (if applicable)
- [ ] Verify admin routes require auth

**Full checklist:** See `docs/living/E2E_SECURITY_CHECKLIST.md` (if created)
