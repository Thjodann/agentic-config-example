# Agentic Config Example Repo

This repository is an isolated target repo for testing
[Agentic Config](https://github.com/Thjodann/agentic-config)
installation, adoption, scanning, and sync behavior without touching a real
project.

> [!IMPORTANT]
> **This is not a clean happy-path demo. It is a conflict / adoption / safety drill.**
>
> This repository is a deliberately messy fixture repo. It is designed to show how
> Agentic Config behaves when a project already has native AI-tool files,
> including same-name files that disagree across tools. A fully clean run requires
> you to make conflict-resolution decisions.
>
> Some fixtures intentionally represent the same logical asset with different
> per-IDE metadata. Agentic Config should **report** those conflicts, not silently
> merge them.

If you just want to try Agentic Config safely, start with
[Recommended First Test: Stealth Mode](#recommended-first-test-stealth-mode).
If you want the committed-source workflow, see
[Normal Install Test](#normal-install-test).

Clone a fresh copy with:

```bash
git clone https://github.com/Thjodann/agentic-config-example.git
cd agentic-config-example
```

## What This Repo Contains

This repo includes native-style assets that users may already have before
installing Agentic Config:

- Cursor fixtures in `.cursor/rules`, `.cursor/commands`, `.cursor/agents`, and
  `.cursor/skills`.
- Claude fixtures in `.claude/rules`, `.claude/commands`, `.claude/agents`, and
  `.claude/skills`.
- Windsurf and Devin fixtures in `.windsurf/rules`, `.windsurf/workflows`,
  `.windsurf/skills`, and `.devin/rules`.
- Codex fixtures in `.agents/skills`, `.codex/skills`, and `.codex/agents`.
- A Codex-only policy fixture in `.codex/rules`, which should be treated as
  execution policy rather than portable behavioral guidance.
- Continue fixtures in `.continue/prompts`.
- Unsupported negative fixtures in `.agent`, `.gemini`, `.aider`, `.github`,
  `.vscode`, `.zed`, `.roo`, and `.clinerules`.

The supported fixtures are meant to be discoverable by `agentic doctor` and
adoptable with `agentic adopt --all` after the kit is initialized. The
unsupported fixtures are present to confirm that unrelated agent/editor folders
are ignored or reported only as unsupported context.

Several fixtures intentionally collide: the same logical asset shows up under
multiple tools with slightly different metadata. That is what produces the
conflicts you will see below, and it is the whole point of the repo. See
[Why `adopt --all` Reports Conflicts](#why-adopt---all-reports-conflicts).

## Install The CLI

Requirement: `python3` 3.6 or newer.

Install from the upstream repository:

```bash
curl -fsSL https://raw.githubusercontent.com/Thjodann/agentic-config/main/install-agentic-config.sh | sh
```

Or install from a local checkout of the kit:

```bash
git clone https://github.com/Thjodann/agentic-config.git
cd agentic-config
./install-agentic-config.sh
```

The installer provides `agentic` as the primary command. `agentic-config` remains
available for compatibility with older docs and scripts.

## Recommended First Test: Stealth Mode

> [!TIP]
> Stealth mode is the safest first experiment. Use it when you want to explore
> Agentic Config **without changing any tracked files**. Everything stays local,
> so this example repo remains disposable.

```bash
agentic init --stealth .
agentic doctor
agentic adopt --all
agentic sync
agentic check
agentic doctor
git status --short --ignored
```

Expected result:

- `.agentic-config/.ai/` is created locally as the canonical source.
- Generated IDE projections are ignored (via `.git/info/exclude`), not tracked.
- `agentic check` can pass — generated output matches the canonical source.
- `agentic doctor` still reports the intentional conflicts and informational
  mappings.
- Git tracked files remain unchanged (`git status` stays clean).

**Expected counts (v0.1.2)** — use these to confirm your run matched the drill:

| Step | Expected output |
| --- | --- |
| `agentic init --stealth .` | `created 39` · 40 manifest entries across 5 IDEs |
| `agentic adopt --all` | `adopted 4 native assets` · `9 … still need manual resolution` |
| `agentic sync` | `Synced 10 canonical assets … -> 52 manifest entries` · 15 tracked outputs skipped |
| `agentic check` | `In sync: 52 generated entries match .agentic-config/.ai master.` |
| `git status --short` | *(empty — zero tracked changes)* |

Stealth mode skips tracked native outputs during sync, so the full sequence
completes end-to-end even though the fixtures contain intentional conflicts. That
is what makes it the best "just try it safely" path.

## Normal Install Test

Normal mode creates `.ai/` as a **commit-ready canonical source**. Use it when you
actually want to adopt Agentic Config into a project and commit the result.

```bash
agentic init .
agentic doctor
agentic adopt --all
```

> [!WARNING]
> At this point, this example repo **intentionally reports canonical conflicts**.
> That is expected. You must resolve them before `agentic sync` will succeed.
> Running `agentic sync` right away will fail, because unresolved markerless
> native files still conflict with `.ai/`.

The simplest resolution for this fixture repo is to **keep the newly adopted
`.ai/` versions and remove the divergent native copies** listed under
**Canonical conflicts** in `agentic doctor`.

To see the **complete** conflict list (all 9), run `agentic status --verbose`.
As of v0.1.2 this prints the full list instead of truncating it, so you no longer
need `doctor` just to read every entry. For this fixture the nine conflicts are:

```text
.claude/skills/fixture-skill/SKILL.md
.codex/agents/fixture-reviewer.toml
.codex/skills/fixture-skill/SKILL.md
.continue/prompts/fixture-summarize.md
.cursor/rules/fixture-repo-guidance.mdc
.cursor/skills/fixture-skill/SKILL.md
.devin/rules/fixture-repo-guidance.md
.windsurf/rules/fixture-repo-guidance.md
.windsurf/skills/fixture-skill/SKILL.md
```

The easy resolution is to keep the adopted `.ai/` copies and delete those nine
divergent native files:

```bash
rm .claude/skills/fixture-skill/SKILL.md \
   .codex/agents/fixture-reviewer.toml \
   .codex/skills/fixture-skill/SKILL.md \
   .continue/prompts/fixture-summarize.md \
   .cursor/rules/fixture-repo-guidance.mdc \
   .cursor/skills/fixture-skill/SKILL.md \
   .devin/rules/fixture-repo-guidance.md \
   .windsurf/rules/fixture-repo-guidance.md \
   .windsurf/skills/fixture-skill/SKILL.md
```

After resolving those conflicts:

```bash
agentic sync
agentic check
agentic doctor
git status --short --ignored
```

Expected result:

- `agentic check` reports **In sync**.
- `agentic doctor` may still report informational items: Cursor-visible overlaps,
  degraded mappings, and the intentional Codex-only policy fixture in
  `.codex/rules`.

**Expected counts (v0.1.2)** — use these to confirm your run matched the drill:

| Step | Expected output |
| --- | --- |
| `agentic init .` | `created 39` · 40 manifest entries across 5 IDEs |
| `agentic adopt --all` | `adopted 4 native assets` · `9 … still need manual resolution` |
| `agentic sync` (after deleting the 9 natives) | `Synced 10 canonical assets … -> 67 manifest entries` |
| `agentic check` | `In sync: 67 generated entries match .ai master.` |
| `agentic doctor` (informational) | 1 Codex-only · 6 Cursor-visible overlaps · 14 degraded mappings |

## Why `adopt --all` Reports Conflicts

The fixture repo intentionally includes the same logical assets across multiple
tools with slightly different metadata. Examples:

- `fixture-skill` has different descriptions in Cursor, Claude, Codex, and
  Windsurf.
- `fixture-reviewer` exists as Markdown agents (`.cursor`, `.claude`) and as a
  Codex TOML agent (`.codex/agents/fixture-reviewer.toml`).
- `fixture-repo-guidance` exists as a Cursor `.mdc` rule, Claude Markdown, Devin,
  and Windsurf rules.

Agentic Config adopts one canonical version into `.ai/` and reports the remaining
same-name-but-different-content files as conflicts. This is intentional: the tool
does not silently choose which wording or metadata should win. Resolving each
conflict is your decision — for this repo, keeping the `.ai/` copy and deleting
the divergent native versions is the easy path.

## Non-standard bundled skills

Some fixture skills live at non-standard paths such as `.cursor/<name>/SKILL.md`
instead of `.cursor/skills/<name>/SKILL.md`. For example:

```text
.cursor/hello-world/SKILL.md
.claude/tone-tuner/SKILL.md
.codex/log-whisperer/SKILL.md
```

Agentic Config intentionally does **not** adopt those during `adopt --all`; it
only scans supported native asset locations. These fixtures are useful for
confirming that unrelated or unusual folders are left alone.

## `check` vs `doctor`

These two commands answer different questions:

- **`agentic check`** answers: *Do generated files match the current `.ai/`
  source?*
- **`agentic doctor`** answers a broader question: *Are there stale files,
  conflicts, duplicate native assets, unsupported files, Cursor-visible overlaps,
  or degraded mappings?*

So it is normal for `agentic check` to pass while `agentic doctor` still reports
informational or intentional items. A passing `check` does **not** mean `doctor`
has nothing left to say.

## Repeatable Testing Notes

- Prefer running experiments in a copy of this repo if you want a clean baseline
  after each install/adopt cycle.
- Use `git status --short --ignored` before and after each test to see which
  paths became tracked, untracked, or ignored.
- Use `agentic doctor` for diagnostics and adoption suggestions.
- Use `agentic check` after `sync` to prove generated output matches the
  canonical source.
- Do not edit generated files with `AUTOGENERATED` markers by hand; edit `.ai/`
  or `.agentic-config/.ai/` instead after initialization.
