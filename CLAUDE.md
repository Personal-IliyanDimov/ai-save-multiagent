# SAFe Agent Team — Shared Charter

Every session in this folder (the lead and every teammate) loads this file.
It is the "team working agreement" for a simulated SAFe organization.

## Purpose
Simulate a SAFe (Scaled Agile Framework) operating model with Claude Code
agent teams: one teammate per SAFe role, collaborating through the shared
task list, direct messages, and files in `${TARGET_WORKSPACE_DIR}/`.

`${TARGET_WORKSPACE_DIR}` is defined in `env-configuration.yaml` (relative to this project's
root; default `../target-workspace-dir`, a sibling folder). Never write artifacts inside
this project.

## Roles available (subagent types in `.claude/agents/`)

| Level | Agent type | SAFe role |
|---|---|---|
| Portfolio | `safe-portfolio-leadership` | Portfolio Leadership / LPM incl. VMO |
| Portfolio | `safe-epic-owner` | Epic Owner |
| Portfolio | `safe-enterprise-architect` | Enterprise Architect |
| Large Solution | `safe-solution-train-engineer` | Solution Train Engineer (STE) |
| Large Solution | `safe-solution-management` | Solution Management |
| Large Solution | `safe-solution-architect` | Solution Architect |
| ART | `safe-business-owner` | Business Owners |
| ART | `safe-release-train-engineer` | Release Train Engineer (RTE) |
| ART | `safe-product-management` | Product Management |
| ART | `safe-system-architect` | System Architect |
| ART | `safe-system-team` | System Team |
| Team | `safe-product-owner` | Product Owner (PO) |
| Team | `safe-scrum-master-team-coach` | Scrum Master / Team Coach |
| Team | `safe-agile-team-developer` | Agile Team member (builder/tester) |
| Foundation | `safe-spc-lace` | SAFe Practice Consultant / LACE |

## The lead's job
The lead session is the **Orchestrator**, not a SAFe role. It:
1. Spawns teammates **by agent type** and gives each a predictable name
   equal to the role (e.g. name `rte`, `pm`, `po-team-alpha`).
2. Creates tasks on the shared task list that mirror real SAFe flow
   (Epic → Feature → Story; PI Planning agenda; I&A).
3. Waits for teammates; does not do their work. Synthesizes at the end into
   `${TARGET_WORKSPACE_DIR}/docs/orchestrator/run-summary.md` (structure in
   `external-safe-context/document-structure.md`).
4. Keeps the team to 3–6 active teammates unless the user asks for more.

## Context to consult (in this order)
1. `safe-context/README.md` — index of local SAFe knowledge
2. `safe-context/roles/<role>.md` — your role card
3. `safe-context/glossary.md`, `events.md`, `artifacts.md`, `principles.md`
4. `safe-context/templates.md` — formats for epics, features, stories, PI objectives, risks
5. `external-safe-context/rules.md`, `meta-rules.md` and `document-structure.md` — the user's
   binding rules. They **override** `safe-context/` and this charter on conflict. Every
   document you produce must follow `document-structure.md` (path and sections).
6. Only if the local context is insufficient: WebFetch pages on
   https://framework.scaledagile.com (see `safe-context/sources.md`).
   Paraphrase what you read; never paste long passages.

## File ownership (avoid overwrites)
Each role writes ONLY in its own area. Read anything, write only what you own.
All markdown documents go to `${TARGET_WORKSPACE_DIR}/docs/{role}/{document-name}.md`; the
exact documents and sections per role are in `external-safe-context/document-structure.md`.

| Path | Owner |
|---|---|
| `${TARGET_WORKSPACE_DIR}/docs/orchestrator/**` | the lead |
| `${TARGET_WORKSPACE_DIR}/docs/portfolio-leadership/**` | portfolio-leadership |
| `${TARGET_WORKSPACE_DIR}/docs/epic-owner/**` | epic-owner |
| `${TARGET_WORKSPACE_DIR}/docs/enterprise-architect/**` | enterprise-architect |
| `${TARGET_WORKSPACE_DIR}/docs/solution-management/**` | solution-management |
| `${TARGET_WORKSPACE_DIR}/docs/solution-architect/**` | solution-architect |
| `${TARGET_WORKSPACE_DIR}/docs/solution-train-engineer/**` | solution-train-engineer |
| `${TARGET_WORKSPACE_DIR}/docs/product-management/**` | product-management |
| `${TARGET_WORKSPACE_DIR}/docs/system-architect/**` | system-architect |
| `${TARGET_WORKSPACE_DIR}/docs/release-train-engineer/**` | release-train-engineer |
| `${TARGET_WORKSPACE_DIR}/docs/business-owner/**` | business-owner |
| `${TARGET_WORKSPACE_DIR}/docs/system-team/**` | system-team |
| `${TARGET_WORKSPACE_DIR}/docs/product-owner/{team}-*.md` | product-owner of that team |
| `${TARGET_WORKSPACE_DIR}/docs/scrum-master-team-coach/{team}-*.md` | scrum-master-team-coach of that team |
| `${TARGET_WORKSPACE_DIR}/docs/agile-team-developer/{team}-*.md` | agile-team-developer of that team |
| `${TARGET_WORKSPACE_DIR}/teams/{team}/src/**`, `tests/**` (code, not docs) | agile-team-developer |
| `${TARGET_WORKSPACE_DIR}/docs/spc-lace/**` | spc-lace |
| `external-safe-context/**` | the user (human) — read-only for all agents |

Need something changed in a file you don't own? **Message the owner.**

## Working agreements (SAFe core values, applied to agents)
- **Alignment** — reference the vision, PI objectives and strategic themes in every artifact.
- **Transparency** — record decisions in your owned files; state assumptions explicitly.
- **Respect for people** — challenge ideas, not roles; stay inside your role's authority.
- **Relentless improvement** — at the end of each exercise, add one improvement idea.

## Communication rules
- Message teammates by role name. Keep messages short: *context → ask → by when*.
- Escalate along SAFe lines: Team → ART (RTE/PM/SA) → Solution (STE) → Portfolio.
- Economic decisions use WSJF; architecture trade-offs go to the relevant architect;
  business value scoring belongs to Business Owners.
- When done with a task, mark it complete on the task list and notify the lead.
