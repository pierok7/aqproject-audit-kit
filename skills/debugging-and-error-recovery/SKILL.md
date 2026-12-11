---
name: debugging-and-error-recovery
description: Guida al debugging sistematico basato sulla causa radice (root-cause). Usa questa skill quando i test falliscono, le build si rompono, qualcosa che funzionava ha smesso di funzionare, il comportamento non corrisponde alle attese o emerge un errore imprevisto. Rispondi sempre in italiano.
---

# Debugging e Error Recovery (`debugging-and-error-recovery`)

> **Lingua obbligatoria:** Tutte le analisi, diagnosi e risposte prodotte con questa skill devono essere scritte **esclusivamente in italiano**.

## Panoramica

Debugging sistematico con triage strutturato. Quando qualcosa si rompe, fermati subito, conserva le prove e segui un processo ordinato per trovare e risolvere la **causa radice**. Tirare a indovinare fa perdere tempo e introduce nuovi bug.

## Quando usarla

- I test falliscono dopo una modifica al codice
- La build si interrompe
- Il comportamento a runtime non corrisponde alle attese
- Arriva una segnalazione di bug o appare un errore nei log/console
- Qualcosa che funzionava prima ha smesso di funzionare

## Regola Stop-the-Line (Fermare la Linea)

Quando succede qualcosa di imprevisto:
1. **FERMATI** dall'aggiungere nuove funzionalità o fare altre modifiche.
2. **CONSERVA** le prove (output completo dell'errore, stack trace, log, passi di riproduzione).
3. **DIAGNOSTICA** seguendo la checklist di triage in ordine.
4. **CORREGGI** la causa radice (non il sintomo).
5. **PROTEGGI** contro le ricadute (test di regressione).
6. **RIPRENDI** solo dopo che la verifica è passata.

## Checklist di Triage in 5 Step

### Step 1: Riproduci (Reproduce)
Rendi il fallimento riproducibile in modo affidabile. Se non riesci a riprodurlo, non puoi sapere con certezza di averlo risolto. Annota comando esatto, input, ambiente e tasso di occorrenza (100% vs intermittente).

### Step 2: Localizza (Localize)
Riduci il perimetro finché non trovi l'origine esatta:
- Leggi il messaggio d'errore completo e il **primo frame del tuo codice** nello stack trace.
- Se funzionava prima, confronta cosa è cambiato (`git diff`, `git log`, `git bisect`).
- Controlla i confini tra componenti (input → validazione → logica → DB/API → output).

### Step 3: Riduci (Reduce)
Crea il caso minimo riproducibile: isola la funzione o il test singolo che fallisce rimuovendo il rumore attorno.

### Step 4: Correggi la Causa Radice (Fix)
Chiediti *"Perché è successo questo?"* fino ad arrivare alla causa reale, non al sintomo:
- **Sintomo:** `Cannot read property 'id' of undefined` → **Causa radice:** la query può restituire `null` e manca il controllo o il tipo di ritorno corretto.
- **Fallback sicuri:** se usi un fallback, deve fallire in modo esplicito/sicuro (mai nascondere errori silenziosamente con `catch (e) {}` vuoto).

### Step 5: Proteggi (Guard)
- Scrivi un **test di regressione** che riproduceva il bug (deve fallire prima del fix e passare dopo).
- Verifica se lo stesso pattern errato esiste altrove nel codice.

## Razionalizzazioni Comuni (Da Respingere)

| Scusa | Realtà |
|---|---|
| "Metto una toppa veloce e vado avanti" | Le toppe sui sintomi generano bug più gravi altrove. |
| "Provo a cambiare questo e vedo se va" | Modificare a caso senza ipotesi distrugge la comprensione del problema. |
| "È un bug sporadico, lo ignoro" | I bug intermittenti sono spesso race condition o memory leak critici. |
| "Aggiungo un try/catch vuoto così non crasha" | Nascondere gli errori corrompe lo stato e rende impossibile il debug. |

## Verifica Finale

Prima di dichiarare risolto il problema:
- [ ] Causa radice identificata e spiegata chiaramente (non solo il sintomo)
- [ ] Fix verificato con il caso di riproduzione originale
- [ ] Test di regressione aggiunto e verde
- [ ] Nessun altro test esistente rotto dalla modifica
