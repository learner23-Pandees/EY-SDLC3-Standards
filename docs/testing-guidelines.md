# Testing guidelines

## Strategy

Test behavior at the lowest layer that gives reliable evidence, and add integration-level tests at API boundaries where contracts matter. Select coverage based on impact and risk, not a fixed percentage. Keep tests deterministic, independent, and fast enough for normal review.

## Current project tooling

- Backend: pytest with FastAPI `TestClient` in `backend/tests/`.
- Frontend: Vite build is configured; `frontend/package.json` currently has no test runner or lint script.
- Backend command from `backend/`: `python -m pytest`.
- Frontend command from `frontend/`: `npm run build`.

## Test design

- Derive cases from acceptance criteria and include a representative happy path, invalid input, meaningful boundaries, and error behavior.
- For API changes, verify status, response shape, values, and filtering—not just that a request returns 200.
- For product behavior, cover active/inactive handling where changed, case-insensitive search, empty search/results, threshold boundaries, and not-found behavior as relevant.
- For UI changes, cover accessible interaction, loading/error/empty states, and stale request behavior when the chosen runner supports them.
- Use fixtures or local in-memory data; do not rely on external services, real user data, credentials, or test order.
- Avoid brittle assertions against private implementation details.
- Preserve regression tests for existing contracts; update them only for intentional, reviewed behavior changes.

## Verification reporting

Record command, environment, result, and relevant failure details in CI or the PR. Distinguish pass, fail, skipped, and not run. Explain environmental blockers. A build passing does not prove runtime integration or security.

## Frontend testing adoption

If frontend behavior requires automated tests, first agree on the runner and standards, add the dependency and scripts deliberately, then include tests in CI. Do not represent an unconfigured test runner as existing capability.
