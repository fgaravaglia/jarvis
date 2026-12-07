# Command: /consultation

## Objective
Query the centralized Knowledge Graph (`04_Wiki/`) to answer complex questions, synthesize cross-area knowledge, support strategic decisions, and identify knowledge gaps.

> **Guardrails**: Inherits all global invariants from `AGENTS.md` (`Shared Command & Agent Guardrails`: read-only preflight, blocking `[ASK]` gates, relative kebab-case paths, bidirectional Wiki links, append-only logs, epistemic rigor).

---

## Operating Protocol

1. **Domain & Area Identification**:
   - Use the Routing Map in `AGENTS.md` to identify the relevant area and load its specific behavioral context.
   - Consult `04_Wiki/index.md` and the area dashboard in `04_Wiki/dashboards/[area-name].md`.

2. **Knowledge Search & Navigation**:
   - If scoped to a specific area/project, start from its dashboard (`04_Wiki/dashboards/[area-name].md`).
   - Otherwise, perform a cross-wiki search across:
     - `04_Wiki/entities/` (people, vendors, tools, systems, organizations: *"Who/What is X"*).
     - `04_Wiki/concepts/` (patterns, methodologies, rules: *"How does Y work"* or *"Why do we do Z"*).
     - `04_Wiki/syntheses/` (comparative analyses, trade-offs, decisions: *"Compare A and B"*).
     - `04_Wiki/sources/` (distilled articles, books, videos, podcasts, talks: *"What did source S say about X"*).
   - Check the area's `MEMORY.md` to integrate recent transient facts not yet compiled into the Wiki.

3. **Structured Synthesis**:
   - Synthesize objective facts (Entities), underlying reasoning (Concepts), and historical decisions (Syntheses).
   - Maintain a concise, decision-oriented style aligned with `00_Resources/BEHAVIOUR.md`.

4. **Punctual Citations**:
   - Always reference source articles with `[[wikilinks]]`.

5. **Knowledge Gap Identification**:
   - Explicitly highlight missing data, uncaptured entities, or unresolved stubs (`[[missing-concept]]`).
   - Suggest which new Wiki articles should be created to close the gap.

6. **Knowledge Compounding & Persistence (Synthesis Promotion)**:
   - Evaluate whether the response produces durable, reusable insight across multiple Wiki nodes (e.g., a comparative evaluation, architectural trade-off, strategic decision, or cross-source synthesis).
   - **If purely factual or exploratory**: deliver the answer in chat and log `not filed, exploratory query` in `[area]/log.md`. Do NOT propose creating a Wiki page for simple lookups.
   - **If high-value compounding knowledge**:
     1. Check `04_Wiki/syntheses/` first to see if an existing synthesis covers the same topic (prefer updating over creating a near-duplicate).
     2. Propose the exact target path (`04_Wiki/syntheses/<kebab-case-slug>.md` or existing article path), frontmatter tags (`areas:`, `projects:`), and source articles to backlink.
     3. **[ASK] (Blocking)**: *"Would you like me to promote this synthesis to `04_Wiki/syntheses/<slug>.md` (or update `[[existing-synthesis]]`) and add backlinks to the cited articles? (yes / edit / no)"* — STOP and wait for confirmation.
     4. **On approval**:
        - Create or update the article in `04_Wiki/syntheses/` strictly following `03_templates/synthesis-template.md` and valid YAML frontmatter (`type: synthesis`, `areas`, `projects`, `aliases`, `created`, `updated`).
        - Add bidirectional backlinks (`[[<slug>]]`) in the Relations section of every cited Wiki article (`entities/`, `concepts/`, `sources/`, `syntheses/`).
        - Do NOT edit `04_Wiki/index.md` or `04_Wiki/dashboards/*.md` manually (they will sync on the next `/compile` or `/audit`).
        - Append the query record to the primary area's `[area]/log.md`:

          ```markdown
          ## [YYYY-MM-DD] query | <Question asked>
          - Filed to: 04_Wiki/syntheses/<slug>.md
          ```

