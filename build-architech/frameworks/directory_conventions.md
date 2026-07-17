# Framework: Directory Conventions

Quy Æ°á»›c Ä‘áº·t tÃªn thÆ° má»¥c vÃ  file cho dá»± Ã¡n AI Agent / Fullstack Python. DÃ¹ng trong Phase 6a khi sinh cáº¥u trÃºc thÆ° má»¥c.

## Quy táº¯c Ä‘áº·t tÃªn

| Loáº¡i | Convention | VÃ­ dá»¥ |
|---|---|---|
| ThÆ° má»¥c Python | snake_case | `src/mcp_server/`, `src/rag/` |
| File Python | snake_case.py | `monitor_agent.py`, `llm_factory.py` |
| ThÆ° má»¥c docs | kebab-case | `docs/data-flow.md` |
| File config | UPPER_CASE hoáº·c kebab | `.env`, `docker-compose.yml` |
| Test file | `test_` prefix | `test_monitor_agent.py` |

## Cáº¥u trÃºc chuáº©n cho AI Agent System

```
project-root/
â”œâ”€â”€ README.md                   # Báº¯t buá»™c: overview, install, quick start
â”œâ”€â”€ .env.example                # Báº¯t buá»™c: template vá»›i comment tá»«ng biáº¿n
â”œâ”€â”€ .gitignore
â”œâ”€â”€ requirements.txt            # Python: pinned versions
â”œâ”€â”€ Dockerfile
â”œâ”€â”€ docker-compose.yml
â”œâ”€â”€ LICENSE
â”‚
â”œâ”€â”€ docs/                       # TÃ i liá»‡u ká»¹ thuáº­t
â”‚   â”œâ”€â”€ architecture.md         # C4 Level 1+2, design decisions
â”‚   â”œâ”€â”€ data-flow.md            # Luá»“ng dá»¯ liá»‡u Ä‘áº§y Ä‘á»§
â”‚   â”œâ”€â”€ api-docs.md             # API contract
â”‚   â”œâ”€â”€ GETTING_STARTED.md      # Checklist cho ngÆ°á»i má»›i
â”‚   â””â”€â”€ decisions/              # ADR files
â”‚       â””â”€â”€ ADR-001-xxx.md
â”‚
â”œâ”€â”€ src/                        # Source code
â”‚   â”œâ”€â”€ agents/                 # AI Agents (1 file = 1 agent)
â”‚   â”œâ”€â”€ api/                    # API layer
â”‚   â”‚   â”œâ”€â”€ main.py
â”‚   â”‚   â”œâ”€â”€ routes/
â”‚   â”‚   â””â”€â”€ middleware/
â”‚   â”œâ”€â”€ core/                   # Config, logging, exceptions
â”‚   â”œâ”€â”€ orchestration/          # Workflow orchestration
â”‚   â”œâ”€â”€ mcp_server/             # MCP adapter
â”‚   â”‚   â”œâ”€â”€ server.py
â”‚   â”‚   â”œâ”€â”€ tools/
â”‚   â”‚   â””â”€â”€ resources/
â”‚   â”œâ”€â”€ rag/                    # RAG pipeline
â”‚   â”‚   â”œâ”€â”€ indexer.py
â”‚   â”‚   â”œâ”€â”€ retriever.py
â”‚   â”‚   â””â”€â”€ documents/          # Source documents
â”‚   â”œâ”€â”€ channels/               # Output channels
â”‚   â”œâ”€â”€ models/                 # LLM factory
â”‚   â”œâ”€â”€ memory/                 # Conversation memory
â”‚   â”œâ”€â”€ resilience/             # Offline/degraded mode
â”‚   â”œâ”€â”€ audit/                  # Audit logging
â”‚   â””â”€â”€ utils/                  # Shared utilities
â”‚
â”œâ”€â”€ tests/
â”‚   â”œâ”€â”€ unit/                   # Mock táº¥t cáº£ external deps
â”‚   â”œâ”€â”€ integration/            # Real services, mock LLM
â”‚   â””â”€â”€ e2e/                    # Full stack
â”‚
â”œâ”€â”€ infra/
â”‚   â”œâ”€â”€ docker/
â”‚   â”œâ”€â”€ k8s/
â”‚   â””â”€â”€ terraform/
â”‚
â”œâ”€â”€ scripts/                    # One-time / utility scripts
â”‚   â”œâ”€â”€ seed_data.py
â”‚   â””â”€â”€ test_connections.py
â”‚
â””â”€â”€ simulations/                # Mock data, test fixtures
```

## README.md báº¯t buá»™c á»Ÿ Má»ŒI thÆ° má»¥c

Má»—i thÆ° má»¥c PHáº¢I cÃ³ `README.md` tráº£ lá»i 3 cÃ¢u há»i:
1. **ThÆ° má»¥c nÃ y chá»©a gÃ¬?** (1 cÃ¢u)
2. **Ai/cÃ¡i gÃ¬ dÃ¹ng nÃ³?** (upstream dependency)
3. **NÃ³ dÃ¹ng cÃ¡i gÃ¬?** (downstream dependency)

### Template README thÆ° má»¥c

```markdown
# tÃªn-thÆ°-má»¥c/

> [1 cÃ¢u mÃ´ táº£ má»¥c Ä‘Ã­ch]

## Ná»™i dung
[Liá»‡t kÃª file quan trá»ng + mÃ´ táº£ ngáº¯n]

## DÃ¹ng bá»Ÿi
[Module nÃ o import/gá»i thÆ° má»¥c nÃ y]

## Phá»¥ thuá»™c vÃ o
[Module nÃ o thÆ° má»¥c nÃ y cáº§n]

## Ghi chÃº
[Gotchas, thá»© tá»± khá»Ÿi Ä‘á»™ng, Ä‘iá»u Ä‘áº·c biá»‡t cáº§n biáº¿t]
```

## .env.example chuáº©n

```bash
# === LLM Configuration ===
OPENAI_API_KEY=           # Required: OpenAI API key â€” get from platform.openai.com
ANTHROPIC_API_KEY=        # Optional: fallback LLM provider
LLM_PRIMARY_PROVIDER=openai  # openai | anthropic | gemini

# === External APIs ===
DMIS_API_KEY=             # Required: DMIS Sandbox API key (phÃ¡t táº¡i hackathon)
DMIS_BASE_URL=https://sandbox.dma-a.vn

# === Database ===
SUPABASE_URL=             # Required: Supabase project URL
SUPABASE_ANON_KEY=        # Required: Supabase anon key
SUPABASE_SERVICE_KEY=     # Required: Supabase service role key (server-side only)

# === Cache ===
REDIS_URL=redis://localhost:6379

# === Vector Store ===
CHROMADB_HOST=localhost
CHROMADB_PORT=8002

# === App ===
API_KEY=                  # Required: API key for FastAPI auth
LOG_LEVEL=INFO            # DEBUG | INFO | WARNING | ERROR
ENVIRONMENT=development   # development | staging | production
```