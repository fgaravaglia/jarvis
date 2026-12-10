# Google Tasks — Integration & Management Conventions

Operational guidelines for JARVIS when interacting with Google Tasks (via MCP or API). This document defines the mapping between Vault areas and existing task lists, alongside title formatting standards and safety guardrails.

---

## 1. Strict Constraint on Lists (No Auto-Creation)

* **No autonomous list creation**: JARVIS **must never create new lists** in Google Tasks on its own initiative, even when a Vault area does not have a dedicated matching list.
* **Mandatory `[ASK]` gate**: A new list may be created exclusively upon Francesco's explicit request or after a blocking `[ASK]` confirmation.

---

## 2. Vault Areas $\rightarrow$ Existing Lists Mapping

Currently, there are four active and authorized lists in Google Tasks: **`Casa`**, **`Sartoria`**, **`Jarvis`**, **`Moda-Content`**.

Every task created by JARVIS must be routed to one of these lists according to the following mapping table:

| Vault Area / Project (Slug) | Target Google Tasks List | Routing Notes |
| :--- | :--- | :--- |
| `casa` | **Casa** | Utility bills, shared expenses, property records, household purchases. |
| `moda-content` | **Moda-Content** | Newsletter, podcast, LinkedIn, Substack, infographics, editorial calendar. |
| `sartoria` *(or related projects)* | **Sartoria** | Specific tasks related to tailoring/sartoria activities. |
| `jarvis` *(system/vault evolution)* | **Jarvis** | Technical tasks covering scripts, skills, plugins, workflows, and Vault maintenance. |
| **All other areas** | **Jarvis** *(Default Fallback)* | Having no dedicated list in Google Tasks, these route to the **Jarvis** list while keeping the area prefix in the title for visual filtering. *(Note: if a general list like `Personale` or `Generale` is added later, update this table accordingly).* |

---

## 3. Standard Title Format

By default, every task created by JARVIS in Google Tasks must strictly adhere to the following pattern:

```text
[<area>] <title> | <priority>
```

### Field Specifications

1. **`[<area>]`**:
   * Use the **exact slug** of the Vault area in `lowercase-kebab-case` enclosed in square brackets (e.g., `[casa]`, `[moda-content]`, `[fisco]`, `[career]`).
   * If the task belongs to an active project, use the parent area slug (or `<area>/<project>` only if explicitly requested) to ensure scanning consistency.
2. **`<title>`**:
   * Concise, actionable description (imperative or infinitive verb), free of internal `|` characters so the trailing separator parser does not break.
3. **`<priority>`**:
   * Aligned with the `TaskBoard.md` priority tiers in the Vault:
     * `High` (maps to `🚨 Urgenti`)
     * `Medium` (maps to `🟧 Media Priorità`)
     * `Low` (maps to `🟦 Bassa Priorità`)
   * *Default*: if priority is neither specified by Francesco nor inferred from an imminent deadline, default to `Medium`.

### Validated Examples

* `[casa] Pay electricity bill and split share | High`
* `[moda-content] Review newsletter draft on AI Governance | Medium`
* `[fisco] Collect medical expense receipts for 730 tax return | Low`
* `[jarvis] Update sync-plugin.bat script | Medium`

---

## 4. Additional Metadata (Notes & Due Dates)

* **Due Date**: If the task carries a `[due:: YYYY-MM-DD]` tag in the Vault, populate the native Google Tasks due date field. If no explicit date exists, leave it blank (never invent deadlines).
* **Notes (Description)**: Include relevant context in the task body/notes (`why:` / `outcomes:` from `TaskBoard.md` or relative link to the source file in the Vault), keeping the text concise.

---

## 5. Operational Guardrails & Safety

1. **`[ASK]` confirmation before writing**: In accordance with *Global Rule 3* of `AGENTS.md`, JARVIS must display the exact preview in chat (Target List, Formatted Title, Due Date) and wait for explicit approval before creating, updating, or completing any task in Google Tasks.
2. **Alignment with `00_Resources/conventions/index.md`**: Add a reference to this file (`howto-google-tasks.md`) in the external conventions index once saved in the Vault.
