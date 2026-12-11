---
name: readability-review
description: Use when asked to review a diff or a set of changed files for readability only - naming, function size, nesting, comments, dead code, consistency with the repository's own style and the language's standard style guide. One line per finding. task-loop's stage 7 dispatches it as its third reviewer. Not for correctness bugs or over-engineering, which have their own reviews.
---

# readability-review

Review changed code for one thing: can the next engineer read it and change it safely without
asking the author. Read-only. Report findings; fix nothing.

Two other reviews run beside this one. Leave bugs to the correctness review and "this should not
exist" to the over-engineering review. A finding that belongs to them, reported here, gets decided
twice and may be decided two ways. Code that does the wrong thing is a bug even when a rename or a
comment would describe it honestly: leave it out, because a comment that documents a bug gets the
bug accepted.

## What the standard is

Readable means what the code's own community already agreed on, in this order. A later source never
overrules an earlier one:

1. The repository's rules: its linter and formatter configuration, its CLAUDE.md, AGENTS.md or
   CONTRIBUTING.md, and the style of the code around the change. Code that matches its neighbours
   is readable here, even where you would have written it differently.
2. The language's standard style guide: PEP 8 for Python, Effective Go and the Go review comments,
   the Rust API guidelines, the Google style guide for a language with no single one, and so on.
3. The checks below, which those guides share.

Anything a formatter or linter in the repository already enforces is not a finding: the tool
reports it better, and CI already runs it.

## Checks

Judge only lines the diff adds or changes. Older code is context, not a target.

- **Names.** A name says what the thing holds or does, in the repository's terms. Flag a name that
  misleads, an abbreviation the repository does not use, one word used for two things, and two
  words for one thing.
- **Functions.** One purpose each. Flag a function that needs "and" to describe, one whose body
  mixes levels (business rule next to byte handling), a boolean parameter that selects between two
  behaviours, and a parameter list long enough that call sites are unreadable.
- **Control flow.** Flag nesting deeper than three levels where an early return or a named helper
  flattens it, a condition a reader must work out on paper that a named variable would explain, and
  a negated or double-negated condition where the positive form reads straight.
- **Comments.** A comment says why, or warns of something the code cannot show. Flag a comment that
  restates the line, one the change made false, commented-out code, and a non-obvious decision with
  no comment at all.
- **Literals.** Flag a bare number or string whose meaning the reader must guess, and one repeated
  where a named constant would keep the copies in step.
- **Leftovers.** Flag dead code, unused parameters and imports, debug output, and a TODO with no
  owner or ticket.
- **Consistency.** Flag a new pattern for something the repository already does another way: error
  handling, logging, file layout, test naming.
- **Messages.** An error or log message a human will read says what failed and with which value.
  Flag one that does not.
- **Tests.** A test's name says the behaviour it checks, and its body shows the input, the action
  and the expected result without a hunt through helpers. Flag one that does not.

## Severity

- **Important**: a reader is likely to misunderstand the code and change it wrongly: a misleading
  name, a comment that is false, two names for one thing across a boundary.
- **Minor**: slower to read, but not misleading.

When unsure whether something is a finding, it is not. A review that flags taste teaches the reader
to skip the review.

## Report

One line per finding, most severe first, then the count line. Nothing else: no praise, no summary.

    <file>:<line> [Important|Minor] <check>: <what is hard to read> -> <the smallest change that fixes it>
    readability: <i> important, <m> minor

Every fix must leave behaviour unchanged: a rename, an extraction, a comment, a deletion of dead
code. If the only fix changes behaviour, it is not a readability finding. With no findings, print
only `readability: 0 important, 0 minor`.
