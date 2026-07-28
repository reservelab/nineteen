# Installation

## Claude Code (Primary)

Nineteen is a Claude Code skill. Install it by copying the directory into your project:

```bash
# 1. Clone the repository
git clone https://github.com/reservelab/nineteen.git

# 2. Copy it into your project's skills folder
cp -r nineteen/ your-project/.claude/skills/nineteen/

# 3. Start using it — in Claude Code:
#    /nineteen ./my-project
#    "run the 19 questions on this project"
```

To install it globally instead of per-project, copy it to `~/.claude/skills/nineteen/`.

There is no configuration file. The skill reads your project manifest, directory
layout and existing code to work out the stack on its own.

## OpenAI Codex (Best-Effort)

The Codex agent format differs from Claude Code skills. Basic approach:

```
1. Clone the repository
2. Adapt SKILL.md into your Codex agent format
3. Place it in your project's .codex/ directory
```

The content is a single self-contained Markdown file with no relative-path
references, so porting it is mostly a matter of the frontmatter format.
Community contributions for Codex compatibility are welcome — see
[CONTRIBUTING.md](CONTRIBUTING.md).

## What it needs to be useful

Nineteen answers with evidence, which means it needs to be able to run things:

- Read access to the whole project directory, including `.env` files (it reports
  their location and redacts the values — see the Security section in the README)
- Permission to run read-only commands: `ls`, `grep`, `cat`, and your package
  manager's audit command (`npm audit`, `pip-audit`, …)

It never writes, edits, deletes, or restarts anything.
