# CONSOLIDATED PHASE DELIVERY PLAN

**Start Date:** March 30, 2026  
**Product:** Academic News Platform (verified academics publish + curate articles)  
**Status:** Ready for Phase 1 kickoff

---

## PHASE 1: FOUNDATION — TRUST & AUTHENTICATION
**Duration:** 2-3 weeks | **Blocker:** None (foundation)  
**Exit Criteria:** Users can verify via ORCID/institutional email, set disciplines, maintain public profiles.

### Scope
- User registration + ORCID/email verification
- User profiles: disciplines (primary + secondary), affiliation, public summary
- Basic API auth scaffolding (JWT tokens)
- Taxonomy seeding: Primary + Secondary category hierarchy
- Sensitive data governance (region, politics, religion marked as PII)

### Agents Responsible
- Backend Engineer: auth service, verification flows, sensitive data schemas
- Data Architect: user & taxonomy schemas, encryption strategy for PII
- API Designer: `/auth/register`, `/auth/verify-academic`, `/taxonomy/*` endpoints
- QA Automation Engineer: auth test coverage (happy path + failure modes)

### Deliverables
- Verified registration flow (ORCID validated, .edu/.ac.uk emails)
- User profile CRUD with discipline selection
- JWT token lifecycle (15min access, 7day refresh)
- Taxonomy DB seeded with 10+ primary categories, 5+ secondaries each
- Unit tests for auth + profile logic

### Open Questions to Resolve
- **Encryption:** At-rest encryption for PII fields? (Recommend: yes, with key rotation policy)
- **ORCID API:** Call during signup or async background job? (Recommend: async, don't block)
- **Profile Privacy:** Disciplines visible in public profile, but not politics/region/religion. Confirmed?

### Notes & Learnings
- None yet; first phase

---

## PHASE 2: MANUAL INGESTION — AUTHOR-AUTHORED ARTICLES
**Duration:** 2-3 weeks | **Dependency:** Phase 1 (verified accounts required)  
**Exit Criteria:** Authors can upload .tex/.pdf, metadata is auto-extracted, articles stored and previewable.

### Scope
- File upload endpoint (.tex/.pdf validation, 50MB limit)
- Pandoc integration: extract title, abstract, references from documents
- Metadata edit form: user overrides extracted values
- Article storage: title, abstract, author, categories, metadata, publish date
- Initial category suggestions (heuristic: keyword matching from abstract)
- Article detail page (mock frontend)

### Agents Responsible
- Backend Engineer: upload service, Pandoc containerization, metadata persistence
- Data Architect: article schema, indexing for search, handling LaTeX notation
- API Designer: `POST /articles/upload`, `GET /articles/{id}` endpoints
- NLP Engineer: category suggestion heuristic (Phase 1 of 3: keyword matching)
- QA Automation Engineer: upload error handling (bad file type, size, corruption)

### Deliverables
- Upload endpoint with file validation + size checks
- Pandoc service callable (Docker container recommended)
- Article metadata auto-extraction + user-edit flow
- Article persisted in DB with author reference
- Category suggestions shown to user (simple keyword scoring)
- Error responses for unsupported formats, timeouts, etc.

### Integration Points
- Phase 1 → Phase 2: Articles linked to verified user accounts
- Phase 2 → Phase 3: Feed query will start returning authored articles

### Open Questions to Resolve
- **Pandoc Deployment:** Self-hosted (Docker) or third-party service? (Recommend: containerized on backend)
- **Parsing Failures:** Auto-suggestion of title/abstract if extraction fails? (Recommend: ask user to provide manually)
- **Latency Budget:** How long for upload + extraction? (Target: <5s for parsing)

### Notes & Learnings
- Pandoc versioning matters; pin version to avoid breaking math rendering
- LaTeX math notation ($...$ and $$...$$) must survive extraction; test with Pandoc filters

---

## PHASE 3: FEED & DISCOVERY — GRID LAYOUT + FILTERING
**Duration:** 2-3 weeks | **Dependency:** Phases 1–2 (need content + users)  
**Exit Criteria:** Feed displays articles in responsive 3/4-column grid; category filtering works end-to-end.

### Scope
- Frontend: responsive grid layout (4 cols desktop, 3 tablet, 1 mobile)
- Card design: title (2 lines), abstract (3 lines), author, ORCID badge, category tag, date, type badge
- Category sidebar: multi-select checkboxes, collapsible/drawer on mobile
- Filter state: applied in real-time, stored in localStorage, shareable URL params
- Grid pagination: 20 articles per page, infinite scroll or next button
- Typography system: serif headers (Charter/Computer Modern), high-contrast accessibility
- Empty state: message when no articles match filters

### Agents Responsible
- UI Designer: grid layout, card anatomy, color palette, hover/focus states, typography hierarchy
- Software Engineer: React/Vue component architecture, filtering logic, responsive breakpoints
- Frontend build team: establish design system tokens, component library structure
- QA Automation Engineer: visual regression tests, layout tests (breakpoints), interaction tests

### Deliverables
- Responsive card grid (passes A/B test for readability)
- Category filter sidebar with multi-select UX (desktop + mobile)
- Feed endpoint pagination: `GET /articles/feed?categories=cat_id_1,cat_id_2&limit=20&offset=0`
- Filter chips UI (tags above grid, click X to clear)
- Keyboard navigation (tab through filters → grid)
- WCAG AA contrast validation (4.5:1 text-to-background)

### Integration Points
- Phase 2 → Phase 3: Feed queries author articles stored in Phase 2
- Phase 3 → Phase 4: Curated articles will also appear on same feed (just with different type badge)

### Design System Established
- Color tokens: `primary-text`, `secondary-text`, `border-light`, `bg-white`
- Typography scale: `heading-xl` (28px Charter), `body-default` (15px), `caption` (12px)
- Spacing: 8px base unit
- Components: Card, Badge, Checkbox, Filter Chip, Empty State

### Open Questions to Resolve
- **Sorting:** Default by date descending; support by relevance or popularity? (Phase 3: date only, can add later)
- **Infinite scroll vs. Pagination:** Which UX? (Recommend: infinite scroll for academic feel, less intrusive)
- **Filter Persistence:** Should filters persist across sessions? (Yes, localStorage + URL params)

### Notes & Learnings
- Serif font readability validated at 15px line-height 1.5 for abstracts
- 3-line abstract truncation prevents layout thrashing
- Card hover shadow is noticeable but subtle (2px blur, 8px offset)

---

## PHASE 4: AUTOMATIC INGESTION — CURATED ARTICLES
**Duration:** 2-3 weeks | **Dependency:** Phases 1–3 (need feed infrastructure, taxonomy)  
**Exit Criteria:** Curators can paste URLs/DOIs or subscribe to RSS feeds; articles auto-ingest with "Curated" badge.

### Scope
- URL/DOI ingestion: frontend form + backend metadata fetch (Open Graph, Crossref API)
- RSS feed monitoring: approved source allowlist, hourly fetch, deduplication
- Curator's note: optional (max 500 chars) context for why article matters
- Peer flagging: "Flag as biased/weak evidence" with predefined reasons
- Moderation queue: flagged articles added to admin review backlog (don't auto-hide)
- Source management: admin blocklist/allowlist of RSS sources
- Category inference: auto-suggest from DOI metadata or RSS category

### Agents Responsible
- Backend Engineer: URL fetch service, Crossref/OpenGraph integration, RSS aggregation service
- Data Architect: moderation flag schema, audit trail for peer-flags
- API Designer: `POST /articles/ingest-url`, RSS subscription endpoints, moderation flag endpoints
- NLP Engineer: category suggestion from DOI/RSS metadata (Phase 1; semantic matching)
- Distributed Systems Engineer: RSS scheduler robustness, retry logic, idempotent ingestion

### Deliverables
- URL/DOI fetch service with metadata extraction
- RSS feed aggregation (hourly cron, configurable sources)
- Deduplication logic (detect re-ingested articles)
- Moderation flag storage and curator notes
- Admin panel interface to manage RSS sources (mock or basic)
- Peer-flag count visible on curated articles

### Integration Points
- Phase 3 → Phase 4: Curated articles use same feed + filtering as authored articles
- Phase 4 → Phase 5: Flags appear in moderation dashboard (Phase 7, but can preview)

### Open Questions to Resolve
- **RSS Sources:** Which journals/outlets to seed with? (e.g., arXiv, Nature, ScienceDaily)
- **Duplicate Detection:** DOI matching only, or full-text similarity? (Recommend: DOI + URL hash initially)
- **Category Inference:** Use Crossref API category or fallback to keyword? (Crossref category preferred, keyword fallback)
- **Curator Attribution:** Credited by name or anonymously? (Recommend: by name for accountability)

### Notes & Learnings
- Crossref API rate limits: ~50 req/sec for authenticated users; implement queue if heavy usage
- RSS parsing is brittle (malformed feeds); use robust library with error recovery
- Deduplication key: (DOI, URL, title_hash) to catch same article from multiple sources

---

## PHASE 5: DISCUSSION & PEER REVIEW
**Duration:** 2-3 weeks | **Dependency:** Phases 1–4 (articles published, users engaged)  
**Exit Criteria:** Threaded discussion on articles; evidence-backed comments; no vanity metrics (no likes).

### Scope
- Comment threads on articles: nested replies, threaded UI
- Markdown support: bold, italic, code blocks, quotes (not full markdown; curated subset)
- Evidence linking: reference other articles, paste DOI, attach research documents
- Author credibility: ORCID badge, institution displayed on comments
- Flagging: "Off-topic," "No evidence," "Hostile tone" → moderation queue
- Email notifications: author notified when article gets new comments
- No vanity metrics: no like/vote buttons, only moderation flag counts (non-prominent)

### Agents Responsible
- Backend Engineer: comment service, threading, evidence linking schema, notifications
- Data Architect: comment storage, hierarchy/reply relationships, moderation flags
- API Designer: `POST /articles/{id}/comments`, `GET /articles/{id}/comments`, reply endpoints
- UI Designer: comment thread visual hierarchy, evidence-link preview styling
- Software Engineer: React comment components, nested reply rendering, markdown parsing
- QA Automation Engineer: thread integrity tests, notification delivery verification

### Deliverables
- Comment CRUD endpoints (create, read, reply, flag, delete)
- Nested comment rendering (indentation, visual connectors)
- Markdown parser subset (bold, italic, code, blockquote)
- Evidence-link inline preview (title, author, snippet)
- Author credibility badge display (ORCID, institution)
- Email notification template + delivery
- Moderation flag reason categories for comments

### Integration Points
- Phase 4 → Phase 5: Discussions layer on top of feed + ingestion
- Phase 5 → Phase 7: Flagged comments appear in moderation dashboard

### Open Questions to Resolve
- **Comment Approval:** Auto-publish or moderation-queue first? (Recommend: auto-publish, flag after if needed)
- **Nested Depth:** Limit reply depth to prevent long threads? (Recommend: unlimited depth, but UI collapses after 3 levels)
- **Evidence Preview:** Show preview tile inline or as tooltip? (Recommend: inline tile, 200px width)
- **Notifications:** Email + in-app bell, or just email? (Phase 5: email only; in-app later)

### Notes & Learnings
- Nested comment performance: preload replies up to 2 levels; lazy-load deeper
- Markdown parsing: use `marked` or `remark` library; sanitize HTML to prevent XSS
- Evidence linking prevents "citation whacking" (making up sources); validates before linking

---

## PHASE 6: POLISH & CITATIONS
**Duration:** 1-2 weeks | **Dependency:** Phases 1–5 (minor polish and utility features)  
**Exit Criteria:** Citation export works (APA/MLA/BibTeX); full-text search functional; author profiles complete.

### Scope
- Citation block: auto-generated from article metadata, copyable snippets
- Citation formats: APA, MLA, BibTeX (generate from title, author, date, DOI/URL)
- Full-text search: index articles by title + abstract + author name
- Author profile pages: authored articles, curated articles, comment count, follow link (optional)
- Search results page: ranked by relevance, category/type filters applied post-search
- Export: bundle articles into BibTeX or PDF collection (MVP: BibTeX only)

### Agents Responsible
- Backend Engineer: citation generation library, full-text indexing, search queries
- UI Designer: citation display, search results layout, author profile layout
- Software Engineer: search input + results component, citation copy-to-clipboard
- QA Automation Engineer: citation format accuracy, search relevance ranking tests

### Deliverables
- Citation generation API: `GET /articles/{id}/citations?format=apa|mla|bibtex`
- Search endpoint: `GET /articles/search?q=term&categories=...&limit=20`
- Author profile page with article list
- Export API: `POST /articles/export?format=bibtex&ids=[id1,id2,...]`
- Copy-to-clipboard button on citation blocks
- Search result ranking (relevance via title > abstract > author priority)

### Integration Points
- Phases 1–5 → Phase 6: Citation and search are non-blocking utilities
- User story: researchers can cite articles in their own work, building network effects

### Open Questions to Resolve
- **Citation Library:** Use `citation-js` library or roll custom? (Recommend: `citation-js` vetted for accuracy)
- **Search Index:** Postgres full-text, Elasticsearch, or Meilisearch? (For MVP: Postgres FTS; scale to Elasticsearch Phase 8+)
- **Export Bundle:** ZIP of PDFs or JSON? (Phase 6: BibTeX text file in ZIP; PDF later)

### Notes & Learnings
- Citation formats notoriously finicky (DOI vs. URL handling, author name order); test against researcher expectations
- Full-text search relevance tuning is ongoing; feedback loop needed
- BibTeX keys should be deterministic (surname_year_keyword) for reproducibility

---

## PHASE 7: MODERATION & GOVERNANCE (Parallel with Phase 6)
**Duration:** 2-3 weeks | **Dependency:** Phases 1–4 (user data + content exists; features backlog Phase 6)  
**Exit Criteria:** Moderation dashboard functional; sensitive data encrypted; admin enforcement tools operational.

### Scope
- Moderation dashboard: flagged articles, flagged comments, suspicious accounts
- Admin actions: approve, reject, request info; all actions logged with timestamp + admin name
- Sensitive data governance: PII marked + encrypted, access logs, user deletion (soft + hard options)
- User deletion flow: soft-delete account, hard-delete sensitive data, anonymize comments
- Audit trail: immutable logs of all moderation actions, data access, deletions

### Agents Responsible
- Backend Engineer: moderation workflows, soft/hard deletion logic, audit logging
- Data Architect: sensitive data encryption, access control, audit schema
- Distributed Systems Engineer: immutable audit logs (append-only, with signatures)
- Code Reviewer: security review of deletion + PII handling

### Deliverables
- Moderation dashboard endpoints: `GET /admin/moderation/queue`, actions API
- Soft/hard deletion logic tested (articles remain anonymous, user data gone)
- Audit log schema + immutable storage
- Encryption at-rest for PII fields verified
- User deletion workflow tested end-to-end
- Admin role + permission checks enforced

### Integration Points
- Phases 1–6 → Phase 7: Governance controls all upstream features
- Executive signal: moderation effectiveness metrics (flag resolution time, false-positive rate)

### Open Questions to Resolve
- **Audit Retention:** Delete logs after 2 years, or keep forever? (Recommend: keep 2y for compliance, archive after)
- **Sensitive Field Export:** Can user request export of their PII before deletion? (Recommend: yes, GDPR right)
- **Admin Approval:** Single admin or consensus (2+) for deletions? (Recommend: single with logging; consensus for policy appeals)

### Notes & Learnings
- Soft-deletion lets users undo within grace period (7 days); hard-deletion is final
- Immutable audit logs critical for regulatory compliance (GDPR, HIPAA if applicable)
- Moderation flag types expand over time (Phase 4 flagging → Phase 7 enforcement)

---

## PHASE 8+: FUTURE ENHANCEMENTS (Roadmap, Not MVP)
- **NLP Phase 2–3:** Semantic embeddings for category suggestion; fine-tuned model from peer-flag feedback
- **Advanced Search:** Similarity graph (this article cites X, cited by Y), semantic search
- **Author Tools:** Reading lists, alert subscriptions, collaboration features
- **Analytics:** Dashboard for curators (trending topics, peer-flag patterns)
- **Dark Mode:** Night-friendly reading experience
- **Internationalization:** Multi-language support for non-English academic communities

---

## CRITICAL ARCHITECTURAL DECISIONS (Resolve Before Phase 1)

| Decision | Recommendation | Rationale |
|----------|-----------------|-----------|
| **Pandoc Deployment** | Containerized (Docker) self-hosted | Avoids vendor lock-in; cost-effective; LaTeX stability |
| **PII Encryption** | At-rest + key rotation policy | Compliance (GDPR); regulatory requirement |
| **Authentication** | JWT Bearer + refresh tokens | Stateless API; align with modern practice |
| **Ingestion Pattern** | Async job queues (background workers) | Don't block HTTP; handle rate limits |
| **Search Index** | PostgreSQL FTS (Phase 6); migrate to Elasticsearch (Phase 8) | MVP simplicity; scale when needed |
| **Comment Moderation** | Auto-publish, flag after (not pre-moderation) | Fast community engagement; async review |
| **Category Suggestion** | Phased: heuristic (P2) → semantic (P5 or P8) → fine-tuned (P8+) | Cold-start strategy; feedback loop |

---

## HANDOFF SEQUENCE BY AGENT ROLE

```
Phase 1: 
  ┌─── Business Analyst ──→ Define requirements
  ├─── Data Architect ───→ Schema design
  └─── Backend Engineer ──→ Implement auth + taxonomy

Phase 2:
  ├─── Backend Engineer ──→ Upload + extract metadata
  ├─── NLP Engineer ─────→ Category heuristics
  └─── QA Engineer ──────→ Upload error cases

Phase 3:
  ├─── UI Designer ──────→ Grid + filter design
  ├─── Frontend Engineer ┼─→ React components
  └─── Backend Engineer ──→ Feed pagination API

Phase 4–5 (Parallel):
  ├─ [Backend] Ingestion + comments
  ├─ [Frontend] Discussion UI
  └─ [NLP] Category refinement

Phase 6–7 (Parallel):
  ├─ [Backend] Citations + moderation
  ├─ [Frontend] Search UI
  └─ [Infra] Deploy + monitor

Phase 8+:
  └─ [ML/NLP/Analytics] Advanced features
```

---

## SUCCESS METRICS

| Phase | Metric | Target |
|-------|--------|--------|
| 1 | User signup success rate | >95% |
| 2 | Manual upload success rate | >90% |
| 3 | Feed load time | <2s (p95) |
| 4 | RSS ingest uptime | >99.5% |
| 5 | Comment moderation latency | <5min avg |
| 6 | Citation accuracy | 100% (sampled) |
| 7 | Moderation queue resolution | <24h avg |

