# Architecture Overview

A high-level look at how CyberSec Toolkit is built. This is intentionally a summary — implementation details, API contracts, and internal configuration live in the private application repository.

```
┌─────────────────────────────────────────────┐
│                CLIENT LAYER                  │
│         React + Vite Dashboard (SPA)         │
└────────────────────┬──────────────────────────┘
                      ▼
┌─────────────────────────────────────────────┐
│               APPLICATION API                │
│         FastAPI (Python) · JWT auth          │
│   Scans · Tools · AI Reports · Metrics       │
└──────┬─────────────────────┬───────────────────┘
       ▼                     ▼
┌───────────────┐   ┌─────────────────────┐
│  SCAN ENGINE   │   │   AI INTEGRATION     │
│  Async network │   │   Groq + Gemini,     │
│  reconnaissance│   │   automatic fallback │
│  & analysis    │   │   report generation  │
└───────┬────────┘   └──────────┬────────────┘
        └─────────────┬─────────┘
                       ▼
┌─────────────────────────────────────────────┐
│                 DATA LAYER                    │
│   PostgreSQL (persistent storage)             │
│   Redis (caching, rate limiting)              │
└─────────────────────────────────────────────┘
```

## Design principles

- **Async-first backend.** The scan engine is built on Python's asyncio rather than shelling out to external tools, so scans stay fast and resource-efficient under concurrent load.
- **Tiered access model.** Authentication and plan-based feature gating (Free / Pro / Team / Enterprise) are enforced at the API layer.
- **AI as an enhancement, not a dependency.** Reporting falls back gracefully if an AI provider is unavailable, so core scanning functionality is never blocked by a third-party outage.
- **Container-first deployment.** The whole stack ships as Docker images, deployed on Azure App Service.

## What's not here

This repository does not include API contracts, database schemas, scan algorithms, rate-limiting configuration, or other implementation details — those live in the private source repository, since CyberSec Toolkit is a commercial product.

---

Questions about the architecture or interested in access? Reach out via [cybersec1.tech](https://cybersec1.tech).
