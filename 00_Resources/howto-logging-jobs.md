# 📝 HOWTO: Sub-Agent Job & Queue Logging (`logs/jobs.jsonl`)

Single source of truth for the JSON Lines log written by sub-agents (`.agents/agents/agt-*.md`) and the Agent OS Queue.

- **Scope:** Sub-agent execution runs and queued requests only.
- **Separation rule:** Never mix JSONL lines into the daily log (`logs/YYYY-MM-DD.log`), and never write human daily audit entries into `logs/jobs.jsonl`.

---

## 1. Core Principles

1. **Append-only, single-line JSON:** One valid JSON object per line, UTF-8 encoding. Never edit, overwrite, or delete existing lines. State changes or corrections are always new lines appended at the end.
2. **Unified stream (`req` + `run`):** Queue lifecycle (`pending_approval`, `approved`, `rejected`) and execution lifecycle (`started`, `ask`, `finished`, `failed`, `skipped`) live in the same file (`logs/jobs.jsonl`).
3. **Minimal mandatory fields:** Because LLM agents append lines directly, required fields are kept to the bare minimum to prevent syntax or schema failures.
4. **No system duplication:** The agent's runtime (`system`: `antigravity`, `codex`, etc.) lives in the agent's `## Metadata` (`DC-1`) and must not be repeated in log lines.
5. **Tolerant readers:** Parsers ignore unknown fields, tolerate `CRLF`/`LF`, and skip malformed JSON lines (counting them as warnings without crashing).

---

## 2. Schema Definition

### 2.1 Required Fields (Every Line)

| Field | Type / Format | Description |
| :--- | :--- | :--- |
| `ts` | String (ISO 8601 + offset) | Event timestamp with local timezone offset, e.g. `2026-11-30T20:45:00+01:00`. |
| `agent` | String | Exact `id` from the agent's `## Metadata` (kebab-case, e.g. `agt-moda-idea-scout`). |
| `event` | Enum | Transition state: `pending_approval`, `approved`, `rejected`, `started`, `ask`, `finished`, `failed`, `skipped`. |

> **Correlation rule:** Every line MUST include at least `req` or `run` (or both when a queued request is executed).

### 2.2 Optional & Conditional Fields

| Field | Type / Format | When to use | Description |
| :--- | :--- | :--- | :--- |
| `req` | String | Queue events & queued runs | Unique request ID (`req-YYYYMMDD-NNN`). Required on `pending_approval`, `approved`, `rejected`, and propagated on `started`/`ask`/`finished`/`failed` when executing a queued request. |
| `run` | String | Execution events | Unique execution attempt ID (`<agent-id>-<YYYYMMDD>-<HHMM>`). Required on `started`, `ask`, `finished`, `failed`, `skipped`. |
| `prompt` | String | `pending_approval` | Short instruction or task title for the queued request. |
| `scheduled_at` | String (ISO 8601) | `pending_approval` (Phase 2) | Target execution timestamp for scheduled items. |
| `trigger` | Enum | `started` | One of: `manual` (default in MVP), `scheduled`, `data`, `ping`. |
| `summary` | String | `ask`, `finished` | One-sentence outcome or approval request (max ~200 characters, no line breaks). |
| `outputs` | Array of strings | `finished` | Relative paths from Vault root of generated files (e.g. `["02_outputs/moda-content/..."]`). |
| `error` | String | `failed`, `rejected` | Concise reason for failure or rejection. |
| `usage` | Object | Terminal events (`finished`, `failed`) | Resource consumption object. Contains any of: `units` (number), `cost_eur` (number), `provider` (string), `model` (string), `tokens_in` (int), `tokens_out` (int). |

---

## 3. State Machine & Derivation Rules

### 3.1 Lifecycle Flows

**A. Queued Execution (Manual Pull)**

1. **Queue creation (Owner / Dashboard):** Appends `event: "pending_approval"` with `req` and `prompt`.
2. **Human gate (Owner / Dashboard):** Appends `event: "approved"` (or `event: "rejected"` with optional `error`) referencing the same `req`.
3. **Pull & Start (Sub-agent at session start):** Reads `logs/jobs.jsonl`, finds records for its `agent` id whose latest state for `req` is `approved`, and appends `event: "started"` carrying **both** `req` and a newly generated `run`.
4. **In-run gate (Sub-agent, if needed):** Appends `event: "ask"` with `run` (and `req` if queued) when stopping for human approval, then resumes or closes.
5. **Completion (Sub-agent):** Appends `event: "finished"` (or `event: "failed"`) with `run`, `summary`, `outputs`, and `usage`.

**B. Direct Execution (Prompted in Chat, No Queue)**

1. **Start (Sub-agent):** Generates `run` (`<agent-id>-<YYYYMMDD>-<HHMM>`) and appends `event: "started"` (omitting `req`).
2. **Completion (Sub-agent):** Appends `event: "finished"` or `event: "failed"` with the same `run`.

### 3.2 Status Derivation (Read-Time)

The latest chronological event for a given `req` (or `run` if unqueued) defines its current status:

- `pending_approval` $\rightarrow$ **Pending Approval** (shown in Queue)
- `approved` $\rightarrow$ **Ready for Pull** (shown in Queue)
- `rejected` $\rightarrow$ **Rejected** (closed)
- `started` $\rightarrow$ **Running**
- `ask` $\rightarrow$ **Waiting for Owner**
- `finished` $\rightarrow$ **Done**
- `failed` $\rightarrow$ **Failed**
- `skipped` $\rightarrow$ **Skipped**

### 3.3 Stalled Runs & Re-Queue Rule

- **Stalled detection:** If a `run` has `started` or `ask` as its last event and no closing event within **4 hours** (`stalled_threshold_hours = 4`), readers display it as **Stalled** (derived state; never rewrite the file).
- **Recovery:** If a stalled run belonged to a `req`, the owner can re-queue it by appending a new `event: "approved"` line with the same `req`. When pulled again, the agent generates a new `run` ID.

### 3.4 Quota & Cost Calculation Rules

- **Deduplication by `run`:** Only the terminal event (`finished` or `failed`) should emit `usage`. If multiple events in the same `run` carry `usage`, readers take only the last one to prevent double counting.
- **Quota (`quota_limit` / `quota_window`):** Sum of `usage.units` across runs within the agent's window. If `usage.units` is omitted on a completed run, count it as `1` unit.
- **API Cost (`budget_eur_month`):** Sum of `usage.cost_eur` across runs in the current calendar month.

---

## 4. Examples (`logs/jobs.jsonl`)

```jsonl
{"ts":"2026-11-30T09:15:00+01:00","agent":"agt-moda-idea-scout","req":"req-20261130-001","event":"pending_approval","prompt":"Scout 7 newsletter ideas on Agentic Architectures"}
{"ts":"2026-11-30T09:20:00+01:00","agent":"agt-moda-idea-scout","req":"req-20261130-001","event":"approved"}
{"ts":"2026-11-30T10:02:00+01:00","agent":"agt-moda-idea-scout","req":"req-20261130-001","run":"agt-moda-idea-scout-20261130-1002","event":"started","trigger":"manual"}
{"ts":"2026-11-30T10:06:35+01:00","agent":"agt-moda-idea-scout","req":"req-20261130-001","run":"agt-moda-idea-scout-20261130-1002","event":"finished","summary":"7 ideas scored and saved","outputs":["02_outputs/moda-content/newsletter-ideas/2026-11-30-ideas.md"],"usage":{"units":1}}
{"ts":"2026-11-30T11:30:00+01:00","agent":"agt-podcast-asset-generator","run":"agt-podcast-asset-generator-20261130-1130","event":"started","trigger":"manual"}
{"ts":"2026-11-30T11:31:12+01:00","agent":"agt-podcast-asset-generator","run":"agt-podcast-asset-generator-20261130-1130","event":"ask","summary":"Approve 2 episodes from Notion Content DB"}
```

---

## 5. Agent Contract & Fallback Script Rule

### 5.1 Standard `## Logging` Section for `agt-*.md`

Every sub-agent file in `.agents/agents/agt-*.md` must reference this standard in its `## Logging` section:

```markdown
## Logging
- Appends execution and queue events to `logs/jobs.jsonl` following `00_Resources/howto-logging-jobs.md` (never `logs/YYYY-MM-DD.log`).
- At session start, checks `logs/jobs.jsonl` for requests matching its `id` whose latest state is `approved`, and processes them sequentially.
```

### 5.2 MVP No-Script Rule & Windows Fallback

- **MVP default:** Agents append JSONL lines directly using their file-write tools (no shell dependency required in frontmatter).
- **Formatting checklist for LLM writers:**
  - Always write a single physical line (no pretty-printed multi-line JSON).
  - Escape double quotes inside `prompt`, `summary`, or `error` (`\"`).
  - Use relative paths only in `outputs` (never `C:\...`).
- **Fallback trigger:** If malformed JSON lines exceed **5%** over a 2-week review, introduce a Windows PowerShell helper `.agents/scripts/write-job-log.ps1` to stamp `ts`, build valid single-line JSON, and append safely to `logs/jobs.jsonl`.
