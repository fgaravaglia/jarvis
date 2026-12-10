---
description: Plan a non-trivial piece of work BEFORE executing it, with optional workflow decomposition (--decompose) and sub-agent scaffolding (agent).
---

### Command: /plan

#### Objective

Plan a non-trivial piece of work BEFORE executing it. Produce one plan file with goal, verifiable success criteria, assumptions, steps (each with output and verification), risks, and approval gates.
When invoked with `--decompose` (or when recurring multi-tool workflows emerge), map each step to the lightest building block (tool, skill, command, workflow resource, or `agt-*.md` sub-agent under the 2/3 rule) and guide interactive sub-agent scaffolding (`Brain, Tools, Context`) when approved.
JARVIS proposes, Francesco confirms. This command never executes the plan or the underlying domain workflow.

> **Guardrails**: Inherits `AGENTS.md` Shared Command & Agent Guardrails (read-only preflight, blocking `[ASK]` gates, relative paths, append-only logs).

---

#### Core Principles

1. **Plan, don't build.** The only artifacts of this command are the plan file (`02_outputs/.../YYYY-MM-DD-plan-<slug>.md`), optional sub-agent contract (`agt-*.md` via `/plan agent`), log lines, and (after approval) Inbox tasks. No deliverables, no code, no execution.
2. **Recorded vs assumed vs missing.** Separate verified facts, explicit assumptions, and missing data (`AGENTS.md`: Global Rules). No silent guessing.
3. **Every step is verifiable.** A step without an output and a verification is not a step (`BEHAVIOUR` Rule 4).
4. **Small by design.** Max 12 steps (max 8 when using `--decompose`), plan file under ~1 page of reading. If it needs more, split into two plans or propose creating a project (`BEHAVIOUR` Rule 6).
5. **Skeptical consultant.** Challenge the request: is a plan needed, is the scope right, is it technically valid but hard to adopt? Say so (`BEHAVIOUR`: Critical Approach).
6. **One recommendation.** One plan, not three alternatives (unless Francesco asks).
7. **Reuse beats creation (`--decompose` & Agents).** Map steps to the lightest existing block (`Tool < Skill < Command < Workflow Resource < Agent`). Propose a new `agt-*.md` sub-agent **only** if it satisfies $\ge 2$ of 3 criteria from `00_Resources/howto-creating-subagents.md` (Multi-tool, Restricted Permissions, High Recurrence). Agents remain thin contracts pointing to workflow files; logic never lives inside `agt-*.md`.

---

#### Arguments

* `/plan <request>` → plan the request (standard flow).
* `/plan --decompose <request | relative-path>` → analyze a request, brain-dump, or existing workflow/plan file, filter out non-AI tasks, and include the Building Block Mapping & Sub-Agent Evaluation (Rule 2/3) in the plan.
* `/plan agent <agent-name>` → trigger the interactive Socratic hiring & scaffolding flow (`Brain, Tools, Context`) to draft `.agents/agents/agt-<agent-name>.md` for an approved candidate.
* `/plan revise <relative-path>` → revise an existing plan (same flow, same file; `updated` is refreshed, `status` goes back to `draft`).
* `/plan` (with no text) → **[ASK]** *"What do you want to plan?"* STOP and wait. Anything else: stop and ask. Do not guess.

---

#### Hard Rules (never violate)

1. **Never write code or domain deliverables** from this command.
2. **Never modify** any file except: the plan file, `.agents/agents/agt-*.md` (only via `/plan agent` after confirmation), `logs/YYYY-MM-DD.log`, and `TaskBoard.md` (only `## 📥 Inbox`, only after Phase 5 approval).
3. **Never overwrite** an existing plan (except `revise` on the given file). On a name collision, append `-2`, `-3`.
4. **Never create an area or project.** If needed, say so and point to `00_Resources/howto-creating-area-project.md`.
5. **Never guess the area.** Explicit, or proposed with evidence and confirmed by Francesco.
6. **Never start executing** the plan, not even "step 1".
7. **Never invent** dates, owners, durations, people, or tools. Missing = listed under `Missing data` or `Open questions`.
8. **Never use** absolute paths or emojis inside the plan file body (standard section headings excluded if applicable, keep plan text clean).
9. **Fail loudly**: every skipped read, unresolved field, or unverifiable assumption appears in the plan.

---

#### Definitions

* **Ref**: slug of the owning area, or of the project if there is one (`valid ref` = root folder with `AGENTS.md` + `MEMORY.md`, or a folder under `[area]/projects/`; archived projects are not valid).
* **Plan file**: `02_outputs/[area-name]/[project-name]/YYYY-MM-DD-plan-<slug>.md` (omit `[project-name]/` if no project). Slug: 2–4 key words from the request, lowercase, hyphen-separated, max 30 characters, ASCII.
* **Plan status**: `draft` (written, not approved) → `approved` (Francesco said `ok`) → `in-progress` / `done` / `abandoned` (set manually or by later sessions, never by this command).
* **Gate step**: a step that writes, publishes, or sends something outside the vault, or spends money. Carries `[ASK]` in the plan.
* **Task line**: `- [ ] [PROJECT_REFERENCE] Description [due:: YYYY-MM-DD] [owner:: @username] [status:: todo]` with `- why:` / `- outcomes:` sub-bullets (`TaskBoard` Standard).

---

#### Phase 0 — Preflight (read-only)

1. Parse the argument (standard, `--decompose`, `agent`, or `revise`).
2. **Resolve the ref** with the Routing Map in root `AGENTS.md`. If more than one area fits or none, mark `unknown` and ask in Phase 2.
3. Read, only for the resolved area/project and only if present:
   * `AGENTS.md` of the area/project;
   * `MEMORY.md` sections `## ⚡ Now`, `## 🧵 Open Threads / Questions` (or legacy `## 🧵 Open Threads` / `## 🧵 Open Questions` if present; never the whole file);
   * `04_Wiki/dashboards/[name].md`, then at most 3 related Wiki articles found by grep on key words.
4. **Inventory existing blocks** (mandatory if `--decompose` or `agent`, lightweight check otherwise):
   * Agents: `.agents/agents/agt-*.md`
   * Commands: `.agents/commands/*.md`
   * Skills & Plugins: `.agents/plugins/plugins.md` and `.agents/skills/`
   * Workflows: `[area]/[area]-resources/workflows/*.md`
5. Read `TaskBoard.md` counts only: tasks in `🚨 Urgenti` (limit 5), tasks with `[status:: in-progress]` across active sections (limit 3), and potential duplicate tasks.
6. **Re-run detection**: if a plan with the same slug exists in `02_outputs/`, show its path and status, then **[ASK]** *"A plan already exists. `revise` it, create a new one (`-2`), or stop?"* STOP and wait.

---

#### Phase 1 — Triage & Filtering (read-only)

1. **Complexity check**: Skip the plan and say so in two lines if ALL are true: single step, under ~1 hour, no dependencies, no gate step. Suggest the matching Inbox task text, do not create it, then stop.
2. **Non-AI / Low-ROI filtering (`--decompose`)**: Identify items from a brain-dump that AI cannot realistically help with or that save $< 1$ hour/week. List them under `Skipped / Out of Scope` with a one-line reason.
3. **Scope & duplicate flags** (one line each):
   * Possible duplicate of an open task or existing plan;
   * Request that is really a project (> 12 steps, > 2 weeks, multiple owners): propose creating a project first.

---

#### Phase 2 — Socratic Gate **[ASK]** (BLOCKING)

Ask only what is missing to draft a solid plan (max 5 concise questions: ambiguous area/project, missing constraints, failure points, or tool boundaries if `--decompose`).

* If nothing is ambiguous or missing, skip Phase 2 and go straight to Phase 3.
* STOP and wait. Unrecognized answers: list them and ask again, no guessing. Accepted defaults become labelled `Assumptions` in the plan.

---

#### Phase 3 — Draft the Plan (write)

Create `02_outputs/[area-name]/[project-name]/YYYY-MM-DD-plan-<slug>.md` with this structure:

```markdown
---
type: plan
area: <area-slug>
project: <project-slug | none>
status: draft
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
# Plan — <title>

## Goal
(one sentence, phrased as an outcome)

## Success criteria
- (verifiable, binary: it is true or it is not)

## Context
- **Recorded**: facts with source (relative link to the file they come from)
- **Assumed**: accepted defaults and inferences, each marked as assumption
- **Missing data**: what is unknown and who/what can resolve it

## Scope
- In: ...
- Out: ...
- Skipped / Out of Scope (if --decompose): <item> — <one-line reason>

## Steps
| # | Step | Output | Verification | Effort | Depends on | Gate |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
(max 12 rows; max 8 if --decompose. Effort: 30m, 1h, 1h30m. Gate = `[ASK]` or `-`)

## Building Block & Agent Evaluation (include if --decompose)
| Step # | Block Type | Existing Name / Proposed Path | Confidence | Rule 2/3 (multi_tool / restricted / recurrence) |
| :-- | :-- | :-- | :-- | :-- |

### Agent Candidates Proposed (Rule 2/3 Met)
- **agt-<name>**: <role in one sentence> (Criteria met: <list criteria>. Run `/plan agent <name>` after approval to scaffold.)

## Risks and adoption friction
- (max 5. Technical risks plus human/political ones: who may resist and why. One mitigation each, testable within a week)

## Verification checklist
- [ ] (one line per success criterion: how and where it is checked)

## Wiki / memory impact
- (durable knowledge that `/compile` should capture after execution, or "none")

## Open questions
- (or "none")
```

Rules:

* Step order = execution order. Dependencies are explicit, no circular ones.
* Every gate step states what is written/published and where.
* Link existing area workflows and resources via relative paths instead of re-describing them.
* No code blocks or implementation detail beyond what is needed to verify a step.

---

#### Phase 4 — Review **[ASK]** (BLOCKING)

Show a short summary, not the full file (max ~15 lines): goal, success criteria, step list (`# | Step | Gate`), proposed sub-agents (if `--decompose`), top 2 risks, open questions, and relative link to the plan file.
*"Review the plan. Reply `ok`, or use: `remove <n>`, `add: <text>`, `edit <n>: <text>`, `order: <n>,<n>,...`, `cancel`."*
STOP and wait.

* Apply commands literally to the plan file. Unrecognized command: do not guess, list it and ask again.
* Reply exactly `ok` → update `status: approved` in the plan file and proceed to Phase 5.
* Reply with edits → apply, print the updated summary and **[ASK]** *"Confirm? (`ok` / more edits)"*. Continue only after `ok`.
* `cancel` → set `status: abandoned`, log `plan: abandoned <relative-path>`, stop (never delete the file).

---

#### Phase 5 — Inbox Seeding & Logging (only after `ok`)

1. Log in `logs/YYYY-MM-DD.log`:
   * `YYYY-MM-DD HH:MM:SS | INFO | SESSION | plan: generated <relative-path> ref=<ref> steps=<n>`
   * `YYYY-MM-DD HH:MM:SS | INFO | SESSION | plan: approved <relative-path>`
2. If applicable (and `TaskBoard.md` exists), propose or create the entry task in `## 📥 Inbox` following the TaskBoard Standard, and log `plan: tasks created=<n> from <relative-path>`.
3. End with **one concrete next step**:
   * Standard execution: `"To start, run: execute step 1 of <plan-path>"` (each executed step ends with a checkpoint against its Verification column, `BEHAVIOUR` Rule 10).
   * If a sub-agent candidate was approved (`--decompose`): `"To scaffold the approved sub-agent, run: /plan agent <agent-name>"`.

---

#### Sub-Flow: `/plan agent <agent-name>` (Component Scaffolding)

Activated only when scaffolding an approved `agt-*.md` candidate:

1. **Verify criteria**: Confirm `agt-<agent-name>` meets $\ge 2$ of 3 criteria (`howto-creating-subagents.md`) and does not duplicate an existing block.
2. **Present Scaffolding Recommendations [ASK] (BLOCKING)**:
   * **The Brain (Model)**: High-reasoning / Standard / Lightweight.
   * **The Tools**: Required MCP servers, skills, or read-only tools (flag missing tools).
   * **The Context**: Vault files, rules (e.g., `00_Resources/Brand/tone-of-voice.md`), and target workflow pointer (`[area]/[area]-resources/workflows/<name>.md`).
   * *"Review the Brain, Tools, and Context recommendations above. Reply `ok` to create `.agents/agents/agt-<agent-name>.md` or specify edits."* STOP and wait.
3. **Write & Register (only after `ok`)**:
   * Generate `.agents/agents/agt-<agent-name>.md` using the thin contract template in `00_Resources/howto-creating-subagents.md` (metadata in body, minimal frontmatter, relative links only, `[ASK]` gates on all external writes).
   * Add the agent to the `Sub-Agents` table in the area's `AGENTS.md` (if present).
   * Log in `logs/YYYY-MM-DD.log`: `YYYY-MM-DD HH:MM:SS | INFO | SESSION | plan: agent created .agents/agents/agt-<agent-name>.md`.

---

#### Edge Cases

| Situation | Behavior |
| :--- | :--- |
| Trivial request | Phase 1: no plan, suggest an Inbox task text, stop |
| Request too big (> 12 steps) | Propose splitting or creating a project, do not write a huge plan |
| Area ambiguous | Ask in Phase 2, never guess |
| Plan with the same slug exists | Phase 0 step 6: `revise`, new `-2`, or stop |
| Francesco answers `ok` to Phase 2 | Defaults become labelled `Assumptions` |
| Missing `TaskBoard.md` | Skip Phase 5 task creation, say so, plan still valid |
| Missing `02_outputs/[area]/` folder | Create the output folder only (staging folder) and mention it in the final message |
| Log write fails | Stop the step, report it, do not continue silently |
| Run interrupted | Draft file exists with `status: draft`; re-run detects it |
| Francesco asks to "just do it" mid-plan | Stop, confirm plan status; execution happens in a separate instruction |
