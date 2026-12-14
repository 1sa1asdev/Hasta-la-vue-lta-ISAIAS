# Known issues

Checked on 2026-12-14 against staging, commit `41e28c2`.

An issue is **critical** if the app cannot be reached, login does not work, data is lost, or a known vulnerability is open. Critical issues get their own GitHub issue and PR before v1.0.

## Critical issues, to be closed before v1.0

| Issue | Impact | Status |
| --- | --- | --- |
| [#220](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/220) Seeded test accounts use a known password on staging | Outsiders can log in, including as editor | Open |
| [#221](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/221) Staging loses all data when the containers restart | Anything users create disappears | Open |
| [#222](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/222) The public tour list exposes users' email addresses | Anyone can collect the addresses without logging in | Open |

## Issues we release v1.0 with

| # | Issue | Impact | Why it does not stop v1.0 |
| --- | --- | --- | --- |
| 1 | Cold start: after the app has been idle, API calls answer 502 for a while | The first visitor sees errors and has to reload | The app comes back on its own. We scale to zero to keep the cost down, see [hosting](decisions/hosting.md). |
| 2 | Reloading the page logs the user out | The user has to log in again | Login works. The token is kept only in memory on purpose, see [security](security.md). |
| 3 | No rate limiting on login and registration | A script can guess passwords | Passwords are hashed and must be at least 8 characters. Staging holds no real user data. |
| 4 | Failed logins and 401/403 responses are not logged | We do not notice an attack | Access control does not depend on logging. |
| 5 | Tokens cannot be revoked | A stolen token works until it expires | Tokens expire after 1 hour. |
| 6 | `unhandledRejection` is swallowed in `api/src/app.js` | The API can keep running in a bad state after an unexpected error | Known errors are handled by the central error handler. |
| 7 | The profile page fetches all tours and filters them in the browser | The page gets slower as the number of tours grows | Fast enough with the current 200 tours, see [debt](debt.md) row 10. |

## Not yet checked

These need a manual walkthrough in the browser:

- Register a new account and log in.
- Create a tour and upload a photo.
- Edit a guide as editor.
- Search, and the pages for guides, tours and profile.
