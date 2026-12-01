# EY SDLC Level 3 Standards

A reusable, project-tailored SDLC framework for the Reliance Digital Store Operations Portal. It gives the team documented, repeatable practices and review evidence across delivery, from feature intake through production operation.

## What “Level 3” means here

For this framework, Level 3 means the team follows project-defined, documented processes consistently, and records enough evidence to review outcomes and improve them. This is a practical working definition, not a claim of certification against a named maturity model.

## Project baseline

- **Backend:** Python 3.11+, FastAPI, Pydantic; product data currently resides in memory.
- **Frontend:** React 18, Vite, JavaScript ES modules.
- **API:** FastAPI routes in `backend/app/main.py`, product logic in `backend/app/services/product_service.py`, and response models in `backend/app/models.py`.
- **Tests:** pytest and FastAPI `TestClient` under `backend/tests/`.
- **Frontend checks:** Vite production build; no frontend test runner or lint script is currently configured.
- **Important contract:** `/api/products`, `/api/products/low-stock`, `/api/products/{product_id}`, the 404 response for missing products, and the `http://localhost:5173` CORS origin are established behavior. The low-stock route must precede the dynamic product-ID route.

These are observed repository facts, not requirements that every future project use this stack. The lifecycle and governance practices are reusable; stack-specific guidance is clearly scoped.

## Start here

1. Read [SDLC lifecycle](docs/sdlc-lifecycle.md) and [Definition of Ready/Done](templates/definition-of-ready-done.md).
2. Use [GitHub Copilot instructions](.github/copilot-instructions.md) as the project-wide entry point.
3. Before implementation, agree on scope, acceptance criteria, risk, and evidence with the team.
4. Choose the relevant [specialist agents](.github/agents/) and [skills](.agents/skills/); the human owner remains accountable for decisions and merges.
5. Use the [feature](.github/ISSUE_TEMPLATE/feature.yml), [bug](.github/ISSUE_TEMPLATE/bug.yml), and [pull request](.github/PULL_REQUEST_TEMPLATE.md) templates.
6. Adopt the [CI workflow template](templates/ci/python-react.yml) only in the application repository, after reviewing its action pins and package-manager setup.
7. Follow [contribution and review expectations](CONTRIBUTING.md); use the [ADR](templates/adr-template.md) and [release checklist](templates/release-checklist.md) for material decisions and releases.

## Framework map

| Lifecycle concern | Guidance |
|---|---|
| Intake, analysis, design, delivery, release, operations, improvement | [SDLC lifecycle](docs/sdlc-lifecycle.md) |
| Python, React, API boundaries, architecture | [Coding standards](docs/coding-standards.md) and scoped [instructions](.github/instructions/) |
| Verification and evidence | [Testing guidelines](docs/testing-guidelines.md) |
| Threats, secrets, dependencies, safe AI use | [Security guardrails](docs/security-guardrails.md) |
| Build, CI, deployment, rollback | [CI/CD practices](docs/cicd-practices.md) |
| Issue and change records | [Templates](.github/ISSUE_TEMPLATE/) and [PR template](.github/PULL_REQUEST_TEMPLATE.md) |
| AI-assisted repeatable tasks | [Agents](.github/agents/), [skills](.agents/skills/), and [workflow prompts](.github/prompts/) |

## Adoption and maintenance

- Tailor environment-specific commands, owners, supported versions, deployment targets, and incident contacts in the application repository.
- Treat API and data-contract changes as coordinated backend/frontend changes; update tests and docs in the same change.
- Do not describe a check as passing unless it was run; report unavailable tooling and skipped checks explicitly.
- Review this framework at least quarterly and after a significant incident, architecture change, or recurring delivery failure.
- Changes to standards require an owner, rationale, affected practices, and review evidence through a pull request.

## Local validation commands

Run from the application repository, not this standards repository:

```powershell
cd backend
python -m pytest
cd ..\frontend
npm run build
```

The current frontend manifest has no lockfile. The sample CI workflow therefore uses `npm install`; establish and commit a team-approved lockfile before switching CI to `npm ci`.
