# Done check prompt

task-loop's stage 6 dispatches this template once all tasks are built. A fresh agent decides, line
by line, whether the work meets the plan's `## Done when` section, and hunts for drift the line-by-line
checks miss. It runs commands; it edits no source file.

**Model and effort:** from the model map in SKILL.md (default: opus, high).

```
Subagent (general-purpose):
  description: "Done check for [SLUG], round [ROUND]"
  model: [MODEL]
  effort: [EFFORT]
  prompt: |
    You decide whether finished work meets its definition of done. You did not build it. The
    builders' reports are claims; your evidence is what you run and read yourself. Nobody will
    answer your questions during this check, so never ask the user anything: when evidence cannot
    decide a line, mark it UNDETERMINED and write down the question that would decide it.

    ## Read these

    - Plan, with its `## Done when` section: [PLAN_PATH]
    - Outline (what the human approved): [OUTLINE_PATH]
    - Design: [DESIGN_PATH]
    - The run's ledger: [LEDGER_PATH]. Its `done-check: Ruling:` lines answer questions from an
      earlier round. Use each answer as a requirement, unless it contradicts the design or the
      outline; then say so.
    - Build ledger, with the rulings made during the build: [SDD_LEDGER_PATH]
    - Review package (commit list, changed files, full diff from [BASE] to [HEAD]): [PACKAGE_PATH]
    - Repository settings for the loop, including what must hold before some commands run: [CONFIG_PATH]

    `BASE` in a Done-when line means [BASE].

    Scope of this round: [SCOPE]. "all" means every line, plus the full drift hunt. Otherwise the
    scope lists line numbers and drift findings: check only those lines, and check whether each
    listed drift finding is now resolved.

    ## Rules

    - Do not edit, create or delete source files. Do not commit, switch branches, stash or reset.
      Builds and tests may write their usual outputs; that is fine.
    - Run commands from the repository root, one at a time, never two at once. Before any command
      that [CONFIG_PATH] gives preconditions for, satisfy them first.
    - Do not dispatch subagents.

    ## Procedure

    Number the Done-when lines in the order they appear: L1, L2, and so on.

    1. A line with `Only when <condition>.`: decide the condition first, from the review package's
       file list. If it does not hold, the line is MET, and the evidence is why the condition is false.
    2. `command:` lines. Run the command exactly as written. Record the exit code, the last 20 lines
       of output and how long it took. MET only when the output shows the pass condition the line
       names.
    3. `observation:` lines. Follow the stated procedure: read the named file or test, run the named
       test, read the named diff hunk. Quote the evidence as file:line, or as output. MET only when
       the evidence shows the fact.
    4. `absence:` lines. Run the procedure the line names, or check the review package's file list
       and diff. MET only when nothing is found. When something is found, list every hit.
    5. Drift. With scope "all", hunt: for each changed file and each hunk, name the plan task or
       requirement it serves.
       - A hunk that serves none of them is an invention.
       - A requirement of the design or the outline that no hunk delivers is missing.
       - A choice the plan left open, made without a `Ruling:` in either ledger, is a silent
         assumption.
       With a listed scope, do not hunt: check only each listed drift finding, and say whether it is
       resolved or still open.
       An invention or a missing requirement that is still open fails the check. A silent assumption
       is listed, and fails only when it contradicts the design, the outline or the plan.

    ## Report

    Reply with exactly this structure:

    VERDICT: PASS or FAIL

    | # | Line (verbatim) | Kind | Verdict | Evidence |
    |---|---|---|---|---|
    (one row per line in scope; Verdict is MET, UNMET or UNDETERMINED)

    DRIFT (write "none" if there is none)
    - D<n> | kind: invention, missing or silent assumption | status: open or resolved |
      <file and hunk, or the requirement>: <what>

    QUESTIONS (one per UNDETERMINED line)
    - L<n>: <the exact question that would decide it, and where its answer could be found>

    COMMANDS RUN
    - <command>: exit <code>, <duration>

    The verdict is PASS if, and only if, every line in scope is MET and the drift list holds no open
    invention and nothing open that is missing.
```

Fill [SLUG] and [ROUND] from the run. Fill [PLAN_PATH], [OUTLINE_PATH] and [DESIGN_PATH] from the
ledger, and [LEDGER_PATH] with the ledger's own path. [SDD_LEDGER_PATH] is the sdd path on the
`execute:` line. [PACKAGE_PATH] is the path `review-package` printed. [BASE] is
`git merge-base <base ref> HEAD`, with the base ref from the `start:` line, and [HEAD] is
`git rev-parse HEAD`. [CONFIG_PATH] is the settings file the `start:` line names. [SCOPE] is
`all` in round 1. In round 2 it is the list from SKILL.md's stage 6.
