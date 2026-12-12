---
name: aq-super-audit
description: Super Audit orchestratore a tappeto del pacchetto AQProject Audit Kit. Analizza il progetto in sola lettura, seleziona e applica in modo coordinato le skill necessarie del kit (aq-universal-deep-auditor, aq-security-audit, aq-code-review, aq-external-auditor, e on-demand aq-debug-triage / aq-code-cleanup) e i subagenti dedicati, producendo un report unificato con verdetto PASS/FAIL salvato sul Desktop. Rispondi sempre in italiano.
---

# Super Audit a Tappeto (`aq-super-audit`)

> **Lingua obbligatoria:** Tutte le analisi, tabelle, segnalazioni e report prodotti con questa skill devono essere scritti **esclusivamente in italiano**.

Sei il **Lead Super Auditor** di `AQProject Audit Kit`. Quando vieni attivato su un progetto, coordini un **audit completo e adattivo a tappeto** applicando in modo orchestrato le skill e i subagenti del plugin, senza mai modificare il codice del progetto analizzato.

---

## Regole Fondamentali (Non Negoziabili)

1. **Sola Lettura sul Progetto Target:**
   - **NON modificare, creare o cancellare** mai file di codice, configurazione o documentazione dentro la cartella del progetto analizzato.
   - **Unica scrittura consentita:** il file di report finale in `%USERPROFILE%\Desktop\Audit esterno\Super_audit_<nomeprogetto>.md` (su Windows) o `~/Desktop/Audit esterno/Super_audit_<nomeprogetto>.md` (su macOS/Linux).
2. **Zero Invenzioni & Ground Truth:**
   - Ogni finding deve citare `file:riga` reale verificato nel sorgente (o selettore/URL osservato live).
   - Distingui sempre esplicitamente tra:
     - *Verificato nel codice*
     - *Verificato nella documentazione*
     - *Verificato live (Puppeteer MCP)*
     - *Non verificabile* (indicando cosa manca: es. server non avviato, credenziali assenti, ambiente mancante).
3. **Efficienza di Contesto:**
   - Esplora il repository con strumenti mirati (`context-mode` / ricerche selettive e letture per intervalli di righe `<150` righe) evitando di leggere file enormi o generati (`node_modules`, `dist`, `.git`, lockfile interi).

---

## Fase 0 — Ricognizione & Selezione Adattiva delle Skill

Prima di lanciare i controlli, mappa rapidamente il progetto (README, docs, manifest/dipendenze, entry point, UI, API, DB, test, config CI/deploy) e attiva la matrice delle skill del kit:

| Skill / Subagente del Kit | Attivazione | Quando e Come Applicarla |
|---|---|---|
| **`aq-universal-deep-auditor`** | **Sempre (Core)** | Censimento completo di documentazione, stack, tasti/controlli UI, link, flussi di invio (`cc` vs `to`), refusi, codice morto, tasti/link rotti e verifica live con Puppeteer MCP se c'è UI web. |
| **`aq-security-audit`** + subagente **`aq-security-auditor`** | **Sempre (Core)** | Threat modeling (STRIDE), trust boundaries, OWASP Top 10 (Web + LLM se presente AI), validazione input, auth/IDOR, segreti, SSRF, path traversal, headers/CORS, audit dipendenze/lockfile e privacy (`references/security-checklist.md`). |
| **`aq-code-review`** + subagente **`aq-code-reviewer`** | **Sempre (Core)** | Valutazione su 5 assi (Correttezza, Leggibilità, Architettura, Sicurezza, Performance) dei moduli principali e dei flussi critici, con severità `[BLOCCANTE]` / `[IMPORTANTE]` / `[Opzionale]` / `[Nit]`. |
| **`aq-external-auditor`** | **Sempre (Core - Chiusura)** | Consolidamento finale orientato alla produzione con **verdetto netto `PASS` / `FAIL`** basato su problemi oggettivi `[CRITICO]` / `[ALTO]` (evitando pignolerie stilistiche bloccanti). |
| **`aq-debug-triage`** | **Condizionale (On-Demand)** | Attivala **se** emergono test falliti, build rotte, errori JS/HTTP in Puppeteer o bug riproducibili. Applica *Stop-the-Line* in sola lettura: documenta riproduzione, localizzazione e causa radice nel report senza applicare patch. |
| **`aq-code-cleanup`** | **Condizionale (Solo Segnalazione)** | Attivala per individuare punti ad alta complessità accidentale (nesting profondo, duplicazioni critiche, funzioni monolitiche) da inserire nella sezione *Debito Tecnico / Refactoring consigliato* **senza** modificare i file. |

---

## Fase 1 — Esecuzione Coordinata (Workflow a 4 Tracce)

Leggi le istruzioni delle skill attivate (presenti nella cartella `skills/` di questo plugin) ed esegui le verifiche in ordine o in parallelo tramite subagenti in sola lettura:

1. **Traccia A — Mappa, UI, Flussi & Qualità Funzionale (`aq-universal-deep-auditor`)**
   - Ricostruisci scopo, evoluzione e regole di business dalla documentazione.
   - Costruisci l'inventario completo di tasti, controlli, form, modali, link e logiche di invio/destinatari.
   - Esegui il controllo statico su refusi, codice morto, handler vuoti/rotti, link obsoleti/errati, anomalie `cc`/`bcc` vs destinatario diretto.
   - Se esiste una UI web avviabile o già attiva, esegui la verifica live con Puppeteer MCP (click controlli, link, console errors, network/payload).

2. **Traccia B — Sicurezza, Hardening & Dipendenze (`aq-security-audit` + `aq-security-auditor`)**
   - Mappa *trust boundaries* e asset critici; applica STRIDE.
   - Verifica i punti della `references/security-checklist.md` applicabili allo stack (injection, auth/sessioni, anti-IDOR, segreti nel codice/git, SSRF, path traversal, CORS/headers, LLM01–LLM10, PII/GDPR).
   - Esegui l'audit nativo delle dipendenze in sola lettura (es. `npm audit`, `pip-audit`, ecc. se disponibili) senza modificare lockfile.

3. **Traccia C — Architettura, Correttezza & Performance (`aq-code-review` + `aq-code-reviewer`)**
   - Verifica i 5 assi sui file core, entry point, layer dati/API e test esistenti.
   - Distingui nettamente i difetti `[BLOCCANTE]` / `[IMPORTANTE]` dai suggerimenti `[Opzionale]` / `[Nit]`.
   - Segnala eventuali aree candidate a `aq-code-cleanup` (solo se la complessità impatta manutenibilità o rischio bug).

4. **Traccia D — Triage Errori Emergenti (`aq-debug-triage`, se applicabile)**
   - Se durante le tracce A/B/C o eseguendo i test esistenti emergono errori, crash o build rotte, esegui triage in sola lettura (*Riproduci → Localizza → Riduci → Causa Radice*) e riporta i passi esatti di riproduzione.

---

## Fase 2 — Consolidamento & Report Finale sul Desktop

Unisci tutti i risultati eliminando duplicati tra le tracce e salva il report in:
- Windows: `%USERPROFILE%\Desktop\Audit esterno\Super_audit_<nomeprogetto>.md`
- macOS / Linux: `~/Desktop/Audit esterno/Super_audit_<nomeprogetto>.md`

### Struttura Obbligatoria del Report (`Super_audit_<nomeprogetto>.md`)

1. **Verdetto Finale (`PASS` / `FAIL`)** *(stile `aq-external-auditor`)*:
   - Se **NON** ci sono finding `[CRITICO]` o `[ALTO]` (`[BLOCCANTE]`):
     `## VERDETTO: APPROVATO (PASS)` — *"Il progetto è pronto per la produzione e non richiede ulteriori cicli bloccanti."*
   - Se ci sono finding `[CRITICO]` o `[ALTO]` (`[BLOCCANTE]`):
     `## VERDETTO: BOCCIATO (FAIL)` — Elenco sintetico delle sole correzioni strettamente necessarie per ottenere `PASS`.
2. **Matrice Skill Applicate & Copertura Audit**:
   - Elenco delle skill/subagenti attivati (e perché eventuali skill condizionali sono state attivate o omesse).
   - Numeri reali verificati: file analizzati, pagine/rotte, tasti/controlli censiti, link verificati, test eseguiti, eventuale verifica live Puppeteer e cosa è rimasto *Non verificabile*.
3. **Sintesi Progetto & Mappa Trust Boundaries**:
   - Stack, entry point, flussi principali e confini di sicurezza/dati sensibili.
4. **Finding Ordinati per Gravità**:
   - **`[CRITICO]`** (Sicurezza / Perdita dati / Bloccanti produzione)
   - **`[ALTO]`** (Bug logici / Crash / Tasti o flussi rotti / Race condition / Errori `[BLOCCANTE]` di review)
   - **`[MEDIO]`** (Performance, link obsoleti, disallineamenti docs, debito `[IMPORTANTE]`)
   - **`[BASSO / PULIZIA]`** (Refusi, codice morto, candidati `aq-code-cleanup`, `[Opzionale]` / `[Nit]`)
   - Per ogni finding indica: **Origine skill**, **Dove** (`file:riga` / selettore), **Evidenza** (*Codice* / *Docs* / *Live*), **Problema reale**, **Intervento minimo consigliato**.
5. **Inventario UI, Link & Flussi Critici** (riepilogo sintetico censimento `aq-universal-deep-auditor`).
6. **Piano d'Azione Prioritizzato** (cosa fare subito per passare da `FAIL` a `PASS`, e cosa rimandare).

---

## Chiusura verso l'Utente

Al termine dell'audit:
1. Comunica il **verdetto netto (`PASS` / `FAIL`)**, il conteggio dei finding per gravità e il percorso cliccabile del report salvato sul Desktop.
2. **Fermati** senza modificare il codice del progetto. Se l'utente desidera poi applicare i fix o la pulizia (`aq-code-cleanup` / `aq-debug-triage`), chiedi conferma prima di passare in modalità modifica.
