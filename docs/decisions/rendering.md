# Decision: Client-side rendering for guide pages

**Date:** 2026-12-01
**Status:** Accepted for the current Vue application.

**Decision:** Keep client-side rendering (CSR). nginx serves the Vue single-page app; the browser loads JavaScript and fetches guide content and notices from GraphQL.

## Evidence and trade-off

`GuideDetailView.vue` uses GraphQL after the app starts. The initial HTML is the SPA shell, so clients that do not execute JavaScript do not receive guide text or page-specific metadata; an unknown guide also initially receives the shell. A staging measurement recorded a 1.7-second LCP, below the 2.5-second warning threshold.

CSR preserves the existing static nginx/API deployment and reflects Contentful publishing without rebuilding the client. SSR could return content and a real 404 in the first response, but adds a server runtime and another rendering path. SSG would require rebuilds or regeneration after editorial changes and could serve stale content.

## Consequences

Search engines and social preview clients that do not render JavaScript may miss guide content and metadata. The generic title and shell response are known limitations, not evidence that the page is server-rendered. The current view and Vite setup remain CSR; no Nuxt/Nitro server is configured.

## Vad som hade fått oss att byta

- Repeated representative measurements show guide p75 LCP above 2.5 seconds.
- Search indexing or social previews become a requirement for complete HTML and a real HTTP 404 before JavaScript runs.
