# AQProject Audit Kit (`aqproject-audit-kit`)

Plugin modulare per **Antigravity** pensato per essere attivato **on-demand** solo durante sessioni di audit, security review, debugging e code review, mantenendo **0 token** di consumo quando disattivato.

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
