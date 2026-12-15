# Decision: REST and GraphQL

**Status:** Current; checked against `main`.

**Decision:** Use GraphQL for the Vue home page, guide list/detail, and tour list. Keep REST for login, photo operations, and the tour-detail view while that view remains unmigrated.

## What the code does

The client uses `@urql/vue` and generated GraphQL documents. GraphQL exposes `tour(id)` with `logs` and `photos`; the old reason for keeping tour detail on REST because GraphQL lacked logs no longer applies. However, `TourDetailView.vue` still calls `GET /api/tours/:id`, so REST is currently a client choice, not a schema limitation.

The REST `GET /api/tours` also remains and queries related rows per tour. The Vue list uses GraphQL instead; its DataLoaders batch related user, guide, photo, and log reads. GraphQL does not reduce the browser request count, but lets the client request only the fields it needs.

## Consequences

Two API styles remain. New Vue read views should use GraphQL unless they need a REST-only capability. The detail view can move when its query and tests cover the existing logs, photos, and error states. The REST list is legacy and should not be used as evidence that the Vue list has the same query cost.

## Vad som hade fått oss att byta

- Revisit the tour-detail choice if a GraphQL query cannot return the fields the page needs with equivalent tests.
- Revisit list-query batching if the integration test for 50 tours exceeds four SQL queries.
