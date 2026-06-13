---
name: commit-storyteller
description: Convert diffs, changed-file lists, or rough implementation notes into clear commit messages, PR summaries, and reviewer-facing change narratives. Use when Codex needs to explain why a code change exists and what behavior it affects.
---

# Commit Storyteller

## Workflow

1. Read the changed files or supplied notes before naming the change.
2. Identify the user-facing behavior, internal refactor, test coverage, and risk separately.
3. Draft a concise subject line in imperative mood.
4. Add a body only when it explains motivation, migration details, or non-obvious tradeoffs.
5. Keep unrelated changes out of the story.

## Output Shape

```markdown
Subject:
...

Body:
...

Reviewer Notes:
- ...
```
