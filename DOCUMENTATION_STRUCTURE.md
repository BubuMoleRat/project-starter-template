# Documentation Structure

This document defines the documentation organization for the project. All agents and contributors should follow this structure.

## Directory Overview

```
{project}/
+-- project_mgmt/              # Strategic vision & product planning
+-- docs/
|   +-- living/                # Living documents (continuously updated)
|   |   +-- _changelogs/       # Archived changelogs (extracted from living docs)
|   +-- architecture/          # Architecture Decision Records (ADRs)
|   +-- epics/                 # Pipeline artifacts grouped by Epic
|       +-- _REGISTRY.md       # Epic tally: sequential IDs, phase mapping
|       +-- _archive/          # Completed epic folders
+-- src/                       # Application source code
```

---

## Epic-Based Artifact Organization (`docs/epics/`)

All 5-agent pipeline artifacts are grouped by Epic, not by type. Everything related to a single Epic lives in one folder for easy traceability.

### Phase vs Epic

**Phases** (in `PRODUCT_ROADMAP.md`) are broad delivery milestones. **Epics** are individual work units that go through the 5-agent pipeline. A Phase may contain one or more Epics — the Architect agent decides the breakdown.

### Epic Registry (`docs/epics/_REGISTRY.md`)

The registry tracks sequential Epic numbering across all Phases. Before creating a new Epic, the Architect checks this file for the next available ID.

### Epic Folder Structure

Each Epic folder `docs/epics/Epic[ID]_[Name]/` contains:

| Order | Filename | Agent | Content |
|-------|----------|-------|---------|
| -- | `_INDEX.md` | Architect (creates) / Librarian (closes) | Manifest: status, dates, pipeline progress |
| 1 | `EPIC[ID]_Implementation_Plan.md` | Architect | Requirements, scenarios, component tree |
| 2 | `EPIC[ID]_BuildSpec.md` | Builder | File operation checklist |
| 3 | `EPIC[ID]_Handover.md` | Builder | Work summary, changelog, decisions, known issues |
| 4 | `EPIC[ID]_TestResults.md` | QA Engineer | Test results, bug reports |
| 5 | `EPIC[ID]_Security_Audit.md` | SecOps | Risk scorecard, vulnerabilities |
| 6 | `EPIC[ID]_Doc_Update.md` | Librarian | Doc rot findings, documentation changes |

### Loop-Back Convention

When QA or SecOps sends work back to the Builder:
- Builder updates BuildSpec and Handover **in place** (git tracks history)
- Adds a `## Revision -- [Date]` section at the top of the Handover

---

## Living Documents (`docs/living/`)

Continuously maintained source of truth. Updated by the Builder agent after each build, verified by the Librarian agent.

| Document | Nickname | Contents |
|----------|----------|----------|
| `SYSTEM_CONTEXT.md` | "The Now" | Tech stack, implemented features, known issues |
| `PRODUCT_ROADMAP.md` | "The Next" | Active backlog with phase tracking |
| `BACKLOG.md` | "The Someday" | Bugs, tech debt, deferred features, ideas |
| `DESIGN_SYSTEM.md` | "The Look" | Design tokens, component guidelines |
| `API.md` | "The Interface" | API routes and server actions |

**Rules:**
- These files describe **what is deployed**, not what is planned
- Changelogs are archived in `docs/living/_changelogs/`
- **Builder** appends new features/issues after each build
- **Librarian** verifies and corrects all living docs against the codebase

---

## Architecture Decision Records (`docs/architecture/`)

Record significant technical decisions with context and rationale in `docs/architecture/DECISIONS.md`.

---

## Strategic Documents (`project_mgmt/`)

| Document | Contents |
|----------|----------|
| `PRODUCT_VISION.md` | Product vision, strategic pillars, feature backlog |

---

## Root Directory

The project root should contain only:
- `README.md` — Project introduction and getting started guide
- `CLAUDE.md` — Claude Code AI agent guidance
- `DOCUMENTATION_STRUCTURE.md` — This file
- Configuration files (package.json, tsconfig.json, etc.)

**Do NOT place** epic-specific documentation or planning docs in the root directory.

---

## Quick Reference

| Document Type | Location | Example |
|---------------|----------|---------|
| Epic registry | `docs/epics/` | `_REGISTRY.md` |
| Implementation plan | `docs/epics/Epic1_Foundation/` | `EPIC1_Implementation_Plan.md` |
| Build spec | `docs/epics/Epic1_Foundation/` | `EPIC1_BuildSpec.md` |
| Living doc | `docs/living/` | `SYSTEM_CONTEXT.md` |
| Archived changelog | `docs/living/_changelogs/` | `SYSTEM_CONTEXT_CHANGELOG.md` |
| Completed epics | `docs/epics/_archive/` | `Epic1_Foundation/` |
| Architecture decisions | `docs/architecture/` | `DECISIONS.md` |
| Product vision | `project_mgmt/` | `PRODUCT_VISION.md` |

---

## For AI Agents

1. **Check `docs/epics/_REGISTRY.md`** for the next available Epic ID before starting a new Epic
2. **Create the Epic folder** and `_INDEX.md` at the start of each pipeline run (Architect's responsibility)
3. **Update living docs** after completing a build (Builder) or audit (Librarian)
4. **Capture out-of-scope items** in `docs/living/BACKLOG.md`
5. **Update CLAUDE.md** with new Lessons Learned from QA/SecOps results
6. **Archive completed epics** to `docs/epics/_archive/` (Librarian's responsibility)
