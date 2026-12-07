# Sketch ASCII — Layout complessi (canvas esteso)

Per i layout con **più elementi strutturati** (dati, griglie, flussi, gerarchie) lo sketch standard 60×15 è troppo povero. Questi layout usano un **canvas esteso 72×20** (70 colonne interne × 18 righe), sempre 16:9.

## Quando usare il canvas esteso

Layout **08, 09, 10, 11, 12, 14, 15, 16, 17, 18, 19** → canvas esteso 72×20 con i template qui sotto.
Layout **01-07 e 13** → canvas standard 60×15 (vedi `ascii-sketch-guide.md`).

## Livello di dettaglio minimo (obbligatorio)

Ogni sketch complesso deve mostrare **tutti** questi elementi, con dati reali della presentazione:

| Layout | Elementi obbligatori nello sketch |
| -------- | ----------------------------------- |
| 08 Dashboard | titolo + sottotitolo con fonte · 3-4 KPI (valore, label, delta) · mini-grafico con assi · box insight |
| 09 Trend | assi con unità · serie dati con punti · tratteggio per proiezioni · box insight (CAGR/variazione) · legenda |
| 10 Builder | 3-5 step con icona, titolo, descrizione · frecce · output e owner per step · durata |
| 11 Comparison | criteri (4-6) in righe · scoring con ●○ · colonna raccomandata marcata · riga "quando sceglierla" |
| 12 GANTT | mesi/trimestri in header · barre per fase · stato (pieno/a rischio/post) · milestone con nome · legenda |
| 14 Business Case | 3 numeri chiave (investimento, risparmio, ROI) · breakdown costi con barre e % · curva break-even con punto di incrocio |
| 15 Risk Matrix | 4 quadranti con rischi etichettati (R1…) · assi Impatto/Probabilità · tabella rischio/owner/azione · legenda colori |
| 16 Stack | 4-5 layer con componenti reali · tecnologie a lato · frecce sync/async · gradiente colore |
| 17 Decision Tree | 2-3 livelli di domande ◇ · rami Sì/No · esiti ▣ con costo e rischio · esito raccomandato marcato |
| 18 Maturity | 4 livelli a gradini con nome e descrizione · marker OGGI · marker TARGET · gap quantificato |
| 19 Exec Summary | 5 sezioni (Situation, Recommendation, Impact, Timeline, Decision Required) · numeri chiave · Decision Required evidenziata a blocco pieno |

## Regole specifiche

- **Dati reali, mai "XX"**: se il dato manca usa un valore plausibile + `[da validare]`.
- **Allineamento**: tutte le righe a 72 caratteri esatti. Controlla le barre `│` interne prima di consegnare.
- **Grafici**: usa `●` per i punti, `╱ ╲ ─` per le linee, `· · ·` per le proiezioni, `█ ░ ▓ ▒` per le barre.
- **Scoring**: usa `●●●`/`●●○`/`●○○` invece di ✓/✗ (larghezza dei simboli prevedibile).
- **Densità**: anche nel canvas esteso, la slide reale deve restare entro 6 bullet / 50 parole. Lo sketch mostra la **struttura**, non obbliga a riempire tutto lo spazio: se non ci stanno gli elementi obbligatori, spezza la slide in due.
- **Niente emoji**; evita simboli ambigui (★ ✓ ✗ ❌). Ammessi: `◆ ◇ ▣ ◎ ● ○ ▲ ▼ ▶ ⇢ █ ░ ▒ ▓ ╱ ╲ ─ │ ┌ ┐ └ ┘ ├ ┤ ┬ ┴ ┼`.
- Nota di lettura: su schermi stretti (mobile) il blocco di codice scorre in orizzontale. È normale.

---

# Template

## Layout 08: The Dashboard

**Quando:** KPI review, snapshot, metriche multiple (max 4 KPI)

```
┌──────────────────────────────────────────────────────────────────────┐
│ Il time-to-market è sceso del 35% in 12 mesi                         │
│ KPI 2025 vs 2024 · Fonte: [da validare]                              │
│                                                                      │
│ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐  │
│ │    -35%      │ │   99.95%     │ │     +12      │ │    €1.2M     │  │
│ │  Lead time   │ │   Uptime     │ │ Release/mese │ │ Costi evitati│  │
│ │  ▼ vs 2024   │ │  ▲ vs 2024   │ │  ▲ vs 2024   │ │  ▲ vs 2024   │  │
│ └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘  │
│                                                                      │
│ Lead time (giorni)                    ┌─ Insight ─────────────────┐  │
│ 40 ┤ ●                                │ Il calo arriva dopo la    │  │
│ 30 ┤    ╲●                            │ pipeline CI/CD (Q2):      │  │
│ 20 ┤       ╲●___●                     │ non dai nuovi tool, dal   │  │
│ 10 ┤                                  │ processo.                 │  │
│    └────Q1───Q2───Q3───Q4             └───────────────────────────┘  │
│                                                                      │
│                                                                      │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

## Layout 09: The Trend

**Quando:** Evoluzione temporale, performance, proiezioni

```
┌──────────────────────────────────────────────────────────────────────┐
│ Il fatturato digitale quadruplica in 3 anni                          │
│ Ricavi canali digitali, €M · Fonte: [da validare]                    │
│                                                                      │
│ €M                                                                   │
│ 12 ┤                                               ┌─ Insight ────┐  │
│ 10 ┤                                        ····○  │ CAGR +59%    │  │
│  8 ┤                              ────●·····       │ 2022 → 2025  │  │
│  6 ┤                    ────●────╱                 │ 2026 = stima │  │
│  4 ┤          ────●────╱                           │ (tratteggio) │  │
│  2 ┤    ●────╱                                     └──────────────┘  │
│  0 ┼────┬─────────┬─────────┬─────────┬─────────┬─                   │
│        2022      2023      2024      2025  2026(p)                   │
│                                                                      │
│ ●─── dato consuntivo     ○· · · stima / proiezione                   │
│                                                                      │
│                                                                      │
│                                                                      │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

## Layout 10: The Builder

**Quando:** Workflow step-by-step, how-it-works (max 5 step)

```
┌──────────────────────────────────────────────────────────────────────┐
│ Dal requisito al rilascio in 4 passaggi, senza handoff               │
│ Il nostro flusso di delivery                                         │
│                                                                      │
│  ┌─────────┐      ┌─────────┐      ┌─────────┐      ┌─────────┐      │
│  │ [ICON]  │      │ [ICON]  │      │ [ICON]  │      │ [ICON]  │      │
│  │    1    │ ───▶ │    2    │ ───▶ │    3    │ ───▶ │    4    │      │
│  └─────────┘      └─────────┘      └─────────┘      └─────────┘      │
│   Discovery        Design           Build            Release         │
│   ─────────        ─────────        ─────────        ─────────       │
│   Interviste e     Architettura     Sprint da        Deploy          │
│   vincoli          e ADR            2 settimane      graduale        │
│                                                                      │
│   Output:          Output:          Output:          Output:         │
│   Backlog          ADR firmati      Incrementi       Go-live         │
│   Owner: PO        Owner: EA        Owner: Team      Owner: SRE      │
│                                                                      │
│   Durata: 2 sett.  3 sett.          12 sett.         1 sett.         │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

## Layout 11: The Comparison

**Quando:** Trade-off tecnici, A vs B, before/after

```
┌──────────────────────────────────────────────────────────────────────┐
│ Parti dal monolite modulare: i microservizi vengono dopo             │
│ Monolite modulare vs Microservizi · team di 6 persone                │
│                                                                      │
│ Criterio          │ MONOLITE MODULARE         │ MICROSERVIZI         │
│                   │ [ RACCOMANDATO ]          │                      │
│ ──────────────────┼───────────────────────────┼────────────────────  │
│ Time-to-market    │ ●●●  rapido               │ ●○○  setup lungo     │
│ Complessità ops   │ ●●●  bassa                │ ●○○  alta (K8s)      │
│ Scalabilità       │ ●●○  verticale            │ ●●●  granulare       │
│ Autonomia team    │ ●○○  un solo codebase     │ ●●●  team autonomi   │
│ Costo anno 1      │ €120k                     │ €310k                │
│ ──────────────────┼───────────────────────────┼────────────────────  │
│ Quando sceglierlo │ team < 10, dominio        │ team > 15, scale     │
│                   │ ancora in evoluzione      │ indipendenti         │
│                                                                      │
│ ●●● = migliore · ●○○ = peggiore                                      │
│                                                                      │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

## Layout 12: The GANTT

**Quando:** Timeline di progetto, roadmap con milestone, status review

```
┌──────────────────────────────────────────────────────────────────────┐
│ Go-live a Q3, hypercare chiusa entro dicembre                        │
│ Roadmap 2026 · 5 fasi, 4 milestone                                   │
│                                                                      │
│               Q1          Q2          Q3          Q4                 │
│               J   F   M   A   M   J   J   A   S   O   N   D          │
│ Discovery     ███████                                                │
│ Design                ███████████                                    │
│ Build                         ███████████████████                    │
│ Migrazione                                ░░░░░░░░░░░                │
│ Hypercare                                         ▓▓▓▓▓▓▓▓▓▓▓        │
│ ─────────────────────────────────────────────────────────────        │
│ Milestone             ◆M1     ◆M2             ◆M3         ◆M4        │
│                       Kickoff Design OK       Go-live     Chiusura   │
│                                                                      │
│ █ pianificato  ░ a rischio  ▓ post go-live  ◆ milestone              │
│                                                                      │
│                                                                      │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

## Layout 14: The Business Case

**Quando:** Approvazione budget, ROI, investment pitch

```
┌──────────────────────────────────────────────────────────────────────┐
│ Con €1.8M recuperiamo l'investimento in 14 mesi                      │
│ Business case migrazione cloud · orizzonte 36 mesi                   │
│                                                                      │
│ ┌────────────────┐  ┌────────────────┐  ┌────────────────┐           │
│ │  INVESTIMENTO  │  │ RISPARMIO/ANNO │  │      ROI       │           │
│ │     €1.8M      │  │     €1.5M      │  │      150%      │           │
│ └────────────────┘  └────────────────┘  └────────────────┘           │
│                                                                      │
│ Breakdown costi (€M)                  Break-even cumulato            │
│ Licenze     ████████░░░░ 40% 0.72                     ╱      risp.   │
│ Migrazione  ██████░░░░░░ 33% 0.60     - - - - - - -◆- - - -  inv.    │
│ Formazione  ███░░░░░░░░░ 17% 0.30               ╱                    │
│ Contingenza ██░░░░░░░░░░ 10% 0.18            ╱                       │
│                                       ─┬─────┬─────┬─────┬──         │
│ Totale investimento      €1.80M        0     7     14    21  mesi    │
│                                                                      │
│ ◆ = break-even al mese 14                                            │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

## Layout 15: The Risk Matrix

**Quando:** Risk assessment, decision gate, prioritizzazione rischi

```
┌──────────────────────────────────────────────────────────────────────┐
│ 2 rischi su 4 richiedono mitigazione prima del go-live               │
│ Valutazione rischi progetto · aggiornata a [data]                    │
│                                                                      │
│ IMPATTO                                                              │
│  Alto  │▒▒▒▒▒▒▒▒▒▒▒▒▒│▓▓▓▓▓▓▓▓▓▓▓▓▓▓│     Rischio       Own  Azione  │
│        │     (R3)    │     (R1)     │  R1 Breach dati   CISO Pentest │
│        │   Lock-in   │ Breach dati  │  R2 Delay vendor  PMO  Penali  │
│        ├─────────────┼──────────────┤  R3 Lock-in cloud CTO  Exit    │
│  Basso │░░░░░░░░░░░░░│▒▒▒▒▒▒▒▒▒▒▒▒▒▒│  R4 Turnover team HR   Backup  │
│        │     (R4)    │     (R2)     │  Colori brand:                 │
│        │   Turnover  │    Vendor    │  ▓ rosso    alto/alta          │
│        └─────────────┴──────────────┘  ▒ arancio  medio              │
│              Bassa          Alta       ░ verde    basso              │
│                PROBABILITÀ                                           │
│                                                                      │
│                                                                      │
│                                                                      │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

## Layout 16: The Stack

**Quando:** Architetture tecniche, layer applicativi

```
┌──────────────────────────────────────────────────────────────────────┐
│ Tre layer, un solo contratto: le API sono il confine                 │
│ Architettura target · flusso dati dall'alto verso il basso           │
│                                                                      │
│  ┌────────────────────────────────────────────────┐  Tecnologie      │
│  │ PRESENTATION   [Web App] [Mobile] [Partner]    │  React · Swift   │
│  ├────────────────────────────────────────────────┤                  │
│  │ API GATEWAY    Auth · Rate limit · Versioning  │  Kong · OAuth2   │
│  ├────────────────────────────────────────────────┤                  │
│  │ BUSINESS       [Ordini] [Pagamenti] [Catalogo] │  .NET 8          │
│  │ LOGIC          Domain model · Eventi           │                  │
│  ├────────────────────────────────────────────────┤                  │
│  │ DATA           [SQL] [Cache] [Event store]     │  PG · Redis      │
│  ├────────────────────────────────────────────────┤                  │
│  │ PLATFORM       Cloud · CI/CD · Osservabilità   │  AKS · Grafana   │
│  └────────────────────────────────────────────────┘                  │
│     ↓ chiamate sincrone (REST)    ⇢ eventi asincroni (bus)           │
│  Colore: gradiente brand chiaro → scuro dall'alto al basso           │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

## Layout 17: The Decision Tree

**Quando:** ADR, logica decisionale if/then

```
┌──────────────────────────────────────────────────────────────────────┐
│ Due domande, una sola architettura giusta per te                     │
│ ADR-007 · Scelta del pattern architetturale                          │
│                                                                      │
│                    ◇ Servono scale indipendenti?                     │
│                   ╱                              ╲                   │
│                 Sì                                No                 │
│                 ╱                                  ╲                 │
│   ◇ Team > 15 e DevOps maturo?              ▣ MONOLITE MODULARE      │
│        ╱                ╲                      Costo: €120k/anno     │
│      Sì                  No                    Rischio: basso        │
│      ╱                    ╲                    [ RACCOMANDATO ]      │
│ ▣ MICROSERVIZI      ▣ MODULAR MONOLITH                               │
│   Costo: €310k        + 1-2 servizi estratti                         │
│   Rischio: alto       Costo: €180k                                   │
│                       Rischio: medio                                 │
│                                                                      │
│ ◇ = domanda   ▣ = esito   Stato ADR: Proposto · Decisione: [data]    │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

## Layout 18: The Maturity Model

**Quando:** Trasformazione, roadmap di maturità, as-is → to-be

```
┌──────────────────────────────────────────────────────────────────────┐
│ Siamo al livello 2 di 4: il salto vero è arrivare a Defined          │
│ Maturità DevOps · stato attuale e target 2027                        │
│                                                                      │
│                                                  ┌────────────────┐  │
│                                                  │ LVL 4          │  │
│                                  ┌───────────────┤ OPTIMIZED      │  │
│                                  │ LVL 3         │ Auto-ottimizz. │  │
│                  ┌───────────────┤ DEFINED       │ ◎ TARGET 2027  │  │
│                  │ LVL 2         │ Standard org. │                │  │
│  ┌───────────────┤ MANAGED       │               │                │  │
│  │ LVL 1         │ ▼ OGGI        │               │                │  │
│  │ INITIAL       │ Per progetto  │               │                │  │
│  │ Ad hoc        │               │               │                │  │
│  └───────────────┴───────────────┴───────────────┴────────────────┘  │
│                                                                      │
│ Gap: 2 livelli · ~18 mesi · Azione chiave: standard di pipeline      │
│                                                                      │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

## Layout 19: The Executive Summary

**Quando:** Apertura C-level, board deck, risposta a RFP (leggibile in 60 secondi)

```
┌──────────────────────────────────────────────────────────────────────┐
│ Executive Summary                                                    │
│                                                                      │
│ SITUATION        Il 60% dei sistemi core ha >12 anni.                │
│                  1 incidente su 2 nasce da integrazioni manuali.     │
│ ──────────────────────────────────────────────────────────────────── │
│ RECOMMENDATION   Modernizzare 3 sistemi in 18 mesi,                  │
│                  approccio incrementale. Investimento: €1.8M.        │
│ ──────────────────────────────────────────────────────────────────── │
│ IMPACT           -35% lead time · -€1.5M costi/anno · ROI 150%       │
│ ──────────────────────────────────────────────────────────────────── │
│ TIMELINE         Kickoff gen 2027 · Go-live fase 1 lug 2027          │
│                                                                      │
│ ████████████████████████████████████████████████████████████████████ │
│ █ DECISION REQUIRED  Approvare oggi €1.8M e il team dedicato       █ │
│ ████████████████████████████████████████████████████████████████████ │
│                                                                      │
│                                                                      │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```
