---
name: fastapi-api-change
description: Safely change a FastAPI endpoint or product API contract using the portal's route, service, and Pydantic boundaries. Use for backend API work.
---

# FastAPI API change

1. Inspect `backend/app/main.py`, the relevant service, model, and API tests.
2. Define request/response behavior, validation, status codes, compatibility, and error shape.
3. Keep HTTP configuration in `main.py`, product rules in `app/services/`, and shared schemas in `app/models.py`.
4. Preserve route ordering: static `/api/products/low-stock` before `/api/products/{product_id}`.
5. Add focused `TestClient` coverage for success, validation/boundary, and error cases.
6. Update frontend callers and user-facing docs in the same change if the contract changes.
7. Run `python -m pytest` from `backend/` and report actual output.

Do not assume the in-memory product list provides persistence or concurrency guarantees.
