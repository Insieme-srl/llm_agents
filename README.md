# Agenti AI Insieme

Istruzioni pubbliche per collegare gli assistenti AI ai servizi Insieme.
Il connettore documentato offre accesso a **CasaGest** e **InsiemeAgenda**
tramite OAuth InsiemeID.

## Per iniziare

Copia il breve [prompt di avvio](PROMPT.md) nel tuo assistente. La configurazione
completa, le differenze tra piattaforme e le regole operative sono in
[INSTRUCTIONS.md](INSTRUCTIONS.md).

- **Istruzioni raw:** https://raw.githubusercontent.com/Insieme-srl/llm_agents/main/INSTRUCTIONS.md
- **Endpoint MCP:** https://mcp.gruppoinsieme.it/mcp
- **Trasporto:** Streamable HTTP remoto, con OAuth.
- **Accesso:** utente e agenzia derivano dal login, non da identificativi inseriti
  nella chat.

Il dominio senza `/mcp` è una pagina web, non l’endpoint del protocollo.
Un prompt può guidare la configurazione, ma non aggiunge da solo un connettore
a una piattaforma che richiede un intervento nelle impostazioni.

Prima del login scegli i prodotti e gli accessi desiderati. Puoi consultare
CasaGest e InsiemeAgenda con lo stesso consenso; per creare appuntamenti usa
il [profilo solo Agenda](INSTRUCTIONS.md#3-scope-connessione-e-permessi-casagest-sono-distinti).

**Claude web:** usa direttamente **«Usa il tuo client OAuth» / Opzioni avanzate**
e segui la [procedura dedicata](INSTRUCTIONS.md#claude-web), inserendo l’URL client
indicato e lasciando vuoto il segreto. Non iniziare dall’identità pubblicata di
Claude. Un errore di registrazione, da solo, non prova un problema DCR.
Verifica poi il login dal connettore Claude.

**Mistral web:** segui la [procedura dedicata](INSTRUCTIONS.md#mistral-web).
Il campo «ID client» usa il documento pubblico già predisposto per questa
integrazione; non occorre cercare una voce CIMD nel menu o inventare credenziali.
Il login completo va comunque verificato dal connettore Mistral.

**Meta AI (Muse):** Muse crea sulla propria VM cloud un client MCP per i
server remoti e salva l’integrazione come skill: passagli l’URL
`https://mcp.gruppoinsieme.it/mcp` e segui la
[procedura dedicata](INSTRUCTIONS.md#meta-ai). Trasporto Streamable HTTP e
OAuth InsiemeID; nessun bridge esterno e nessun token nella chat.

## Contenuto

| File | Scopo |
|---|---|
| [INSTRUCTIONS.md](INSTRUCTIONS.md) | Guida completa per utenti e assistenti; include la sezione `RULES`. |
| [PROMPT.md](PROMPT.md) | Unico breve testo da copiare nella conversazione. |
| [oauth/casagest-mcp-remote.json](oauth/casagest-mcp-remote.json) | Identità OAuth pubblica del ponte locale `mcp-remote`, senza segreti. |
| [oauth/casagest-mistral-web.json](oauth/casagest-mistral-web.json) | Identità OAuth pubblica predisposta da Insieme per il connettore CasaGest su Mistral web; flusso completo da collaudare. |
| [oauth/casagest-claude-web.json](oauth/casagest-claude-web.json) | Identità OAuth pubblica predisposta da Insieme per il connettore CasaGest su Claude web; flusso completo da collaudare. |
| [oauth/casagest-muse.json](oauth/casagest-muse.json) | Identità OAuth pubblica predisposta da Insieme per il connettore CasaGest su Meta Muse (callback `agent.meta.ai`); flusso completo da collaudare. |

Le istruzioni coprono OpenCode, Claude, Cursor, VS Code, ChatGPT, Mistral web
e Meta AI (Muse). Preferisci
HTTP remoto nativo; usa il ponte stdio soltanto quando necessario. La guida
distingue gli esempi di configurazione dai collegamenti effettivamente collaudati.

## Riservatezza

Questo repository contiene soltanto documentazione e metadata pubblici.
Non pubblicare account reali, dati di immobili o clienti, token, codici OTP,
URL di callback completi, password, esportazioni del database o log non oscurati.
Le richieste di assistenza su dati personali vanno trattate nei canali privati.
