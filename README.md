# task-loop

A Claude Code skill that takes one change from idea to pull request. You join the brainstorm and
approve a one-screen outline. A background session then writes the plan, has it checked, builds it,
runs a done check and two code reviews, opens the PR and notifies you, under `/goal`.

This repository is the source. Podium installs a pinned copy of it.

## Install on a machine

Needs Claude Code with `/goal` and `claude --bg` (verified on 2.1.302), `gh` logged in, and two
plugins:

    /plugin install superpowers@claude-plugins-official
    /plugin marketplace add DietrichGebert/ponytail
    /plugin install ponytail@ponytail

Then install the skill for your user, so every repository on the machine has it:

    npx skills add ishahadathb/task-loop -g -a claude-code -y

The repository is private. The CLI clones it with your git credentials, then `gh`, then SSH, and sends
no telemetry for a private repository.

## Use it in a repository

In Claude Code, in a clean checkout of any repository with a GitHub remote named `origin`:
`/task-loop <the change in one line>`. Nothing needs adding to the repository. The run works out the
setup and check commands from the README, build files and CI, and the outline shows them for your go.

To fix those commands for every run, commit a filled-in copy of
`skills/task-loop/task-loop.example.md` as `.claude/task-loop.md`.

## Update

Edit `skills/task-loop/` here and push. Then, on each machine, `npx skills update -g`, and in a
repository that pins a copy, `npx skills update -p`.
