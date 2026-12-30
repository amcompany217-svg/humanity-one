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
| D-009 | 2026-12-30 | Process | Staged build, seven stages; each stage verified before the next begins. | Owner approved (Q-13). | Accepted |
| D-010 | 2026-12-30 | Technical | Proposed stack: Next.js with TypeScript, Supabase (PostgreSQL, Auth, Storage), row-level security. | Proposed in ARCHITECTURE.md. Owner has not explicitly approved this stack. | Proposed, awaiting explicit approval |
| D-011 | 2026-12-30 | Security | Secret keys only on the server; permissions enforced in the database and the interface. | Owner spec AUTH-08, ROLE-06. | Accepted |
| D-012 | 2026-12-30 | Safety | Verified and unverified content are visually and structurally separate; private contact details need consent. | Owner spec SAFE-02, SAFE-05. | Accepted |
| D-013 | 2026-12-30 | Process | The assistant does not create or store API keys or credentials. The owner creates external accounts and holds the keys. | Owner spec PM-03. | Accepted |
| D-014 | 2026-12-30 | Maps | Use MapLibre GL JS with OpenStreetMap data. Serve tiles from a self-hosted PMTiles file (Protomaps) in the owner's storage, not the public OSM tile server. Attribution on every map. | Owner Q-01: open source, avoid paid map dependencies. OSM's public tile policy does not allow heavy application use. Data is under ODbL, which requires attribution. | Accepted (owner direction). Tile size, bandwidth, and policy details to verify at Stage 2. |
| D-015 | 2026-12-30 | Infrastructure | Primary data region: Frankfurt, Germany (Supabase eu-central-1). Hosting functions in Frankfurt (fra1) to sit near the database. | Owner Q-02: no strict storage requirement; choose by security, performance, privacy, legal, and availability. Frankfurt gives a mature set of services, EU data protection standards, and a route to the database that is close to Egypt by network standards. Trade-off: latency from Egypt is higher than from an in-region server, and there may be legal limits on transferring data outside Egypt. | Accepted, subject to Q-11 legal review. Confirm the region is still offered when the project is created. |
| D-016 | 2026-12-30 | Scope | Stage 1 includes core administration (ADM-10), role permissions, audit logging, and moderation foundations. Admin dashboard is extended in each later stage. | Owner adjustment to Q-13. | Accepted |
| D-017 | 2026-12-30 | Development route | Private code repository plus a hosting service with automated builds and deployments. Every change is tested on a preview address before going live. Secrets live only in hosting and database settings. | Owner Q-16; the current chat workspace cannot install packages. | Accepted (owner direction). Specific providers to confirm (see TODO.md). |
| D-018 | 2026-12-30 | Languages | Arabic is the fallback language for missing translations (LANG-03). Every missing translation is logged (LANG-04). | Owner confirmation. | Accepted |
| D-019 | 2026-12-30 | Module design | Overlapping modules are grouped into hubs (A: marketplace; B: events; C: news and announcements). Every module keeps its requirement ID. | Owner Q-14: resolve overlaps without removing functionality. | Accepted |
| D-020 | 2026-12-30 | Process | External accounts and services are created only after the owner confirms each step. | Owner instruction. | Accepted |
