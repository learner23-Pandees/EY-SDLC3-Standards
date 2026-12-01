# Copilot instructions

Use this file as the entry point for AI-assisted work in the Reliance Digital Store Operations Portal. Follow the relevant scoped instructions, standards, and task workflow before changing code.

## Working principles

- Understand the existing code and tests before proposing or editing. Prefer small, reviewable changes that satisfy the stated acceptance criteria.
- Preserve existing behavior and API contracts unless the user explicitly approves a change; update dependent callers, tests, and docs together.
- Keep HTTP concerns in `backend/app/main.py`, product operations in `backend/app/services/product_service.py`, and shared Pydantic shapes in `backend/app/models.py`.
- Keep React presentation and request state in `frontend/src/App.jsx`; keep network calls in `frontend/src/api.js`.
- The product catalogue is currently in memory, not persisted. Do not imply database durability or introduce a database without explicit scope.
- Keep `/api/products/low-stock` above `/api/products/{product_id}` in `main.py` so the static route is matched correctly.
- Preserve the established not-found response (`404`, `{"detail":"Product not found"}`), case-insensitive product-name search, low-stock default threshold of 5, and explicitly configured CORS origin unless requirements intentionally change them.
- Follow [coding standards](../docs/coding-standards.md), [testing guidelines](../docs/testing-guidelines.md), and [security guardrails](../docs/security-guardrails.md).

## Delivery expectations

- Clarify or record scope, acceptance criteria, risks, and out-of-scope work before implementation when these are ambiguous.
- Add or update focused tests for behavior changed; do not make unsupported claims about tests or checks.
- Run the smallest relevant test/build commands and report exact outcomes, including unavailable tooling.
- Surface failures rather than swallowing exceptions or returning success-shaped fallbacks.
- Do not expose secrets, weaken access controls, or make deployment/production changes without explicit authorization.
- A human reviewer owns approval, merge, release, and risk acceptance.

## Scoped guidance

Copilot also loads file-specific guidance from `.github/instructions/`. Reusable task procedures are in `.agents/skills/`; specialist role definitions are in `.github/agents/`; end-to-end task prompts are in `.github/prompts/`.
