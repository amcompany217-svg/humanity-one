# HUMANITY ONE: Decision Register

Decisions are never deleted. A changed decision gets a new entry that supersedes the old one.

| ID | Date | Type | Decision | Reason | Status |
|---|---|---|---|---|---|
| D-001 | 2026-12-30 | Process | Do not start coding until the owner gives an explicit go-ahead. | Owner instruction. | Accepted |
| D-002 | 2026-12-30 | Process | Maintain the eight Markdown documents. PROJECT_STATUS.md is the main source of truth. | Owner instruction. | Accepted |
| D-003 | 2026-12-30 | Process | Owner provides the latest documents at the start of each new session. | Chats may not keep earlier context. | Accepted |
| D-004 | 2026-12-30 | Process | Do not mark anything complete without verification; do not invent results. | Owner instruction. | Accepted |
| D-005 | 2026-12-30 | Platform | All instructions are written to be followed on an iPhone. | Owner's working device. | Accepted |
| D-006 | 2026-12-30 | Product | Platform serves Bostan El-Assema and Badr City, Egypt (VIS-01, VIS-02). | Owner spec. | Accepted |
| D-007 | 2026-12-30 | Product | Exactly five languages: Arabic (default, RTL), English, French, German, Spanish (LANG-01). | Owner spec. | Accepted |
| D-008 | 2026-12-30 | Product | Scope: 20 modules, 10 engagement features, 5 roles, 9 admin functions, plus ADM-10. | Owner spec. | Accepted |
| D-009 | 2026-12-30 | Process | Staged build, seven stages; each verified before the next. | Owner approved (Q-13). | Accepted |
| D-010 | 2026-12-30 | Technical | Stack approved: Next.js with TypeScript; Supabase (PostgreSQL, Auth, Storage); private GitHub repository; Vercel as candidate host. Conditions: (1) Vercel pricing, deployment compatibility, region availability, and iPhone usability verified before use; (2) Frankfurt provisional; (3) no real personal data before legal review; (4) OSM tile licensing and costs verified before map infrastructure; (5) no external accounts without owner confirmation; (6) push access verified before relying on it. | Owner approval, Session 4. | Accepted with conditions |
| D-011 | 2026-12-30 | Security | Secret keys only on the server; permissions enforced in the database and the interface. | Owner spec AUTH-08, ROLE-06. | Accepted |
| D-012 | 2026-12-30 | Safety | Verified and unverified content are visually and structurally separate; private contact details need consent. | Owner spec SAFE-02, SAFE-05. | Accepted |
| D-013 | 2026-12-30 | Process | The assistant does not create or store API keys or credentials. The owner creates external accounts and holds the keys. | Owner spec PM-03. | Accepted |
| D-014 | 2026-12-30 | Maps | MapLibre GL JS with OpenStreetMap data. Tiles from a self-hosted Protomaps PMTiles file, not the public OSM tile server. Attribution on every map. | Owner Q-01: open source, avoid paid dependencies. OSM policy forbids heavy use of its public tiles. | Accepted |
| D-015 | 2026-12-30 | Infrastructure | Primary data region: Frankfurt (Supabase eu-central-1); functions in Frankfurt (fra1). | Owner Q-02. Trade-off: latency from Egypt; possible legal limits on transfer. | Accepted, provisional (INF-04); subject to Q-11 |
| D-016 | 2026-12-30 | Scope | Stage 1 includes core administration (ADM-10), role permissions, audit logging, and moderation foundations. | Owner adjustment to Q-13. | Accepted |
| D-017 | 2026-12-30 | Development route | Private repository, hosting with automated builds, preview address per change, secrets only in settings. | Owner Q-16; chat cannot install packages. | Accepted |
| D-018 | 2026-12-30 | Languages | Arabic fallback (LANG-03); missing translations logged (LANG-04). | Owner confirmation. | Accepted |
| D-019 | 2026-12-30 | Module design | Overlapping modules grouped into hubs A, B, C; every module keeps its ID. | Owner Q-14. | Accepted |
| D-020 | 2026-12-30 | Process | External accounts and services are created only after the owner confirms each step. | Owner instruction. | Accepted |
| D-021 | 2026-12-30 | Cost | Free tiers are for development only. Paid tiers are required before launch. Launch baseline is about $45 per month before tiles, email, and domain (estimate; see ARCHITECTURE.md section 8). | Supabase Free pauses inactive projects and has no backups (third-party source; verify). | Accepted |
| D-022 | 2026-12-30 | Maps | Tile host is not Supabase Storage. Candidate: a separate object store with low or no egress charges. | Supabase egress is limited and billed per GB over quota. | Proposed; verify before Stage 2 (MAP-05) |
| D-023 | 2026-12-30 | Data gate | No real residents' personal data in any environment until Q-11 legal review is complete and the owner confirms. Development uses test data only. | Owner condition, Session 4. | Accepted |
| D-024 | 2026-12-30 | Hosting | Vercel Hobby is non-commercial only. Launch requires a plan that permits commercial use, verified before launch. | Vercel Hobby terms. | Accepted as constraint; plan choice open |
| D-025 | 2026-12-30 | Workflow | The assistant cannot push code until GitHub is connected to the chat and given access to the repository. | Verified: no GitHub account linked (Session 4). | Accepted |
