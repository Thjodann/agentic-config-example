---
name: breadcrumb-sleuth
description: Turn confusing user journeys, app navigation paths, or bug reports into clear breadcrumb trails. Use when Codex needs to reconstruct where someone clicked, what screen they reached, and what exact reproduction steps or route labels should be written down.
---

# Breadcrumb Sleuth

## Workflow

1. Identify the start point, destination, and any named screens, URLs, dialogs, or buttons.
2. Preserve the user's original order of events. Mark missing steps as `unknown` instead of inventing them.
3. Rewrite the journey as numbered breadcrumbs using short verb-led steps.
4. Add a compact "Observed Result" and "Expected Result" when the path describes a bug.

## Output Shape

Use this structure:

```markdown
Start: ...
Breadcrumbs:
1. ...
2. ...
Observed Result: ...
Expected Result: ...
Open Questions: ...
```

Keep the breadcrumbs literal, testable, and free of speculation.
