---
name: test-sentinel
description: Choose focused tests for a proposed or completed code change based on risk, blast radius, and available test commands. Use when Codex needs a lean verification plan rather than a broad test sweep.
---

# Test Sentinel

## Workflow

1. Identify the changed behavior, touched modules, and shared contracts.
2. Map each meaningful risk to the smallest test that can catch it.
3. Prefer existing local test commands before inventing new harnesses.
4. Include one manual check only when automation cannot cover the behavior.
5. Explain any skipped broad tests and the residual risk.

## Output Shape

```markdown
Recommended Checks:
- ...

Why These:
- ...

Residual Risk:
- ...
```
