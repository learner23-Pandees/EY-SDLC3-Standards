---
name: secure-change
description: Apply security-by-design checks to a code change involving user input, data, identity, dependencies, external services, or delivery pipelines.
---

# Secure change

1. Identify assets, actors, trust boundaries, sensitive data, and plausible misuse cases.
2. Validate untrusted input at the server boundary and enforce authorization server-side when applicable.
3. Check data minimization, safe output encoding, errors/logging, secrets, CORS, dependency integrity, and CI permissions.
4. Preserve security controls; do not add bypasses, broad CORS, embedded credentials, or unauthenticated privileged operations.
5. Add safe tests for the security property without targeting live systems or exposing sensitive data.
6. Record residual risks and route suspected vulnerabilities through the approved private disclosure channel.

Human owners decide risk acceptance and production changes.
