# Decision: Azure Container Apps for staging

**Status:** Current repository configuration; checked against `main`.

**Decision:** Run the staging client, API, PostgreSQL 16, and MongoDB 8.2 as four containers in one Azure Container App in Sweden Central. The app scales from zero to one replica. The API connects to the local database containers. The template defines no persistent volumes.

## Persistence status

This is suitable only for disposable staging data: database contents may be lost when containers or revisions are recreated. `SEED_ON_START=1` seeds an empty database; it does not make user-created data durable.

The Neon migration is not part of `main`'s `infra/azure/staging.yaml`. A live check by the subscription owner on 2026-12-15 showed `client`, `api`, `postgres`, and `mongo`; `/api/health` returned HTTP 200 with both databases `ok`. Health confirms connectivity, not persistence. The migration and persistence test remain pending.

The client is the public ingress; nginx proxies API requests internally. GitHub Actions deploys the client/API images and uses OIDC for Azure authentication. The image function is a separate Azure Function resource.

## Consequences

Scale-to-zero reduces idle compute but causes cold starts. One replica keeps the app and its databases together, but does not protect their data. Local development and CI use their own PostgreSQL and MongoDB containers.

## Vad som hade fått oss att byta

- Any requirement that staging preserve user-created tours across restarts requires managed PostgreSQL or durable storage before that use.
- Production launch requires a separate hosting and backup decision; this staging configuration is not production-ready.
