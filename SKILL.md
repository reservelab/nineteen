---
name: nineteen
description: "Asks a codebase 19 fundamental audit questions and produces an evidence-based report card: architecture, tests, auth, secret handling, validation, database/migrations, monitoring, payment security, dead code, dependencies, performance, rollback, backup, attack resistance, handover readiness. Triggers on 'nineteen', 'report card', 'audit my project', 'vibe coding audit', '19 questions'."
---

# Nineteen — A 19-Question Code Report Card

The same 19 questions you would ask a thirty-year veteran, asked of a vibe-coded
project. This skill asks them of the CODE, not of a person: every answer carries a
file/line citation, and where there is no evidence, the answer is "no evidence."

## Absolute Rules

1. **No invention.** Every answer needs evidence: a `file:line` reference or the output
   of a command you actually ran. Do not answer without reading the code. If evidence
   cannot be found, the answer is "🔴 No evidence" — not a guess.
2. **The report card is written in plain language.** Not jargon. Not
   "the JWT claim is unverified in middleware" → "Whether a signed-in user can see
   someone else's data is never checked on the server."
3. **Read and report only.** This skill fixes nothing, edits no file, restarts no
   service. Fixing is separate work — the owner decides what to fix.
4. **The report is delivered in the conversation.** Do not create files unless asked.

## Usage

`/nineteen <project-directory>` — if no directory is given, ask which project to
audit. Do not guess.

## Method

1. **Recon (5 min):** At the project root run `ls`; read `package.json` /
   `requirements.txt` / `Cargo.toml` / `go.mod`, the README, any implementation notes,
   and docker/systemd files. Establish the stack and the topology.
2. **Sweep:** Ask the code each of the 19 questions below, in order. For each, run the
   listed evidence commands or read the listed files. On a large project (>200 files),
   use an exploration subagent for the sweep.
3. **Report card:** Fill in the output table. No cell may be green without evidence.

## The 19 Questions and Where the Evidence Lives

Grades: 🟢 good, with evidence · 🟡 partial or risky · 🔴 absent or dangerous ·
⚪ not applicable to this project (state why)

| # | Question | Where you look for evidence |
|---|---|---|
| 1 | **Architecture:** Which part is frontend, backend, database? | Directory layout, framework config, connection strings. A 3–5 sentence plain-language architecture summary is MANDATORY in the report. |
| 2 | **Where it actually runs:** Are the decisions that matter (price, permission, limits) really enforced on the server? | Look for business rules inside client components/JS; check whether the same rule has a server-side counterpart. |
| 3 | **Tests:** What is the coverage? Is there a unit/integration/e2e split? If there are no tests, what is the evidence that nothing broke? | Test directories, test scripts in the manifest; run the coverage command if one exists. With no tests, look for a CI or verification mechanism. |
| 4 | **Authentication vs authorization:** Can a signed-in user reach every record? | Permission checks in middleware/route guards; row-level security policies; `user_id` filters on endpoints. |
| 5 | **Secrets:** Where are the API keys and tokens? Are any baked into the frontend bundle? | Check `.env` against `.gitignore`; grep client code and build output for key patterns (`sk-`, `key`, `token`, `secret`). |
| 6 | **Server-side validation:** Is user-supplied data validated again on the server? | Look for schema validation (zod, pydantic, manual checks) in API handlers. Frontend-only validation is 🔴. |
| 7 | **Schema legibility:** Which table exists for what, and how do they relate? | Migration/schema files, model definitions. Write a one-paragraph plain-language schema summary into the report. |
| 8 | **Migrations:** How does a schema change happen without destroying production data? | Is there a migration directory or tool, or is the schema edited by hand (🔴)? |
| 9 | **Failure awareness:** When something breaks, how does anyone find out? | Log writes, crash reporting, alerting or chat notifications, use of the system journal. |
| 10 | **Half-finished operations:** If the connection drops mid-write, is data corrupted — and can the operation be retried? | Transaction usage, idempotency, retry logic, queueing. |
| 11 | **Payments and credits:** Is premium status or credit balance verified on the backend? Can you become premium by editing the frontend? | Webhook signature verification; plan/limit checks living server-side. ⚪ if there are no payments. |
| 12 | **Dead code:** Are unused components, endpoints, or packages still lying around? | Files never imported, endpoints never called, commented-out blocks. |
| 13 | **Dependencies:** Is every package needed, and are there known advisories? | Dependency count plus an audit tool run (`npm audit`, `pip-audit`, or equivalent) where available. |
| 14 | **Is the code being read:** Is the architecture coherent, or are there "it works, merge it" scars? | Repeated code doing the same job, inconsistent patterns, giant files (>500 lines), copy-paste blocks. |
| 15 | **Performance debugging:** When it gets slow, where do you look — does a measurement point exist? | Timing logs, slow-query logs, APM. If there is nothing, grade 🟡 and write one sentence on where to start. |
| 16 | **Rollback:** If a broken release ships, how do you get back? | Git tags/releases, a deploy script, whether the previous build is retained. If deployment is "copy files by hand," 🔴. |
| 17 | **Backup:** If data is deleted or corrupted, can it come back? Has a restore ever been tested? | Backup cron/timer, dates on the backup directory, evidence of a restore test. If none, write "restore has never been attempted." |
| 18 | **Attack resistance:** Is there rate limiting, input sanitization, brute-force or bot protection? | Rate limiting in middleware, login attempt limits, CAPTCHA/turnstile, grep for string-concatenated SQL. |
| 19 | **Handover readiness:** In six months, will someone else — or another AI session — understand this? | Presence of a README or handover notes, naming consistency, whether the folder structure makes sense. |

## Output Format (required)

```
# REPORT CARD — <project name> (<date>)

**Architecture summary:** (3–5 sentences, plain language — answers questions 1 and 7)

| # | Topic | Grade | One-line status + evidence |
|---|-------|-------|---------------------------|
| 1 | Architecture | 🟢 | ... (file reference) |
| ... 19 rows ...

**Overall:** X green · Y yellow · Z red · W not applicable

**Top 3 risks:** (from the reds, in plain language: what happens, why it matters)
1. ...
2. ...
3. ...
```

After the report card, STOP. Do not write a list of proposed fixes, do not ask
"want me to fix it?" and start fixing. The owner decides which red they care about.

## Common Mistakes

- **Believing the README.** The README says "there are tests" — that is not a 🟢. Open
  the test file. Run it.
- **Trusting the framework and moving on.** "Next.js handles that" is not evidence.
  Show the config or middleware that does it.
- **Using ⚪ as an escape hatch.** "Not applicable" is only for features that genuinely
  do not exist (e.g. question 11 with no payments). "I could not check" is 🔴, not ⚪.
- **A jargon-filled report card.** If the person who owns the project cannot read the
  report card and understand it, the report card has failed.
