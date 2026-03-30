# Reference

## 1. Product Goal
- Build an academic news platform where verified academics can publish:
  - Original articles they author.
  - Curated articles discovered online.
- Preserve scholarly quality, neutrality, and evidence-based discussion.

## 2. Core User and Trust Requirements
- Only verified academics can contribute (ORCID and/or institutional email).
- User profile should include:
  - Verified identity and publication-facing summary.
  - Discipline metadata (primary and secondary fields).
  - Region, political view, and religion fields (if retained, treat as sensitive data).
- Platform must support moderation signals for sensationalism and weak evidence.

## 3. Content Ingestion Requirements
- Manual upload pipeline:
  - Accept `.tex` and `.pdf`.
  - Parse with Pandoc-compatible workflow.
  - Extract title, abstract, references metadata.
- Automatic ingestion pipeline:
  - Ingest from pre-approved scholarly feeds and URLs/DOIs.
  - Fetch metadata, image, and summary.
  - Support bias or quality peer-flagging.

## 4. Taxonomy and Discovery Requirements
- Dual-layer taxonomy is mandatory:
  - Primary category: broad discipline.
  - Secondary category: specific sub-field.
- Feed and filtering requirements:
  - Grid cards with category and type badges.
  - Multi-select category filters.
  - Cross-discipline exploration support.
- Auto-tagging requirements:
  - Manual uploads: suggest categories from abstract text.
  - Auto-ingested content: infer categories from DOI/feed metadata.

## 5. UX Direction
- Academic-first interface:
  - Serif-forward reading experience.
  - Clean, high-contrast, minimal visual noise.
  - Citation-focused article presentation.
- Engagement model:
  - Evidence-backed discussion threads over casual comments.
  - Avoid social-media style vanity metrics.

## 6. Agent Ownership Model
- Lead agent:
  - Owns orchestration, scope boundaries, sequencing, and conflict resolution.
- Business Analyst:
  - Converts product intent into clear requirements and acceptance criteria.
- UI Designer + Software Engineer:
  - Own frontend information architecture, component design, and implementation.
- Backend Engineer + API Designer + Data Architect:
  - Own APIs, service boundaries, data model, taxonomy schema, and ingestion services.
- NLP Engineer + ML Engineer:
  - Own category suggestion logic, ranking hints, and model behavior specs.
- QA Automation Engineer + Code Reviewer:
  - Own quality gates, validation strategy, regression checks, and release readiness.
- MLOps Engineer + Kubernetes Specialist + Distributed Systems Engineer:
  - Own runtime reliability, scaling, deployment topology, and observability.

## 7. Delivery Boundaries by Folder
- `frontend/`:
  - User experience, grid feed, filters, profile views, and citation rendering.
- `backend/`:
  - Auth, verification, ingestion, taxonomy, moderation, storage, and APIs.
- `infra/`:
  - Environments, CI/CD, IaC, monitoring, secrets, and runtime policies.

## 8. Handoff Contract
- Frontend consumes typed API contracts and taxonomy endpoints from backend.
- Backend relies on infra for deployment, data services, observability, and secrets.
- Infra enforces non-functional requirements: uptime, performance, security, auditability.
