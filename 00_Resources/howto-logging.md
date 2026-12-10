# Logging Standard — JARVIS (`00_Resources/howto-logging.md`)

Definisce il formato, i livelli, le destinazioni e le regole di governance per i log tecnici di JARVIS.

## 1. Daily Log (`logs/YYYY-MM-DD.log`)

### 1.1 Scopo e Regola Append-Only

- Traccia tecnica greppabile per singola giornata: piano giornaliero (`PLAN`), attività (`ACTIVITY`), chiusura di fine giornata (`EOD-*`), eventi di sessione (`SESSION`) ed errori (`ERROR-EVENT`).
- **Append-only**: le righe esistenti non vengono mai modificate o cancellate. Se un file di log giornaliero non esiste all'avvio, viene creato vuoto senza inventare eventi passati.

### 1.2 Regola Anti-Rumore (Signal over Noise)

Per mantenere `logs/YYYY-MM-DD.log` leggibile e veloce da parsare per `/weekly-review` e `/monthly-summary`:

- **Nessun log per operazioni read-only** (`/consultation`, `/plan` prima dell'approvazione, letture di contesto, `/audit` in sola lettura).
- **Log di batch per `/daily-sync`**: durante `/daily-sync`, registra un'unica riga riepilogativa di batch (`sync: batch completed ...`) invece di una riga per ogni singolo task, nota, risorsa o riga di `MEMORY.md` elaborata. Fa eccezione `sync: meeting processed ...`, che funge da ledger di stato per evitare di riprocessare lo stesso verbale.
- **Area `log.md` solo per conoscenza e query**: `[area]/log.md` registra esclusivamente `ingest`, `query` (se rilevante/salvata nella Wiki) e `lint` d'area. Non duplicare qui gli eventi ordinari di `/daily-sync` o task.

### 1.3 Formato Riga

```text
YYYY-MM-DD HH:MM:SS | <LEVEL> | <TYPE> | <MESSAGE>
```

- `<LEVEL>`: `INFO` | `WARNING` | `ERROR`
- `<TYPE>`: `PLAN` | `ACTIVITY` | `EOD-DONE` | `EOD-CARRYOVER` | `EOD-BLOCKER` | `SESSION` | `ERROR-EVENT`

### 1.4 Catalogue of Lines

Stringhe canoniche emesse dai comandi (`<...>` indica segnaposto):

| Type / Level | Message | Written by |
| :--- | :--- | :--- |
| `PLAN / INFO` | `1) [ref] text; 2) [ref] text; ...` (singola riga, elementi numerati e separati da `;`. Se presenti più righe nello stesso giorno, **l'ultima vince**) | `/daily-start` |
| `ACTIVITY / INFO` | `name="<activity name>" area=<slug> category=<cat> duration=<dur> problems=<notes>` (`name` opzionale e virgolettato in testa; `problems` ultimo campo fino a fine riga, `none` se vuoto) | `/daily-sync` |
| `EOD-DONE / INFO` | `<description>` | `/daily-end` |
| `EOD-CARRYOVER / INFO` | `<description>` | `/daily-end` |
| `EOD-BLOCKER / INFO` | `<description>` | `/daily-end` |
| `SESSION / INFO` | `Moved task <name>: inbox -> <section>` | `/daily-start` |
| `SESSION / INFO` | `Task unblocked: <name>` | `/daily-start` |
| `SESSION / INFO` | `Cleared task: <task line> / why: <why> / outcomes: <outcomes>` | `/daily-start` |
| `SESSION / WARNING` | `WIP limit exceeded, kept: <task names>` | `/daily-start` |
| `SESSION / INFO` | `Completed task: <task-name>` | `/daily-end` |
| `SESSION / INFO` | `EOD closed: done=<n> carryover=<n> blockers=<n> time=<total or partial> tasks_moved=<n> tasks_created=<n>` | `/daily-end` |
| `SESSION / INFO` | `sync: meeting processed file=<filename> actions=<n> tasks_created=<n>` | `/daily-sync` |
| `SESSION / INFO` | `sync: batch completed tasks=<n> memory=<n> resources=<n> notes=<n> scratchpad_processed=<n> dropped=<n> left=<n>` | `/daily-sync` |
| `SESSION / INFO` | `compile: moved <old-path> -> <new-path>` | `/compile` |
| `SESSION / INFO` | `compile: wiki created=<n> updated=<n> sources_moved=<n> left_in_inbox=<n>` | `/compile` |
| `SESSION / INFO` | `audit: scope=<scope> critical=<n> high=<n> medium=<n> low=<n> fixed=<n>` | `/audit` |
| `SESSION / INFO` | `weekly-review: generated <relative-path> week=<YYYY-Www> partial=<true\|false> tracked_time=<total or partial>` | `/weekly-review` |
| `SESSION / INFO` | `plan: generated <relative-path> ref=<ref> steps=<n>` | `/plan` |
| `SESSION / INFO` | `plan: approved <relative-path>` | `/plan` |
| `SESSION / INFO` | `plan: tasks created=<n> from <relative-path>` | `/plan` |
| `SESSION / INFO` | `plan: abandoned <relative-path>` | `/plan` |
| `SESSION / INFO` | `plan: generated <relative-path> ref=<ref> steps=<n> new_agents_proposed=<n>` | `/plan --decompose` |
| `SESSION / INFO` | `plan: agent created <relative-path>` | `/plan agent` |
| `SESSION / INFO` | `skills: created <relative-path> plugin=<plugin | standalone>` | Skill / Plugin ops |
| `SESSION / INFO` | `skills: updated <relative-path> plugin=<plugin | standalone>` | Skill / Plugin ops |
| `SESSION / INFO` | `skills: moved <old-path> -> <new-path> plugin=<plugin | standalone>` | Skill / Plugin ops |
| `SESSION / INFO` | `skills: removed <relative-path> plugin=<plugin | standalone>` | Skill / Plugin ops |
| `SESSION / INFO` | `plugins: created\|updated\|renamed\|removed <relative-path>` | Skill / Plugin ops |
| `SESSION / INFO` | `plugins: index synced <relative-path> changes=<n>` | Skill / Plugin ops |
| `SESSION / INFO` | `Created meeting note: 01_inputs/YYYY-MM-DD-meeting-<title-slug>.md` | `/meeting-new` |
| `SESSION / INFO` | `defend-bloat: scanned=<n> findings=<n> ledger_updated=<n>` | `/defend-bloat` |
| `ERROR-EVENT / ERROR` | `<command>: <what failed> <path or id>` | Qualsiasi comando |

### 1.5 Esempio di Daily Log

```text
2026-10-01 08:42:10 | INFO | SESSION | Moved task Update CV: inbox -> 🚨 Urgenti
2026-10-01 08:44:31 | INFO | PLAN | 1) [career] Update CV; 2) [moda-content] Draft newsletter intro; 3) [fisco] Collect 730 documents
2026-10-01 11:20:05 | INFO | ACTIVITY | name="CV rewrite" area=career category=deep-work duration=1h30m problems=none
2026-10-01 12:05:44 | INFO | SESSION | sync: batch completed tasks=1 memory=0 resources=0 notes=0 scratchpad_processed=1 dropped=0 left=0
2026-10-01 18:10:02 | INFO | EOD-DONE | CV rewritten and sent for review
2026-10-01 18:10:03 | INFO | EOD-CARRYOVER | Newsletter intro draft
2026-10-01 18:10:04 | INFO | EOD-BLOCKER | Waiting for accountant's reply on 2025 deductions
2026-10-01 18:10:20 | INFO | SESSION | Completed task: Update CV
2026-10-01 18:10:21 | INFO | SESSION | EOD closed: done=1 carryover=1 blockers=1 time=1h30m tasks_moved=1 tasks_created=0
```

## 2. Area & Root Knowledge Log (`log.md`)

### 2.1 Formato Voci

Le voci vengono **appese in fondo** al file `[area]/log.md` (o `04_Wiki/log.md` per il log globale della Wiki) usando i seguenti schemi:

```markdown
## [YYYY-MM-DD] ingest | <Source title>
- Pagine toccate: <wikilinks of created/updated articles>
- Key takeaway: <one or two sentences>
- Source moved to: <relative-path>

## [YYYY-MM-DD] query | <Question asked>
- Filed to: <relative-path of the Wiki article>   (or: not filed, exploratory query)

## [YYYY-MM-DD] lint | Health check
- Scope: full | standard | area:<slug>
- Findings: Critical=<n> High=<n> Medium=<n> Low=<n>
- Fixed: <IDs or none>
- Open: <IDs left open>
- Semantic checked: <n> remaining=<n> - Semantic through: YYYY-MM-DD
```

## 3. Governance & Modifiche allo Standard

1. Aggiorna prima questo file (`00_Resources/howto-logging.md`).
2. Allinea il comando che emette la riga e successivamente i comandi che la leggono (`daily-end.md`, `weekly-review.md`, `monthly-summary.md`, `audit.md`).
3. Non modificare la semantica o il formato di una riga di stato senza aggiornare contestualmente i rispettivi lettori.
