---
applyTo: "**/tests/**/*,**/*.{test,spec}.{js,jsx,ts,tsx}"
---

# Test guidance

- Derive tests from observable acceptance criteria and risk, not implementation details.
- Cover representative success, invalid input, boundary values, and error behavior for changed paths.
- Use the existing FastAPI `TestClient` pattern for backend HTTP behavior; keep tests deterministic and isolated.
- For frontend behavior, use the test runner already adopted by the application repository. Do not add a competing runner without agreement.
- Tests must not depend on network services, real credentials, production data, or order-dependent shared mutable state.
- Keep assertions specific enough to catch regressions and diagnostic enough to explain a failure.
- Update tests when a contract intentionally changes; do not weaken or delete a test merely to make a change pass.
