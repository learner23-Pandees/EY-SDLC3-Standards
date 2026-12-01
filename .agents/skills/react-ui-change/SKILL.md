---
name: react-ui-change
description: Make a scoped React/Vite UI change while preserving API separation, accessibility, and asynchronous UI states. Use for frontend feature and bug work.
---

# React UI change

1. Inspect `frontend/src/App.jsx`, `frontend/src/api.js`, and the current package scripts.
2. Keep fetch/query construction in `api.js`; keep UI state and rendering in `App.jsx` unless the architecture is deliberately expanded.
3. Preserve loading, error, empty-result, accessibility, and unmount behavior.
4. Render remote text safely and use stable list keys.
5. Coordinate API contract changes with backend models, routes, and tests.
6. Run `npm run build` from `frontend/`. Report if npm or dependencies are unavailable.

Do not claim frontend tests or linting exist; check `package.json` first.
