# Framework: Resilience Checklist

DÃ¹ng trong Phase 4 (Red Team) Ä‘á»ƒ kiá»ƒm tra kháº£ nÄƒng chá»‹u lá»—i trÆ°á»›c khi chá»‘t kiáº¿n trÃºc. Äáº·c biá»‡t quan trá»ng vá»›i há»‡ thá»‘ng váº­n hÃ nh trong tÃ¬nh huá»‘ng kháº©n cáº¥p (thiÃªn tai, y táº¿, an ninh).

## Checklist theo tá»«ng Ä‘iá»ƒm lá»—i

### External API / Third-party Services
- [ ] Timeout Ä‘Æ°á»£c set cho má»i HTTP call (khuyáº¿n nghá»‹: 10s)
- [ ] Retry vá»›i exponential backoff (khÃ´ng retry mÃ£i)
- [ ] Fallback khi API khÃ´ng pháº£n há»“i (cache, default value, hoáº·c bÃ¡o lá»—i rÃµ rÃ ng)
- [ ] Circuit breaker: sau N láº§n fail liÃªn tiáº¿p â†’ ngá»«ng gá»i trong T giÃ¢y

### Database / Storage
- [ ] Connection pool Ä‘Æ°á»£c giá»›i háº¡n (trÃ¡nh exhaustion)
- [ ] Read replica cho query náº·ng (náº¿u cáº§n)
- [ ] Backup strategy (táº§n suáº¥t? restore test?)
- [ ] Migration an toÃ n (khÃ´ng drop column trá»±c tiáº¿p)

### LLM Provider
- [ ] Fallback sang provider khÃ¡c khi primary down
- [ ] Fallback sang local model (Ollama) khi máº¥t internet
- [ ] Token limit Ä‘Æ°á»£c handle (khÃ´ng crash khi input quÃ¡ dÃ i)
- [ ] Cost guard: alert khi spend vÆ°á»£t ngÆ°á»¡ng

### Network / Connectivity
- [ ] Degraded mode khi máº¥t internet (há»‡ thá»‘ng váº«n lÃ m Ä‘Æ°á»£c gÃ¬?)
- [ ] Queue offline: báº£n tin/request Ä‘Æ°á»£c queue vÃ  retry khi cÃ³ máº¡ng
- [ ] Health check endpoint Ä‘á»ƒ detect degraded sá»›m

### State / Memory
- [ ] Conversation memory cÃ³ TTL (khÃ´ng grow vÃ´ háº¡n)
- [ ] Cache cÃ³ TTL vÃ  invalidation strategy
- [ ] Stateless design cho API (scale horizontal Ä‘Æ°á»£c)

### Security
- [ ] Secrets khÃ´ng hardcode (dÃ¹ng .env hoáº·c secrets manager)
- [ ] Rate limiting trÃªn API
- [ ] Input validation trÆ°á»›c khi pass vÃ o LLM (prompt injection)
- [ ] Audit log cho má»i action nháº¡y cáº£m (append-only)

## Scoring

Äáº¿m sá»‘ checkbox Ä‘Ã£ check:

| Äiá»ƒm | Nháº­n xÃ©t |
|---|---|
| < 50% | â›” ChÆ°a production-ready â€” rá»§i ro cao |
| 50â€“75% | âš ï¸ Cháº¥p nháº­n Ä‘Æ°á»£c cho MVP/hackathon |
| 75â€“90% | âœ… Äá»§ cho pilot |
| > 90% | ðŸ† Production-grade |

## Ghi chÃº cho há»‡ thá»‘ng kháº©n cáº¥p

Vá»›i há»‡ thá»‘ng há»— trá»£ á»©ng phÃ³ thiÃªn tai / y táº¿ / an ninh, cÃ¡c má»¥c sau lÃ  **MUST-HAVE** (khÃ´ng thÆ°Æ¡ng lÆ°á»£ng):
- Degraded mode khi máº¥t internet
- Offline queue cho báº£n tin cáº£nh bÃ¡o
- Audit log Ä‘áº§y Ä‘á»§
- Fallback LLM
- Timeout + circuit breaker cho má»i external call