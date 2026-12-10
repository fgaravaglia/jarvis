### 📂 Knowledge Graph (Centralized Wiki — 04_Wiki/)
One Wiki for the whole workspace. Areas and projects are metadata (tags in frontmatter), not subfolders:
* **04_Wiki/index.md**: global index linking to all area dashboards. Projects are linked from area dashboards.
* **04_Wiki/entities/**: atomic elements (people, tools, vendors, systems, organizations). Template: `03_templates/entity-template.md`.
* **04_Wiki/concepts/**: abstract knowledge (methodologies, architectural patterns, rules). Created on demand when the first concept article is compiled. Template: `03_templates/concept-template.md`.
* **04_Wiki/syntheses/**: aggregated knowledge (comparisons, strategic decisions, trade-offs). Template: `03_templates/synthesis-template.md`.
* **04_Wiki/sources/**: external knowledge sources (articles, books, videos, podcasts, talks). Created on demand when the first source article is compiled. Template: `03_templates/source-template.md`.
* **04_Wiki/dashboards/[name].md**: filtered views per Area or Project.

#### Wiki Frontmatter & Editorial Principles
Every Wiki article MUST declare frontmatter:
```yaml
---
type: entity # entity | concept | synthesis | source
areas: [area-slug]
projects: [project-slug]
aliases: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

* **People Promotion Rule:** Create an entity page in 04_Wiki/entities/ (entity_type: person) when a person has a recurring professional role, strategic relevance, or appears across multiple meetings/sources. Keep transient status, pending follow-ups, and open threads in [area]/MEMORY.md.
* **Multimedia Sources Rule:** Articles, books, videos, podcasts, and talks with reusable insights are compiled into 04_Wiki/sources/ using source_type metadata (article | book | video | podcast | talk), linking authors to 04_Wiki/entities/ and ideas to 04_Wiki/concepts/.
* **Compounding Syntheses Rule**: Articles in `04_Wiki/syntheses/` (`type: synthesis`) are created either by `/compile` (when distilling external comparisons/decisions from `01_inputs/`) or by `/consultation` (when Francesco approves promoting a cross-node synthesis generated from existing Wiki articles).s
* **Wikilinks**: link related articles with `[[wikilinks]]`. Use `[[stub-name]]` for missing concepts.
* **Bi-directional Linking (MANDATORY)**: when Article A links to Article B, update Article B with a backlink to A.
* **Anti-Duplication**: search the entire `04_Wiki/` before creating. Prefer updating and multi-tagging an existing article over creating near-duplicates.
* **Derived Dashboards & Index**: `04_Wiki/index.md` and `04_Wiki/dashboards/[name].md` are generated views, not primary sources. Do not touch them when editing a single wiki article; let `/compile` or `/audit` rebuild/sync them in batch.
