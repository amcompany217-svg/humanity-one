# HUMANITY ONE: Testing and Verification

## Rule
A feature is complete only when it passes every level below. Writing code is not completion.

## Verification levels (per feature)
1. **Specification check:** Matches its requirement ID in PROJECT_MASTER_SPEC.md.
2. **Functional frontend:** Works and matches the design.
3. **Backend integration:** Data saved, loaded, and updated correctly.
4. **Permissions:** Each role (guest, resident, verified business, moderator, administrator) can and cannot do exactly what ROLE and ADM allow. Checked on the server and in the database, not only in the interface.
5. **Validation and errors:** Invalid input rejected with a clear message in the user's language.
6. **Languages:** Works in all five languages; Arabic RTL layout checked; Arabic fallback works; missing translations are logged (LANG-04).
7. **Themes and responsiveness:** Light, dark, and system modes at iPhone, tablet, and desktop widths.
8. **Automated tests:** Unit and end-to-end tests pass.
9. **Preview check on iPhone:** Owner tests the preview address (DEV-03) and confirms the feature works.
10. **Record:** Result added to the test log; PROJECT_STATUS.md updated.

## Stage 1 specific checks
- Each role's access tested against ROLE-01 to ROLE-07.
- Admin actions write audit log entries (ADM-09) and cannot be altered by ordinary users.
- Moderation queue receives reports and records actions (SAFE-04, ADM-02, ADM-03).
- Missing translation falls back to Arabic and is logged (LANG-03, LANG-04).
- Google sign-in, email sign-in, and password recovery each tested end to end.
- No secret appears in the browser bundle.
- Rate limits on sign-in and recovery.

## Map checks (Stage 2)
- Attribution "© OpenStreetMap contributors" visible on every map (MAP-02).
- Map loads from owner's tile storage only; no requests to the public OSM tile server (MAP-03).
- Arabic labels checked (MAP-04). Fallback recorded if not met.
- Tile-file size and bandwidth measured and recorded.

## Test log

| Date | Requirement IDs | Levels passed | Result | Tested by |
|---|---|---|---|---|
| (none yet) | | | | |

## Known issues
- None recorded yet.
