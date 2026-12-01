# AI agent workflows

Use agents and skills as bounded assistants, not autonomous authorities. Humans remain responsible for requirements, review, access, merge, risk acceptance, and release.

## Feature workflow

1. **Intake:** use `feature-intake` or the `solution-planner` agent; capture user outcome, scope, acceptance criteria, risks, and open questions.
2. **Design:** map the request to the existing route/service/model and React/API-helper boundaries. Obtain a human decision on compatibility or persistence changes.
3. **Implement:** use the relevant backend or frontend specialist and `implement-feature.prompt.md`; make the approved minimal change.
4. **Verify:** use `test-evidence` or `quality-engineer`; run existing checks and report exact evidence.
5. **Review:** use `review-change.prompt.md`; request human peer review and security review where risk warrants it.
6. **Release:** use `release-coordinator` or `release-readiness.prompt.md`; confirm evidence, approval, monitoring, and rollback before a human-operated deployment.

## Guardrails

- Supply the task, acceptance criteria, and bounded scope; do not ask for open-ended repository rewrites.
- Require agents to inspect relevant instructions, source, and tests rather than assume architecture.
- Review diffs and commands before execution. Never provide credentials or production data to an agent.
- Do not let an agent approve its own work or perform unapproved deployments, destructive actions, or external communication.
- Verify every factual claim against source or command output; mark assumptions and limitations.
- Stop and ask when scope, API compatibility, data retention, access, or risk acceptance is ambiguous.

## Reusable definitions

Custom agent roles are in `.github/agents/`. Task-specific procedures are in `.agents/skills/`. Reusable prompt workflows are in `.github/prompts/`. Keep these aligned with the architecture and lifecycle standards when they change.
