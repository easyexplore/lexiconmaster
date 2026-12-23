# GRIDWORD by SkilSkool

**Tagline:** Every Letter Finds Its Place.

GRIDWORD is an India-first English crossword platform with Quick and Cryptic formats, three difficulty levels, an academy, word finder, competitions and freemium membership.

## Current build
- Responsive editorial-style homepage and navigation.
- Quick and Cryptic product sections.
- Interactive 5x5 sample crossword with across/down clues and keyboard navigation.
- Sample word finder supporting pattern, length, meaning, prefix and suffix.
- Academy lesson catalogue, leaderboard and membership previews.
- Registration/login interface shell.

The sample puzzle and dictionary are demonstration content only. Authentication, saved progress, admin functions, paid entitlements, competition ranking and production puzzle delivery are not yet connected.

## Target architecture
- Cloudflare Pages: static frontend.
- Cloudflare Workers / Pages Functions: API and access control.
- Cloudflare D1: accounts, sessions, progress, subscriptions, coupons, competition attempts and audit log.
- Google Sheets: editorial master for puzzles, clues, answers, explanations, tutorials and dictionary curation.
- Cloudflare R2: lesson media and optional puzzle assets.
- Payment provider: Indian UPI and cards, after merchant account approval.

Google Sheets is an editorial source, not the live transactional database. The publishing API must validate a draft and synchronise approved puzzle data into D1. Answer keys must never be included in public puzzle payloads.

## Security
- Never place passwords, API keys, Google service-account credentials, Apps Script tokens or admin secrets in frontend code or Git.
- Passwords must be securely hashed server-side; use secure, HttpOnly, SameSite cookies for sessions.
- Admin access must be role-based and protected by MFA.
- Validate payment webhooks server-side and make coupon redemption atomic.
- Competition scores must be calculated and verified server-side.
- Keep private user data out of Google Sheets.
- The previous LexiconMaster prototype contains legacy client-side credentials and authentication patterns. GRIDWORD must not reuse those patterns. Rotate any legacy credentials that may still be active before further use.

## Next implementation stages
1. Create a dedicated Cloudflare Pages project for this folder and bind gridword.skilskool.com.
2. Create a separate D1 database and apply migrations/0001_initial.sql.
3. Implement Worker APIs for registration, login, logout, email verification, password reset, puzzle delivery, progress and admin.
4. Create the Google Sheets master workbook using sheets-template.csv as the tab/column guide.
5. Add authenticated Google Sheets publishing and validation.
6. Add membership entitlements, coupon administration, payment integration and competition scoring.
7. Add automated tests, privacy/terms pages, backups and production monitoring.

## Local preview
Open index.html in a browser or serve this folder using a local static server. The sample puzzle and dictionary run locally; account and admin actions intentionally remain inactive until the secure API is implemented.
