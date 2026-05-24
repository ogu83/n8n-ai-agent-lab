# n8n AI Agent Engineering

Companion repository for the **n8n AI Agent Engineering** YouTube series by [Beyond The Developer](https://www.youtube.com/@BeyondTheDeveloper).

**Audience:** Senior engineers who already know Python/LangGraph and want to understand how n8n compares for production AI agent delivery.

---

## Series Overview

| Branch | Episode | What You Build |
|---|---|---|
| [ep1-concepts](../../tree/ep1-concepts) | [n8n 2.0 for Engineers](https://www.youtube.com/@BeyondTheDeveloper) | Architecture diagrams, Python vs n8n comparison table, node taxonomy reference |
| [ep2-persistent-agent](../../tree/ep2-persistent-agent) | Persistent Memory Agent | Slack bot + Redis Chat Memory + 3 Workflow Tool Nodes + HITL email gate |
| [ep3-rag-pipeline](../../tree/ep3-rag-pipeline) | RAG Pipeline in n8n | Qdrant vector search as agent tool — bridges directly to [qdrant-hybrid-search-lab](https://github.com/ogu83/qdrant-hybrid-search-lab) |
| [ep4-production](../../tree/ep4-production) | Production n8n | Self-hosted Docker stack (n8n + Postgres + Redis + Caddy), multi-agent router, governance checklist |

Each branch contains importable `.json` workflow exports alongside companion infrastructure config.

---

## Quick Start

### Prerequisites

- Docker Desktop
- n8n (via Docker — setup in each episode branch)
- OpenAI API key (or swap any provider — n8n supports 14+)
- Brave Search API key (for `search_web` tool)

### Run n8n locally

```bash
git clone https://github.com/ogu83/n8n-ai-agent-lab
cd n8n-ai-agent-lab
git checkout ep2-persistent-agent
cd docker
cp .env.example .env
# Fill in your API keys in .env
docker compose up -d
```

n8n opens at `http://localhost:5678`. Import any workflow from `workflows/*.json` via the n8n UI: **Settings → Import Workflow**.

---

## Cross-Series Dependencies

**Episode 3** connects to the [`qdrant-hybrid-search-lab`](https://github.com/ogu83/qdrant-hybrid-search-lab) repo — the same `products` collection built in that series powers the RAG tool here. See the [Qdrant series](https://www.youtube.com/watch?v=Tl6dfZtXCww) for collection setup if starting from scratch, or use the setup script in `ep3-rag-pipeline`.

---

## Citing This Repo

If you're a client reviewing this series as part of a proposal:

- **n8n agent architecture + self-hosting** → ep1 + ep4
- **Persistent memory across sessions** → ep2 (Redis Chat Memory pattern)
- **RAG knowledge base integration** → ep3 (Qdrant Vector Store node)
- **HITL approval gates for high-stakes actions** → ep2 + ep4

Upwork: [upwork.com/freelancers/oguzkoroglu](https://www.upwork.com/freelancers/oguzkoroglu)

---

## License

MIT
