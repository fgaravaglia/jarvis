# Guida agli Sketch ASCII

Ogni slide dell'outline DEVE chiudersi con uno sketch ASCII che mostri come verrà la slide nel PPT. Serve all'utente per "vedere" il deck prima di costruirlo.

## Regole di rendering

> **Layout complessi** (08, 09, 10, 11, 12, 14, 15, 16, 17, 18, 19): usa il canvas esteso **72×20** e i template di `ascii-layouts-complex.md`. Il canvas 60×15 qui sotto vale per i layout 01-07 e 13.

- **Canvas fisso 16:9**: 60 colonne × 15 righe (i caratteri monospace sono ~2× più alti che larghi, quindi 60×15 ≈ 16:9).
- **Sempre in blocco di codice** (``` ```), altrimenti l'allineamento si rompe.
- **Cornice**: `┌ ─ ┐ │ └ ┘`. Divisori interni: `├ ┤ ┬ ┴ ┼`.
- **Niente emoji dentro lo sketch**: hanno larghezza variabile e sfasano i bordi. Usa solo caratteri ASCII/box-drawing.
- **Contenuto reale, non placeholder**: scrivi il titolo vero (troncato a ~50 caratteri se serve), i numeri veri, le etichette vere. Lo sketch deve rispecchiare i *Contenuti* della slide.
- **Proporzioni fedeli al layout**: se il layout dice 40% immagine / 60% testo, lo sketch rispetta quel rapporto.
- **White space**: lascia almeno ~40% dell'area vuota (regola universale dei layout). Se lo sketch è pieno, la slide è troppo carica: semplifica la slide, non lo sketch.
- **Max 6 bullet**, max ~50 parole totali per slide.
- **Una sola slide per sketch**, nessuna annotazione fuori dalla cornice tranne una riga di legenda opzionale.

## Legenda simboli

| Simbolo | Significato |
| --------- | ------------- |
| `[IMG: descrizione]` | Immagine / foto / illustrazione |
| `[ICON]` | Icona |
| `████` | Riempimento pieno (barra, blocco brand color) |
| `▓▓▓▓` | Riempimento secondario / accento |
| `░░░░` | Riempimento tenue / sfondo / opacità ridotta |
| `● ○` | Punto dati / milestone / bullet |
| `→ ← ↑ ↓` | Frecce, flusso |
| `~~~` / `╱ ╲` | Linee di trend |
| `▲ ▼` | Variazione positiva / negativa |
| `[ ... ]` | Placeholder di elemento (bottone, tag, chip) |

## Esempi

### Layout 01: The Hook

```
┌──────────────────────────────────────────────────────────┐
│░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│
│░░░░░░░░░ [IMG: server room, luce blu, full-bg] ░░░░░░░░░░│
│░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│
│                                                          │
│          IL 60% DEI PROGETTI CLOUD SFORA IL BUDGET       │
│          E se il problema non fosse la tecnologia?       │
│                                                          │
│▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ gradiente nero 60% → 0 ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│
└──────────────────────────────────────────────────────────┘
```

### Layout 08: The Dashboard

```
┌──────────────────────────────────────────────────────────┐
│ Il time-to-market è sceso del 35% in 12 mesi             │
│ KPI Q1–Q4 2025                                           │
│                                                          │
│ ┌────────────┐  ┌────────────┐  ┌────────────┐           │
│ │   -35%     │  │   99.95%   │  │   +12      │           │
│ │ Lead time  │  │ Uptime     │  │ Release/mese│          │
│ │ ▼ vs 2024  │  │ ▲ vs 2024  │  │ ▲ vs 2024  │           │
│ └────────────┘  └────────────┘  └────────────┘           │
│                                                          │
│ Trend lead time:  ╲___╲___╲___                           │
└──────────────────────────────────────────────────────────┘
```

### Layout 11: The Comparison

```
┌──────────────────────────────────────────────────────────┐
│ Monolite vs Microservizi: dipende dal team, non dalla moda│
│                                                          │
│ ┌──────────────────────┬───────────────────────┐         │
│ │ MONOLITE             │ MICROSERVIZI          │         │
│ ├──────────────────────┼───────────────────────┤         │
│ │ ● Deploy semplice    │ ● Scalabilità granulare│        │
│ │ ● Un solo team       │ ● Più team autonomi   │         │
│ │ ○ Scala tutto insieme│ ○ Complessità operativa│        │
│ └──────────────────────┴───────────────────────┘         │
│                  → Regola: parti dal monolite modulare   │
└──────────────────────────────────────────────────────────┘
```

## Checklist prima di consegnare ogni sketch

1. Tutte le righe hanno la stessa lunghezza (60 colonne)?
2. Titolo e numeri coincidono con i *Contenuti* della slide?
3. Il layout dichiarato è riconoscibile nello sketch?
4. White space ≥ 40%?
5. Nessuna emoji dentro la cornice?
