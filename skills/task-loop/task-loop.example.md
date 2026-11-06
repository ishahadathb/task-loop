# task-loop settings for <repository>

Optional. Without it, each run writes these settings itself at the start, from the repository's
README, build files and CI, and the outline shows them for your go. Commit a filled-in copy as
`.claude/task-loop.md` when you want every run to start from the same lines. The loop reads it at
every stage.

- base: `origin/main`
- branch_prefix: `<your-github-login>/`
- rules: `<files every agent must read, for example CLAUDE.md>`
- setup: `<the command that makes a fresh checkout buildable, for example npm ci>`

## Settle before the go

The human is present only until the go, so the brainstorm settles these:

- <a decision this repository needs from a human before work starts, or delete this section's
  bullets>

## Standing Done-when lines

The loop copies these verbatim into every plan's `## Done when`. `BASE` means
`git merge-base <base ref> HEAD`, with the base ref from the ledger's `start:` line. `Only when` makes
a line apply only when its condition holds. A `(slow)` line runs at the very end only if a fix wave
committed after the done check ran it.

- command: `<the command CI runs, for example npm test>` exits 0.
- absence: no changed file outside the plan's `Files:` blocks and the scope allowlist below. Procedure:
  `git diff --name-only BASE..HEAD`.
- absence: no dependency the plan does not name. Procedure: read the diff of every package manifest
  and lock file.
- absence: no change to the loop's own guardrails. Procedure:
  `git diff --name-only BASE..HEAD -- .claude/settings.json .claude/task-loop.md .claude/skills/task-loop`
  prints nothing.

## Left to the reviewer

The loop does not run these. The PR lists them under "Not run by the loop", and the reviewer runs them:

- <a slow or manual check, with its command, or delete this bullet>

## Scope allowlist

Paths a plan may touch without naming them in a `Files:` block:

- `docs/superpowers/` (the run's design, outline and plan)

## Models

Overrides of the model map in the skill, one per line: `<role as written in the map>: <model> <effort>`.
None yet, so the defaults apply.

## Time allowances

How long a run may work without a human answer, by the outline's size. It is counted from the go, and
again from every answer and every resume. Past it, the run ends with the blocked tail: small 2h,
medium 6h, large 24h.
