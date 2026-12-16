# Decision: AI review is a suggestion, not a gate

**Date:** 2026-12-07
**Status:** Accepted for M11; checked against `main`.

**Decision:** GitHub Actions may post AI review suggestions on first-party pull requests, but a human owns review and merge decisions. AI is not a required check, does not approve or merge, and must not be the sole security reviewer.

## Current workflow

On `opened` and `synchronize`, the workflow reviews changes under `client/src` and `api/src`, excluding generated `client/src/gql` files. Fork PRs are skipped. Diffs over 1,500 lines and PRs without changes in those paths are skipped. Review errors do not fail the job; the workflow posts a comment explaining the result. The diff is sent to Anthropic, so authors must check it for sensitive material first. Details and evaluation are in `docs/ai-in-pipeline.md`.

The small evaluation in that document found useful contrast feedback and missed context that a human reviewer caught. This supports a second opinion, not an automated merge decision.

## Consequences

Authors should answer or fix review points, and a teammate still reads the complete diff. The model sees only the configured code diff, not the whole repository, tests, or product intent. Skipped reviews provide no assurance.

## Vad som hade fått oss att byta

- Consider making a narrowly scoped finding category a required check only after at least 20 reviewed PRs show at least 90% verified precision and fewer than 5% false positives.
- Re-evaluate the policy after a serious defect is missed by human review but correctly flagged by AI.
