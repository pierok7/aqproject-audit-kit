---
name: code-review-and-quality
description: Esegue una code review multi-asse (correttezza, leggibilità, architettura, sicurezza, performance). Usa questa skill prima del merge, dopo aver implementato una feature/bugfix, o quando devi valutare un diff, una PR o codice scritto da altri agenti. Rispondi sempre in italiano.
---

# Code Review e Qualità (`code-review-and-quality`)

> **Lingua obbligatoria:** Tutte le analisi, i feedback e i verdetti prodotti con questa skill devono essere scritti **esclusivamente in italiano**.

## Panoramica

Code review multi-dimensionale con quality gate prima del merge. Ogni modifica viene valutata su **cinque assi**: Correttezza, Leggibilità, Architettura, Sicurezza e Performance.

**Standard di approvazione:** Approva una modifica quando migliora chiaramente la salute complessiva del codice, anche se non è perfetta. Non bloccare una PR solo per preferenze personali se rispetta le convenzioni del progetto ed è sicura e corretta.

## I Cinque Assi di Review

### 1. Correttezza
- Il codice fa ciò che richiede la specifica o il task?
- I casi limite sono gestiti (`null`, vuoto, valori limite, percorsi d'errore)?
- I test verificano davvero il comportamento atteso (non solo il *happy path*)?
- Ci sono race condition, errori off-by-one o stati inconsistenti?

### 2. Leggibilità e Semplicità
- Un altro sviluppatore capirebbe il codice senza spiegazioni vocali?
- I nomi sono chiari e coerenti con il progetto?
- Il flusso è lineare (niente ternari annidati, nesting eccessivo)?
- Le astrazioni sono giustificate o è over-engineering?

### 3. Architettura e Confini
- Rispetta i pattern e i confini di modulo esistenti?
- Introduce dipendenze circolari o accoppiamento inutile?
- Le modifiche sono ben dimensionate (idealmente piccole e focalizzate, ~100-200 righe per unità logica)?

### 4. Sicurezza
- Input validati ai confini, query parametrizzate, autorizzazione verificata (anti-IDOR)?
- Nessun segreto, token o PII esposto in codice, risposte o log?
- *(Per review approfondite, applica la skill `security-and-hardening`.)*

### 5. Performance
- Ci sono query N+1, loop ridondanti, caricamenti non paginati o chiamate bloccanti evitabili?
- Ci sono allocazioni o re-render inutili in percorsi caldi?

## Etichette di Severità nei Commenti

Classifica sempre ogni osservazione per evitare confusione tra blocchi reali e dettagli minori:
- **`[BLOCCANTE]`**: Bug, vulnerabilità di sicurezza, perdita dati, violazione contrattuale → **Va risolto prima del merge**.
- **`[IMPORTANTE]`**: Problema serio di manutenibilità, performance o test mancanti su logica critica → **Va risolto o motivato**.
- **`[Opzionale]`**: Suggerimento di miglioramento legittimo ma non bloccante.
- **`[Nit]`** *(dettaglio)* / **`[FYI]`** *(informativo)*: Stile minore o nota culturale, non blocca mai.

## Verifica Finale

Prima di dare il verdetto di review:
- [ ] Tutti i 5 assi verificati sul diff reale (non a memoria)
- [ ] Ogni segnalazione è accompagnata da file/riga precisa e severità
- [ ] Distinzione netta tra problemi **bloccanti** e suggerimenti **opzionali/nit**
- [ ] Verdetto finale chiaro: **APPROVATO**, **APPROVATO CON NOTE** o **RICHIESTE MODIFICHE**
