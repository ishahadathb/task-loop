---
name: task-loop
description: Use when the user runs /task-loop, or asks to take one task from idea to pull request where they join only the brainstorm and a one-screen outline, and everything after their go (detailed plan, plan check, build, done check, code review, PR, notification) runs unattended in a background session under /goal while this session stays on as the run's desk. Also /task-loop status SLUG, /task-loop watch SLUG, /task-loop resume SLUG, and the background session's own "Continue" for a run.
---

# task-loop

One task, from idea to pull request. The human joins the brainstorm and reads a one-screen outline.
On their go, this session hands the run to a background session whose first message is a `/goal`.
From then on everything runs unattended. Each check is a fresh agent. Claude Code's own goal
evaluator, a separate small model, reads the run's ledger after every turn and keeps the session
working until the run is finished. This session stays on as the run's desk: it speaks each completion
and asks each question here, where the human is, and a notification is the phone's copy.

**Announce at start:** "Using task-loop: we brainstorm and agree a one-screen outline, then a
background session runs it to a pull request and notifies you."

```
 this session, with the human;      background session under /goal (evaluator checks every turn)
 then the desk
 0 start → 1 brainstorm → 2 outline ─go→ 3 plan → 4 plan check → 5 build → 6 done check → 7 review → 8 receive → 9 PR + notify
                                                  ≤2 rounds                 ≤2 rounds     1 fix wave
```

## Entry points

- `/task-loop <task in one line> [--base <ref>]`: stages 0 to 2 here, then the handoff.
- `/task-loop status <slug>`: what a run is doing, from any session in this worktree. Read-only.
- `/task-loop watch <slug>`: become the run's desk, from any session in this worktree.
- `/task-loop resume <slug>`: start the background session again for a run that stopped.
- **Continue** a run: what the background session does, from its goal's first message.

## Requires

- The superpowers plugin, version 7.0.0 or later: brainstorming, writing-plans,
  subagent-driven-development (sdd), requesting-code-review, receiving-code-review.
- The ponytail plugin, for `ponytail:ponytail-review`.
- The `readability-review` skill, which ships in this plugin beside this one.
- A Claude Code version with `/goal` and background sessions (`claude --bg`). Verified on 2.1.302.
- `gh`, logged in, and a GitHub remote named `origin`. Nothing else in the repository: any language,
  build tool or layout. Settings, below, says how a run learns the repository's commands.
- This plugin installed for the user or for the project, or this skill committed on the base ref
  the run branches from, so the background session finds it. Installing the plugin installs
  superpowers and ponytail with it.

This skill's base directory holds `plan-verifier-prompt.md`, `done-check-prompt.md` and
`task-loop.example.md`.

## Settings

A run's settings hold what is specific to the repository: base, branch prefix, rules files, setup
command, the standing Done-when lines, what is left to the reviewer, the scope allowlist, model
overrides and time allowances. `task-loop.example.md` shows every section. "The settings" below
means the file the run uses, which the `start:` line names (a `start:` line that names none means
`.claude/task-loop.md`):

- `.claude/task-loop.md`, when the base ref has it. A repository that runs the loop often commits
  one, so every run starts from the same lines.
- Otherwise `<run directory>/settings.md`, which stage 0 writes. It stays out of git, so the
  repository needs nothing added.

Write `settings.md` from what the repository says, never from habit: its README and CONTRIBUTING,
the rules files, the build files at the root (Makefile, package.json, pyproject.toml, Cargo.toml,
go.mod and the like) and the CI workflows under `.github/workflows/`. Follow the template's sections:

- base: from stage 0. branch_prefix: the output of `gh api user --jq .login`, then `/`.
- rules: whichever of `CLAUDE.md`, `AGENTS.md` and `CONTRIBUTING.md` exist at the root, else none.
- setup: what a fresh clone runs before it can build and test, as the README or CI runs it; `true`
  when nothing is needed.
- Settle before the go: what the rules files require a human to decide or provide before code, such
  as a design or a decision record; else none.
- Standing Done-when lines: a `command:` line for each check CI runs on a pull request that can run
  here without secrets or outside services (tests, lint, type check, build), as CI runs it. With no
  CI, the test and lint commands the repository documents. Then the template's absence lines,
  verbatim.
- Left to the reviewer: the CI checks left out above, each with its command. A job that deploys,
  publishes or releases is not a check: it goes in neither list.
- Scope allowlist, Models and Time allowances: the template's.

After each command, put the file it came from in parentheses. A repository that documents no test
command gets no command line; the outline says so. Only this session writes `settings.md`, and only
before the go; the background session never edits it.

## The run directory and the ledger

Every run owns `<repo>/.superpowers/task-loop/<slug>/` (below: the run directory). It holds the
ledger `loop.md` and every report: `verify-<n>.md`, `done-check-<n>.md`, `done-fix-<n>.md`,
`review-correctness.md`, `review-overengineering.md`, `review-readability.md`,
`review-accepted.md`, `review-fix.md`,
`pr-body.md`, and the run's questions for the human, `questions/<n>.md`, numbered from 1 in each
run. Hand any of these to an agent as a path, never pasted. Numbered reports are numbered
across the whole run and never reused: each new one takes the next free number, while the ledger's
round numbers restart after an `answer:` or a reopening `resume:` (below). "The newest" report is the
highest number.

The ledger is append-only: the goal evaluator judges the run from it, and a rewritten line would hide
what happened. Never edit the file. Append each line with a quoted heredoc, which survives apostrophes
and quotes:

```
cat >> .superpowers/task-loop/<slug>/loop.md <<'EOF'
<line>
EOF
```

One line per event. A tool's answer that spans lines goes in with its line breaks turned into spaces.
Get times with `date -Iseconds`. The lines:

```
# task-loop ledger — task: <one line>
start: <time> branch <branch> from <base ref>@<sha7>; settings <path>
setup: <PASS|FAIL> <time>
brainstorm: <design path>
outline: <outline path>; size <small|medium|large>; notify: <tool answer>
go: <time>; second gate <yes|no>
handoff: background session <id>
plan: <plan path>
verify: round <n> <PASS|FAIL> (<b> blocking)
verify: Ruling: <finding> — <why the plan stands> — <cost if wrong>
wait: <time> <what for>; question: <path>; notify: <tool answer>
answer: <time> <the human's answer>
resume: <time> <reason>
execute: <time> sdd <path of sdd's progress.md>; skill dir <sdd's base directory>
task: <time> <k>/<n> done <title>
execute: done <n>/<n> tasks
done-check: round <n> <PASS|FAIL> (unmet: <line numbers>; drift: <count>)
done-check: Ruling: <question> — <answer> — <cost if wrong>
review: correctness <c>, over-engineering <o>, readability <r>; accepted <a>, dismissed <d>, parked <p>
review: dismissed|parked <finding> — Ruling: <why> — <cost if wrong>
review: fix wave <base7>..<head7>; re-review <clean|k open>    or    review: fix wave none; re-review skipped
gates: <the Done-when line, shortened> <PASS|FAIL> <time>
blocked: stage <n> <reason>
pr: #<n> <ready|draft> <url>
notify: <tool answer>
```

**When a stage is complete:**

| Stage | Complete when the ledger has |
|---|---|
| 0 | `start:`, and before the handoff a `setup: PASS` |
| 1 | `brainstorm:` |
| 2 | `go:`. `outline:` only records that the outline was shown. `handoff:`, written after the background session starts, records which session took the run |
| 3 | `plan:` |
| 4 | a `verify:` PASS, or an `answer:` after a round-2 FAIL; with the second gate on, also an `answer:` that is a go |
| 5 | `execute: done` |
| 6 | a `done-check:` PASS |
| 7 | nothing: all three review reports exist in the run directory |
| 8 | the `review:` totals line; a `review: fix wave` line if it accepted anything; a PASS `gates:` line for every gate stage 8 runs |
| 9 | `pr:`, then `notify:` |

A `wait:` with no later `answer:` is still open: the desk asks it, the worker waits on it.

A run that ended blocked and is then resumed reopens work. Call a `resume:` line a reopening resume
when at least one `blocked:` line lies between it and the `resume:` before it (or the start of the
ledger). Take the last reopening resume. The first `blocked:` line in that span names a stage: that
stage and every later stage are incomplete again, and only their completing lines after the
reopening resume count. A `resume:` with no `blocked:` since the one before it is a restart after a
crash: it reopens nothing, and it does not move this boundary.

Round numbers and round caps count only the rounds after the last `answer:` or reopening `resume:`;
the numbering starts at 1 again there. A restart after a crash keeps counting: it brings no decision
from the human about the rounds before it. After a compaction, trust the ledgers and `git log` over
your memory.

## Notifications and questions

Load the PushNotification tool once (`ToolSearch` with `select:PushNotification`). Call it with
`status: "proactive"` and one line under 200 characters that leads with what the human should do.
Record the tool's answer in the ledger line that asks for it. The tool skips a notification while the
human is at the terminal; send it anyway. If the tool is not available, record `tool unavailable`.

Notify at exactly these points: the outline is ready; the plan check needs a ruling; the second gate;
an sdd stop condition; a tool was denied; the run ended.

The background session never asks the human itself: they are at the desk (below), not here, and a
question asked here goes unseen. At each point where the run needs them (a plan check FAIL in round
2, the second gate, an sdd stop condition), do three things, in order:

1. Write `<run directory>/questions/<n>.md`, `<n>` counting from 1 in this run, for someone who has
   seen the outline and nothing else. Five sections, each a few lines. **Where the run is**: the
   stage, and what the plan does at this point, in the outline's words. **What was found**: the
   finding or the stop condition, concretely. **Why it matters**: what goes wrong if it is left.
   **What is proposed**: the checker's, the reviewer's or sdd's proposal. **Options**: two to four,
   one line each, mutually exclusive; one marked `(recommended)` with one line of why; `Stop the run`
   is always the last.
2. Notify, and append `wait: <time> <what for>; question: <path>; notify: <tool answer>`.
3. Wait on the ledger for an `answer:` line later than that `wait:`, with this command through the
   Bash tool, in the foreground, timeout 600000:

   ```
   bash -c 'exec 3< <(exec tail -F -n0 "$1"); tp=$!; grep -m1 "^answer:" <&3; kill $tp' _ <run directory>/loop.md
   ```

   It blocks until the line lands and prints it. When the tool reports a timeout instead (that is a
   timeout, not a denied tool), read the ledger's tail first: an `answer:` that landed in the gap is
   the answer; otherwise run it again. Only the desk writes `answer:` lines; you never do. No
   `sleep` (the harness refuses it in the foreground), no `Monitor` (it ends the turn), and never
   AskUserQuestion. The turn stays open, so the goal evaluator waits too, and agent view shows the
   session working. Take the first `answer:` after your `wait:` and ignore any later one. Apply it as
   the stage says. An answer that is the stop option: append `blocked: stage <n> stopped by the human`
   and run the blocked tail.

A denied tool is not a question: it goes to the blocked tail, as stage 9 says.

## The desk

The desk is the human's side of the run: the session that handed off (stage 2 step 5), resumed
(Resume step 5) or ran `/task-loop watch`. It reads the ledger, the question files and
`claude agents --json`, and appends `answer:` lines. It never edits the tree, runs git, or dispatches
an agent.

Start a `Monitor`, `timeout_ms` 1800000 (its maximum), on

```
tail -F -n0 <run directory>/loop.md | grep --line-buffered -E '^(plan|verify|task|done-check|review|gates|wait|blocked|pr|notify):|^execute: done'
```

The desk is idle between events; the human can type in it. When the Monitor fires, speak one line
per new ledger line, in plain words:

| Ledger line | The desk says |
|---|---|
| `plan:` | Plan written: `<path>`, `<n>` tasks. |
| `verify: round <n> PASS` | Plan check passed (round n). Building. |
| `verify: round <n> FAIL` | Plan check round n failed, `<b>` blocking; the run is revising. |
| `task: … done` | Task `<k>/<n>` done: `<title>`. |
| `execute: done` | Build done, `<n>` tasks. Done check next. |
| `done-check: round <n> PASS/FAIL` | Done check passed / round n failed (`<unmet>` unmet, `<drift>` drift); fixing. |
| `review:` totals | Review: `<accepted>` accepted, `<dismissed>` dismissed, `<parked>` parked. |
| `review: fix wave` | Fix wave applied; re-review `<clean/open>`. |
| `gates: … PASS/FAIL` | Gate `<line>` passed / failed. |
| `wait:` | The question, as below. |
| `blocked:` | Blocked at stage `<n>`: `<reason>`. Then the PR line when it comes. |
| `pr:` | PR #n `<ready/draft>` `<url>`. |
| `notify:` as the ledger's last line | The run is finished. The desk stops watching. |
| (no line; the worker's session is gone from `claude agents --json`) | The worker session has ended without finishing. Run `/task-loop resume <slug>`. The desk stops watching. |

`handoff:`, `setup:`, `resume:`, `execute: <time> sdd`, `Ruling:` and `answer:` lines are not
spoken. When the Monitor expires, re-arm it first, then read the ledger from the last line spoken
(keep its line number in the conversation) and speak whatever was missed: a line that lands between
expiry and re-arm is not lost, and one that lands between re-arm and the read is spoken once, because
the line number says so. At every re-arm also run `claude agents --json`: a ledger that has gone
quiet because the worker died looks the same as one that is quiet because the worker is busy, and
only the session list tells them apart. The worker is alive while the session from the last
`handoff:` line has `status` busy or `state` working; a worker waiting on an `answer:` shows working,
and a worker between turns can show blocked for a moment. If the session is gone, or at two re-arms
in a row it is not alive and no ledger line landed between them, and the ledger's last line is not
`notify:`, speak the gone-worker row and stop watching.

On a `wait:` line, read the file its `question:` names and ask with AskUserQuestion: the header is
the stage; the question is the file's What was found and What is proposed in two or three sentences;
the options are the file's options with the recommended one first, labelled `(Recommended)`; Other is
the human's free text. Then re-read the ledger: if that `wait:` already has a later `answer:`
(another desk got there first), append nothing and say so. Otherwise append
`answer: <time> <the option's label, or the human's text>` with the heredoc, and say nothing more
until the next event. A second `answer:` is not harmless: round caps and the time allowance restart
at the latest one. A `wait:` with no later `answer:` found at the
start of a desk turn is asked the same way: that is how a reopened desk picks up a question the
closed one missed.

## Model map

Every subagent dispatch names `model` and `effort`. An omitted model inherits the session's model,
usually the most expensive one. Tiers, cheapest first: haiku, sonnet, opus, fable. The settings may
override any row under `## Models`.

| Role | Model | Effort |
|---|---|---|
| Builder check (stage 1) | sonnet | medium |
| Plan checker | opus | high |
| Implementer, the brief holds the complete code or a one-file mechanical change | haiku | medium |
| Implementer, signatures and tests, one or two files | sonnet | medium |
| Implementer, three or more files, integration, or design judgment | opus | high |
| Task reviewer, small mechanical diff | sonnet | medium |
| Task reviewer, diff changes a contract, shared state, concurrency, or more than five files | opus | high |
| Scoped re-review, one or two findings | haiku | low |
| Scoped re-review, three or more findings | sonnet | low |
| Fix rounds 1 to 3 | the same agent, resumed | unchanged |
| Fix rounds 4 and 5, or any role that came back BLOCKED twice | one tier above the last | high |
| Done check | opus | high |
| Done-check fix | sonnet, or opus when the fix spans three or more files | medium |
| Code review, correctness | fable | high |
| Code review, over-engineering | sonnet | medium |
| Code review, readability | sonnet | medium |
| Review fix wave | sonnet, or opus when a finding is about design | medium |

The goal evaluator is not in the map. It runs on Claude Code's small fast model, which the
`ANTHROPIC_DEFAULT_HAIKU_MODEL` environment variable changes.

Choose the implementer and task-reviewer rows per task from the brief's `Files:` block and the diff's
stat. Write the choice into sdd's completion line, for example
`Task 2: complete (commits a1b2c3d..d4e5f6a, review clean; impl sonnet, review sonnet)`.

Never re-run in a reviewer what an implementer's report already proves. Never run a build, a test or a
commit while a subagent that edits this worktree is running.

## Stage 0: Start

1. `git status --porcelain`. Any output: refuse, list the paths, stop. The human is present now.
2. `gh auth status`. A failure: refuse. Then the superpowers version: in
   `~/.claude/plugins/installed_plugins.json`, under the key that starts with `superpowers@`, take
   the entry whose `projectPath` is this worktree's root, else the one with `scope` user. Refuse if
   there is none or its `version` is below 7.0.0: older versions lack sections the later stages
   build on, and the background session would find that out with nobody there. Say which version
   was found and where.
3. `git fetch origin`. The base is `--base`; else `base:` in the working tree's `.claude/task-loop.md`;
   else the remote's default branch: `git symbolic-ref --short refs/remotes/origin/HEAD`, which prints
   `origin/<name>`, or `origin/` and the output of
   `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`. The settings are
   `.claude/task-loop.md` if `git cat-file -e <base>:.claude/task-loop.md` succeeds, else
   `settings.md` (Settings, above). When this skill's base directory is inside the repository,
   `git cat-file -e <base>:.claude/skills/task-loop/SKILL.md` must succeed too. Otherwise refuse: the
   run's branch would not contain the loop. Say which `--base` would.
4. Slug: lowercase kebab-case from the task's first words, at most 40 characters. If the run directory
   or the branch exists already, append `-2`, then `-3`. The branch is `<branch_prefix><slug>`, with
   branch_prefix from the settings, or as Settings derives it for `settings.md`.
5. Permissions. A session in this worktree will load `.claude/settings.json` from the branch, so read
   `git show <base>:.claude/settings.json`, `~/.claude/settings.json`, and `.claude/settings.local.json`
   at the main checkout's root (the parent of `git rev-parse --path-format=absolute --git-common-dir`).
   A file that does not exist has no entries. Refuse if any `ask` or `deny` entry would match
   `git push -u origin <branch>` or `gh pr create`. Say which file and which entry.
6. `git switch -c <branch> <base>`.
7. `mkdir -p .superpowers/task-loop/<slug>`. If `.superpowers/task-loop/.gitignore` does not exist, write
   a single `*` into it, so the whole directory stays out of git. Write the ledger's first line and the
   `start:` line. If the settings are `settings.md`, write it now, as Settings says.
8. Start the `setup:` command from the settings in the background, and go on with the brainstorm
   while it runs. When it passes, run the baseline in the background too: each standing `command:`
   line with no `Only when` and no `(slow)`, as written, on the base before any change.

## Stage 1: Brainstorm (with the human)

Invoke `superpowers:brainstorming` and follow it, with these changes:

- Whatever size it picks, write the design to `docs/superpowers/specs/<YYYY-MM-DD>-<slug>-design.md`. A
  small change gets a short design. If the human skips the questions, write it from what they said. The
  background session, the plan checker and the done check read it, and none of them saw this
  conversation, so it must stand on its own.
- Settle every item that the settings list under `## Settle before the go`. The human is
  here now and will not be later.
- Run its builder check, on the model map's row.
- Its final hand-over is stage 2: the go on the outline approves the design and the outline together.

Append `brainstorm: <design path>`.

## Stage 2: Outline, then the handoff

Write `docs/superpowers/specs/<YYYY-MM-DD>-<slug>-outline.md`, one screen, plain words, in this order.
Repo terms are fine. Process jargon (ledger, dispatch, subagent, hub) is not. No drama.

1. One sentence: what gets built and why.
2. A diagram only when there is a shape worth seeing: a flow of four or more steps, or three or more
   pieces that connect. ASCII, nothing fancier.
3. The pieces: three to seven bullets, one line each, "piece: what it does".
4. Done when: each line in plain words. The exact commands go in the plan.
5. Calls the human may want to overrule: at most five bullets. When the settings are `settings.md`,
   one of them names its setup command and its standing commands, so the go approves them too.
6. Size: small, medium or large, and what makes it so.
7. "Go, change something, or ask."

Show the outline as your message. Notify `<slug>: outline ready for your go`. Append
`outline: <path>; size <size>; notify: <tool answer>`. End your turn and wait.

A requested change: revise the outline, and the design if needed, and show it again. "Show me the
detailed plan" turns on the second gate. On the go:

1. Wait for the setup command and the baseline if they are still running. Append
   `setup: <PASS|FAIL> <time>`. On a FAIL, show its output and stop: the run cannot be built. With
   `settings.md`, correct its setup line with the human and run it again. A baseline command that
   fails: show its last 20 lines, and say that the base already fails it, so the done check will
   hold the run on that line unless the change fixes it. Go on only when the human gives the go
   again.
2. Commit the design and the outline together.
3. Append `go: <time>; second gate <yes|no>`.
4. From the repository root, start the handoff:

   ```
   claude --bg --permission-mode auto -n "task-loop: <slug> #<k>" "/goal <the goal text below, with the slug filled in>"
   ```

   `<k>` is the number of `handoff:` lines the ledger will have once this one is appended, so a
   resumed run and a finished one are told apart in `claude agents`. It prints
   `backgrounded · <id> · <name>`. Append `handoff: background session <id>`. If the command
   fails, show the error and stop. The human is here, and `/task-loop resume <slug>` retries the
   handoff.
5. Tell the human in two lines: the run continues in background session `<id>`, and this session
   will speak here when something is done or when the run needs them. Then become the desk (The
   desk, below). This session does nothing more in the tree.

The goal text, at most 4,000 characters. Keep it free of double quotes, backticks and apostrophes:

> Task-loop run SLUG is finished. To get there, follow the Continue section of the task-loop skill for
> slug SLUG. End every turn by printing the whole ledger .superpowers/task-loop/SLUG/loop.md with cat,
> so this can be judged. The current part of the ledger is everything after its last resume: line, or
> the whole ledger if it has none. The run is finished only when all of these hold. One: the last line
> of the ledger starts with notify:. Two: the current part has a blocked: line, or Three, Four and
> Five all hold. Three: the ledger has a verify: PASS line or an answer: line after a second failed
> verify round, an execute: done line, a done-check: PASS line, and a review: totals line. Four: for
> each gate, its last gates: line says PASS and comes after the last blocked: line that names a stage
> before 9, if there is one.
> Five: after the last line that is an answer: or a reopening resume:, or from the start of the ledger
> if it has neither, there are at most two verify rounds and at most two done-check rounds. A resume:
> is reopening when a blocked: line lies between it and the resume: before it, or the start of the
> ledger. Six: every parked or dismissed finding has a Ruling:, on its
> own line or on a later line that names it. Seven: every wait: line has a later answer: line. Every
> question for the human goes through a question file and a wait: line and is answered by an answer:
> line on the ledger, as the skill section Notifications and questions says; never ask with
> AskUserQuestion, and never write an answer: line yourself: only the desk writes them. A missing
> piece is repaired by doing the missing work and appending its lines; the ledger is never edited.

## Continue (the background session)

1. Read the ledger. Stages 0 to 2 belong to the interactive session and are done once `go:` exists.
   Find the first incomplete stage from 3 on, using the table above. An open `wait:` comes first: wait
   on the ledger for its `answer:` as Notifications and questions says, and write no second question
   file: the desk already has the question open.
2. Work from that stage on, to stage 9.
3. End every turn by printing the whole ledger with `cat`. The goal evaluator judges only what the
   conversation shows.
4. Time: the allowance in the settings is for the outline's size, counted from the latest
   `go:`, `answer:` or `resume:` time, so time spent waiting for the human does not count. Any
   `resume:` restarts it, a restart after a crash included, because the human ran it. Check it at the
   start of every turn and after every task in stage 5, but not while a `wait:` is open: the run is
   waiting then, not working. Past it, append
   `blocked: stage <n> over time` and run the blocked tail. This also stops a run that loops without
   progress, which Claude Code's own no-progress stop misses because every turn prints the ledger.
5. A human message telling you to stop: append `blocked: stage <n> stopped by the human` and run the
   blocked tail.

## Stage 3: Detailed plan

Invoke `superpowers:writing-plans`, with these settings:

- The execution method is supplied: subagent-driven.
- The header's `**Spec:**` names the design. Add `**Outline:** <outline path>` under it.
- After `## Review Focus`, add `## Done when`. First come the standing lines from the settings,
  copied verbatim, with their `Only when` conditions and `(slow)` marks. Then the task's own lines,
  including any task-specific lines the settings ask for, such as the e2e scripts the change
  touches. The line format is defined in `plan-verifier-prompt.md`. Every plain-words line of the outline's "Done
  when" maps to at least one line.
- Save it to `docs/superpowers/plans/<YYYY-MM-DD>-<slug>.md`. Run its Self-Review. Skip its Execution
  Handoff: stage 4 replaces it.

Commit the plan. Append `plan: <path>`.

## Stage 4: Plan check

Dispatch a fresh read-only agent with `plan-verifier-prompt.md`, filled in, on the model map's row.
Save its reply as the next `verify-<k>.md`. Append `verify: round <n> <PASS|FAIL> (<b> blocking)`.

- **FAIL in round 1:** revise the plan for every blocking finding. Where you keep the plan as it is,
  append `verify: Ruling: …`. Commit. Dispatch a fresh checker for round 2.
- **FAIL in round 2:** notify `<slug>: plan check needs your ruling` and put the question through a
  question file, as Notifications and questions says, with the open blocking findings in its What was
  found. The `answer:` tells you what to do: apply it, commit, and go to stage 5 without a third
  round. This answer also serves as the second gate's go.
- **PASS with the second gate on:** notify `<slug>: detailed plan verified, waiting for your go` and
  put the go through a question file whose What was found holds the plan's path, its task count and
  its Done-when lines in plain words, with Go as the recommended option. An `answer:` that is a go:
  continue. A change: revise the plan, run one more plan-check round, and ask again.
- **PASS:** continue.

## Stage 5: Build

Invoke `superpowers:subagent-driven-development`. Its base directory is printed when it loads; call
it the sdd directory. Run `bash <sdd directory>/scripts/sdd-workspace <plan path>`, and append
`execute: <time> sdd <printed directory>/progress.md; skill dir <sdd directory>`. Later stages take the
sdd directory from this line. Run sdd on the plan, with these changes:

- In sdd's Setup, skip the isolated-workspace step, and with it `superpowers:using-git-worktrees`:
  the run already has its own branch in this tree, and stage 0 ran the setup command. Work in place;
  create no worktree and ask nothing about one. The rest of sdd's Setup runs as sdd says.
- Models come from the model map, not from sdd's Model Selection.
- sdd's four stop conditions: notify `<slug>: needs you — <one line>` and put the question through a
  question file, as Notifications and questions says.
- After every task, append `task: <time> <k>/<n> done <title>` and check the time as in Continue.
- When every task is complete, skip sdd's Final Review, its workspace deletion and
  finishing-a-development-branch. Keep sdd's workspace. Append `execute: done <n>/<n> tasks`.

## Stage 6: Done check

BASE is `git merge-base <base ref> HEAD`, with the base ref from the `start:` line. Until the base is
merged in, that is the sha on the `start:` line; after a merge it keeps the base's own commits out of
the run's diff. Run `bash <sdd directory>/scripts/review-package <plan> <BASE> HEAD`; it prints the
package's path. Dispatch a fresh agent with `done-check-prompt.md`, filled in, with
scope `all`, on the model map's row. Save its reply as the next `done-check-<k>.md`. Append
`done-check: round <n> <PASS|FAIL> (unmet: <lines>; drift: <count>)`.

On a FAIL in round 1:

1. Answer each UNDETERMINED question that the design, the outline, the plan or the ledgers answer.
   Append each answer as `done-check: Ruling: …`. A question none of them answers stays open, and its
   line stays unmet.
2. If something is left to fix, dispatch one fresh implementer on the model map's done-check-fix row.
   Give it the plan, the report, the unmet lines that have something to fix, the drift findings and
   your rulings. Tell it to fix exactly those: deliver what is missing, remove what was invented, make
   each line met. It runs the commands that cover its changes, commits, and writes its report to the
   next `done-fix-<k>.md`. If nothing is left to fix, because every unmet line is a question and there
   is no drift, go straight to round 2.
3. Make a new review package. Dispatch a fresh done check for round 2. Its scope lists the unmet lines,
   the round-1 drift findings, every command line, every absence line, and every observation whose
   evidence file the fix changed.

A FAIL in round 2: append `blocked: stage 6 done check unmet <lines>` and run the blocked tail.

## Stage 7: Code review

Send three read-only agents in one message, so they run in parallel. All get the stage 6 package.
Save their replies as `review-correctness.md`, `review-overengineering.md` and
`review-readability.md`.

- **Correctness**, on the model map's row: `<sdd directory>/../requesting-code-review/code-reviewer.md`,
  filled in. For DESCRIPTION use the outline's first sentence. For PLAN_OR_REQUIREMENTS give the paths
  of the plan, the design, the outline and the newest done-check report. Use BASE and HEAD. Add: "The
  whole diff is in <package path>; read it instead of running git diff. sdd's ledger <path> lists
  deferred minor findings and parked findings; say which must be fixed before merge."
- **Over-engineering**, on the model map's row: "Read-only. Invoke the `ponytail:ponytail-review`
  skill and apply it to the diff in <package path>. The requirements are in <plan path>. The run's
  design, outline and plan under `docs/superpowers/` are the loop's own records, which the human
  approved and the gates read: leave them out. Answer in that skill's one-line format, ending with
  its `net:` line. Do not dispatch subagents and do not edit anything."
- **Readability**, on the model map's row: "Read-only. Invoke the `readability-review` skill of the
  task-loop plugin and apply it to the diff in <package path>. The repository's rules files are
  <rules files from the settings>. The run's design, outline and plan under `docs/superpowers/`
  are the loop's own records: leave them out. Answer in that skill's one-line format, ending with
  its `readability:` line. Do not dispatch subagents and do not edit anything."

## Stage 8: Receive the review

Use `superpowers:receiving-code-review`: check every finding against the code before you act on it.
Where that skill says to stop and ask, rule instead: nobody is there to answer.

- A real Critical or Important finding inside this diff: accept it.
- An over-engineering finding: accept it when the cut keeps every Done-when line met, and the code it
  cuts is in this diff.
- A readability finding: accept an Important one when its fix changes no behaviour and the code is
  in this diff. A Minor one follows the next rule.
- A real Minor finding: accept it if it is a one-line change, otherwise park it.
- A real finding outside this diff, or one whose fix needs a file outside the plan's `Files:` blocks
  and the scope allowlist: park it. The gates below would fail that fix.
- A finding that contradicts the design or the outline: dismiss it. The human approved those.
- A wrong or unclear finding: dismiss it.
- Each line of the correctness reviewer's "Declined to judge" list: accept it as a finding, or rule on
  why it stays out.

Every dismissal, every parked finding and every declined line you keep out gets a
`review: dismissed|parked … — Ruling: …` line. Write the accepted findings to `review-accepted.md`.
Append the `review:` totals line.

If you accepted anything, note FIX_BASE = HEAD. Dispatch one fix agent on the model map's row, with
`review-accepted.md` and the plan. Tell it that the plan's Done-when lines, the absence lines
included, are checked again after its fix, so it changes only files the plan names or the scope
allowlist covers. It commits and writes its report to `review-fix.md`.

- It made no commit: park every accepted finding with a ruling, and append
  `review: fix wave none; re-review skipped`.
- Otherwise: make a package from FIX_BASE to HEAD, and dispatch one scoped re-review with
  `<sdd directory>/re-review-prompt.md`, on the model map's row: the plan's path as BRIEF_FILE,
  `review-accepted.md` as FINDINGS, `review-fix.md` as REPORT_FILE, the package as DIFF_FILE. Park
  anything still open, with rulings. Append `review: fix wave …`.

There is no second wave.

A reopened stage 8 does not receive the review again when its totals line, and its `review: fix wave`
line if it accepted anything, come before the reopening resume. Those findings were decided, and the
accepted ones fixed, before the block; receiving them again finds nothing to commit and parks fixed
findings. Append both lines again unchanged and go on to the gates. The rulings made before the
block still stand; do not append them again.

Then run the gates yourself; never relay a subagent's run. The gates are:

- every Done-when command line whose `Only when` condition holds. A `(slow)` line runs only if a fix
  wave committed after the done check ran it.
- every absence line's procedure
- every observation whose evidence file the fix wave changed

Append a `gates:` line for each. Any FAIL: append `blocked: stage 8 gate failed: <line>` and run the
blocked tail.

## Stage 9: Tail

1. Write `pr-body.md`:
   - the outline's first sentence, and the paths of the design, outline and plan
   - the Done-when table: every line of the plan's `## Done when`, with the verdict and evidence from
     the newest done-check report that judged that line, and from the gates
   - the gates run: line, result, time
   - every `Ruling:` line from this ledger and from sdd's ledger, each with its cost if wrong, and
     every `answer:` line, with what its `wait:` was for, all in order
   - parked and deferred findings, and any open questions
   - under "Not run by the loop", every item of `## Left to the reviewer` in the settings,
     with its command
   - Status: "ready for review", or "blocked: <reason>" with the unmet lines first
   - the attribution lines the harness gives for pull requests
2. `git push -u origin <branch>`.
3. The PR's base branch is the base ref without `origin/`. Write its title: at most 70 characters that
   say what the change does, as a whole phrase. Do not cut a longer sentence to fit. If the ledger has
   no `pr:` line, run
   `gh pr create --base <base branch> --head <branch> --title "<title>" --body-file <run directory>/pr-body.md`.
   A blocked run adds `--draft`, and its title starts with `[blocked] `. If a `pr:` line exists, because
   this is a resumed run, update that PR through the REST API instead, since `gh pr edit` fails where
   GitHub still answers for Projects (classic):
   `gh api -X PATCH repos/{owner}/{repo}/pulls/<n> -f title="<title>" -F body=@<run directory>/pr-body.md`.
   Then run `gh pr ready <n>` when the run is no longer blocked. Append `pr: …`.
4. Notify `<slug>: PR #<n> ready <url>`, or `<slug>: blocked, <reason>; draft PR #<n>`. Append
   `notify: <tool answer>`. That line finishes the goal.
5. Print the ledger, and end with three lines: the outcome, the PR's URL, the ledger's path. The
   worktree stays on the branch for PR feedback. The loop never merges.

**The blocked tail** is stage 9 with the blocked marks. When a push or PR command fails, try it once
more. If it still fails, or it was denied, there can be no PR: notify `<slug>: blocked, <command>
failed`, append `blocked: stage 9 <command> failed` and then `notify: <tool answer>`, and stop. Any other
denied tool goes to the blocked tail.

## Status

`/task-loop status <slug>`, run by the human in any session in this worktree. Read-only: it reads
the ledger, the question files, `claude agents --json` and `gh`, and writes nothing. Say, in plain
words:

- the stages complete and the current one, from the stage table;
- the last `task:` line;
- any `wait:` with no later `answer:`, with its `question:` path and the file's Options;
- the worker: the session from the last `handoff:` line and its `status` and `state` from
  `claude agents --json` (working, blocked, done, or no such session), read as The desk says;
- if a `pr:` line exists, the PR and its checks: `gh pr checks <n>` for the list, and
  `gh api repos/{owner}/{repo}/commits/<head sha>/check-runs` for the detail. A check run whose
  `conclusion` is `startup_failure`, or whose `started_at` is null, is `CI did not run: <the first
  annotation's message, if any>`; a `failure` with a `started_at` is `CI failed: <name>`. The two
  look alike in the PR's check list and mean different things.

## Watch

`/task-loop watch <slug>`, run by the human in any session in this worktree: become the desk. Read
the ledger; if a `wait:` has no later `answer:`, ask it as The desk says; then watch as The desk says.
Two desks on one run do no harm as long as each re-reads the ledger before it appends an `answer:`,
as The desk says.

## Resume

`/task-loop resume <slug>`, run by the human in any session in this worktree:

1. If the ledger's last line starts with `notify:`, the last session finished its goal: go on. Agent
   view can still show that session as blocked. Otherwise run `claude agents --json`: if the session
   from the last `handoff:` line has `status` busy or `state` working, the run is alive: say so, offer
   `/task-loop watch <slug>`, and stop. A waiting worker shows working, so a session that is neither
   while the ledger has an open `wait:` is a dead worker: go on. With no `handoff:` line, go on.
2. Check out the branch from the `start:` line if it is not checked out; the tree must be clean. To
   take in commits the base ref gained since the start, run `git fetch origin` and
   `git merge <base ref>`, and stop on a conflict. BASE is a merge-base, so the merged commits stay
   out of the run's diff.
3. Run the `setup:` command from the settings again: merged commits can change the
   dependencies, and the build output may be stale. On a FAIL, show its output and stop without
   appending anything, so the next resume starts the same way.
4. Append `resume: <time> <reason>`, then `setup: PASS <time>`.
5. Start the handoff as in stage 2, step 4, and append a new `handoff:` line. If it fails, show the
   error and stop. The background session continues at the first incomplete stage, and its tail
   updates the existing PR. Then become the desk.

## Common rationalizations

| Thought | Reality |
|---|---|
| "A one-task plan doesn't need the plan check." | It is one cheap read. Run it. |
| "The implementer's report says the tests pass." | A report is a claim. The done check runs the commands, and you run the gates. |
| "This review finding is obviously wrong." | Dismiss it with a `Ruling:` line. The goal evaluator holds the run open without one. |
| "One more fix round will do it." | The caps are fixed. The blocked tail is the honest exit. |
| "All green, I'll merge it." | The loop never merges. |
| "The tree is only a little dirty." | Refuse. The human is here at the start and can clean it. |
| "This Done-when line is obviously true." | If nobody can run or read something to check it, rewrite it. |
| "The outline needs one more section." | One screen. The details go in the plan. |
| "I can guess the answer to the done check's question." | Answer only from the design, outline, plan or ledgers, as a ruling. Otherwise the line stays unmet. |
| "I'll skip printing the ledger this turn." | The evaluator only sees the conversation. Without the ledger it cannot judge. |
| "I'll fix this small thing myself instead of dispatching." | Your fixes skip review. Dispatch, as sdd says. |
| "I'll just ask with AskUserQuestion, it's quicker." | The owner is at the desk, not here. Write the file, append `wait:`, wait on the ledger. |
