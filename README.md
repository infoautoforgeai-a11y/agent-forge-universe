# Agent Forge Universe

A public collection of 100 focused, open-source projects for **Claude Code**, **OpenAI Codex**, and **Google Antigravity**.

This is the central index and coordination repository. Each project is intended to become an independently usable repository, with portable instructions and adapters where supported.

## Project families

| Family | Focus |
|---|---|
| Agent core | Memory, routing, evaluation, context, workflows and policy |
| Claude Code | Skills, hooks, project setup, review, testing and debugging |
| Codex | Skills, task execution, audits, PRs, migrations and performance |
| Antigravity | Workspace recipes, browser testing, UI, QA and planning |
| MCP | Servers, clients, schemas, permissions, docs and configuration |
| Repository quality | Health, licenses, dependencies, CI, releases and issues |
| Testing | Unit, integration, E2E, contracts, coverage and accessibility |
| Security | Config, threat models, auth, supply chain and verification |
| Browser | Automation, snapshots, links, smoke tests and research |
| LLM/data | RAG, embeddings, retrieval, local models, SQL and observability |

## Compatibility

- **Claude Code:** use project instructions, skills, and hooks where the feature is supported by the installed version.
- **OpenAI Codex:** use portable skills and repository instructions compatible with the current Codex workflow.
- **Google Antigravity:** use workspace and agent recipes, adapting to the currently supported configuration format.

Compatibility is not assumed just because a project has an adapter folder. Each adapter must be tested against the target client and documented.

## Project registry

See [PROJECTS.md](PROJECTS.md) for all 100 projects, descriptions, and direct repository links. The machine-readable source is [catalog/projects.json](catalog/projects.json).

## Standards

- MIT license for original project code unless a repository explicitly documents a different dependency license.
- No API keys, credentials, or personal data committed to source control.
- Local-first defaults and explicit confirmation for destructive or external side effects.
- Tests and a clear README before a project is marked production-ready.
- Do not claim compatibility or functionality until it has been tested.

## Status

The central repository is created. The standalone repositories are being provisioned in batches because GitHub applies secondary limits to rapid repository creation. A project is marked **created** only after GitHub confirms its repository exists; otherwise it remains **planned**.

