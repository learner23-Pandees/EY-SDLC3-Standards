# CI/CD practices

## Continuous integration

Run checks on pull requests and protected-branch pushes. For the current application, baseline checks are:

1. Install the pinned backend requirements and run `python -m pytest`.
2. Install frontend dependencies and run `npm run build`.
3. Add lint, type, security, or frontend test checks only after the project has explicitly configured and maintained them.

The example workflow at `templates/ci/python-react.yml` is a starting point for the application repository, not an active workflow in this standards-only repository.

## Supply-chain controls

- Pin GitHub Actions to full reviewed commit SHAs; automate update review rather than silently following mutable tags.
- Use least-privilege `permissions`, short-lived credentials, and protected GitHub environments for deployments.
- Never make secrets available to code from untrusted forks or pull-request contexts.
- Prefer deterministic dependency installation from committed lockfiles. The current frontend has no lockfile, so its example uses `npm install`; agree on and commit the lockfile before changing to `npm ci`.
- Review dependency updates for compatibility, provenance, and known vulnerabilities. Do not treat a scanner result as a substitute for review.
- Retain only required build/release artifacts and avoid uploading secrets or sensitive data.

## Branch and pull request controls

- Protect the default branch; require CI, review, and resolution of conversations before merge.
- Require additional designated review for high-risk changes.
- Keep changes small and link PRs to issues/acceptance criteria.
- Do not merge on a red, missing, or skipped required check. Document approved exceptions and their owner.

## Release and deployment

- Separate build/test from deployment; deploy an immutable, traceable artifact where supported.
- Use environment-specific configuration outside source code.
- Gate production deployment with an authorized human and protected environment.
- Confirm compatibility, migration sequencing, monitoring, and rollback before release.
- Record version/commit, approver, deployment result, and follow-up actions.
- Make rollback criteria explicit; for data migrations, document forward-fix and recovery constraints.

## Example application CI

Review `templates/ci/python-react.yml` before copying it into the application repository. The Python matrix checks the documented minimum and a current supported runtime. Keep that matrix aligned with actual support policy.
