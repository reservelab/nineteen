# Security Policy

## What this project is

Nineteen is a Markdown skill definition. It ships no executable code, no dependencies,
and no build step. The security surface is what the skill instructs an AI agent to do
inside your repository.

## What it is allowed to do

- **Read** any file in the project directory it is pointed at, including `.env` files
- **Run read-only commands**: directory listings, file reads, greps, and package
  audit commands

## What it must never do

- Write, edit, delete, or move a file
- Restart, stop, or start a service
- Send anything anywhere over the network
- Print a secret value

Secrets are reported as **path + line number + `[REDACTED]`**. If you ever see an
actual key, token, password, connection string, or personal detail reproduced in a
report card, that is a security bug in this skill. Report it.

## Reporting a vulnerability

Open an issue at
[github.com/reservelab/nineteen/issues](https://github.com/reservelab/nineteen/issues).

If the report itself would expose a secret or a vulnerable pattern in a real project,
open the issue with a redacted description and say so — do not paste the sensitive
material into a public issue.

Expect a first response within a week.

## Supported versions

The latest released version is the supported one. This is a single-file skill with no
runtime; upgrading means copying the new file over the old one.
