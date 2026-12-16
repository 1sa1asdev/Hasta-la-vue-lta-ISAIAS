# Decision: Contentful as the CMS

**Status:** Accepted; checked against `main`.

**Decision:** Contentful stores editorial guides and notices. Only the API calls Contentful (`api/src/cms/contentful.js`); Vue receives the mapped data through GraphQL. PostgreSQL retains guide IDs and slugs and supplies guide facts when Contentful is unavailable or unconfigured.

## Why

Editors can publish and preview without changing application code. Contentful Rich Text is mapped to a limited GraphQL shape; the client renders supported blocks rather than injecting CMS HTML. Notice previews require the editor role and are not cached.

The API caches published guides and notices in memory for 60 seconds by default, shares concurrent fetches, and serves the last cached content on failure. If no guide content has been fetched, it falls back to PostgreSQL facts; the body may be empty. A secret-authenticated publish webhook clears the cache. Notice-to-guide links use a plain `guideSlug`, so renaming a slug can leave a notice unlinked.

## Alternative

Self-hosted Strapi would keep content in our infrastructure, but adds a service, database operations, editor access management, and upgrades. PostgreSQL-only editing does not provide the preview and publishing workflow chosen for this project.

## Vad som hade fått oss att byta

- A legal or contractual requirement to keep editorial content inside team-controlled infrastructure.
- Contentful’s monthly request allowance is exceeded for two consecutive months despite caching.
