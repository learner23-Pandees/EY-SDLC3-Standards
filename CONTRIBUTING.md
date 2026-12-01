# Contributing

This repository contains reusable engineering standards and Copilot assets for the Reliance Digital Store Operations Portal.

## Proposing a change

1. Open an issue describing the problem, users affected, intended outcome, and acceptance criteria.
2. Identify affected lifecycle stages, architecture guidance, agent/skill assets, and examples.
3. Keep the change reusable where practical; label project-specific instructions clearly.
4. Update links and related standards together. Avoid duplicating or contradicting guidance.
5. Submit a pull request using the repository template and include reviewable evidence.

## Review expectations

- Check factual accuracy against the application repository; distinguish observed behavior from recommendations.
- Check that examples do not introduce insecure defaults, unpinned supply-chain dependencies, or invented infrastructure.
- Check relative links, frontmatter, and paths used by agents, skills, prompts, and templates.
- Require human review before merge. Changes that alter security or release controls require an appropriately knowledgeable reviewer.
- Resolve blocking feedback and record any accepted risk with an accountable owner.

## Scope and compatibility

This framework is tailored to the current sample application but should not force its Python/React stack on other projects. Update the baseline facts when the application changes. Do not label recommendations as implemented controls.
