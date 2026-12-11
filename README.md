# task-loop

A Claude Code skill that takes one change from idea to pull request. You join the brainstorm and
approve a one-screen outline. A background session then writes the plan, has it checked, builds it,
runs a done check and three code reviews (correctness, over-engineering, readability), opens the PR and notifies you, under `/goal`.

This repository is the source. Podium installs a pinned copy of it.

## Install on a machine

Needs Claude Code with `/goal` and `claude --bg` (verified on 2.1.302), `gh` logged in, and the
two marketplaces the plugin depends on:

    /plugin marketplace add anthropics/claude-plugins-official
    /plugin marketplace add DietrichGebert/ponytail

Then install the plugin for your user, so every repository on the machine has it:

    /plugin marketplace add ishahadathb/task-loop
    /plugin install task-loop@task-loop

The plugin names superpowers and ponytail as dependencies, so the install adds whichever is
missing. The repository is private; Claude Code clones it with your git credentials.

## Use it in a repository

In Claude Code, in a clean checkout of any repository with a GitHub remote named `origin`:
`/task-loop <the change in one line>`. Nothing needs adding to the repository. The run works out the
setup and check commands from the README, build files and CI, and the outline shows them for your go.

To fix those commands for every run, commit a filled-in copy of
`skills/task-loop/task-loop.example.md` as `.claude/task-loop.md`.

## Update

Edit `skills/` here, raise `version` in `.claude-plugin/plugin.json`, and push. Then, on each
machine, `/plugin update task-loop@task-loop`.
