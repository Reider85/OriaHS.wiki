# 13. Troubleshooting and failure modes

Parent: [OriaHS: Complete Guide](https://github.com/Reider85/OriaHS/wiki/Home)

| Symptom | Likely cause | What to check / do |
|---|---|---|
| Document accepted but not searchable | outbox not processed yet, or worker down | poll `/index/status/{doc_id}`; inspect reconciler logs; check `/health/ready` outbox lag |
| Status stays `pending` | reconciler unavailable, embedding model errors, Qdrant unavailable | check reconciler container/process, outbox `last_error`, Qdrant connectivity |
| Status becomes `dead` | retry budget exceeded | inspect `search_outbox.last_error` and dead digest; fix root cause, then re-queue/recreate document |
| `/index` returns `202` | pending outbox backlog above warn threshold | expected backpressure signal; monitor reconciler throughput and outbox metrics |
| Search sets `degraded: true` | vector disabled, Qdrant health check failed, or one channel failed | check `VECTOR_SEARCH_ENABLED`, Qdrant connectivity, collection initialization |
| Search sets `partial: true` | deadline cut off a straggler channel | raise `timeout_ms` if appropriate, or inspect channel latency; verify `degraded` semantics |
| Search returns `504` | both channels exceeded `timeout_ms` | inspect PostgreSQL/Qdrant latency, model load/cold-start, timeout budget |
| Rerank requested but no effect | `RERANK_ENABLED=false`, reranker not available, or breaker open | inspect `explain=true` debug (`rerank_degraded`), breaker state metric, reranker logs |
| Requests with `fusion: "weighted"` behave like RRF | `WEIGHTED_FUSION_ENABLED=false` | check flag; inspect `explain` fusion metadata |
| Personalization does not change order | cold-start profile, flag disabled, missing `user_id`, or missing profile vector | check `personalization` metadata and user click history |
| A/B routes return `403` | `AB_TESTING_ENABLED=false` | enable flag; shadow routes also require `SHADOW_TRAFFIC_ENABLED=true` |
| Experiment create returns `409` | duplicate ID or parallel experiment budget exhausted | list active experiments; inspect `AB_TESTING_MAX_PARALLEL_EXPERIMENTS` |
| Shadow experiment create returns `403` | shadow or A/B flag disabled | enable both flags; set `SHADOW_ENABLED=true` and a valid experiment ID/strategies for sampling |
| Schema drift warning from `init_qdrant` | existing collection differs from YAML | do not overwrite; plan a reindex/migration |
| `RuntimeError: Model dimension mismatch` | embedding model output differs from expected dimension | verify `EMBEDDING_HF_MODEL` and `EMBEDDING_EXPECTED_DIMENSION`; collection dimension is 1024 |
| Model downloads fail at startup | no internet/HF cache, or `HF_HOME` missing | pre-populate cache or set `RERANKER_MOCK_MODE=true` / disable vector operations as appropriate |
| Readiness returns `503` | one of PostgreSQL, Qdrant, Redis, or outbox backlog is failing | inspect `/health/ready` check details; backlog 10000+ is `fail` |
| Nightly eval scores are zero or too low | eval corpus was not seeded/synced to Qdrant | run `--seed-eval`, wait for outbox, then rerun evaluation |
| Config changes have no effect | settings are cached for process lifetime | restart API and worker processes after editing `.env` or environment |
