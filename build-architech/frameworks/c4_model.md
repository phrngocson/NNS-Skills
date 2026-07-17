# Framework: C4 Model Diagram Guide

C4 Model lÃ  cÃ¡ch váº½ kiáº¿n trÃºc há»‡ thá»‘ng theo 4 cáº¥p Ä‘á»™ zoom. DÃ¹ng trong Phase 6a Ä‘á»ƒ táº¡o sÆ¡ Ä‘á»“ trong `docs/architecture.md`.

## 4 Cáº¥p Ä‘á»™

### Level 1 â€” System Context (ToÃ n cáº£nh)
"Há»‡ thá»‘ng nÃ y náº±m trong tháº¿ giá»›i rá»™ng lá»›n nhÆ° tháº¿ nÃ o?"
- CÃ¡c Actor (ngÆ°á»i dÃ¹ng, há»‡ thá»‘ng ngoÃ i) xung quanh há»‡ thá»‘ng
- Chá»‰ váº½ ranh giá»›i ngoÃ i cÃ¹ng, khÃ´ng Ä‘i vÃ o bÃªn trong

### Level 2 â€” Container (CÃ¡c thÃ nh pháº§n triá»ƒn khai)
"Há»‡ thá»‘ng gá»“m nhá»¯ng process/service nÃ o cháº¡y riÃªng biá»‡t?"
- Má»—i container lÃ  má»™t Ä‘Æ¡n vá»‹ deployable Ä‘á»™c láº­p
- Ghi rÃµ: tÃªn, cÃ´ng nghá»‡, vai trÃ²

### Level 3 â€” Component (BÃªn trong 1 container)
"BÃªn trong container X cÃ³ nhá»¯ng module/package nÃ o?"
- Chá»‰ váº½ khi cáº§n giáº£i thÃ­ch chi tiáº¿t container phá»©c táº¡p

### Level 4 â€” Code
- ThÆ°á»ng khÃ´ng cáº§n váº½ â€” Ä‘á»ƒ code tá»± document

## Template Mermaid cho Level 2

```mermaid
graph TB
    subgraph Frontend["Frontend Layer"]
        WEB["Web Dashboard (Next.js)"]
        ZALO["Zalo OA Chatbot"]
    end
    subgraph Backend["Backend Layer"]
        API["FastAPI Server"]
        MCP["MCP Server"]
        ORCH["Orchestrator (LangGraph)"]
    end
    subgraph Data["Data Layer"]
        CHROMA["ChromaDB (Vector Store)"]
        REDIS["Redis (Cache + Queue)"]
        DB["PostgreSQL (Audit + Sessions)"]
    end
    subgraph External["External Services"]
        DMIS["DMIS API"]
        LLM["LLM Provider"]
    end
    WEB --> API
    ZALO --> API
    API --> ORCH
    ORCH --> MCP
    ORCH --> CHROMA
    MCP --> DMIS
    ORCH --> LLM
    API --> REDIS
    API --> DB
```

## NguyÃªn táº¯c

- Má»—i há»™p = 1 cÃ¢u: tÃªn + cÃ´ng nghá»‡ + vai trÃ²
- Má»—i mÅ©i tÃªn ghi rÃµ protocol (REST, WebSocket, MCP, SQL...)
- Level 1 + Level 2 báº¯t buá»™c trong `docs/architecture.md`
- KhÃ´ng váº½ táº¥t cáº£ 4 level â€” chá»‰ Ä‘áº¿n level Ä‘á»§ Ä‘á»ƒ ngÆ°á»i Ä‘á»c hiá»ƒu