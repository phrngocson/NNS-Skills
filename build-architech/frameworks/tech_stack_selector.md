# Framework: Tech Stack Selector

DÃ¹ng trong Phase 3 Ä‘á»ƒ chá»n cÃ´ng nghá»‡ cho tá»«ng lá»›p kiáº¿n trÃºc. NguyÃªn táº¯c: chá»n cÃ´ng nghá»‡ nhÃ m chÃ¡n nháº¥t mÃ  váº«n giáº£i Ä‘Æ°á»£c bÃ i toÃ¡n.

## Báº£ng chá»n theo lá»›p

### Frontend
| Nhu cáº§u | Lá»±a chá»n | Khi nÃ o dÃ¹ng |
|---|---|---|
| Dashboard web phá»©c táº¡p, realtime | Next.js 14 (App Router) | Cáº§n SSR, WebSocket, responsive |
| Chat UI Ä‘Æ¡n giáº£n | React + Vite | KhÃ´ng cáº§n SSR |
| KhÃ´ng cÃ³ FE riÃªng | FastAPI Jinja2 templates | MVP cá»±c nhanh |

### API Layer
| Nhu cáº§u | Lá»±a chá»n | Khi nÃ o dÃ¹ng |
|---|---|---|
| Async-first, auto docs, Python | FastAPI + Uvicorn | Default cho AI system |
| Node.js ecosystem | Express / Fastify | Team quen Node |
| ÄÆ¡n giáº£n nháº¥t | FastAPI (khÃ´ng cáº§n Express) | Solo builder |

### AI Orchestration
| Nhu cáº§u | Lá»±a chá»n | Khi nÃ o dÃ¹ng |
|---|---|---|
| Multi-agent, stateful workflow | LangGraph | Cáº§n Ä‘iá»u phá»‘i phá»©c táº¡p |
| Single agent, tools | LangChain AgentExecutor | Agent Ä‘Æ¡n |
| Lightweight, Ã­t dependency | Custom loop + tool calling | Kiá»ƒm soÃ¡t tuyá»‡t Ä‘á»‘i |

### LLM Provider
| Provider | Äiá»ƒm máº¡nh | Khi nÃ o dÃ¹ng |
|---|---|---|
| OpenAI GPT-4o | Tool calling tá»‘t nháº¥t | Default |
| Anthropic Claude | Context window lá»›n, Ã­t hallucinate | RAG + long doc |
| Google Gemini | Multimodal, giÃ¡ ráº» | Budget tháº¥p |
| Ollama (local) | Offline, khÃ´ng tá»‘n phÃ­ | Degraded mode fallback |

### Vector Store (RAG)
| Lá»±a chá»n | Khi nÃ o dÃ¹ng |
|---|---|
| ChromaDB | Local dev, solo builder, khÃ´ng cáº§n managed |
| pgvector (PostgreSQL) | ÄÃ£ cÃ³ PostgreSQL, khÃ´ng muá»‘n thÃªm service |
| Pinecone / Weaviate | Scale lá»›n, managed service |

### Cache / Queue
| Nhu cáº§u | Lá»±a chá»n |
|---|---|
| Cache Ä‘Æ¡n giáº£n + offline queue | Redis |
| Chá»‰ cache in-memory | Python dict (TTL manual) |
| Message queue phá»©c táº¡p | Celery + Redis |

### Database
| Nhu cáº§u | Lá»±a chá»n |
|---|---|
| Auth + Realtime + PostgreSQL managed | Supabase |
| PostgreSQL tá»± quáº£n | RDS / self-hosted |
| Audit log append-only | PostgreSQL (Supabase) |

## Quy táº¯c vÃ ng

1. **Äá»«ng thÃªm service náº¿u service hiá»‡n cÃ³ lÃ m Ä‘Æ°á»£c** â€” Redis Ä‘Ã£ cÃ³, Ä‘á»«ng thÃªm RabbitMQ
2. **TrÃ¡nh distributed system khi chÆ°a cáº§n** â€” Monolith trÆ°á»›c, tÃ¡ch sau
3. **Offline capability** â€” Báº¥t ká»³ há»‡ thá»‘ng cá»©u náº¡n/kháº©n cáº¥p nÃ o pháº£i cÃ³ fallback
4. **Solo builder test** â€” Náº¿u setup cáº§n > 30 phÃºt láº§n Ä‘áº§u, cÃ¢n nháº¯c láº¡i