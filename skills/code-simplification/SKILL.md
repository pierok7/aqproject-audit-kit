---
name: code-simplification
description: Semplifica il codice per renderlo più chiaro e manutenibile senza alterarne il comportamento. Usa questa skill quando il codice funziona ma è troppo annidato, verboso o complesso, durante una review o dopo implementazioni rapide. Rispondi sempre in italiano.
---

# Semplificazione del Codice (`code-simplification`)

> **Lingua obbligatoria:** Tutte le analisi, proposte di refactoring e risposte prodotte con questa skill devono essere scritte **esclusivamente in italiano**.

## Panoramica

Semplifica il codice riducendo la complessità accidentale **mantenendo identico il comportamento**. L'obiettivo non è scrivere meno righe a tutti i costi, ma ottenere codice che un altro sviluppatore (o agente) capisca, modifichi e debugghi più velocemente.

## Quando usarla

- Dopo che una feature funziona e i test passano, ma il codice risulta pesante o contorto
- Quando incontri logiche profondamente annidate (`if` dentro `if` dentro `for`), funzioni lunghissime o nomi ambigui
- Per consolidare logica duplicata sparsa in più punti

**Quando NON usarla:**
- Il codice è già pulito e leggibile
- Non hai ancora compreso cosa fa davvero il codice
- Il codice è *performance-critical* e la versione più semplice sarebbe misurabilmente più lenta

## I Cinque Principi

1. **Preserva il Comportamento Esattamente:** Stessi input, stessi output, stessi side effect, stessa gestione degli errori e degli edge case. Se non sei sicuro che una semplificazione mantenga il comportamento, non farla.
2. **Segui le Convenzioni del Progetto:** Non introdurre stili estranei al repository.
3. **Preferisci la Chiarezza alla Brevità "Furba":** Niente one-liner criptici o operatori ternari annidati; usa **early return** (guard clause) per appiattire il flusso.
4. **Chesterton's Fence (Non Rimuovere Ciò che Non Capisci):** Prima di eliminare un controllo o un ramo apparentemente strano, verifica *perché* esisteva.
5. **Astrazioni Solo Quando Guadagnano Complessità:** Non creare helper o pattern generici per un solo caso d'uso; estrai un helper quando elimina duplicazione reale o isola una responsabilità chiara.

## Tecniche Pratiche

- **Appiattisci il nesting** con *early return* al posto di `if/else` profondi.
- **Sostituisci `if/elif` ripetitivi** su valori/tipi con una tabella/mappa dati.
- **Rinomina variabili generiche** (`data`, `temp`, `res`) con nomi che esprimono il dominio.
- **Spezza funzioni lunghe** in sotto-funzioni con nomi auto-esplicativi.
- **Rimuovi codice morto**, import inutilizzati e commenti obsoleti che descrivono *cosa* fa una riga ovvia invece del *perché*.

## Verifica Finale

Dopo ogni semplificazione:
- [ ] Tutti i test esistenti passano senza modifiche alle asserzioni
- [ ] Nessun comportamento, caso limite o errore è cambiato
- [ ] La complessità (nesting, lunghezza funzioni, leggibilità) è effettivamente migliorata
