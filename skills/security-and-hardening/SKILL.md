---
name: security-and-hardening
description: Protegge il codice dalle vulnerabilità (hardening). Usa questa skill quando fai audit su handler di input, gestione autenticazione, autorizzazione, storage dati, integrazioni esterne, upload file, dipendenze o funzionalità AI/LLM, e quando verifichi conformità OWASP Top 10 o privacy (GDPR/CCPA). Rispondi sempre in italiano.
---

# Sicurezza e Hardening (`security-and-hardening`)

> **Lingua obbligatoria:** Tutte le analisi, segnalazioni, tabelle di rischio e risposte prodotte con questa skill devono essere scritte **esclusivamente in italiano**.

## Panoramica

Pratiche di sviluppo *security-first*: tratta ogni input esterno come ostile, ogni segreto come sacro e ogni controllo di autorizzazione come obbligatorio. La sicurezza non è una fase finale: è un vincolo su ogni riga di codice che tocca dati utente, autenticazione o sistemi esterni.

## Quando usarla

- Costruzione o audit di endpoint che accettano input utente
- Implementazione o verifica di autenticazione e autorizzazione
- Salvataggio o trasmissione di dati sensibili / PII / pagamenti
- Integrazione con API esterne, webhook, upload file o funzionalità AI/LLM
- Audit delle dipendenze e della supply chain

## Processo: Prima il Threat Modeling

Applicare controlli senza threat model significa tirare a indovinare. Prima di intervenire, dedica cinque minuti a ragionare come un attaccante:

1. **Mappa i *trust boundaries*:** Dove entrano dati non fidati nel sistema? Richieste HTTP, form, upload, webhook, API di terze parti, **output di LLM**, e anche valori locali scritti da altri processi (argomenti CLI, variabili d'ambiente, nomi file su volumi condivisi). La fiducia segue *chi ha scritto* il valore, non il canale che lo trasporta.
2. **Identifica gli asset critici:** Credenziali, PII, dati di pagamento, azioni admin, movimentazione fondi.
3. **Applica STRIDE su ogni confine:**
   - **S**poofing (impersonificazione) → Autenticazione, verifica firme
   - **T**ampering (manomissione) → Integrità, query parametrizzate, HTTPS
   - **R**epudiation (ripudio) → Audit log degli eventi di sicurezza
   - **I**nformation Disclosure (esposizione dati) → Cifratura, allowlist campi, errori generici
   - **D**enial of Service → Rate limiting, limiti di dimensione, timeout
   - **E**levation of Privilege → Controlli di autorizzazione, principio del minimo privilegio
4. **Scrivi gli *abuse cases* accanto agli use case:** "Come potrei abusare di questa funzione?" — e trasformalo nel primo test.

## Sistema a Tre Livelli

### Sempre (Nessuna Eccezione)
- **Valida ogni input esterno** ai confini di sistema (route API, form handler) tramite schema/allowlist.
- **Parametrizza tutte le query DB** — mai concatenare input utente in SQL/NoSQL/shell.
- **Codifica l'output** per prevenire XSS (usa l'auto-escaping del framework).
- **Usa HTTPS** per ogni comunicazione esterna.
- **Hasha le password** con `bcrypt` (≥12 round), `scrypt` o `argon2`.
- **Imposta i security headers** (`CSP`, `HSTS`, `X-Frame-Options`, `X-Content-Type-Options`).
- **Usa cookie `httpOnly`, `secure`, `sameSite`** (`lax` o `strict`) per le sessioni.
- **Esegui l'audit nativo** del package manager sul lockfile committato prima di ogni rilascio.

### Chiedi Prima (Richiede Conferma Umana)
- Aggiungere o modificare flussi di autenticazione
- Salvare nuove categorie di dati sensibili (PII, pagamenti)
- Aggiungere nuove integrazioni con servizi esterni
- Modificare la configurazione CORS, handler di upload file, rate limiting o permessi/ruoli elevati

### Mai Fare
- **Mai committare segreti** nel repository (API key, password, token)
- **Mai loggare dati sensibili** (password, token, numeri di carta completi)
- **Mai fidarsi della sola validazione lato client** come confine di sicurezza
- **Mai disabilitare security headers** per comodità
- **Mai usare `eval()` o `innerHTML`** con dati forniti dall'utente o da un LLM
- **Mai salvare token di sessione/auth in `localStorage`**
- **Mai esporre stack trace** o dettagli interni degli errori agli utenti

## Controlli Principali di Hardening

- **Injection, XSS e Access Control:** Verifica l'**autorizzazione** su ogni richiesta, non solo l'autenticazione: l'utente autenticato deve possedere o essere autorizzato sulla specifica risorsa (anti-IDOR).
- **Header, CORS e Risposte:** CORS ristretto a una whitelist esplicita di origini; mai `*` con `credentials: true`. Rimuovi campi sensibili (`passwordHash`, reset token) dalle risposte API.
- **SSRF (Server-Side Request Forgery):** Per URL influenzati dall'utente (webhook, import da URL, proxy immagini), usa allowlist di schema e host, risolvi i record DNS bloccando IP privati/loopback/link-local (`169.254.169.254`) per IPv4 e IPv6, e vieta i redirect.
- **Operazioni distruttive su path derivati (`delete`/`move`/`overwrite`):** Prima dell'operazione verifica tutte e tre le condizioni: target risolto (dopo `realpath` sui symlink) dentro una **root in allowlist**, almeno un livello **sotto** tale root, ed evidenza di **ownership** letta prima della chiamata.
- **Rate Limiting:** Limita le API e in modo stretto gli endpoint di autenticazione (es. ≤10 tentativi / 15 min), usando uno store condiviso se girano più istanze.
- **Dipendenze e Supply Chain:** Un solo lockfile per confine di installazione; blocca gli script `postinstall` non revisionati prima della prima esecuzione; non eseguire `npm audit fix --force` automaticamente; controlla provenance e typosquatting sui nuovi pacchetti.
- **Dati Personali e Privacy:** Classifica i campi (non-personali, PII, sensibili), raccogli solo per scopi dichiarati, imposta TTL/retention e garantisci cancellazione reale (inclusi backup, cache e indici).
- **Funzionalità AI / LLM:** Tratta l'output del modello come input non fidato (LLM05); applica i permessi nel codice e non nel system prompt (LLM01); tieni segreti e dati di altri tenant fuori dal contesto (LLM02/LLM07); conferma le azioni distruttive dei tool (LLM06); limita token, rate e ricorsione (LLM10).

## Checklist di Riferimento

Per le verifiche dettagliate (snippet path traversal, matrice `npm`/`pnpm`/`Yarn`, Security Headers, CORS, OWASP Top 10 Web e LLM), consulta:
- [references/security-checklist.md](references/security-checklist.md)

## Razionalizzazioni Comuni (Da Respingere)

| Scusa | Realtà |
|---|---|
| "È uno strumento interno, la sicurezza non serve" | Gli strumenti interni vengono compromessi. Gli attaccanti cercano l'anello più debole. |
| "Aggiungeremo la sicurezza dopo" | Mettere in sicurezza a posteriori costa 10 volte di più. |
| "Il framework gestisce già tutto" | Il framework fornisce strumenti, non garanzie se usato male. |
| "È solo un prototipo" | I prototipi finiscono in produzione. Buone abitudini dal giorno zero. |
| "È solo output di un LLM, è solo testo" | Quel testo può essere SQL, un tag `<script>` o un comando shell. |
| "L'audit dipendenze è passato, quindi è sicuro" | Gli audit vedono solo advisory noti, non pacchetti malevoli nuovi o script `postinstall`. |

## Red Flags (Segnali di Allarme)

- Input utente o output LLM passati direttamente a query DB, comandi shell, `eval` o DOM
- Operazioni `delete`/`move`/`overwrite` su path derivati senza risoluzione symlink + allowlist root + verifica ownership
- Segreti nel codice o nella history Git; `.env` non in `.gitignore`
- Endpoint API senza autenticazione/autorizzazione o CORS con `*`
- Stack trace o query SQL esposti nelle risposte HTTP
- Dipendenze con vulnerabilità critiche raggiungibili o lockfile multipli in conflitto

## Verifica Finale

Prima di approvare codice critico per la sicurezza:
- [ ] Audit nativo dipendenze pulito (nessun finding critico/alto raggiungibile non mitigato)
- [ ] Nessun segreto nel codice o nella history Git
- [ ] Tutti gli input validati ai confini di sistema
- [ ] Operazioni distruttive su filesystem protette con risoluzione symlink, allowlist root e ownership
- [ ] Autenticazione e autorizzazione (anti-IDOR) verificate su ogni endpoint protetto
- [ ] Security headers e CORS restrittivo attivi
- [ ] Errori generici verso l'esterno (nessun dettaglio interno)
- [ ] Rate limiting attivo sugli endpoint di autenticazione
- [ ] Nessun SSRF su fetch lato server; output LLM trattato come non fidato
- [ ] Dati personali minimizzati con retention e percorso di cancellazione funzionante
