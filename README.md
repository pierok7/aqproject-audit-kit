# AQProject Audit Kit (`aqproject-audit-kit`)

Plugin modulare multi-agente (**Antigravity, Claude Code, Cursor, Codex** e altri agenti compatibili) pensato per essere attivato **on-demand** durante sessioni di audit, security review, debugging e code review, mantenendo **0 token** di consumo quando disattivato.

Tutte le skill e i subagenti usano il prefisso `aq-` (nessun conflitto con altri plugin installati) e sono configurati per operare e rispondere **in italiano**.

## Contenuto del Plugin

### Skill (`skills/`)
- **`aq-super-audit`**: Orchestratore master per un **audit a tappeto** in sola lettura che seleziona e applica dinamicamente le skill e i subagenti necessari del kit (`aq-universal-deep-auditor`, `aq-security-audit`, `aq-code-review`, `aq-external-auditor` e, on-demand, `aq-debug-triage` / `aq-code-cleanup`), salvando un report unificato con verdetto `PASS`/`FAIL` sul Desktop (`Super_audit_<nomeprogetto>.md`).
- **`aq-external-auditor`**: Audit di sicurezza e qualità in sola lettura con verdetto netto `PASS` / `FAIL` e report salvato sul Desktop nella cartella `Audit esterno` (`External_audit_<nomeprogetto>.md`).
- **`aq-universal-deep-auditor`**: Auditor adattivo in sola lettura che mappa automaticamente documentazione, stack, controlli UI, link, refusi e codice morto, con supporto opzionale a Puppeteer MCP.
- **`aq-security-audit`**: Threat modeling (STRIDE), hardening OWASP Top 10 (Web + LLM), gestione segreti, supply chain e privacy, corredata da `references/security-checklist.md`.
- **`aq-debug-triage`**: Regola *Stop-the-Line* e triage sistematico in 5 step (*Riproduci → Localizza → Riduci → Correggi → Proteggi*).
- **`aq-code-review`**: Code review su 5 assi (Correttezza, Leggibilità, Architettura, Sicurezza, Performance) con etichette di severità chiare.
- **`aq-code-cleanup`**: Refactoring per leggibilità e riduzione della complessità mantenendo identico il comportamento.

### Subagenti (`agents/`)
- **`aq-security-auditor`**: Revisore dedicato a vulnerabilità, threat modeling e hardening.
- **`aq-code-reviewer`**: Senior code reviewer multi-asse per verifiche pre-merge.

---

## Come Funziona `aq-super-audit` (Audit a Tappeto)

`aq-super-audit` è l'**orchestratore master** del kit: invece di lanciare una singola verifica isolata, analizza prima il progetto (documentazione, stack, entry point, UI, API, DB, test e dipendenze) e **seleziona e coordina automaticamente tutte le skill necessarie** del pacchetto.

### Principi Chiave
- **Sola lettura sul progetto:** non modifica, crea o cancella mai file dentro il repository analizzato.
- **Zero invenzioni:** ogni segnalazione riporta `file:riga` reale (o selettore/URL osservato live) distinguendo tra *Verificato nel codice*, *Verificato nella documentazione*, *Verificato live (Puppeteer MCP)* e *Non verificabile*.

### Selezione Adattiva delle Skill
| Skill / Subagente | Modalità | Ruolo nel Super Audit |
|---|---|---|
| `aq-universal-deep-auditor` | **Sempre attiva (Core)** | Mappa documentazione e stack, inventaria ogni tasto/controllo/link/flusso, cerca refusi, codice morto, tasti o link rotti, anomalie destinatari (`cc` vs `to`) e verifica live via **Puppeteer MCP** se è presente una UI web. |
| `aq-security-audit` + `aq-security-auditor` | **Sempre attiva (Core)** | Threat modeling (STRIDE), trust boundaries, controlli OWASP Top 10 (Web + LLM), auth/IDOR, segreti, SSRF, path traversal, headers/CORS, privacy/PII e audit nativo delle dipendenze. |
| `aq-code-review` + `aq-code-reviewer` | **Sempre attiva (Core)** | Review su 5 assi (Correttezza, Leggibilità, Architettura, Sicurezza, Performance) sui moduli principali e sui flussi critici. |
| `aq-external-auditor` | **Sempre attiva (Chiusura)** | Consolida i risultati eliminando i duplicati ed emette il **verdetto netto `PASS` / `FAIL`** (basato solo su problemi oggettivi `[CRITICO]` e `[ALTO]`). |
| `aq-debug-triage` | **Condizionale (On-Demand)** | Si attiva automaticamente se emergono test falliti, build rotte o errori runtime/console/network, documentando riproduzione e causa radice senza toccare il codice. |
| `aq-code-cleanup` | **Condizionale (Solo Segnalazione)** | Individua punti ad alta complessità accidentale o duplicazioni critiche da inserire nel piano di refactoring consigliato (eventuali modifiche si applicano solo su conferma successiva). |

### Output e Verdetto Finale
Al termine delle 4 tracce di analisi, genera e salva sul Desktop un **unico report unificato**:
- **Windows:** `%USERPROFILE%\Desktop\Audit esterno\Super_audit_<nomeprogetto>.md`
- **macOS / Linux:** `~/Desktop/Audit esterno/Super_audit_<nomeprogetto>.md`

Il report include:
1. **Verdetto Finale (`APPROVATO (PASS)` / `BOCCIATO (FAIL)`)** con le sole correzioni bloccanti necessarie per ottenere il `PASS`.
2. **Matrice Skill Applicate & Copertura** (file, rotte, tasti, link e test effettivamente verificati vs *Non verificabile*).
3. **Mappa Trust Boundaries & Architettura**.
4. **Finding ordinati per gravità** (`[CRITICO]`, `[ALTO]`, `[MEDIO]`, `[BASSO / PULIZIA]`).
5. **Inventario UI, Link & Flussi Critici** e **Piano d'Azione Prioritizzato**.

### Come Avviarlo
Attiva il plugin `aqproject-audit-kit` nel tuo agente (Antigravity, Claude Code, Cursor, Codex, ecc.) e scrivi in chat:
```text
Avvia un super audit a tappeto su questo progetto con aq-super-audit
```

---

## Installazione

### Antigravity CLI
Da repository Git:
```bash
agy plugin install https://github.com/pierok7/aqproject-audit-kit.git
```

Da cartella locale:
```bash
agy plugin install ./aqproject-audit-kit
```

### Claude Code / Altri Agenti (`npx skills`)
Con plugin locale su Claude Code:
```bash
git clone https://github.com/pierok7/aqproject-audit-kit.git
claude --plugin-dir ./aqproject-audit-kit
```

Oppure tramite `skills` CLI (compatibile con Claude Code, Cursor, Codex, ecc.):
```bash
npx skills add pierok7/aqproject-audit-kit
```

## Licenza e Attribuzione

Rilasciato sotto licenza [MIT](LICENSE).  
Le skill `aq-security-audit`, `aq-debug-triage`, `aq-code-cleanup`, `aq-code-review` e i subagenti `aq-security-auditor` / `aq-code-reviewer` includono adattamenti e traduzioni in italiano ispirati a [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (licenza MIT).
