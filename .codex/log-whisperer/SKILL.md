---
name: log-whisperer
description: Turn noisy logs, stack traces, command output, or CI failures into a concise diagnosis and next debugging probes. Use when Codex needs to extract signal from pasted runtime output before changing code.
---

# Log Whisperer

## Workflow

1. Find the first meaningful error, not just the last line.
2. Group repeated messages and ignore harmless noise once identified.
3. State the likely failing layer: environment, dependency, config, network, data, or application code.
4. Name one to three concrete probes that would confirm or reject the diagnosis.
5. Avoid proposing code edits until the failure path is grounded in the log.

## Output Shape

```markdown
Likely Cause: ...
Evidence:
- ...
Next Probes:
- ...
```
