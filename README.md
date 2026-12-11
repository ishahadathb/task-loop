# task-loop

A Claude Code plugin that takes a single change from idea to pull request.

You take part in the brainstorm and approve a one-screen outline. After your approval, a background
session runs the rest unattended under `/goal`: it writes a detailed plan, has the plan verified,
implements it, runs a done check and three code reviews (correctness, over-engineering and
readability), opens the pull request, and notifies you.

This repository is the source of the plugin. Podium installs a pinned copy of it.

## Workflow

```
0 start → 1 brainstorm → 2 outline ─go→ 3 plan → 4 plan check → 5 build → 6 done check → 7 review → 8 receive → 9 PR + notify
```

Stages 0–2 run in your session. Stages 3–9 run in a background session, while your session stays
open to relay progress and any questions.

## Contents

| Path | Purpose |
| --- | --- |
| `skills/task-loop/` | The `task-loop` skill, its plan-verifier and done-check prompts, and an example settings file |
| `skills/readability-review/` | The readability reviewer used in stage 7 |
| `.claude-plugin/` | Plugin and marketplace manifests |

## Requirements

- Claude Code with `/goal` and background sessions (`claude --bg`). Verified on 2.1.302.
- The GitHub CLI (`gh`), authenticated.
- A repository with a GitHub remote named `origin`.
- The `superpowers` and `ponytail` plugins. Both are declared as dependencies and install with this
  plugin once their marketplaces are added (see below).

## Installation

Add the marketplaces that provide the dependencies. This step is required: Claude Code installs
dependencies only from marketplaces you have already added, and without them task-loop fails to load.

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin marketplace add DietrichGebert/ponytail
```

Then install the plugin at user scope, so it is available in every repository on the machine:

```
/plugin marketplace add ishahadathb/task-loop
/plugin install task-loop@task-loop
```

This repository is private; Claude Code clones it using your git credentials.

## Usage

From a clean checkout of any repository with a GitHub `origin` remote, run:

```
/task-loop <the change, in one line> [--base <ref>]
```

No changes to the target repository are required. Each run derives its setup and check commands
from the repository's README, build files and CI configuration, and shows them in the outline for
your approval.

Other commands:

| Command | Description |
| --- | --- |
| `/task-loop status <slug>` | Show what a run is doing (read-only) |
| `/task-loop watch <slug>` | Attach the current session to a run to relay its progress and questions |
| `/task-loop resume <slug>` | Restart the background session for a run that stopped |

## Configuration

Runs work without configuration. To use the same settings for every run in a repository, commit a
filled-in copy of [`skills/task-loop/task-loop.example.md`](skills/task-loop/task-loop.example.md)
as `.claude/task-loop.md`. It covers the base branch, branch prefix, rules files, setup command,
standing done-when checks and scope allowlist.

## Releasing an update

1. Edit the files under `skills/`.
2. Increment `version` in `.claude-plugin/plugin.json`.
3. Push the change.
4. On each machine, run `/plugin update task-loop@task-loop`.
