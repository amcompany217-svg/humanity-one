# HUMANITY ONE: Database Schema

**Status:** Stage 1 tables are drafted below. They are final only after the owner approves the architecture (D-010). Full field definitions, row-level security rules, and indexes are written in Stage 1 before the migration is created.

## Conventions
- Every table has `id`, `created_at`, `updated_at`, `created_by`.
- User-facing text lives in translation tables keyed by language: ar, en, fr, de, es. Arabic is the required fallback (LANG-03).
- Soft delete (`deleted_at`) for anything moderation or audit may need.
- Verification status is a separate field from content (SAFE-05).
- Admin actions write to `audit_logs` (ADM-09).

## Stage 1 tables (foundation)

**Identity and access**
- `profiles`: display name, preferred language, theme (AUTH-04, APP-04)
- `roles`: guest (implicit), resident, verified_business, moderator, administrator (ROLE-01 to ROLE-05)
- `user_roles`: user to role, granted by, granted at, revoked at
- `business_verifications`: submitted documents reference, status, reviewer, decision date (ADM-04). Content of documents is stored in private storage only.

**Languages**
- `translation_keys`: key name, description, screen
- `translations`: key, language, text, status (approved or pending)
- `missing_translations`: key, language, screen, count, first_seen, last_seen, status (open, fixed). Written when a string falls back to Arabic (LANG-04).

**Administration and safety**
- `audit_logs`: actor, action, target type, target id, before and after summary, time, IP hash (ADM-09)
- `reports`: reporter, target type, target id, reason, status (open, reviewing, closed), handler (SAFE-04, ADM-03)
- `moderation_actions`: report link, moderator, action, reason, time (ADM-02)
- `site_settings`: key, value, updated by (ADM-07)

## Later stages (outline; detailed in each stage)

**Stage 2:** `listings` (shared base for services, restaurants, schools, medical), `listing_translations`, `listing_contacts` (consent flag, SAFE-02), `locations` (map coordinates), `listing_approvals` (ADM-05)

**Stage 3:** `news_posts`, `announcements` (verified flag, SAFE-05), `events`, `forum_topics`, `forum_replies`, `volunteer_opportunities`, `lost_found_items`, `talent_profiles`, `stories`, `reviews`

**Stage 4:** `marketplace_items` (serves MOD-02 and MOD-16 through a neighborhood field), `property_listings`, `job_posts`, `deals`, `coupons`

**Stage 5:** `polls`, `poll_votes`, `questions_of_the_day`, `alerts`, `newsletter_issues`, `newsletter_subscribers`

**Stage 6:** Analytics views and notification templates

## Entity template (for detailed design)
### Entity name
- **Purpose:**
- **Fields:**
- **Relationships:**
- **Language handling:**
- **Row-level security:**
- **Requirement IDs:**

## Change history
| Date | Change | Reason |
|---|---|---|
| 2026-12-30 | Document created | Documentation system setup |
| 2026-12-30 | Draft entity list added | Owner spec recorded (Session 2) |
| 2026-12-30 | Stage 1 tables detailed; grouped Stage 2 to 6 outline; missing_translations and reports added | Owner answers (Session 3) |
