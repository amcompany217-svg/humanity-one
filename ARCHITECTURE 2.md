# HUMANITY ONE: Architecture

**Status (Session 4):** Stack approved with conditions (D-010). Map library approved (D-014). Data region Frankfurt is provisional (D-015, INF-04). No external account exists yet. No code exists yet.

## 1. Requirements that shape the architecture
- Five languages, Arabic default with RTL, Arabic fallback, missing-translation logging (LANG-01 to LANG-04)
- Google sign-in, email sign-in, password recovery, roles (AUTH, ROLE)
- Themes saved per user (APP)
- Responsive, mobile-first (APP-05)
- Interactive map on open data (MAP-01 to MAP-05)
- Secrets stay on the server (AUTH-08, DEV-04)
- Audit logs, moderation, and core admin from Stage 1 (ADM-09, ADM-10, SAFE-04)
- Automated builds, preview addresses, automated tests (DEV, IMPL-04)
- No real personal data before legal review (INF-04, D-023)

## 2. Final proposed architecture

| Layer | Choice | Status | Notes |
|---|---|---|---|
| Web app | Next.js with TypeScript | Approved | Server-side rendering for SEO; server code holds secrets |
| Database | PostgreSQL via Supabase, Frankfurt (eu-central-1) | Approved, region provisional | Row-level security on every table |
| Authentication | Supabase Auth: Google and email | Approved | Google needs an OAuth client the owner creates |
| File storage | Supabase Storage with access rules | Approved for user uploads | Not used for map tiles (D-022) |
| Languages | Message files per language; Arabic fallback; RTL; missing-translation table | Accepted | |
| Theme | CSS variables; system preference; saved choice | Approved in principle | |
| Maps | MapLibre GL JS; OpenStreetMap data (ODbL); Protomaps vector tile file | Approved (D-014) | Tile host decision pending (D-022) |
| Search | PostgreSQL full-text search | Approved in principle | Arabic quality tested in Stage 2 |
| Email | Provider not chosen | Open (Q-09) | Required before Stage 1 accounts go live |
| Hosting | Vercel, functions in Frankfurt (fra1) | Candidate (D-010 condition) | Plan must suit commercial use (D-024) |
| Source control | Private GitHub repository `humanity-one` | Approved | Chat needs GitHub connected to push (DEV-06) |
| Testing | Vitest; Playwright at phone and desktop widths | Approved in principle | |

## 3. Security principles
- Row-level security on every table, tested per role.
- Server keys only in hosting and database settings; never in browser code.
- Every admin action writes an audit log entry.
- Private contact details are hidden without consent (SAFE-02).
- Verified and unverified content are kept separate (SAFE-05).
- Rate limits on sign-in, recovery, and form submission.
- Development uses test data only (D-023).

## 4. Map architecture (MAP)
- **Renderer:** MapLibre GL JS, BSD-3-Clause license, no paid SDK.
- **Data:** OpenStreetMap, ODbL. Attribution "© OpenStreetMap contributors" on every map. The ODbL share-alike terms apply to derived databases, so any derived data must be checked before publishing.
- **Public OSM tile server (tile.openstreetmap.org):** not used. Its policy forbids heavy application use without permission from the Operations Working Group, and it asks apps not to hard-code the URL. Verified Session 4 from the OSMF policy page.
- **Vector tiles:** Protomaps publishes a free daily planet build as a single PMTiles file. An Egypt area can be cut out with the `pmtiles extract` command using a bounding box, and a maximum zoom can be set to reduce size. The browser reads it directly using HTTP range requests. Verified Session 4 from Protomaps documentation.
- **Size:** The full planet file is around 100 GB or more. The Egypt extract size is not yet measured. Each zoom level roughly doubles file size, so the maximum zoom level is a cost control (to measure in Stage 2).
- **Tile host (D-022, open):** Supabase Storage counts downloads against its egress quota (Free: 5 GB; Pro: 250 GB, then $0.09 per GB). A busy map could exhaust that. Candidate: a separate object store with lower or no egress charges. Must be verified before Stage 2.
- **Arabic labels (MAP-04):** Stage 2 test.

## 5. Infrastructure and region (INF)
- **Database and authentication:** Frankfurt (eu-central-1), provisional.
- **Web functions:** Frankfurt (fra1).
- **Implications:**
  - Data is stored in the EU. Latency from Egypt is higher than an in-country server would give.
  - Legal review (Q-11) must confirm that storing this data outside Egypt is allowed. If not, INF-03 applies and D-015 is superseded.
  - Backups and replicas follow the chosen region.
- Region availability is re-checked when the project is created.

## 6. Workflow (DEV)
1. Owner creates the private repository `humanity-one`.
2. Owner connects GitHub to the chat in claude.ai settings and grants access to that repository (DEV-06). Verified Session 4: no GitHub account is linked yet.
3. Owner connects the hosting service to the repository.
4. Each change goes on a branch; the host builds a preview address.
5. Owner tests the preview on iPhone (TESTING level 9).
6. Owner approves the merge; the main branch deploys live.
7. Database changes are versioned migration files.
8. Secrets are entered only in the hosting and database settings.

## 7. Development vs launch
- **Development (now):** free tiers, test data only, no real residents' data.
- **Before any real data:** legal review (Q-11), region confirmed, email provider chosen (Q-09), paid plans in place if the platform is commercial.
- **Launch:** paid tiers as in section 8.

## 8. Costs (estimates; verify each price before buying)

Prices checked in Session 4 from public pricing pages. They change, so each one is rechecked when the account is opened.

| Item | Free tier | Paid tier | Notes |
|---|---|---|---|
| GitHub (private repository) | Expected free; verify | Not needed for launch | |
| Vercel | Hobby: free, personal and non-commercial use only | Pro: includes a $20 monthly credit; price and overage to verify (about $20 per month is the expected base) | A business-facing platform is likely commercial, so Hobby is not suitable for launch (D-024) |
| Supabase | Free: $0; 5 GB egress; projects pause after 1 week of inactivity; 2 active projects | Pro: $25 per month (first project included); 250 GB egress; 8 GB disk per project; spend cap on by default; additional projects from about $10 each | Paid projects are not paused. Free tier is for development only |
| Supabase backups | Not included on Free (third-party source; verify) | Daily backups on Pro (third-party source; verify) | Needed before real data |
| Google Cloud sign-in | Expected no charge for basic sign-in; verify | | |
| OpenStreetMap data | Free under ODbL | | Attribution required |
| Protomaps basemap | Free daily builds | | Egypt extract size and hosting cost unknown until measured |
| MapLibre GL JS | Free (BSD-3) | | |
| Map tile hosting | Undecided (D-022) | Depends on storage size and downloads | Largest unknown cost |
| Email provider | Many have free tiers; verify | | Needed for Q-09 |
| Domain name | Not chosen | Annual registrar fee; varies | |
| Legal review | | One-time, unknown | Required before real data (Q-11) |

**Estimate:**
- Development: about $0 while on free tiers and within limits.
- Launch baseline (before map tiles and email): about $45 per month (Supabase Pro $25 plus Vercel Pro about $20), plus the domain, email, and any tile storage or downloads beyond included amounts.

## 9. Open architecture questions
- D-022: tile host.
- Q-03 (translation workflow), Q-04 (numerals), Q-09 (email), Q-11 (legal, can change INF).
- Arabic full-text search quality (Stage 2 test).
- Exact Egypt tile-file size and bandwidth (Stage 2).

## 10. Diagrams
- None yet.
