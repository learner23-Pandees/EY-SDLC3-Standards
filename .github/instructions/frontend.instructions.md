---
applyTo: "frontend/src/**/*.{js,jsx}"
---

# Frontend guidance

- Keep React components and JSX in the existing React/Vite structure; use ES module imports and exports.
- Keep fetch details and API URL construction in `src/api.js`; keep user-facing state and rendering in `src/App.jsx`.
- Preserve loading, error, empty-state, and unmount-safe request behavior when changing asynchronous UI flows.
- Encode user-provided query values and handle non-success HTTP responses explicitly.
- Render data as text by default; do not introduce unsafe HTML rendering for API content.
- Preserve accessible labels, table semantics, and stable React keys.
- Keep backend and frontend API contracts synchronized. Do not silently hardcode a changed origin in only one layer.
- Run `npm run build` from `frontend/`. There is currently no configured frontend test or lint script; do not claim otherwise.
