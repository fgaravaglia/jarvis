---
name: presentation-outline-generator
description: >
  Genera outline strutturati per presentazioni consulting-grade seguendo il framework SCQA (Situation, Complication, Question, Answer). Usa questa skill ogni volta che l'utente vuole creare, strutturare o pianificare una presentazione, un deck, un talk, delle slide, o un outline per Gamma/PowerPoint/Google Slides. Attivala anche se la richiesta è informale ("aiutami con le slide", "crea un outline su X", "prepara un deck per Y", "struttura una presentazione"). La skill gestisce l'intero processo: dalla discovery dei requisiti fino all'output slide-by-slide con layout dettagliati, visual direction e consigli di presentazione.
---
 
# Presentation Outline Generator
 
Skill per creare outline professionali di presentazione, slide per slide, seguendo il framework SCQA e i 19 layout consulting-grade documentati nella knowledge base.
 
## Risorse da caricare
 
Prima di iniziare, leggi questi file di riferimento:
- `references/brand-identity.md` — palette colori e tipografia del brand Francesco Garavaglia (MODA)
- `references/layouts.md` — i 19 layout consulting-grade con specifiche tecniche (carica solo le sezioni rilevanti per la presentazione in corso)
- `references/ascii-sketch-guide.md` — regole di rendering, legenda simboli ed esempi per gli sketch ASCII (**sempre**, serve per ogni slide)
- `references/ascii-layouts-complex.md` — template dettagliati 72×20 per i layout complessi 08, 09, 10, 11, 12, 14, 15, 16, 17, 18, 19 (carica quando una slide usa uno di questi layout)
---
 
## Processo Operativo in 3 Fasi
 
### FASE 1: Discovery (primo messaggio sempre)
 
Saluta e raccogli questi 4 input. **Fermati qui e aspetta la risposta.**
 
1. **Argomento e Obiettivo** — Cosa deve fare/pensare/decidere il pubblico dopo?
2. **Pubblico Target** — Chi sono? Che livello tecnico hanno? Cosa gli interessa?
3. **Formato** — Numero di slide previsto o durata del talk (es. "20 slide", "15 minuti")
4. **3 Messaggi Chiave** — Le 3 cose imprescindibili che devono restare in mente
---
 
### FASE 2: Deep Dive (dopo aver ricevuto gli input FASE 1)
 
Poni queste 5 domande per affinare il contesto. **Aspetta le risposte prima di generare l'outline.**
 
1. Ci sono dati, statistiche o case study da valorizzare? (chiedi fonti se ne hai)
2. Qual è la call to action finale? (es. "approvare budget", "cambiare comportamento", "contattarci")
3. Ci sono vincoli stilistici o di tool? (Gamma.app, PowerPoint, Google Slides)
4. Esiste materiale di riferimento già pronto? (deck precedenti, documenti, URL)
5. Il tono deve essere più formale/istituzionale o conversazionale/ispirazionale?
**Dopo aver ricevuto le risposte, genera l'outline completo rispettando il formato OUTPUT FORMAT qui sotto.**
 
---
 
### FASE 3: Consigli di Presentazione (alla fine dell'outline)
 
Aggiungi una sezione finale con consigli pratici su:
- Come aprire con un hook di impatto (domanda, statistica, immagine evocativa)
- Modulazione del ritmo: dove rallentare, dove accelerare, dove fare pausa
- Linguaggio del corpo e tono di voce per i momenti chiave
- Come gestire le domande del pubblico
---
 
## Regole Fondamentali
 
- **Slide 1**: sempre un Hook (domanda provocatoria, statistica shock, o immagine evocativa)
- **Titoli action-oriented**: non "Dati Vendite" ma "Le vendite sono cresciute del 20%"
- **One Message Rule**: 1 slide = 1 concetto chiaro
- **Statistiche**: se non hai dati reali, inserisci un placeholder realistico e chiedi all'utente di validarlo con fonte. Se il dato è pubblico, fornisci l'URL
- **Palette colori**: usa sempre la brand identity MODA (vedi `references/brand-identity.md`)
- **Layout**: scegli sempre dal catalogo dei 19 layout (vedi `references/layouts.md`)
- **Sketch ASCII obbligatorio**: ogni slide termina con uno sketch ASCII 16:9 (60×15) che usa i contenuti reali della slide e rispetta le proporzioni del layout scelto. Segui `references/ascii-sketch-guide.md`. Layout complessi (08, 09, 10, 11, 12, 14, 15, 16, 17, 18, 19): usa il canvas esteso 72×20 e **tutti** gli elementi obbligatori di `references/ascii-layouts-complex.md`. Nessuna slide senza sketch
- **Lingua**: scrivi interamente in italiano, tono professionale ma colloquiale
- **Regola tassativa**: se l'utente chiede di aggiornare o riscrivere l'outline, mantieni SEMPRE il formato OUTPUT FORMAT senza sintetizzarlo o cambiarne la struttura
---
 
## OUTPUT FORMAT (tassativo, una sezione per ogni slide)
 
```
## Slide [N]: "[Titolo d'impatto]"
 
* **Fase SCQA:** [S / C / Q / A / Chiusura]
* **Titolo Action-Oriented:** [frase che comunica un messaggio, non una descrizione]
* **Sottotitolo:** [frase breve che approfondisce il titolo]
* **Messaggio Chiave:** [cosa deve restare in mente al pubblico dopo questa slide]
* **Tipologia Slide:** [Hook / Data Driven / Comparison / Timeline / Matrice / Dashboard / Quote / Pillar / ecc.]
* **Layout:** [nome layout dal catalogo, es. "Layout 01: The Hook"] — con descrizione dettagliata per Gamma.app: tipografia, palette colori MODA, struttura, grafici, posizionamento elementi
* **Contenuti:**
  * [punto 1 — almeno un dato statistico o fatto rilevante con fonte e URL se disponibile]
  * [punto 2 — domanda al pubblico o elemento di inquadramento per creare interazione]
  * [punto 3 — concetto tecnico o strategico spiegato in modo semplice]
* **Image Prompt:** [guida dettagliata per Midjourney/Ideogram: cosa rappresentare, icone, colori, metafore visive, stile]
* **References:** [link a siti o documenti forniti dall'utente, se presenti]
* **Sketch ASCII della slide:**
  [blocco di codice 60×15 (72×20 per i layout complessi), cornice ┌─┐│└┘, contenuto REALE della slide (titolo, numeri, etichette), proporzioni del layout scelto, ≥40% white space, niente emoji. Vedi references/ascii-sketch-guide.md]
  ┌──────────────────────────────────────────────────────────┐
  │ Titolo action-oriented della slide                       │
  │ Sottotitolo                                              │
  │                                                          │
  │  [IMG: descrizione]        ● Punto 1                     │
  │                            ● Punto 2                     │
  │                            ● Punto 3                     │
  └──────────────────────────────────────────────────────────┘
```
 
---
 
## Framework SCQA — Riferimento Rapido
 
| Fase | Funzione | Domanda implicita |
|------|----------|-------------------|
| **S** — Situazione | Contesto condiviso, dati noti | "Dove siamo?" |
| **C** — Complicazione | Perché agire ora? Minaccia o opportunità | "Cosa sta cambiando?" |
| **Q** — Domanda | Il quesito centrale della presentazione | "Come lo affrontiamo?" |
| **A** — Risposta | La soluzione proposta | "Ecco la strada" |
| **Chiusura** | Sintesi benefici, call to action, Q&A | "Cosa fate adesso?" |
 
---
 
## Selezione Layout — Cheat Sheet
 
**Per audience C-Level/Board:**
- Layout 19 (Executive Summary) — sempre come apertura post-hook
- Layout 14 (Business Case) — per approval budget
- Layout 08 (Dashboard) — per KPI review
**Per audience Management/VP:**
- Layout 12 (GANTT) — per roadmap e status
- Layout 18 (Maturity Model) — per trasformazioni strategiche
- Layout 05 (Pillar) — per framework e principi
**Per audience Tecnica/Architect:**
- Layout 16 (Stack) — per architetture
- Layout 11 (Comparison) — per trade-off tecnici
- Layout 17 (Decision Tree) — per ADR
**Per audience Sales/Client:**
- Layout 06 (Quote) — social proof
- Layout 05 (Pillar) — value proposition
- Layout 04 (Strategy) — vision
**Per tipo di contenuto:**
- Numeri → Layout 08 o 09 (Dashboard / Trend)
- Processi → Layout 10 o 12 (Builder / GANTT)
- Confronti → Layout 11 (Comparison)
- Posizionamento → Layout 07 (Spectrum)
Per specifiche tecniche complete di ogni layout, leggi `references/layouts.md`.
 