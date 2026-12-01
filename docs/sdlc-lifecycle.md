# SDLC lifecycle and evidence

Apply controls proportionately to change risk. A documentation typo should not require a heavyweight review; a change to identity, customer data, or deployment should have stronger evidence and explicit ownership.

| Stage | Required activity | Minimum evidence / exit condition |
|---|---|---|
| 1. Intake | Record user need, owner, scope, constraints, and priority. | Issue or change record with acceptance criteria and out-of-scope items. |
| 2. Analysis | Inspect current behavior, dependencies, users, data, and failure modes. | Confirmed facts, assumptions, risks, and resolved blocking questions. |
| 3. Design | Describe affected layers, API/data contracts, security/privacy/accessibility, and compatibility. | Reviewed design note for material changes; small changes can document decisions in the issue/PR. |
| 4. Planning | Break work into reviewable tasks and define verification. | Traceable acceptance criteria, owners, and test plan. |
| 5. Implementation | Make minimal changes following architecture and secure coding guidance. | Reviewable diff; no unrelated changes or secrets. |
| 6. Verification | Run relevant tests, build, and checks; inspect results. | Actual command/CI evidence linked to the change; failures and skips explained. |
| 7. Review | Peer-review behavior, maintainability, tests, security, and compatibility. | Required approvals and resolved blocking comments; risk owner identified. |
| 8. Release | Confirm readiness, configuration, migration, rollout, monitoring, and rollback. | Release record with approver, artifacts, deployment steps, and rollback trigger. |
| 9. Operate | Monitor service health, errors, inventory/API behavior, and user feedback. | Operational owner, incident/escalation route, and recorded incidents or changes. |
| 10. Improve | Review incidents, recurring defects, delivery friction, and control effectiveness. | Follow-up actions with owners and dates; update standards when justified. |

## Risk tiers

- **Routine:** docs, low-risk UI copy, or isolated internal refactors. Focused tests/review appropriate to changed behavior.
- **Elevated:** API contract, data handling, dependency, or cross-layer behavior. Require contract review, regression tests, and security considerations.
- **High:** authentication/authorization, sensitive data, production infrastructure, or release controls. Require threat analysis, designated security and operational review, explicit human approval, and rollback plan.

The change owner records the tier and rationale in the issue or pull request. Never treat a tier as a substitute for human judgement.

For material architecture decisions, record context, alternatives, consequences, and review in the [ADR template](../templates/adr-template.md). Use the [release checklist](../templates/release-checklist.md) to capture approval and operational readiness.

## Project-specific architectural guardrails

- `backend/app/main.py`: HTTP routes, CORS, status codes, and FastAPI request/response configuration.
- `backend/app/services/product_service.py`: product selection and filtering.
- `backend/app/models.py`: shared Pydantic response shapes.
- `frontend/src/api.js`: API URL and network request behavior.
- `frontend/src/App.jsx`: React state and page rendering.
- Product data is currently in-memory. Durable storage requires a separate design, migration, and operational plan.
- Keep static `/api/products/low-stock` before `/api/products/{product_id}`.

## Traceability

Every acceptance criterion should map to code/config/docs and a verification result. If not applicable, say why. A successful build alone does not demonstrate feature correctness, security, or production readiness.
