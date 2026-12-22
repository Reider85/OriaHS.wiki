# OriaHS: Complete Guide

<p align="center">
  <img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-async-009688?logo=fastapi&logoColor=white">
  <img alt="PostgreSQL 16" src="https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white">
  <img alt="Qdrant 1.x" src="https://img.shields.io/badge/Qdrant-1.x-DC382D?logo=qdrant&logoColor=white">
  <img alt="Redis 7" src="https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white">
  <img alt="OpenTelemetry" src="https://img.shields.io/badge/OpenTelemetry-tracing-425CC7?logo=opentelemetry&logoColor=white">
  <img alt="License Apache 2.0" src="https://img.shields.io/badge/License-Apache%202.0-blue.svg">
</p>

<p align="center">
  <a href="https://github.com/Reider85/OriaHS/blob/main/README.md">Short README</a> |
  <a href="https://github.com/Reider85/OriaHS/blob/main/analitics/ENV.md">Environment reference</a> |
  <a href="https://github.com/Reider85/OriaHS/blob/main/analitics/ARCHITECT.md">Architecture specification</a> |
  <a href="https://github.com/Reider85/OriaHS/blob/main/docs/schema_drift.md">Schema drift contract</a>
</p>

![OriaHS demo](https://raw.githubusercontent.com/Reider85/OriaHS/main/assets/demo.gif)

> **About this guide.** This is the long-form, task-oriented manual for OriaHS. It explains the search pipeline, setup, every major integration scenario, feature flags, failure behaviour, and operational workflows. For the complete list of environment variables with defaults, constraints, and examples, see [`ENV.md`](https://github.com/Reider85/OriaHS/blob/main/analitics/ENV.md). For a one-page project overview, return to the [short README](https://github.com/Reider85/OriaHS/blob/main/README.md).

---

## Table of contents

1. [[1-What-OriaHS-is|What OriaHS is]]
2. [[2-Ways-to-use-OriaHS|Ways to use OriaHS]]
3. [[3-Architecture-and-request-lifecycle|Architecture and request lifecycle]]
4. [[4-Quick-start|Quick start]]
5. [[5-Configuration-model|Configuration model]]
6. [[6-Using-the-API-complete-scenario-guide|Using the API: complete scenario guide]]
   - [[6.7-50-demo-scenarios-with-Python-examples|50 demo scenarios with Python examples]]
7. [[7-Search-features-in-detail|Search features in detail]]
8. [[8-Personalization-experiments-and-diversification|Personalization, experiments, and diversification]]
9. [[9-Data-quality-offline-evaluation|Data quality: offline evaluation]]
10. [[10-Embedding-model-migrations|Embedding-model migrations]]
11. [[11-Operations-and-observability|Operations and observability]]
12. [[12-Deployment-recipes|Deployment recipes]]
13. [[13-Troubleshooting-and-failure-modes|Troubleshooting and failure modes]]
14. [[14-Development-testing-and-project-layout|Development, testing, and project layout]]
15. [[15-Known-boundaries-and-current-limitations|Known boundaries and current limitations]]
16. [[16-Related-documentation|Related documentation]]
