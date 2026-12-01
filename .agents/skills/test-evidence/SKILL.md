---
name: test-evidence
description: Design and run risk-focused, deterministic tests and report reproducible evidence for a code change. Use for test planning, regression checks, and verification summaries.
---

# Test evidence

1. Extract observable acceptance criteria and changed contracts.
2. Select tests by risk: representative success, invalid input, boundaries, failures, and regression cases.
3. Reuse existing pytest/TestClient patterns; use an already adopted frontend runner if present.
4. Keep checks isolated from external services, secrets, production data, and execution order.
5. Run the smallest relevant checks first, then broaden only to resolve uncertainty.
6. Report exact commands, pass/fail/skip status, environment limitations, and uncovered risk.

Never weaken a test to hide a product defect or state that an unrun check passed.
