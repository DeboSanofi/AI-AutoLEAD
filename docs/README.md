# AI AutoLEAD – ChemDiary integration: documents

Scope: a REST API that lets a client (first the lab orchestration software GBG) create, fill and close experiments in ChemDiary. All documents are drafts (24 Nov to 1 Dec 2026). Hosting and authentication follow the project middleware page: Python FastAPI container on SCALe, simple API key.

| Document | Purpose |
| --- | --- |
| [BRD.md](BRD.md) | Business requirements, scope, prerequisites and technical spikes |
| [PROJECT_TIMELINE.md](PROJECT_TIMELINE.md) | Four-phase plan with gates, owners and indicative durations |
| [FIELD_MAPPING_MATRIX.md](FIELD_MAPPING_MATRIX.md) | API fields to ChemDiary template fields, with types, mandatory flags and open questions |
| [TECHNICAL_OVERVIEW.md](TECHNICAL_OVERVIEW.md) | REST API structure, how it talks to ChemDiary, JSON examples, REST best practices and the Phase 1 spikes |
| [API_SCENARIOS.md](API_SCENARIOS.md) | Four API scenarios as sequence diagrams: create and fill, create then fill, fill a worksheet, close; and how success and failure are reported |
