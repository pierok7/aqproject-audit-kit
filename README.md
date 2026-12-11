# AQProject Audit Kit (`aqproject-audit-kit`)

Plugin modulare per **Antigravity** pensato per essere attivato **on-demand** solo durante sessioni di audit, security review, debugging e code review, mantenendo **0 token** di consumo quando disattivato.

Tutte le skill e i subagenti sono configurati per operare e rispondere **in italiano**.

## Contenuto del Plugin

### Skill (`skills/`)
- **`external-auditor`**: Audit di sicurezza e qualità in sola lettura con verdetto netto `PASS` / `FAIL` e report salvato sul Desktop nella cartella `Audit esterno` (`External_audit_<nomeprogetto>.md`).
- **`universal-deep-auditor`**: Auditor adattivo in sola lettura che mappa automaticamente documentazione, stack, controlli UI, link, refusi e codice morto, con supporto opzionale a Puppeteer MCP.
- **`security-and-hardening`**: Threat modeling (STRIDE), hardening OWASP Top 10 (Web + LLM), gestione segreti, supply chain e privacy, corredata da `references/security-checklist.md`.
- **`debugging-and-error-recovery`**: Regola *Stop-the-Line* e triage sistematico in 5 step (*Riproduci → Localizza → Riduci → Correggi → Proteggi*).
- **`code-review-and-quality`**: Code review su 5 assi (Correttezza, Leggibilità, Architettura, Sicurezza, Performance) con etichette di severità chiare.
- **`code-simplification`**: Refactoring per leggibilità e riduzione della complessità mantenendo identico il comportamento.

### Subagenti (`agents/`)
- **`security-auditor`**: Revisore dedicato a vulnerabilità, threat modeling e hardening.
- **`code-reviewer`**: Senior code reviewer multi-asse per verifiche pre-merge.

## Installazione

Da repository Git:
```bash
agy plugin install https://github.com/pierok7/aqproject-audit-kit.git
```

Da cartella locale:
```bash
agy plugin install ./aqproject-audit-kit
```

> **Nota:** Se hai già installato il plugin `agent-skills` di Addy Osmani, disattivalo prima di attivare `aqproject-audit-kit` per evitare collisioni sui nomi delle skill condivise.

## Licenza e Attribuzione

Rilasciato sotto licenza [MIT](LICENSE).  
Le skill `security-and-hardening`, `debugging-and-error-recovery`, `code-simplification`, `code-review-and-quality` e i subagenti `security-auditor` / `code-reviewer` sono adattati e tradotti in italiano da [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (licenza MIT).
