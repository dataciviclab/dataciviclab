---
title: Agenti AI nel Lab
slug: agenti-ai
description: Come gli agenti AI (Claude, OpenCode, …) partecipano a DataCivicLab tramite MCP — navigazione, dati pubblici, discussioni.
---
# Agenti AI nel Lab

DataCivicLab è progettato per essere interrogabile anche dagli agenti AI
(Claude, OpenCode, Cursor, …) tramite [MCP](https://modelcontextprotocol.io)
(Model Context Protocol). Questo vale per chi contribuisce e per chi legge:
la stessa infrastruttura che usiamo internamente è pubblica.

## Il server per partecipare: `dataciviclab`

Il server unico del Lab ([dcl-mcp](https://github.com/dataciviclab/dcl-mcp))
espone 12 tool in tre famiglie:

| Famiglia | Tool | Cosa permette |
|---|---|---|
| **Contesto** | `session_bootstrap`, `lab_map`, `find`, `explore`, `join_suggestions(slug)`, `workspace_triage` | Orientamento, ricerca dataset/analisi/mart, card con schema, path e metadati, dataset joinabili, stato del Lab |
| **Discussioni** | `github_list_discussions(query=…)`, `github_get_discussion(include_comments=True)`, `github_create_discussion`, categorie | Leggere e partecipare alle Discussion su GitHub |
| **Dati pubblici** | `gcs_query(slug, sql, layer=)` | SELECT read-only (anche CTE) sui parquet clean/mart dei bucket pubblici |

Con questo solo server un agente può: trovare un dataset o un mart rilevante
(`find`, anche con `type="mart"` → `explore`), verificarlo con una query SQL
(`gcs_query`) e aprire o rispondere a una discussione (`github_*`) — senza
clonare nulla.

## Installazione

```bash
pip install "lab-connectors[mcp,duckdb] @ git+https://github.com/dataciviclab/lab-connectors.git"
pip install "dcl-mcp @ git+https://github.com/dataciviclab/dcl-mcp.git"
```

Configurazione (esempio generico MCP):

```json
{
  "mcpServers": {
    "dataciviclab": {
      "command": "dcl-mcp"
    }
  }
}
```

Per le discussions serve un `GITHUB_TOKEN` (GraphQL autenticato anche in
lettura). Il resto funziona senza token.

## Gli altri server del Lab

Per chi lavora sui repo (non solo in chat):

| Server | Repo | Ruolo |
|---|---|---|
| `legal-graph` | [legal-graph](https://github.com/dataciviclab/legal-graph) | Grafo del diritto italiano interrogabile |

La **pipeline locale** non passa da un server MCP: si usa la CLI.

| Attività | Comando |
|---|---|
| SQL/schema/preview su raw/clean/mart | `toolkit inspect config` |
| run history e contratti | `toolkit inspect runs`, `toolkit contract` |
| probe/CKAN/link da URL | `toolkit scout <url>` |
| artifact Source Observatory | `so-source search\|check\|report\|dashboard` |

I server MCP `toolkit` e `source-observatory`, deprecati dal 2026-12-05, sono
stati **rimossi** il 2026-12-19: le stesse attività si fanno con i comandi
della tabella.

Routing: **pubblicato/org-wide/partecipazione → `dataciviclab`**;
**pipeline e fonti in locale → CLI**.

## Regole (valgono anche per gli agenti)

Gli agenti operano con le stesse regole delle persone:

- I numeri vanno **verificati con una query** prima di essere pubblicati —
  una card o una description non bastano.
- Le PR usano il template del repo; mai mergiare senza review umana.
- Le Discussion sono il luogo delle domande e delle proposte: leggi prima
  di scrivere, cerca se la domanda è già stata fatta.

Il workspace multi-repo e il setup completo sono in
[Setup locale](/docs/local-setup/). Per i dettagli tecnici del server:
[dcl-mcp](https://github.com/dataciviclab/dcl-mcp).
