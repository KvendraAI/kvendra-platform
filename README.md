<p align="center">
  <img alt="Kvendra" src="https://kvendra.com/brand-assets/press-kit/svg/kvendra-lockup-color-on-light.svg#gh-light-mode-only" width="360">
  <img alt="Kvendra" src="https://kvendra.com/brand-assets/press-kit/svg/kvendra-lockup-color-on-dark.svg#gh-dark-mode-only" width="360">
</p>

<p align="center">
  <strong>Self-hosted knowledge base engine for AI agents.</strong><br>
  <sub>Typed entities and relations · Drafts that go live together · Change history · Semantic search with your own embeddings · MCP server</sub>
</p>

<p align="center">
  <a href="#install">Quickstart</a> &nbsp;·&nbsp;
  <a href="docs/mcp-tools.md">MCP tools</a> &nbsp;·&nbsp;
  <a href="docs/embeddings.md">Embeddings</a> &nbsp;·&nbsp;
  <a href="https://kvendra.dev">kvendra.dev</a> &nbsp;·&nbsp;
  <a href="https://kvendra.com/llms.txt">llms.txt</a>
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-0A0B0D?style=flat-square&labelColor=0A0B0D"></a>
  <img alt="Status: alpha" src="https://img.shields.io/badge/status-0.1.0--alpha.2-0A0B0D?style=flat-square&labelColor=0A0B0D">
  <a href="https://hub.docker.com/r/kvendra/kvendra-platform"><img alt="Docker image" src="https://img.shields.io/badge/docker-kvendra%2Fkvendra--platform-0A0B0D?style=flat-square&labelColor=0A0B0D"></a>
</p>

<hr>

> **Status:** alpha (`0.1.0-alpha.2`). Maintained for security fixes only; active development happens in [hosted Kvendra](https://kvendra.com).

kvendra-platform is the open engine behind Kvendra: one Postgres, one MCP endpoint, and a typed record of what a software project decided, required, tested and released. Coding agents read and write that record across sessions, so each new session starts from the project's decisions and their reasons, not from a blank chat.

It runs on your machine with Docker Compose. Single-tenant by design, AGPL-3.0.

> **Working as a team?** [Hosted Kvendra](https://kvendra.com) is the multi-tenant version: workspaces with their own schema, roles and permissions, approvals, a shared inbox for agents and people, and managed embeddings. Nothing to operate. [See plans →](https://kvendra.com/pricing)

## Capabilities

| Capability | What it gives you |
|---|---|
| **Typed knowledge graph** | 20 entity types — requirements, decisions, tests, runs, releases, roadmaps, standards, docs, config — and 14 relation types, validated on every write. |
| **Change history** | Every update stores a new version and a required change summary. Read the history back with the entry. |
| **Conflict-safe writes (CAS)** | Pass `expected_version`: a stale write gets `VERSION_CONFLICT` instead of overwriting someone else's change. |
| **Draft change sets** | Open a transaction, create entries as drafts, then activate them together or cancel the transaction. Known alpha limitation: an entry created with an explicit `status` inside a transaction is live at once. |
| **Session recovery** | `txn_check_interrupted` lists the transactions a stopped session left open, so the next one can finish or cancel them. |
| **Semantic and structured retrieval** | Cosine search over pgvector, nearest related entries, and boolean filters on type, project, component, status and tags. |
| **Bring your own embeddings** | Any OpenAI-compatible endpoint, a local Ollama to run the whole stack offline, or a deterministic mock for CI (no semantic meaning). |
| **Self-describing** | Help topics served by the engine, and error codes that name the topic to read. |
| **Layered configuration** | Config entries merge user → project → project-user. |
| **Operable** | `/healthz`, Prometheus `/metrics`, and a signed multi-arch image with an SPDX SBOM. |

## What you can build

| Use case | What it's for |
|---|---|
| **Agent project memory** | Decisions, standards and their reasons that your coding agent reads at the start of each session |
| **Decision log** | ADRs linked to the requirements and components they affect |
| **Requirement-to-evidence trail** | Requirement → test → run → release, linked in one graph |
| **Offline knowledge base** | The whole stack on a laptop with Ollama, no account needed |
| **Custom agent backend** | A typed, transactional store behind your own MCP agents |

## Install

```bash
git clone https://github.com/KvendraAI/kvendra-platform
cd kvendra-platform
docker compose up -d

curl http://localhost:7777/healthz
# {"status":"ok","schema_version":"v1.0"}

cat ./data/auth.token   # bearer token, created on first start (mode 0600)
```

Prefer a prebuilt stack with Postgres, the engine, a local Ollama and backups? Use [`kvendra-reference-stack`](https://github.com/KvendraAI/kvendra-reference-stack).

## Connect your agent

```json
{
  "mcpServers": {
    "kvendra-platform": {
      "type": "http",
      "url": "http://localhost:7777/mcp",
      "headers": { "Authorization": "Bearer <token from ./data/auth.token>" }
    }
  }
}
```

Put it in `.mcp.json` (project) or `~/.claude/settings.json` and restart Claude Code. The 14 tools appear as `kvendra-platform__*`.

## Read and write

Record a decision and the requirement it affects as drafts, then publish both at once:

```text
txn_create      { "project_id": "DEMO", "type": "feature", "started_by": "me" }
entity_create   { "entity_type": "REQ", "project_id": "DEMO", "title": "Export to CSV", "txn_id": "<txn>" }
entity_create   { "entity_type": "ADR", "project_id": "DEMO", "title": "Stream exports, do not buffer",
                  "relations": [{ "type": "affects", "target": "<req id>" }], "txn_id": "<txn>" }
txn_activate    { "txn_id": "<txn>", "activated_by": "me" }
```

Find it again later, by meaning or by filter:

```text
entity_search   { "query": "how do we export large files", "project_id": "DEMO" }
entity_query    { "entity_type": "ADR", "project_id": "DEMO", "status": "active" }
```

Full schemas: [`docs/mcp-tools.md`](docs/mcp-tools.md).

## Security & scope

- **Single-tenant:** one instance, one knowledge base, one Postgres.
- **Token auth:** a bearer token is generated on first start in `./data/auth.token` (mode 0600). The engine reads the file on every check, so rotating it needs no restart.
- **Runs where you run it:** with a local Ollama for embeddings, the whole stack runs offline on your machine.
- **Before you expose the host:** the default `docker-compose.yml` publishes port 7777 and PostgreSQL 5432 on all interfaces, with the PostgreSQL password `kvendra`. On a shared network, bind both ports to `127.0.0.1` and set your own password.
- **Signed releases:** images are signed with cosign (keyless) and ship an SPDX SBOM.
- **Not in the open engine:** multi-tenancy, roles, identity providers, managed embeddings, and the work cycle (specs, proof per criterion, releases with checks). Those are part of hosted Kvendra — [kvendra.com](https://kvendra.com).

## Hosted Kvendra

This engine is single-tenant: one instance, one knowledge base, one token. For a team, [hosted Kvendra](https://kvendra.com) runs the same tool names as a managed, multi-tenant service and adds what the open engine leaves out.

| | kvendra-platform (this repo) | Hosted Kvendra |
|---|---|---|
| **Tenancy** | Single-tenant, one instance | Multi-tenant: each workspace has its own schema |
| **Workspaces** | One knowledge base | One account, several workspaces (Team and up) |
| **People** | One bearer token | Roles and permissions: each role opens its own doors (Team and up) |
| **Review** | — | A member's change to a decision waits for a second signature (Team and up) |
| **Coordination** | — | A shared inbox for agents and people (Team and up) |
| **Embeddings** | Bring your own | Managed |
| **Work cycle** | — | Specs, proof per criterion, releases with checks |
| **Operations** | You run it | Hosted: nothing to install or operate |

[Compare plans at kvendra.com/pricing →](https://kvendra.com/pricing)

## Clients & related projects

| Client | Use it for | Where |
|---|---|---|
| **MCP over HTTP** | connect Claude Code or any MCP client to `POST /mcp` | [MCP tools](docs/mcp-tools.md) |
| **JSON-RPC** | call the same 14 tools from any language | [MCP tools](docs/mcp-tools.md) |
| **kvendra-skills** | Claude Code plugin with the Kvendra workflows, built for hosted Kvendra; uses the same tool names (MIT) | [KvendraAI/kvendra-skills](https://github.com/KvendraAI/kvendra-skills) |
| **kvendra-cli** | local capability broker and vault for agent credentials (Apache-2.0) | [KvendraAI/kvendra-cli](https://github.com/KvendraAI/kvendra-cli) |
| **Reference stack** | Docker Compose with Postgres, the engine, Ollama and backups (MIT) | [KvendraAI/kvendra-reference-stack](https://github.com/KvendraAI/kvendra-reference-stack) |

## Docs

- [MCP tool reference](docs/mcp-tools.md) · [Embeddings providers](docs/embeddings.md)
- [kvendra.dev](https://kvendra.dev) — developer portal, labs and the engine manual

## Build and test

```bash
npm ci
npm run build
npm run lint && npm run typecheck
npm test                 # unit + integration (needs PostgreSQL with pgvector)
npm run test:e2e         # needs the compose stack running
```

Node 20+, PostgreSQL 16 with pgvector.

## Contributing

Open an issue before sending a large change; a concrete problem statement is the fastest way in.

## License

[AGPL-3.0-only](LICENSE). **Section 13 in plain English:** if you modify kvendra-platform and offer it as a network service to third parties, you must publish your modifications under AGPL-3.0. Using it inside your own team, laptop or CI does not trigger §13.

Hosted Kvendra (`kvendra-enterprise`) is a separate proprietary product and is not covered by this license.

---

[kvendra.com](https://kvendra.com) · [kvendra.dev](https://kvendra.dev) · hello@kvendra.ai
