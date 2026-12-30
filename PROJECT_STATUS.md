# HUMANITY ONE: Project Status

**Main source of truth for project progress.**
Last updated: 2026-12-30 (Session 3)

## Current summary
- **Current phase:** Phase 1, Specification and setup planning
- **Development status:** No code written. Nothing is implemented, tested, or verified.
- **Answered:** Q-01 (maps), Q-02 (region), Q-13 (build order), Q-14 (overlaps), Q-16 (workflow), LANG-03 (fallback)
- **Waiting for owner:** confirmation to begin external setup (D-020); remaining open questions (Q-03 to Q-12, Q-15)
- **Next step:** Owner reviews the iPhone setup steps below and confirms each one before anything is created.

## Phase overview

| Phase | Description | Status |
|---|---|---|
| 0 | Documentation system | Done |
| 1 | Specification and setup planning | In progress; answers recorded |
| 2 | Architecture and database design | Not started. Needs stack approval (D-010) and Q-09, Q-11 |
| 3 | Stage 1 build (foundation and core admin) | Not started. Coding not allowed yet |
| 4 | Stages 2 to 7 | Not started |

## Completed (verified)
- None. Nothing has been built or tested.

## Completed (recorded, awaiting owner review)
- Documentation system (Session 1)
- Owner specification and owner answers recorded (Sessions 2 and 3)

## Pending
- Owner approval of the stack (D-010)
- Owner answers: Q-03 to Q-12, Q-15
- Owner confirmation of each external setup step (below)
- Architect: Stage 1 detailed design (after approvals)

## Blocked
- Stage 1 build: needs stack approval, repository and hosting set up, and Q-09 (email) answered.

## Stage 1 scope (approved with ADM-10 adjustment)
- Accounts: Google sign-in, email sign-in, recovery, profiles (AUTH)
- Roles and permissions in the database and server (ROLE)
- Languages: five languages, Arabic RTL, Arabic fallback, missing-translation logging (LANG)
- Themes and responsive layout (APP)
- Guest access (AUTH-07, page list: Q-12)
- Core administration: user management basics, role assignment, moderation queue, report intake, audit log viewer, missing-translation viewer (ADM-10)
- Audit logs (ADM-09)
- Repository, preview deployments, automated production deployment (DEV)

## Stages 2 to 7 (approved order)
2. Directories and map (MOD-01, 03, 05, 17, 15, 18; ADM-04, ADM-05)
3. Community (MOD-04, 20, 07, 11, 08, 09, 12, 10, 19)
4. Commerce (MOD-02, 16, 06, 14, 13; needs Q-07)
5. Engagement (ENG-01 to ENG-10)
6. Administration expansion (ADM-06, 07, 08 and remaining tools)
7. Launch (security, accessibility, language, performance, owner acceptance)

## External setup (owner does each step; nothing is created until confirmed)

Each step below is confirmed one at a time (D-020). Steps 1 to 4 can be done from the iPhone.

1. **Email and password manager:** Confirm you have an email address you control for the project's accounts. Use a password manager (for example, the iPhone's built-in iCloud Keychain) for every account below.
2. **GitHub account (code repository):** Create or sign in at github.com in Safari. Create a **private** repository named `humanity-one`.
3. **Hosting account:** Sign up at the hosting provider (candidate: Vercel) using "Continue with GitHub." Connect the `humanity-one` repository. Choose Frankfurt (fra1) as the function region when asked.
4. **Supabase account and project:** Sign up at supabase.com. Create a project named `humanity-one`, region **Frankfurt (eu-central-1)**. Save the database password in the password manager. Do not paste it into chat.
5. **Google Cloud (Google sign-in):** Create a project, configure the consent screen, create an OAuth client, and add the callback address that Supabase gives you. Store the client ID and secret only in Supabase's authentication settings.
6. **Email provider (Q-09):** Choose and sign up for a transactional email service. Verify your sending domain when the domain exists.
7. **Domain name:** Optional at first; the hosting service gives a free address for previews and the live site.

**Rule:** Keys and passwords are entered only into the service's own settings pages. They are never sent in chat or written into documents.

## Rules in force
- No coding until the owner explicitly says to start.
- No feature is complete without verification (TESTING.md).
- No implementation results are invented.
- All instructions must work on an iPhone.
- The owner provides the latest documents at the start of each session.
- External accounts and services are changed only after the owner confirms each step (D-020).
- Secrets never appear in files, code, or chat.
