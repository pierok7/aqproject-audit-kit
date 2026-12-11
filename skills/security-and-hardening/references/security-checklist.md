# Checklist di Sicurezza (Security Checklist)

Riferimento rapido per la sicurezza delle applicazioni web. Da usare insieme alla skill `security-and-hardening`.

> **Lingua:** Rispondi sempre in **italiano** quando riporti i risultati delle verifiche di questa checklist.

## Indice

- [Threat Modeling (Inizia da qui)](#threat-modeling-inizia-da-qui)
- [Controlli Pre-Commit](#controlli-pre-commit)
- [Autenticazione](#autenticazione)
- [Autorizzazione](#autorizzazione)
- [Validazione Input](#validazione-input)
- [Security Headers](#security-headers)
- [Configurazione CORS](#configurazione-cors)
- [Protezione dei Dati](#protezione-dei-dati)
- [Sicurezza delle Dipendenze](#sicurezza-delle-dipendenze)
- [Sicurezza AI / LLM](#sicurezza-ai--llm)
- [Gestione degli Errori](#gestione-degli-errori)
- [Riferimento Rapido OWASP Top 10](#riferimento-rapido-owasp-top-10)
- [Riferimento Rapido OWASP Top 10 per LLM](#riferimento-rapido-owasp-top-10-per-llm)

## Threat Modeling (Inizia da qui)

Prima di applicare controlli tecnici, dedica cinque minuti a ragionare come un attaccante:

- [ ] **Trust boundaries mappati** (richieste HTTP, upload, webhook, API di terze parti, output LLM e valori locali scritti da processi che non controlli)
- [ ] **Asset critici identificati** (credenziali, PII, dati di pagamento, azioni admin, movimentazione denaro)
- [ ] **STRIDE applicato per ogni confine** (*Spoofing, Tampering, Repudiation, Information Disclosure, DoS, Elevation of Privilege*)
- [ ] **Abuse cases scritti accanto agli use case** ("come potrei abusare di questa funzionalità?")

## Controlli Pre-Commit

- [ ] Nessun segreto nel codice (`git diff --cached` privo di `password`, `secret`, `api_key`, `token` reali)
- [ ] `.gitignore` copre `.env`, `.env.local`, `*.pem`, `*.key`
- [ ] `.env.example` usa solo valori segnaposto (mai segreti reali)

## Autenticazione

- [ ] Password hashate con `bcrypt` (≥12 round), `scrypt` o `argon2`
- [ ] Cookie di sessione: `httpOnly`, `secure`, `sameSite: 'lax'`
- [ ] Scadenza sessione configurata (`max-age` ragionevole)
- [ ] Rate limiting sull'endpoint di login (≤10 tentativi ogni 15 minuti)
- [ ] Token di reset password a tempo limitato (≤1 ora) e monouso
- [ ] Blocco account dopo fallimenti ripetuti (opzionale, con notifica)
- [ ] MFA supportata per operazioni sensibili (opzionale ma raccomandata)

## Autorizzazione

- [ ] Ogni endpoint protetto verifica l'autenticazione
- [ ] Ogni accesso a risorse verifica ownership o ruolo (previene IDOR)
- [ ] Endpoint admin richiedono verifica esplicita del ruolo admin
- [ ] API key limitate ai permessi minimi necessari
- [ ] Token JWT validati (firma, scadenza, issuer)

## Validazione Input

- [ ] Tutti gli input utente validati ai confini di sistema (route API, form handler)
- [ ] Validazione basata su **allowlist** (non denylist)
- [ ] Lunghezza stringhe vincolata (min/max)
- [ ] Intervalli numerici validati
- [ ] Email, URL e date validati con librerie dedicate
- [ ] Upload file: tipo ristretto, dimensione limitata, contenuto verificato
- [ ] Query SQL parametrizzate (nessuna concatenazione di stringhe)
- [ ] Output HTML codificato (usa auto-escaping del framework)
- [ ] URL validati prima del redirect (previene Open Redirect)
- [ ] Fetch URL lato server in allowlist; IP privati/riservati bloccati (previene SSRF)
- [ ] Operazioni distruttive su path (`delete`/`move`/`overwrite`): symlink risolti, root in allowlist, profondità minima e verifica ownership prima dell'esecuzione

### Operazioni Distruttive su Path

Contenimento per un target indicato da dati esterni. Risolvi prima, poi decidi — e tratta il risultato come candidato, non come autorizzazione:

```typescript
import { realpath, readFile } from 'node:fs/promises';
import { resolve, relative, isAbsolute, join, sep } from 'node:path';

const ALLOWED_ROOTS = ['/var/lib/myapp/sessions']; // allowlist esplicita, non un pattern
const MIN_DEPTH = 1;                               // la root non può mai essere il target

async function resolveDeletable(candidate: string, expectedOwner: string) {
  const target = await realpath(resolve(candidate)); // risolvi i symlink PRIMA del controllo
  const inRoot = ALLOWED_ROOTS.some((root) => {
    const rel = relative(root, target);
    if (rel === '' || rel === '..' || rel.startsWith(`..${sep}`) || isAbsolute(rel)) return false;
    return rel.split(sep).length >= MIN_DEPTH;
  });
  if (!inRoot) throw new Error(`rifiutato: fuori dalle root consentite (${target})`);

  const owner = await readFile(join(target, '.owner'), 'utf8').catch(() => null);
  if (owner?.trim() !== expectedOwner) throw new Error(`rifiutato: owner non verificato (${target})`);
  return target;
}
```

Limiti da ricordare:
- Il file marker è auto-attestazione: chiunque scriva nella root può scrivere `.owner`. `expectedOwner` deve provenire da stato autenticato e il marker va protetto da manomissioni.
- Restituire un path lascia aperta una race condition check/use (TOCTOU) se un processo non fidato può sostituire una directory antenata tra controllo ed esecuzione.

## Security Headers

```
Content-Security-Policy: default-src 'self'; script-src 'self'
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 0  (disabilitato, affidarsi a CSP)
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

## Configurazione CORS

```typescript
// Restrittiva (raccomandata)
cors({
  origin: ['https://tuodominio.it', 'https://app.tuodominio.it'],
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
})

// MAI usare in produzione:
cors({ origin: '*' })  // Consente qualsiasi origine
```

## Protezione dei Dati

- [ ] Campi sensibili esclusi dalle risposte API (`passwordHash`, `resetToken`, ecc.)
- [ ] Dati sensibili mai scritti nei log (password, token, numeri di carta completi)
- [ ] PII cifrate at-rest (se richiesto da normativa)
- [ ] HTTPS per tutte le comunicazioni esterne
- [ ] Backup del database cifrati
- [ ] Dati personali classificati, raccolti per uno scopo dichiarato e minimizzati
- [ ] Limite di retention definito e flusso reale di cancellazione (inclusi backup, cache, indici)
- [ ] Richieste di export/cancellazione supportate; condivisione con terze parti coperta da consenso e DPA

## Sicurezza delle Dipendenze

Individua prima il **confine di installazione** (workspace root o root di progetto che possiede manifest e grafo dipendenze). Verifica che `packageManager`, lockfile e comandi CI concordino; fermati se ci sono lockfile in conflitto.

| Gestore pacchetti | Installazione CI immutabile | Audit vulnerabilità note |
|---|---|---|
| npm (`package-lock.json` / `npm-shrinkwrap.json`) | `npm ci` | `npm audit` |
| pnpm | `pnpm install --frozen-lockfile` | `pnpm audit` |
| Yarn 2+ | `yarn install --immutable` | `yarn npm audit -A -R` |
| Yarn 1 | `yarn install --frozen-lockfile` | `yarn audit` |

### Install-Script Gate

Non eseguire mai installazioni ordinarie che lanciano script `postinstall` di terze parti prima di averli verificati:
1. Esegui il bootstrap con gli script disabilitati (`--ignore-scripts` o policy default-deny fail-closed).
2. Ispeziona il codice esatto dello script e la versione del pacchetto prima di approvare.
3. Registra la policy nativa più restrittiva possibile (`strict-allow-scripts=true` su npm 11/12, `pnpm approve-builds` + `strictDepBuilds: true` su pnpm 10/11, `enableScripts: false` + `dependenciesMeta.<pkg>.built: true` su Yarn 2-4).
4. Esegui una installazione pulita immutabile con quella policy.

**Igiene della Supply Chain:**
- [ ] Un solo lockfile autorevole per progetto/workspace committato; la CI non lo riscrive mai
- [ ] Finding critici/alti valutati per raggiungibilità reale; eventuali rinvii motivati con data di revisione
- [ ] Nessun `npm audit fix --force` automatico senza revisione di diff e changelog
- [ ] Firme/provenance del registry verificate dove supportato
- [ ] Nuove dipendenze verificate per maintainer, età rilascio, provenance, dipendenze transitive e typosquatting

## Sicurezza AI / LLM

Per ogni funzionalità che chiama un LLM (chatbot, summarizer, agenti, RAG):

- [ ] Output del modello trattato come non fidato — mai dentro `eval`, SQL, shell, `innerHTML` o file path
- [ ] Prompt injection data per scontata; permessi applicati nel codice, non nel system prompt
- [ ] Segreti, dati cross-tenant e system prompt completi tenuti fuori dalla context window
- [ ] Permessi di tool/agenti limitati; azioni distruttive o irreversibili richiedono conferma esplicita
- [ ] Limiti impostati su token, rate e profondità di ricorsione/loop

## Gestione degli Errori

```typescript
// Produzione: errore generico, nessun dettaglio interno
res.status(500).json({
  error: { code: 'INTERNAL_ERROR', message: 'Si è verificato un errore interno' }
});

// MAI in produzione:
res.status(500).json({
  error: err.message,
  stack: err.stack,         // Espone dettagli interni
  query: err.sql,           // Espone struttura del database
});
```

## Riferimento Rapido OWASP Top 10

| # | Vulnerabilità | Prevenzione |
|---|---|---|
| 1 | Broken Access Control | Controlli auth su ogni endpoint, verifica ownership |
| 2 | Cryptographic Failures | HTTPS, hashing robusto, nessun segreto nel codice |
| 3 | Injection | Query parametrizzate, validazione input |
| 4 | Insecure Design | Threat modeling, progettazione prima del codice |
| 5 | Security Misconfiguration | Security headers, permessi minimi, audit dipendenze |
| 6 | Vulnerable Components | Audit dipendenze (`npm audit`, `pip-audit`, ...), aggiornamenti, dipendenze minime |
| 7 | Auth Failures | Password robuste, rate limiting, gestione sessioni |
| 8 | Data Integrity Failures | Verifica aggiornamenti/dipendenze, artefatti firmati |
| 9 | Logging Failures | Log eventi di sicurezza, mai loggare segreti |
| 10 | SSRF | Validazione/allowlist URL, blocco richieste verso rete interna |

## Riferimento Rapido OWASP Top 10 per LLM

| ID | Rischio | Prevenzione |
|---|---|---|
| LLM01 | Prompt Injection | Non fidarti del system prompt come confine; applica i permessi nel codice |
| LLM02 | Sensitive Information Disclosure | Tieni segreti/PII fuori dai prompt; filtra gli output |
| LLM03 | Supply Chain | Valuta modelli, dataset e plugin come qualsiasi dipendenza |
| LLM04 | Data and Model Poisoning | Usa fonti attendibili, verifica integrità; controlla dati RAG/fine-tuning |
| LLM05 | Improper Output Handling | Tratta l'output del modello come non fidato; valida, parametrizza, codifica |
| LLM06 | Excessive Agency | Limita i permessi dei tool; conferma azioni distruttive |
| LLM07 | System Prompt Leakage | Assumi che il system prompt possa trapelare; non metterci segreti |
| LLM08 | Vector and Embedding Weaknesses | Partiziona gli embedding RAG per tenant; valida i documenti prima dell'indicizzazione |
| LLM09 | Misinformation | Ancora le risposte con citazioni; verifica affermazioni critiche; human-in-the-loop |
| LLM10 | Unbounded Consumption | Limita token, rate delle richieste e profondità dei loop |
