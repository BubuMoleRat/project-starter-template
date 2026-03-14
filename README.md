# {Project Name}

> *Run `/setup` in Claude Code to define this project through an interactive dialogue.*

## Getting Started

1. **Create a repo from this template** — click "Use this template" on GitHub
2. Clone your new repo and open it in **Claude Code**
3. Run `/setup` — the wizard will interview you, generate your PRD, and fill in all placeholder sections
4. Install your stack (the setup wizard will guide you)
5. Create `.env.local` with your keys
6. Run the Architect agent to plan your first Epic

## What's Included

| Component | Location | Purpose |
|-----------|----------|---------|
| 5-Agent Pipeline | `.agent/skills/` | Architect, Builder, QA, SecOps, Librarian |
| Setup Wizard | `.claude/skills/setup/` | Interactive project scaffolding via `/setup` |
| Living Docs | `docs/living/` | System Context, Roadmap, Backlog, Design System, API |
| Epic Registry | `docs/epics/` | Feature tracking with sequential IDs |
| Security Checklist | `docs/living/E2E_SECURITY_CHECKLIST.md` | 13-domain security audit guide |
| ADR Template | `docs/architecture/DECISIONS.md` | Architecture Decision Records |
| Project Brain | `CLAUDE.md` | Agent guidance, security standards, conventions |

## Development Workflow

This template uses a **5-Agent pipeline** for feature development:

```
Architect -> Builder -> QA -> SecOps -> Librarian
```

Each agent produces documented artifacts in `docs/epics/Epic[ID]_[Name]/`, creating a full audit trail from idea to deployment.

See `CLAUDE.md` for full details.
