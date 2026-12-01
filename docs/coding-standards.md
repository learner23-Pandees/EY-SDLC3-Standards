# Coding standards

These standards reflect the current portal architecture. Apply equivalent separation and clarity if the technology changes.

## General

- Prefer the smallest clear change that meets approved acceptance criteria.
- Keep responsibilities cohesive and respect existing module boundaries.
- Use names that express domain intent; keep public interfaces and error behavior explicit.
- Validate untrusted input at boundaries and avoid silent fallbacks that mask failure.
- Document non-obvious decisions and externally visible contracts, not obvious implementation details.
- Avoid introducing dependencies or abstractions without a concrete need.

## Python and FastAPI

- Follow standard Python style and the conventions already present; use clear type annotations for public functions and nontrivial data.
- Define shared API payloads with Pydantic models in `backend/app/models.py`.
- Keep route/HTTP concerns in `backend/app/main.py`; delegate catalogue rules to `backend/app/services/`.
- Apply FastAPI/Pydantic validation at the boundary, with explicit constraints for numeric ranges and user-controlled fields.
- Keep error responses intentional and stable; do not leak tracebacks, secrets, or internal implementation details.
- Avoid blocking work in async handlers; use async only where the complete call path benefits from it.
- The in-memory `_PRODUCTS` data is demonstration state, not a persistence layer.

## JavaScript and React

- Use the existing ES module and JSX style; preserve the React/Vite structure.
- Keep HTTP behavior in `frontend/src/api.js` and page state/rendering in `frontend/src/App.jsx`.
- Handle network failure, loading, empty results, and stale/unmounted component state explicitly.
- Encode query input, check `response.ok`, and render remote data as text rather than injecting markup.
- Use semantic HTML, associated labels, and stable keys for mapped elements.
- Do not add a frontend framework, global state package, or test runner without a justified requirement.

## API compatibility

- Treat paths, fields, status codes, defaults, filtering, and error shapes as contracts.
- Existing paths are `/api/products`, `/api/products/low-stock`, and `/api/products/{product_id}`.
- Missing products return 404 with `{"detail":"Product not found"}`.
- Search is case-insensitive and matches product names; low-stock threshold defaults to 5.
- Change contracts intentionally, describe migration/compatibility impact, and update clients, tests, and documentation together.
- Maintain static route ordering so `low-stock` is not interpreted as a product identifier.
