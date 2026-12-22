# 15. Known boundaries and current limitations

Parent: [OriaHS: Complete Guide](https://github.com/Reider85/OriaHS/wiki/Home)

The following points are important when planning a production integration:

- **Personalization profile updates are partially scaffolded.** The click endpoint logs events and schedules profile updates, and personalized scoring is wired into search. However, `PersonalizationService.update_on_click` currently uses placeholder document vectors in the absence of full document-embedding integration. Validate or complete that path before relying on learned profiles in production.
- **GDPR profile export is a placeholder.** `GET /users/{user_id}/profile` returns a fixed response structure rather than reading the user's populated profile. The reset path used by delete is implemented, but storage-side audit/export semantics should be reviewed for your compliance requirements.
- **Some settings are reserved or not yet wired into every runtime path.** Examples include `SEARCH_K_FINAL`, `SEARCH_DEFAULT_FUSION`, `SEARCH_WEIGHTED_ALPHA`, `EMBEDDING_HF_MODEL_V2`, incremental-facets cache keys, and several migration knobs. The current normative behavior is in the routes/services; [`ENV.md`](https://github.com/Reider85/OriaHS/blob/main/analitics/ENV.md) marks settings that are configuration surface or used by specific workflows rather than every request.
- **Reranker model provisioning is external to the application.** The cross-encoder is not bundled; first use may trigger a model download into the Hugging Face cache (`HF_HOME`). Use mock mode for CI or pre-provision the cache for production.
- **Redis stream publication is best effort.** The reconciler/outbox is the durability mechanism; do not build integrations that assume the Redis stream itself is a durable task queue.
- **Evaluation scheduling is external.** `EVAL_CRON` records the intended schedule, but no in-process scheduler is started by the API; use the Compose nightly profile or an external scheduler.
- **Search hit `attributes` may be empty.** The orchestrator currently emits hits with an empty `attributes` object; do not treat it as a full copy of document metadata unless you extend the orchestrator.
- **No separate versioned Python SDK.** Use the HTTP API as the stable integration contract. Python modules are repository internals used by workers, scripts, and tests.
