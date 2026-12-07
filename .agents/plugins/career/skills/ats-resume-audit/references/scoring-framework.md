# Framework di scoring e ranking

Metodologia per produrre un punteggio coerente e un ranking dei fix riproducibile, non arbitrario.

## Le 4 dimensioni del punteggio

Ogni dimensione va da 0 a 100. Il punteggio complessivo (mostrato nell'hero del report, se generato) è la media semplice delle quattro, arrotondata.

1. **Formato / parsing** — quanto del contenuto arriva intatto a un parser ATS reale. Parti da 100 e sottrai in base alla checklist di `ats-parsing-rules.md`: -25/-30 per ogni killer CRITICO, -15 per ALTO, -7 per MEDIO, -3 per BASSO. Non scendere sotto 0.
2. **Keyword match (per il ruolo target)** — quanto vocabolario di `role-signal-libraries.md` (o della libreria costruita ad hoc) è effettivamente presente nel testo, in forma contestuale (non solo come tag isolato). Stima empirica: percentuale di segnali attesi effettivamente coperti.
3. **Struttura sezioni** — presenza e completezza delle sezioni standard attese per il livello di seniority (summary mirato, esperienza con bullet orientati a risultato, skill contestualizzate, education, eventuali certificazioni). Penalizza bullet duplicati/copiati tra ruoli diversi.
4. **Risultati quantificati** — percentuale di bullet in "Esperienza" che contengono un numero, una percentuale o un impatto misurabile, invece di sola descrizione di attività.

Non presentare mai queste percentuali come una misura oggettiva/certificata — sono una stima diagnostica utile per dare priorità, vanno comunicate come tali se l'utente chiede la fonte del numero.

## Come assegnare la severità agli ATS-killer

Vedi la sezione dedicata in `ats-parsing-rules.md`. Regola generale: la severità dipende da **cosa si perde**, non da quanto è "brutto" esteticamente. Un elemento decorativo discutibile ma che non impedisce la lettura del contenuto è al massimo BASSO.

## Come ordinare i Top 5 fix

Ordina per: **(impatto sul punteggio) × (facilità di esecuzione)**, non solo per impatto puro — un fix ad altissimo impatto ma che richiede di riscrivere l'intero CV va comunque per primo se è anche il più determinante per superare il filtro iniziale (es. mismatch di titolo/keyword sul ruolo target è quasi sempre da mettere per primo, perché è il campo più pesato dagli ATS ed è modificabile in pochi minuti).

Criteri pratici, in ordine di priorità quando ci sono più fix di impatto comparabile:

1. Fix che risolvono un problema di **matching sul titolo di ruolo** — quasi sempre il #1.
2. Fix strutturali di **layout/parsing** (es. eliminare colonne) — perché sbloccano la leggibilità di tutto il resto del contenuto.
3. Fix di **vocabolario/keyword** nei bullet esistenti — alto impatto, basso sforzo, non richiedono nuovi contenuti.
4. Fix di **contenuto duplicato o debole** (bullet ripetuti, generici) — impatto medio-alto, sforzo medio.
5. Fix di **tono/framing** (summary, apertura) — importante ma spesso l'ultimo, perché ha più impatto sul recruiter umano che sul parser stesso.

## Formato del blocco before/after

Ogni fix con esempio deve mostrare la riga **originale esatta** del CV (non riassunta) seguita dalla riscrittura proposta. Non inventare mai una riga "originale" plausibile se non è presente nel testo fornito — se il fix riguarda qualcosa che manca del tutto (non una riga da correggere), descrivilo come aggiunta, non come sostituzione.
