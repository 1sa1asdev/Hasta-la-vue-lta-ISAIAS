# Demo script – Friday 18/12

The presentation is 12 minutes long. The script below takes 11:30, which leaves 30 seconds in case something is slow. It follows the M12 assignment: what we built, a live demo in the cloud, how we work (pipeline, security, performance), what is left, and why we made our choices.

> **To the team:** the presenter for each row is a proposal based on who owned that part in GitHub. Swap names if you want, but every member must keep at least one row. Lines marked **TODO** need someone who was at the rehearsal.

## Before we start (no later than 10 minutes before)

Staging scales to zero, and the first request after a quiet period answers 502 for up to about a minute (known issue 1). Data is also reset when the app restarts (known issue 12). So:

1. Open <https://hasta-la-vue-lta-staging.wittycliff-f2acc780.swedencentral.azurecontainerapps.io/api/health> and reload until it answers `"ok":true` with `postgres` and `mongodb` both `ok`.
2. Create the demo account again through the API, because the UI has no registration page (known issue 9) and the account disappears on restart:

   ```bash
   curl -X POST https://hasta-la-vue-lta-staging.wittycliff-f2acc780.swedencentral.azurecontainerapps.io/api/auth/register \
     -H "Content-Type: application/json" \
     -d '{"displayName":"Demo","email":"demo@utpost.test","password":"<password from the team chat>"}'
   ```

3. Log in once in the browser to check the account, then log out.
4. Keep the staging site open in a tab and visit it again a minute before we start, so it does not go back to sleep.
5. Start the local backup (see [Backup](#backup-if-the-cloud-does-not-answer)) on the presenting computer, so it is ready if we need it.
6. Open these tabs in order: staging start page, the GitHub Actions run of the latest merge to `main`, a PR with an AI review comment (#206), `docs/known-issues.md`, the README architecture diagram.

## Script

| Time        | What is shown                                                                                                                                                                                                                                                        | Who                | Fallback if it fails                                                                                        |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | ----------------------------------------------------------------------------------------------------------- |
| 0:00–1:00   | **Intro.** Who we are, what Utpost is: a platform for outdoor destinations with editorial guides, user tours and photos. What the next 12 minutes cover.                                                                                                             | MariaMagdalenaRios | –                                                                                                           |
| 1:00–2:00   | **Architecture.** The diagram in the README: Vue 3 + Nginx client, Express + GraphQL Yoga API, PostgreSQL and MongoDB in one Azure Container App, Contentful, the `process-image` Azure Function, and GitHub Actions → GHCR → Azure.                                 | Osman20108         | Screenshot of the diagram                                                                                   |
| 2:00–4:00   | **Live demo, visitor.** Staging start page → guide list → search for a guide → open a guide → tour list → open a tour → About page.                                                                                                                                  | izuvelli           | Switch to the local backup at <http://localhost:3001>, same steps                                           |
| 4:00–5:30   | **Live demo, logged in.** Log in with the demo account → profile and "Mina turer" → upload a photo and show "Bildbehandling klar!" → log out. Say it out loud: the image function produces the variants, but the file itself is not stored (known issue 10).         | 1sa1asdev          | Local backup. If upload answers 502 locally, the image function is not running: show the screenshot instead |
| 5:30–7:00   | **Pipeline and AI review.** The latest run on `main`: quality, build, integration, security scan, performance budget, image, deploy to Azure, deploy to Functions. Then the AI review comment on PR #206 and when we trust it ([ai-in-pipeline](ai-in-pipeline.md)). | AnastasiaSkachenko | Screenshots of the run and the comment                                                                      |
| 7:00–8:30   | **Security.** The two critical issues found in M12 and fixed: #220 (known seed password on staging, fixed in #224 and #228) and #222 (tour list exposed email addresses, fixed in #225). Show `/api/tours` on staging returning no email addresses.                  | negarbaharmand     | Screenshot of the `/api/tours` response                                                                     |
| 8:30–9:30   | **Performance.** Start page LCP from 1.8 s to 1.4 s, JavaScript from 140 kB to 51 kB, the budget in `lighthouserc.json` that stops a PR ([performance](performance.md)).                                                                                             | Osman20108         | Table in `docs/performance.md`                                                                              |
| 9:30–10:30  | **What we release v1.0 with.** The known issues and why they do not stop the release, with #221 (staging loses data on restart) as the clearest one, and what we would do next: a managed PostgreSQL ([known-issues](known-issues.md), [debt](debt.md)).             | AnastasiaSkachenko | –                                                                                                           |
| 10:30–11:30 | **Decisions and wrap-up.** One line each on why we chose our API style, database, hosting, CMS and serverless ([decisions](decisions/)), what we learned, then questions.                                                                                            | MariaMagdalenaRios | –                                                                                                           |
| 11:30–12:00 | Buffer.                                                                                                                                                                                                                                                              | –                  | –                                                                                                           |

Every member has at least one row. If a row runs long, cut the next row's examples, not the live demo.

## Backup if the cloud does not answer

If staging still answers 502 after one reload, or Azure is down, we do not wait. We run the same app from the repo on the presenting computer and continue from where we were.

**On the presenting computer, before the presentation:**

```bash
git clone https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta.git
cd Hasta-la-vue-lta
docker compose up -d --build
docker compose exec api npm run seed
curl http://localhost:3001/api/health   # "ok":true, postgres and mongodb ok
```

The app is then at <http://localhost:3001>. Log in with a seeded user and the local password `hemligt123`. List the emails with:

```bash
docker compose exec postgres psql -U utpost -tAc "select email from users limit 5"
```

This needs Docker and no internet once the images are built, so build them the day before. Photo upload needs the image function as well (see the README). Without it, upload answers 502, so we show the screenshot for that step instead.

**If the computer fails too:** the screenshots in `docs/demo/` (see below) cover every step of the script, in order.

## Screenshots

**TODO:** take one screenshot per step on staging and put them in `docs/demo/` with these names, so they work as a backup and as a record:

| File                     | Step                                 |
| ------------------------ | ------------------------------------ |
| `01-arkitektur.png`      | Architecture diagram                 |
| `02-start.png`           | Start page                           |
| `03-guider-sok.png`      | Guide list with a search             |
| `04-guide.png`           | One guide                            |
| `05-turer.png`           | Tour list                            |
| `06-tur.png`             | One tour                             |
| `07-login.png`           | Login                                |
| `08-profil.png`          | Profile and "Mina turer"             |
| `09-bilduppladdning.png` | "Bildbehandling klar!" after upload  |
| `10-pipeline.png`        | Green pipeline run on `main`         |
| `11-ai-review.png`       | AI review comment on PR #206         |
| `12-api-tours.png`       | `/api/tours` without email addresses |

A screen recording of the whole run-through works instead, if it is in the repo or on the presenting computer.

## Generalrepet fredag 11/12

**TODO:** fill in by whoever ran the rehearsal. If it has not been done, do it before Friday 18/12 with this script and a timer, and fill in the date it was actually held.

|               |                                |
| ------------- | ------------------------------ |
| Date held     | TODO                           |
| Who was there | TODO                           |
| Total time    | TODO (target: under 11:30)     |
| Ran on        | TODO (staging or local backup) |

**Time per row:**

| Row                    | Planned | Actual | Note |
| ---------------------- | ------- | ------ | ---- |
| Intro                  | 1:00    | TODO   |      |
| Architecture           | 1:00    | TODO   |      |
| Live demo, visitor     | 2:00    | TODO   |      |
| Live demo, logged in   | 1:30    | TODO   |      |
| Pipeline and AI review | 1:30    | TODO   |      |
| Security               | 1:30    | TODO   |      |
| Performance            | 1:00    | TODO   |      |
| What we release with   | 1:00    | TODO   |      |
| Decisions and wrap-up  | 1:00    | TODO   |      |

**What went wrong or was slow:** TODO (for example a cold start, a step that did not work, a row that ran long)

**What we changed afterwards:** TODO
