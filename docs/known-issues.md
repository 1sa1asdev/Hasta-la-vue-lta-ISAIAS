# Known issues

Checked on 2026-12-14 against staging, commit `41e28c2`. The critical table was updated on 2026-12-15 (staging on commit `4650bcd`).

An issue is **critical** if the app cannot be reached, login does not work, data is lost, or a known vulnerability is open. Critical issues get their own GitHub issue and PR before v1.0.

## Critical issues, to be closed before v1.0

| Issue | Impact | Status |
| --- | --- | --- |
| [#220](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/220) Seeded test accounts use a known password on staging | Outsiders can log in, including as editor | Fixed and verified. PR [#224](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/224) added `SEED_PASSWORD`, but we could not set the Azure secret (our account is refused when it joins the environment). PR [#228](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/228) makes the seed use a random password when `SEED_ON_START=1`, which needs no Azure change. On staging (commit `4650bcd`) the old password returns 401. |
| [#221](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/221) Staging loses all data when the containers restart | Anything users create disappears | Not closed before v1.0. Accepted as a known issue on 2026-12-15, see row 12 below. |
| [#222](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/222) The public tour list exposes users' email addresses | Anyone can collect the addresses without logging in | Fixed and verified. PR [#225](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/225) is merged, and `/api/tours` on staging returns no email addresses. |

## Issues we release v1.0 with

| # | Issue | Impact | Why it does not stop v1.0 |
| --- | --- | --- | --- |
| 1 | Cold start: after the app has been idle, API calls answer 502 for a while | The first visitor sees errors and has to reload | The app comes back on its own. We scale to zero to keep the cost down, see [hosting](decisions/hosting.md). |
| 2 | Reloading the page logs the user out | The user has to log in again | Login works. The token is kept only in memory on purpose, see [security](security.md). |
| 3 | No rate limiting on login and registration | A script can guess passwords | Passwords are hashed and must be at least 8 characters. Staging holds no real user data. |
| 4 | Failed logins and 401/403 responses are not logged | We do not notice an attack | Access control does not depend on logging. |
| 5 | Tokens cannot be revoked | A stolen token works until it expires | Tokens expire after 1 hour. |
| 6 | `unhandledRejection` is swallowed in `api/src/app.js` | The API can keep running in a bad state after an unexpected error | Known errors are handled by the central error handler. |
| 7 | The profile page asks for the tour list, which returns only the 50 newest tours in the app (`api/src/routes/tours.js`), and filters those in the browser | "Mina turer" and its count miss your older tours if they are not among the 50 newest of all tours | No data is lost: the tours are still stored and open on their own pages. The fix is to filter on the server, see [debt](debt.md) row 10. |
| 8 | A failed request shows the raw error, including nginx HTML, on the page | The user sees unreadable code instead of a message, for example during a cold start | It goes away on reload once the API is up. No data is lost and the page reveals nothing sensitive. |
| 9 | There is no registration page: `POST /api/auth/register` exists but the client has no form | New visitors cannot create an account in the UI | Existing accounts can log in and use the app. Registering still works through the API. On staging the seeded accounts have a random password (once #228 is deployed), so a user registers an account through the API first. |
| 10 | Image upload only sends the filename and size. The image file is not stored, and uploaded photos are never shown on the tour page | The user sees "Bildbehandling klar!", but after a reload there is no image | By design in this version, see [image-upload](image-upload.md). Only the metadata and image variants are produced, and nothing a user owns is lost. |
| 11 | The interface is plain and unfinished: default-styled controls, long raw text where there should be messages, and no way to create tours or edit guides | The app is harder to use and looks unfinished | Every page loads and the main flows work as expected in the walkthrough. Nothing is broken or lost because of the design. |
| 12 | Staging loses all data when the app restarts ([#221](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/221)). PostgreSQL and MongoDB run as containers without persistent storage, and the app scales to zero | Accounts, tours and photos created on staging disappear when the app has been idle and starts again, or after a deploy. The database is seeded again, so the app still works. The demo account made through the API has to be created again | Only staging is affected, and it holds seed data and test accounts, no real user data. Our budget for persistence is 0 €. What we would do next (move PostgreSQL to a free managed database; MongoDB is rebuilt from PostgreSQL at every start and needs no storage) is described in [hosting](decisions/hosting.md) section 4. |

## Walkthrough

Done in the browser on staging on 2026-12-14: start page, guides, guide search, tours, tour page, login, profile, image upload, reload, logout and the about page. Apart from the rows above, everything behaved as expected.
