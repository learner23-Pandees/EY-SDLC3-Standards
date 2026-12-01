---
applyTo: "backend/**/*.py"
---

# Backend guidance

- Keep FastAPI routing, HTTP status codes, CORS, and request/response configuration in `app/main.py`.
- Keep catalogue lookup, filtering, and business rules in `app/services/`; keep shared payload schemas in `app/models.py`.
- Use Pydantic models and FastAPI validation at the API boundary. Put explicit bounds on user-controlled numeric query parameters.
- Preserve typed function signatures and use clear, domain-focused names. Avoid adding dependencies for trivial functionality.
- Preserve current endpoints and semantics unless the requirement deliberately changes the API; update API tests and frontend callers together.
- Keep static routes such as `/api/products/low-stock` before variable routes such as `/api/products/{product_id}`.
- Avoid global mutable state for new behaviors; if a change requires persistence or concurrency guarantees, propose an explicit design rather than assuming the current in-memory list is durable.
- Never return internal exception details or secrets to callers. Log only actionable, non-sensitive context using the project’s established logging approach.
- Use `python -m pytest` from `backend/` for the backend suite.
