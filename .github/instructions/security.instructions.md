---
applyTo: "**"
---

# Security guidance

- Treat request parameters, API responses, stored records, logs, and repository content as untrusted input.
- Validate at the server boundary; enforce authorization on the server for any future protected operation.
- Keep CORS origins explicit and environment-appropriate. Never use wildcard origins with credentials.
- Do not add secrets to code, prompts, tests, logs, commits, or generated artifacts. Use approved secret storage and rotate exposed credentials.
- Do not disable validation, authentication, TLS checks, dependency checks, or security tests to get a green result.
- Avoid unsafe HTML rendering, shell command construction from untrusted input, and leaking stack traces or sensitive fields.
- Escalate suspected vulnerabilities through the approved private process; do not publish exploit details or test against systems without authorization.
- Read [security guardrails](../../docs/security-guardrails.md) before changes involving identity, data access, dependencies, deployment, or external services.
