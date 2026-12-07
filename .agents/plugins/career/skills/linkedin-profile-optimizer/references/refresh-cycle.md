# Refresh ciclico: procedura

Aggiornamento del profilo LinkedIn ogni 4 mesi. Il testo dei prompt sta in [refresh-prompts.md](./refresh-prompts.md): questo file non lo ripete. Leggilo solo quando lanci lo step.

> **BLOCKING RULE**: ogni step marcato **[ASK]** si ferma e aspetta la risposta di Francesco. Niente anticipazioni dello step successivo.

## Obiettivo

Un profilo che converte per ruoli reali (Francesco cerca lavoro) e che parla al pubblico MODA: IT leader, CTO, enterprise architect. Un solo posizionamento per ciclo, deciso allo step 0.

## Regole fisse

- Nessuna metrica inventata: un numero mancante resta `[METRIC NEEDED]`.
- Nessun dato interno dell'employer senza verifica: un numero dubbio resta `[CHECK PUBLISHABLE]` finché Francesco non conferma che è pubblicabile.
- Ogni step legge l'output dello step precedente da file, non dalla chat.
- Percorsi relativi, mai assoluti.
- I vincoli dei prompt prevalgono sulla Fase 2 dell'audit rapido.

## Step 0: Input e posizionamento (**[ASK]** se manca qualcosa)

Servono:

1. PDF del profilo LinkedIn attuale.
2. 5 JD, salvate in `career/career-resources/linkedin-jds/YYYY-MM-DD/` (così il ciclo dopo sono confrontabili).
3. `[TARGET_COMPANIES]` e `[TARGET_ROLES]`: reali, non esempi.
4. Un solo posizionamento in una frase che tenga insieme ruolo target e pubblico MODA.

Se le 5 JD non condividono un ruolo comune con il pubblico MODA (EA, head of architecture, AI leadership), dillo qui e fai decidere prima di procedere. Altrimenti il prompt 2 produce un profilo che non parla a nessuno dei due.

Verifica: le 5 JD sono salvate e il posizionamento è scritto in una riga.

## Step 1: Diagnostica (prompt 1)

Anteponi il blocco di contesto. Salva in `02_outputs/career/YYYY-MM-DD-linkedin-diagnostic.md`.

**[ASK]** Mostra una sintesi e chiedi: "Procedo con la riscrittura di headline e About?"

## Step 2: Headline e About (prompt 2)

Input: output dello step 1. Salva in `02_outputs/career/YYYY-MM-DD-linkedin-headline-about.md`.

**[ASK]** Francesco sceglie 1 headline e 1 versione di About, oppure chiede una revisione. La scelta diventa input degli step 3 e 4.

Verifica: headline entro 120 caratteri, About entro 2.000, nessuna parola vietata, CTA unica.

## Step 3: Esperienze (prompt 3)

Input: step 1, versioni scelte dello step 2, PDF. Salva in `02_outputs/career/YYYY-MM-DD-linkedin-experience.md`.

**[ASK] Gate sui metrici**: Francesco compila ogni `[METRIC NEEDED]` e conferma che i numeri interni sono pubblicabili. Gli item non confermati restano esclusi dalla versione finale.

Verifica: ogni bullet ha un numero reale o è marcato, massimo 3 bullet per ruolo.

## Step 4: Featured e Skills (prompt 4)

Input: step 1, 2 e 3 (versioni scelte). Salva in `02_outputs/career/YYYY-MM-DD-linkedin-featured-skills.md`.

Note di lettura:

- Per la rete, indica ruoli e tipi di persona, non nomi: i nomi li sceglie Francesco.
- L'affermazione sull'effetto di "Top Skills" sul ranking è un'ipotesi non verificata: dillo.

**[ASK]** Francesco conferma cosa applicare.

## Step 5: Chiusura

1. **[ASK]** Scelte di posizionamento da registrare come `DECISION:` in `career/MEMORY.md` (solo quelle approvate).
2. **[ASK]** Task nel `TaskBoard.md`, sezione Inbox, per il prossimo ciclo (4 mesi), con `[due::]`: "Refresh LinkedIn, ciclo successivo".
3. Riga nel daily log (vedi sotto).

## Logging

Riga di fine ciclo nel daily log:

`YYYY-MM-DD HH:MM:SS | INFO | SESSION | linkedin-refresh: completed cycle outputs=<n> ref=career`

Questa riga **non è ancora nel catalogo** di `howto-logging.md` (sezione 1.4): va aggiunta lì prima del primo uso.
Fallimenti: `... | ERROR | ERROR-EVENT | linkedin-refresh: <what failed> <path>`

## Prossimo ciclo

Prima di partire: rileggi i prompt, carica le 5 JD nuove e confronta la diagnostica con quella del ciclo precedente in `02_outputs/career/`.
