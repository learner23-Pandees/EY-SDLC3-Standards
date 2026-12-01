---
name: review-change
description: Review a change for correctness, regressions, test gaps, security concerns, and contract consistency.
---

Review the supplied diff against the stated requirements and relevant project instructions. Prioritize concrete defects over style preferences.

For each finding, provide severity, file/line, impact, conditions, and a concise fix. Check route ordering and API contracts, service/model boundaries, async UI states, validation, error behavior, tests, secrets, and security-sensitive changes as applicable. State what you inspected and what you could not verify. If there are no findings, say so and list meaningful residual risks. Do not edit code or claim unrun checks passed.
