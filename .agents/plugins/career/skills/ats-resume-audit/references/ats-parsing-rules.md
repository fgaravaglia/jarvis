# Checklist ATS-killer — formato e parsing

Controlla sistematicamente ogni voce su questo CV. Segna solo quelle effettivamente presenti — non elencare voci "a scopo di completezza" se non si applicano.

## Layout e struttura

- **Colonne multiple / sidebar** — Workday, Taleo, iCIMS e la maggior parte dei parser leggono in un unico flusso lineare (left-to-right, top-to-bottom). Contenuto in una sidebar (contatti, skill, badge) rischia di non essere mai letto, o di essere letto nell'ordine sbagliato e mischiato col contenuto della colonna principale. → **CRITICO** se skill o esperienza chiave sono in sidebar.
- **Tabelle** per esperienza o skill — molti parser non seguono la struttura a celle e concatenano il testo in ordine imprevedibile. → **CRITICO/ALTO** a seconda di cosa contiene la tabella.
- **Header/footer con informazioni chiave** — numero di telefono, titolo di sezione, o dati di contatto messi in header/footer del documento spesso non vengono estratti da alcuni parser. → **ALTO**.
- **Caselle di testo / text box** — contenuto in text box separati dal flusso del documento spesso viene ignorato completamente. → **CRITICO**.
- **Icone al posto del testo** (es. icona telefono invece della parola "Tel") — se l'ATS non riconosce l'icona, l'informazione sparisce. → **MEDIO**.

## Contenuti a rischio bias / privacy inutile

- **Foto** — rischio bias in molte pipeline (US, UK, molti mercati EU la scartano attivamente); rischio aggiuntivo di corruzione del testo vicino se il parser non gestisce bene le immagini incorporate. → **CRITICO**.
- **Data di nascita, nazionalità, stato civile** — non richiesti nella maggior parte dei mercati anglosassoni ed EU moderni, segnalano un template CV non aggiornato agli standard attuali. → **CRITICO/ALTO**.
- **Boilerplate legale obsoleto** (es. clausole GDPR/consenso trattamento dati) — non serve nel documento, occupa spazio utile. → **MEDIO/BASSO**.

## Date e cronologia

- **Formati data incoerenti** nello stesso documento (es. `07/2022 – present` vs `1997 - 2002` vs mese/anno mancante) — alcuni parser falliscono silenziosamente su stringhe malformate e alterano l'ordine cronologico ricostruito. → **MEDIO**.
- **Date mancanti o troppo vaghe** (solo l'anno, senza mese) su ruoli recenti — riduce la precisione del calcolo di anzianità che l'ATS fa per il matching sul livello di seniority richiesto. → **MEDIO**.
- **Gap non spiegati** superiori ai 6 mesi senza alcuna nota — non è un problema di parsing ma di scoring umano successivo; segnalalo comunque nel blocco "segnali mancanti" se rilevante.

## Skill e keyword

- **Skill isolate senza contesto** (tag/colonna di parole chiave senza una frase che le usi) — il keyword-matching ATS pesa tipicamente di più le menzioni contestuali ("Kubernetes" dentro un bullet con un risultato) di quelle orfane in una lista. → **ALTO**.
- **Titolo di ruolo disallineato dal ruolo target** — se il candidato ha fatto il lavoro ma il job title reale non contiene la parola chiave che l'ATS cerca (es. "Project Manager" per candidarsi come "Architect"), il matching sul titolo — spesso il campo più pesato — fallisce. → **CRITICO**, va sempre in cima ai fix.
- **Acronimi senza forma estesa (o viceversa)** — se la job description usa "CI/CD" e il CV scrive solo "pipeline automation" (o viceversa), il match testuale letterale può fallire su alcuni ATS meno sofisticati. Quando possibile, riporta entrambe le forme almeno una volta.

## File e tecnico

- **File non testuale** (CV solo immagine/scansione, PDF con testo rasterizzato) — l'ATS non estrae nulla. → **CRITICO** (va verificato se applicabile; con un PDF testuale nativo questo punto non si applica).
- **Font non standard o decorativi** per il corpo del testo — rischio di caratteri non riconosciuti correttamente in fase di estrazione. → **BASSO/MEDIO**.
- **Nome file generico** (`CV.pdf`, `Resume_final_v3.pdf`) — non è un problema di parsing ma di tracciabilità lato recruiter/ATS quando gestiscono centinaia di candidature. → **BASSO**, menzionalo solo se non c'è nient'altro di più rilevante da segnalare.

## Come assegnare la severità

- **CRITICO** = rischio concreto di scarto automatico o di perdita completa di un'informazione chiave (titolo, skill principali, esperienza recente).
- **ALTO** = riduce sensibilmente lo score di matching ma l'informazione probabilmente arriva comunque, in forma degradata.
- **MEDIO** = problema reale ma di impatto limitato o solo su alcuni parser meno diffusi.
- **BASSO** = rifinitura, da menzionare solo se lo spazio lo consente o se non ci sono problemi più gravi da segnalare prima.
