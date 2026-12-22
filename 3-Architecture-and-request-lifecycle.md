# 3. Architecture and request lifecycle

Parent: [[Home|OriaHS: Complete Guide]]

```mermaid
flowchart LR
    Client([Client]) --> API[FastAPI API]
    API -->|POST /index| PG[(PostgreSQL<br/>documents + outbox)]
    API -->|XADD, best effort| Redis[(Redis<br/>cache / stream)]
    Worker[Reconciler worker] -->|claim outbox| PG
    Worker -->|embed| Emb[bge-m3]
    Worker -->|upsert / delete| QD[(Qdrant<br/>documents)]
    Worker -->|mark done / retry / dead| PG
    Digest[Digest worker] -->|aggregate dead rows| PG
    API -->|POST /search| Lex[Lexical channel]
    API -->|POST /search| Vec[Vector channel]
    Lex --> PG
    Vec -->|query embedding| Emb
    Vec --> QD
    API -->|fuse, optional rerank, diversify| API
    API --> Client
```

## Pages

- [[3.1-Write-path-indexing-and-synchronization|3.1 Write path: indexing and synchronization]]
- [[3.2-Read-path-search|3.2 Read path: search]]
