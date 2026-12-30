# HUMANITY ONE: Master Specification

**Source:** Owner's main specification (recorded 2026-12-30, Session 2), updated with owner answers (Session 3).
**Status:** Owner answers to Q-01, Q-02, Q-13, Q-14, Q-16 and confirmation of LANG-03 are recorded. Other open questions remain open (Section 13).

Requirement IDs are permanent. Never reuse an ID. If a requirement changes, mark the old entry "Superseded" and add a new ID.

## 1. Vision (VIS)
- **VIS-01:** Build HUMANITY ONE, a comprehensive community platform serving Bostan El-Assema and Badr City, Egypt.
- **VIS-02:** Target users: residents, local businesses, students, families, property seekers, and visitors.
- **VIS-03:** Goal: a useful daily destination.
- **VIS-04:** Quality: professional, modern, fast, secure, mobile-first, scalable.

## 2. Languages (LANG)
- **LANG-01:** Exactly five languages: Arabic (default, full RTL), English, French, German, Spanish.
- **LANG-02:** All interface elements, navigation, forms, notifications, validation messages, and essential system content support all five languages.
- **LANG-03 (confirmed by owner, Session 3):** When a translation is missing, Arabic is shown as the fallback.
- **LANG-04 (new, Session 3):** Every missing translation is logged (key, language, screen, count, first and last seen) so it can be corrected. Missing-translation records are viewable by administrators (ADM-07).

## 3. Authentication and accounts (AUTH)
- **AUTH-01:** Google sign-in.
- **AUTH-02:** Email authentication.
- **AUTH-03:** Secure account management.
- **AUTH-04:** User profiles.
- **AUTH-05:** Password recovery.
- **AUTH-06:** Role-based permissions (ROLE).
- **AUTH-07:** Guest browsing where appropriate (page list: Q-12).
- **AUTH-08:** Secret keys never appear in frontend code.
- **AUTH-09:** Supabase Auth is the proposed provider, pending architecture approval.

## 4. Appearance (APP)
- **APP-01:** Light mode.
- **APP-02:** Dark mode.
- **APP-03:** System preference.
- **APP-04:** The user's theme choice persists.
- **APP-05:** Responsive on iPhone, tablets, and desktop.

## 5. Platform modules (MOD)
- **MOD-01:** Local services directory.
- **MOD-02:** Local second-hand marketplace.
- **MOD-03:** Restaurants and cafés directory.
- **MOD-04:** Local news and announcements (official, verified).
- **MOD-05:** Schools and nurseries directory.
- **MOD-06:** Real estate listings.
- **MOD-07:** Community forum.
- **MOD-08:** Volunteering and initiatives.
- **MOD-09:** Lost and found.
- **MOD-10:** Local talents directory.
- **MOD-11:** Events calendar.
- **MOD-12:** Local history and stories.
- **MOD-13:** Discounts and coupons.
- **MOD-14:** Jobs and opportunities.
- **MOD-15:** Interactive local map (MapLibre, see MAP).
- **MOD-16:** Buy from your neighbor (neighborhood-based sellers).
- **MOD-17:** Medical services directory.
- **MOD-18:** Frequently asked questions.
- **MOD-19:** Reviews and recommendations.
- **MOD-20:** Community announcements and reports (community-submitted, unverified unless verified).

### 5.1 Module groups (resolved overlaps, Session 3)
No requested functionality is removed. Overlapping modules share one hub, and each keeps its own requirement ID.
- **Group A, Marketplace hub:** MOD-02 (all second-hand listings) and MOD-16 (the same listings filtered to nearby sellers, shown as a "Buy from your neighbor" section).
- **Group B, Events hub:** MOD-11 (full events calendar) and ENG-05 (the "current local events" feed, which reads the same event data).
- **Group C, News and announcements hub:** MOD-04 (official, verified news), MOD-20 (community submissions, labelled unverified until verified per SAFE-05), and the report workflow in ADM-03.

## 6. Daily engagement (ENG)
- **ENG-01:** Community pulse.
- **ENG-02:** Question of the day.
- **ENG-03:** Deal of the day.
- **ENG-04:** Community polls.
- **ENG-05:** Current local events (feed from MOD-11, see Group B).
- **ENG-06:** Important alerts.
- **ENG-07:** Most searched services.
- **ENG-08:** Weekly community reviews.
- **ENG-09:** Newly added services.
- **ENG-10:** Weekly newsletter.

## 7. User roles (ROLE)
- **ROLE-01:** Guest.
- **ROLE-02:** Registered resident.
- **ROLE-03:** Verified local business.
- **ROLE-04:** Content moderator.
- **ROLE-05:** Platform administrator.
- **ROLE-06:** Permissions enforced in the database (row-level security) and on the server, not only in the interface.
- **ROLE-07 (new, Session 3):** The role system and permission checks are built in Stage 1, before any module.

## 8. Administration (ADM)
- **ADM-01:** User management.
- **ADM-02:** Content moderation.
- **ADM-03:** Reports and complaints management.
- **ADM-04:** Business verification.
- **ADM-05:** Listing approval.
- **ADM-06:** Analytics.
- **ADM-07:** Site settings.
- **ADM-08:** Notification management.
- **ADM-09:** Audit logs.
- **ADM-10 (new, Session 3):** Stage 1 delivers the core administration system: user management basics, role assignment, the moderation queue and report intake, audit log viewer, and missing-translation viewer (LANG-04). Later stages extend the dashboard with the remaining ADM functions and each module's approval tools.

## 9. Safety and privacy (SAFE)
- **SAFE-01:** Protect personal information.
- **SAFE-02:** Do not publish private contact information without consent.
- **SAFE-03:** Prevent spam and fraudulent listings.
- **SAFE-04:** Reporting and moderation workflows.
- **SAFE-05:** Clearly separate verified announcements from unverified submissions.
- **SAFE-06:** Secure authentication and authorization.
- **SAFE-07:** Protect minors and vulnerable users (rules: Q-08).

## 10. Technical (TECH)
- **TECH-01:** Choose the best maintainable architecture after review.
- **TECH-02:** Use a technology only where it is the best justified choice.

## 11. Maps (MAP, new, Session 3)
- **MAP-01:** Use MapLibre GL JS (open-source) for the interactive map. No paid map SDK is used unless the owner later approves one.
- **MAP-02:** Map data is OpenStreetMap, which requires attribution ("© OpenStreetMap contributors") and is licensed under the ODbL. The attribution is shown on every map.
- **MAP-03:** The public OpenStreetMap tile server is not used in production, because its usage policy does not permit heavy application use. Tiles are served from a self-hosted vector tile file (PMTiles, from the Protomaps project) stored in the owner's own storage. Usage limits, storage size, and bandwidth are documented in ARCHITECTURE.md and checked before launch.
- **MAP-04:** Arabic place names are a Stage 2 test item. If the basemap does not show Arabic labels correctly, the fallback is local names entered by administrators, and the fallback is recorded in DECISIONS.md.
- **MAP-05 (new, Session 4):** Before any map infrastructure is built, the owner-approved assistant verifies current OpenStreetMap and Protomaps licensing, attribution, storage size for the Egypt extract, update process, and hosting cost. Results are recorded in ARCHITECTURE.md. Serving tiles from Supabase Storage counts against its egress quota, so the tile host is a separate decision (D-022).

## 12. Infrastructure (INF, new, Session 3)
- **INF-01:** Primary data region: Frankfurt, Germany (Supabase region eu-central-1). Rationale and implications in DECISIONS.md D-015.
- **INF-02:** The web app runs in a region close to the database (Frankfurt) to reduce latency.
- **INF-03:** Choice is subject to Q-11 (legal review of Egypt's data protection law). If the legal review requires a different region, a new decision supersedes D-015.
- **INF-04 (new, Session 4):** Frankfurt is a provisional region, not a final legal decision. No real residents' personal data is stored in any environment until Q-11 is reviewed and the data gate in DECISIONS.md (D-023) is cleared. Development uses test data only.
- **INF-05 (new, Session 4):** Cost tiers are recorded in ARCHITECTURE.md section 8. Free tiers are used for development only. Paid tiers are required before launch (D-021).

## 13. Development workflow (DEV, new, Session 3)
- **DEV-01:** Code is stored in a private code repository the owner controls.
- **DEV-02:** Hosting builds and deploys automatically when code changes are merged.
- **DEV-03:** Every change is tested on a preview address before it reaches the live site, so the owner can test on iPhone.
- **DEV-04:** Secrets are stored only in the hosting and database settings, never in the code or in chat.
- **DEV-05:** Database changes are written as versioned migration files and applied through the automated workflow.
- **DEV-06 (new, Session 4):** The assistant can push code to the repository only after the owner connects GitHub to the chat and grants access to the private repository. Until then, the assistant cannot push. (Verified Session 4: no GitHub account is linked to this chat.)
- **DEV-07 (new, Session 4):** Hosting is Vercel, candidate only (D-010 condition). Hobby plan is non-commercial only, so a plan suitable for a business-facing platform must be verified before launch (D-024).

## 14. Implementation expectations (IMPL)
- **IMPL-01:** One coordinated platform, not disconnected demos.
- **IMPL-02:** Work through modules systematically, keeping them integrated.
- **IMPL-03:** Do not stop at a visual prototype.
- **IMPL-04:** Each feature includes: functional frontend, backend integration, database design, authentication and permissions where required, validation, error handling, and testing.
- **IMPL-05:** No completion is claimed until verified (TESTING.md).

## 15. Staged build order (approved by owner, Session 3)
1. **Stage 1, Foundation:** accounts (AUTH), roles (ROLE), languages and missing-translation logging (LANG), themes (APP), responsive layout, guest access, core administration (ADM-10), audit logs (ADM-09), moderation foundations (ADM-02, ADM-03, SAFE-04), repository and automated deployment (DEV).
2. **Stage 2, Directories and map:** MOD-01, MOD-03, MOD-05, MOD-17, MOD-15, MOD-18, with listing approval (ADM-05) and business verification (ADM-04).
3. **Stage 3, Community:** MOD-04, MOD-20 (Group C), MOD-07, MOD-11 (Group B), MOD-08, MOD-09, MOD-12, MOD-10, MOD-19.
4. **Stage 4, Commerce:** MOD-02 and MOD-16 (Group A), MOD-06, MOD-14, MOD-13. Depends on Q-07.
5. **Stage 5, Engagement:** ENG-01 to ENG-10, ENG-05 uses Group B.
6. **Stage 6, Administration expansion:** ADM-06, ADM-07, ADM-08 and remaining tools for each module.
7. **Stage 7, Launch:** security review, accessibility and language review, performance, owner acceptance on iPhone.

## 16. Open questions

| ID | Question | Status | Answer or note |
|---|---|---|---|
| Q-01 | Map provider | Answered | MapLibre with OpenStreetMap (MAP-01 to MAP-04) |
| Q-02 | Data residency | Answered | No strict requirement. Frankfurt selected (INF-01, D-015). Subject to Q-11. |
| Q-03 | Who writes and translates content? Is machine translation acceptable for user submissions? | Open | |
| Q-04 | Arabic numerals (Arabic-Indic or Western) | Open | |
| Q-05 | Who verifies businesses and against which documents? | Open | |
| Q-06 | Medical services: listing only, or bookings and doctor reviews? | Open | |
| Q-07 | Payments on the platform, or off-platform? | Open | Blocks Stage 4 |
| Q-08 | Minors: minimum age and posting rules | Open | |
| Q-09 | Email provider | Open | Needed before Stage 1 accounts go live |
| Q-10 | Moderation team size and hours | Open | |
| Q-11 | Legal review: Egypt's data protection law and terms of use | Open | Can change INF-01 |
| Q-12 | Pages open to guests | Open | |
| Q-13 | Build order | Answered | Seven stages approved, with Stage 1 adjustment (ADM-10) |
| Q-14 | Overlapping modules | Answered | Groups A, B, C (Section 5.1). No functionality removed. |
| Q-15 | Account ownership and key holding | Open | |
| Q-16 | Development route | Answered | Repository and automated hosting (DEV-01 to DEV-05) |

## 17. Agreed requirements register

| Range | Source | Date | Status |
|---|---|---|---|
| VIS-01 to VIS-04 | Owner spec | 2026-12-30 | Recorded, approval pending |
| LANG-01, LANG-02 | Owner spec | 2026-12-30 | Recorded, approval pending |
| LANG-03 | Owner confirmation | 2026-12-30 | Confirmed |
| LANG-04 | Owner answer (logging) | 2026-12-30 | Confirmed in principle |
| AUTH-01 to AUTH-09 | Owner spec | 2026-12-30 | Recorded, approval pending |
| APP-01 to APP-05 | Owner spec | 2026-12-30 | Recorded, approval pending |
| MOD-01 to MOD-20 | Owner spec, grouping by Owner's approval of Q-14 | 2026-12-30 | Recorded, approval pending |
| ENG-01 to ENG-10 | Owner spec | 2026-12-30 | Recorded, approval pending |
| ROLE-01 to ROLE-07 | Owner spec, ROLE-07 added | 2026-12-30 | Recorded, approval pending |
| ADM-01 to ADM-10 | Owner spec, ADM-10 added | 2026-12-30 | Recorded, approval pending |
| SAFE-01 to SAFE-07 | Owner spec | 2026-12-30 | Recorded, approval pending |
| TECH-01, TECH-02 | Owner spec | 2026-12-30 | Recorded, approval pending |
| MAP-01 to MAP-04 | Owner answer Q-01 | 2026-12-30 | Confirmed direction; MAP-04 to verify in Stage 2 |
| INF-01 to INF-03 | Owner answer Q-02 | 2026-12-30 | Confirmed direction; subject to Q-11 |
| DEV-01 to DEV-05 | Owner answer Q-16 | 2026-12-30 | Confirmed direction |
| DEV-06, DEV-07 | Verification, Session 4 | 2026-12-30 | Recorded; blocking conditions noted |
| MAP-05, INF-04, INF-05 | Owner conditions, Session 4 | 2026-12-30 | Recorded |
| D-010 stack components | Owner approval, Session 4 | 2026-12-30 | Approved, with conditions (see DECISIONS.md D-010) |
| IMPL-01 to IMPL-05 | Owner spec | 2026-12-30 | Recorded, approval pending |
| PM-01 to PM-04 | Owner spec | 2026-12-30 | Recorded, approval pending |
