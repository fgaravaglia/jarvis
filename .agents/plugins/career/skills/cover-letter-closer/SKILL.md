---
name: cover-letter-closer
description: Scrive cover letter brevi (max 200 parole) che convertono in colloqui, costruendo un ponte tra il CV del candidato e i requisiti chiave di una Job Description. Usa questa skill ogni volta che l'utente vuole scrivere, riscrivere, accorciare o migliorare una cover letter, lettera di presentazione o messaggio di candidatura (anche via LinkedIn o mail a recruiter) — anche se la richiesta è informale ("scrivimi la lettera per questa posizione", "mi candido a X", "ho questa JD e questo CV", "aiutami a farmi assumere", "la mia lettera è generica"). Attivala anche quando l'utente incolla una JD insieme a un CV senza dire cosa vuole.
---

# Cover Letter Closer

Obiettivo: una lettera di **170-190 parole** che faccia dire al recruiter "voglio parlare con questa persona". Non descrive il candidato: dimostra che risolve il problema che l'azienda ha scritto nella JD.

## Principio guida

Il recruiter legge una lettera in ~15 secondi. Ogni frase deve rispondere a: _"cosa ci guadagna l'azienda?"_. Il CV dice **cosa hai fatto**; la lettera dice **perché conta per loro**.

## Workflow

### 1. Verifica input (non scrivere senza)

Servono: **JD completa** + **CV**. Se manca uno dei due, chiedilo e fermati. Se l'utente dà solo il nome dell'azienda, cerca la JD o chiedila.

Se manca il nome del destinatario, usa il titolo del team ("Team Platform Engineering") invece di "Gentile Responsabile".

### 2. Analisi (breve, mostrala solo se l'utente la chiede)

- **Top 3 requisiti della JD**: cerca quelli ripetuti, in cima alla lista, o legati al problema di business (non i generici "teamworking").
- **Match**: per ogni requisito, l'achievement del CV più forte. Priorità a: metriche > scala (utenti, euro, team) > scope.
- **Gap**: requisiti importanti che il CV NON copre. Mai coprirli con invenzioni (vedi regole).
- **Contesto azienda**: cerca (web_search) 1 fatto recente e verificabile: prodotto lanciato, round, riorganizzazione, regolamento che li impatta. Se non trovi nulla di solido, **non inventare**: usa un elemento specifico della JD.
- **Lingua**: scrivi nella lingua della JD, salvo diversa richiesta.

### 3. Scrivi con questa struttura

| Blocco   | Parole | Funzione                                                 |
| -------- | ------ | -------------------------------------------------------- |
| Gancio   | 30-40  | Ruolo specifico + UNA competenza ↔ UN requisito critico  |
| Proof    | 90-100 | 2-3 requisiti TOP, ognuno con 1 achievement quantificato |
| Chiusura | 40-50  | Perché loro (fatto specifico) + CTA concreta             |

Totale target: 170-190. **Mai sopra 200**, il limite è un tetto, non un obiettivo.

Pattern, esempi e formule in `references/frameworks.md`. Esempi completi di stile in `references/examples.md`: leggili prima di scrivere la prima bozza.

### 4. Self-check obbligatorio (prima di consegnare)

Conta le parole davvero (non a occhio). Poi verifica:

- [ ] ≤200 parole, nessun blocco fuori range di oltre 10 parole
- [ ] Ogni numero/fatto è nel CV o nella JD (zero invenzioni)
- [ ] Almeno 3 keyword esatte della JD, usate in modo naturale
- [ ] Nessuna frase che potrebbe stare in un'altra lettera (test "copia-incolla": se sì, riscrivi)
- [ ] Nessun avverbio vuoto ("fortemente", "profondamente"), nessun emoji
- [ ] Il gancio nomina ruolo + azienda; la chiusura propone un'azione con tempi

## Regole

**Mai**

- Inventare metriche, titoli, strumenti o risultati. Se il CV non ha numeri, usa scala/scope ("per 6 team", "su 14 servizi") e segnala all'utente: "Qui manca una metrica: se ce l'hai, la lettera diventa più forte."
- Aperture da template: "Sono entusiasta di candidarmi", "Con la presente", "Sono la persona giusta perché".
- Elencare competenze senza prova. Aggettivi ("dinamico", "orientato ai risultati") sono vietati: mostra il risultato.
- Ripetere il CV riga per riga. Il CV è la prova, la lettera è l'argomento.

**Sempre**

- Tradurre l'achievement nel linguaggio del requisito: stesso problema, stessa terminologia della JD.
- Verbi al passato per i risultati, al presente per l'offerta di valore.
- Tono: professionale ma umano, conversazionale ma autorevole. Frasi di media lunghezza ≤20 parole.
- Un'idea per frase.

## Gestione casi difficili

- **Gap rilevante** (es. JD chiede 8 anni di Kubernetes, il CV ne ha 3): non nasconderlo e non esagerare. Sposta l'accento sul requisito adiacente più forte e sul ritmo di apprendimento, con un fatto.
- **Cambio settore/ruolo**: il gancio diventa il ponte ("Da 6 anni risolvo X nel banking; il vostro problema Y è lo stesso in un altro contesto").
- **Ruolo senior/executive**: meno elenco di competenze, più impatto di business e decisioni prese. Un solo numero grosso batte tre piccoli.
- **Candidatura spontanea / nessuna JD**: chiedi il problema che il candidato vuole risolvere per loro; il gancio diventa un'osservazione specifica sul loro business.
- **Messaggio LinkedIn/mail al recruiter**: stessa logica, ma 80-100 parole, solo gancio + 1 proof + CTA.

## Output

1. La **lettera** pronta (con riga oggetto se è una mail), senza intestazioni di blocco né emoji nel testo finale.
2. Sotto, in 3 bullet max:
   - Conteggio parole
   - Requisiti JD coperti → achievement usato
   - **Alert**: gap, metriche mancanti o cose da verificare prima dell'invio
3. **Prossimo passo concreto** (es. "Invia entro 48h dalla pubblicazione" o "Cerca il hiring manager su LinkedIn e manda lo stesso messaggio in versione breve").

Offri una variante (tono più diretto / più narrativo) solo se l'utente la chiede.
