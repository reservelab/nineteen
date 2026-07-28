# Contributing to Nineteen

Nineteen is a 19-question report card for AI-generated codebases. Contributions that
make the questions sharper, the evidence requirements stricter, or the report card
more readable are all welcome.

## The one rule

**Every change must preserve the evidence requirement.** A contribution that lets the
skill answer a question without a `file:line` citation or a command output will be
rejected, however useful it looks. The whole value of this tool is that it cannot
bluff.

## How to Contribute

### Improve where the evidence lives

The right-hand column of the question table is the working part of this skill. If you
know a better place to look for the answer to a question — a config file, a command,
a pattern to grep — open a PR editing that cell.

Good contribution: "For question 17, also check for a `restic`/`borg` repository, not
just a cron entry."

### Add stack-specific evidence hints

The 19 questions are deliberately stack-agnostic. The evidence hints do not have to be.
If you want to add "on Django, look here; on Rails, look there," add it to the evidence
column, keeping the question itself unchanged.

### Propose a question change

The question list is intentionally fixed at 19 — the number is the point. A new
question means an existing one has to go, so open an issue and argue the trade before
writing a PR.

### Report a false grade

If the skill gave a green where your project deserved a red (or the reverse), that is
the most valuable bug report there is. Open an issue with:

- The question number
- What the skill answered, and the evidence it cited
- What is actually true, and where

## What does not belong here

- **Auto-fixing.** Nineteen reads and reports. Fixing is a separate decision that
  belongs to the project owner.
- **Scores and percentages.** Grades are 🟢 🟡 🔴 ⚪. "73% healthy" is fake precision
  and will not be merged.
- **Silent narrowing.** If a change makes the sweep skip files (sampling, top-N,
  timeouts), it has to say so in the report. An audit that quietly skipped half the
  codebase reads as "all clear" when it is not.

## Style

- Plain language in anything the user sees. The report card is read by people who do
  not write code.
- No jargon in the "one-line status" column. If it needs a glossary, rewrite it.
- Keep `SKILL.md` self-contained — no relative-path references to other files.
