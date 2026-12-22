# 1. What OriaHS is

Parent: [OriaHS: Complete Guide](https://github.com/Reider85/OriaHS/wiki/Home)

**OriaHS** is an asynchronous hybrid-search backend written in Python. It combines:

- a **lexical channel** in PostgreSQL 16: full-text ranking (`tsvector` / `ts_rank`), trigram fuzzy matching (`pg_trgm`), JSONB and array filters;
- a **vector channel** in Qdrant: multilingual 1024-dimensional embeddings from `BAAI/bge-m3`;
- a **fusion layer**: Reciprocal Rank Fusion (RRF) by default, weighted fusion as an alternative, optional cross-encoder reranking with `BAAI/bge-reranker-v2-m3`, and MMR diversification;
- a **transactional outbox** between PostgreSQL and Qdrant, serviced by background workers with retry, backoff, dead-letter state, and an hourly dead-letter digest;
- **production safeguards**: degraded mode, circuit breaker, request deadlines, adaptive throttling, push-down filters, feature flags, and an OpenTelemetry/Prometheus/Grafana observability stack;
- **quality feedback loops**: nightly offline evaluation, A/B experiments, shadow traffic, contextual personalization, and embedding-model migration tooling.

PostgreSQL is the source of truth for documents. Qdrant is a derived index, synchronized through the outbox. Redis is used for embedding caches, throttling counters, adaptive-K statistics, and best-effort queue notifications.

| Component | Technology | Role |
|---|---|---|
| API | FastAPI + Uvicorn | `/search`, `/index`, `/experiments`, `/users`, `/health`, `/metrics` |
| Metadata store | PostgreSQL 16 + `pg_trgm` + `pgvector` extension installed | documents, outbox, search events, users, experiments, eval results |
| Vector store | Qdrant 1.x | dense-vector kNN, payload filters |
| Cache / coordination | Redis 7 | embedding cache, negative cache, pending-count cache, best-effort stream notification |
| Embeddings | `BAAI/bge-m3` (1024 dimensions) | query and document vectors |
| Reranker | `BAAI/bge-reranker-v2-m3` | optional cross-encoder reranking |
| Language ID | FastText `lid.176.ftz`, fallback `langdetect` | indexing-time language detection and mixed-query handling |
| Migrations | Alembic + async SQLAlchemy | schema evolution |
| Observability | Prometheus, Grafana, OpenTelemetry, Tempo, Loki | metrics, dashboards, traces, correlated logs |
| Offline archive | S3-compatible storage (MinIO in Compose) | search-event Parquet archive and Qdrant snapshots |

## Pages

- [1.1 Core guarantees and boundaries](https://github.com/Reider85/OriaHS/wiki/1.1-Core-guarantees-and-boundaries)
