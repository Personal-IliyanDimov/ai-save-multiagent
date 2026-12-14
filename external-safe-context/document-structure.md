# Document structure per role

Every role produces only the documents listed in its section, at the path given, with the
listed sections as `##` headings, in that order. Item formats (epic, feature, story, PI
objective, risk, WSJF) come from `safe-context/templates.md`.

**Templates:** every document below has a ready-made template at
`external-safe-context/templates/{role}/{document-name}.md`. Start each new document by copying
its template, replace every `<placeholder>`, and keep all headings (write `n/a` rather than
deleting a section).

## Path rules
- Pattern: `${TARGET_WORKSPACE_DIR}/docs/{role}/{document-name}.{extension}`
- `{role}` = the role name without the `safe-` prefix (same as the file name in
  `safe-context/roles/`), e.g. `product-owner`, `release-train-engineer`.
- `{document-name}`: lower-case kebab-case.
- Team-scoped documents are prefixed with the team name: `{team}-team-backlog.md`.
- If more than one ART is simulated, ART-scoped documents are prefixed with the ART name:
  `{art}-program-board.md`.
- A role that needs a document not listed here creates it in its own `docs/{role}/` folder and
  mentions it in its summary to the lead (`CONFIG SUGGESTION:` to add it to this file).

## Header block (every document)
```markdown
# <Document title>
- Owner: <role>   - Team/ART: <name or n/a>   - PI: <PI id>   - Last updated: <YYYY-MM-DD>
- Inputs: <documents this one is based on, as relative paths>
```

## Footer block (every document)
- `## Assumptions` — every `ASSUMPTION:` made
- `## Decisions` — dated decision log
- `## Open questions` — with the role that must answer
- `## Improvement idea` — one relentless-improvement suggestion

The sections listed below go between the header and the footer.

---

## orchestrator (the lead session)
**`run-summary.md`** — Scenario & input · Teammates spawned · Task flow & status ·
Key outputs (links) · PI objectives with business value · Top risks · Confidence vote ·
Improvement per role

## portfolio-leadership
**`strategy.md`** — Portfolio vision · Strategic themes · Value streams · Success measures (OKRs)
**`lean-budgets.md`** — Budget per value stream · Guardrails · Spending approval rules
**`portfolio-kanban.md`** — WIP limits · Board (Funnel → Done) · Go/no-go decisions with rationale

## epic-owner
**`epic-{id}.md`** — Epic hypothesis statement · Business outcomes · Leading indicators · NFRs ·
Lean Business Case · MVP (scope, cost, success criteria) · Kanban state

## enterprise-architect
**`architecture-vision.md`** — Technology vision · Standards & reuse · Enabler epics ·
Architecture roadmap · Technical risks

## solution-management
**`solution-vision.md`** — Solution context · Customer needs · Vision · Solution roadmap
**`solution-backlog.md`** — Capabilities (WSJF table) · Capability details with benefit hypothesis

## solution-architect
**`solution-intent.md`** — Fixed vs. variable intent · Solution NFRs · Integration points ·
Solution-level architectural runway · Supplier interfaces

## solution-train-engineer
**`solution-board.md`** — Cross-ART dependencies · Capability milestones · Solution risks (ROAM)

## product-management
**`vision.md`** — Problem · Target customers · Product vision · Strategic theme alignment
**`roadmap.md`** — PI-by-PI roadmap · Milestones
**`art-backlog.md`** — WSJF table · Feature details (benefit hypothesis, acceptance criteria, NFRs)

## system-architect
**`architectural-runway.md`** — Architecture overview · Components & interfaces ·
Enabler features · Runway gaps
**`nfrs.md`** — NFR list (id, category, measurable criterion, verification method)

## release-train-engineer
**`program-board.md`** — Iterations × teams grid · Features per iteration · Dependencies · Milestones
**`risks-roam.md`** — Risk table (id, description, owner, ROAM state, mitigation)
**`pi-planning-log.md`** — Agenda · Outcomes per agenda item · Confidence vote (per role, with reason)
**`inspect-adapt.md`** — PI System Demo summary · Predictability measure · Retrospective ·
Problem-solving workshop · Improvement backlog items

## business-owner
**`business-value-scores.md`** — Planned business value per PI objective (1–10, with reason) ·
Actual value achieved · Predictability %

## system-team
**`cdp-and-demo.md`** — Pipeline stages · Environments · Integration & test strategy ·
System Demo script · Demo results

## product-owner
**`{team}-team-backlog.md`** — Ordered backlog · Stories (with acceptance criteria) · Enabler stories
**`{team}-pi-objectives.md`** — Committed objectives · Uncommitted objectives · Business value (from BO)

## scrum-master-team-coach
**`{team}-iteration-plan.md`** — Capacity per iteration · Load per iteration · Iteration goals
**`{team}-team-sync.md`** — Dated sync log (progress, impediments, actions)
**`{team}-retro.md`** — What went well · What to improve · Actions (owner, due)

## agile-team-developer
**`{team}-estimates.md`** — Estimate per story with rationale · Technical risks
**`{team}-specification.md`** — Requirements traceability (story → spec item) · Functional
specification per story · Interfaces & data model · Test specification · Regeneration notes
(what must be re-read to regenerate the code)
Code and tests are not markdown documents; they stay at `${TARGET_WORKSPACE_DIR}/teams/{team}/src/`
and `tests/`.

## spc-lace
**`implementation-roadmap.md`** — Current state · Value streams & ARTs · Roadmap steps
**`fidelity-review.md`** — SAFe fidelity findings · Coaching recommendations
