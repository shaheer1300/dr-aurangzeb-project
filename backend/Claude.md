# Backend Claude Guide

Scope: APIs, ingestion, verification, moderation, and data services.

Read only these lines in `../reference.md`:
- 9-15 (trust and profile requirements)
- 17-25 (ingestion pipelines)
- 27-37 (taxonomy behavior)
- 55-58 (backend/data/ML ownership)
- 64-68 (backend delivery boundary)
- 72-74 (backend handoff contract)

Primary agents:
- Backend Engineer: services, auth, ingestion, moderation workflows.
- API Designer: API contracts, versioning, and interface consistency.
- Data Architect: schema, indexing, and category model integrity.
- NLP Engineer + ML Engineer: category suggestion and metadata enrichment logic.
- QA Automation Engineer: API/integration test strategy and release gates.

Do not implement deployment topology here; coordinate with infra.
