# Nineteen

**EN** A 19-question report card for AI-generated codebases. Asks the code, not the coder.
**TR** Yapay zeka ile uretilen kod tabanlari icin 19 soruluk karne. Soruyu gelistiriciye degil, koda sorar.

---

## What is this? / Bu nedir?

**EN** Your app works. That is not the same as your app being finished. Nineteen asks the 19 questions a thirty-year veteran would ask — and answers each one with a file and a line number, or admits there is no evidence.

**TR** Uygulaman calisiyor. Bu, uygulamanin bittigi anlamina gelmez. Nineteen, otuz yillik bir yazilimcinin soracagi 19 soruyu sorar — her cevabi dosya ve satir numarasiyla verir, kanit yoksa "kanit yok" der.

---

## The Problem

AI writes code that runs. Running is the easy part.

What it quietly skips:

- **Server-side truth** — the price check lives in the React component. Anyone can edit it.
- **Authorization** — you are logged in, so you can read row 1. Can you read row 2? Nobody checked.
- **Secrets** — the API key made it into the client bundle three prompts ago.
- **Migrations** — the schema changes by hand, on production, at 2am.
- **Rollback** — the previous version exists nowhere.
- **Backup** — there is a backup script. It has never been restored from.

None of this shows up while you are building. All of it shows up on the day it matters.

---

## Why "ask the code"

You can ask a developer these questions and get an answer. You cannot ask a vibe-coded project — there is no one to ask. So Nineteen asks the codebase directly, and it is not allowed to guess:

> Every answer needs evidence: a `file:line` reference or the output of a command
> that was actually run. If evidence cannot be found, the answer is "🔴 No evidence."

A green grade without a citation is a bug in the audit, not a pass for the project.

---

## Quick Start

```bash
git clone https://github.com/reservelab/nineteen.git
cp -r nineteen/ your-project/.claude/skills/nineteen/
```

No config. No setup. Then, in Claude Code:

```
> /nineteen ./my-project
> "run the 19 questions on this project"
> "give me a report card for this codebase"
```

---

## The 19 Questions

| # | Question |
|---|---|
| 1 | **Architecture** — which part is frontend, backend, database? |
| 2 | **Where it actually runs** — are price, permission and limits enforced on the server? |
| 3 | **Tests** — what is the coverage? With no tests, what proves nothing broke? |
| 4 | **Authentication vs authorization** — can a signed-in user reach every record? |
| 5 | **Secrets** — where are the keys? Any of them in the frontend bundle? |
| 6 | **Server-side validation** — is user input validated again on the server? |
| 7 | **Schema legibility** — which table exists for what, and how do they relate? |
| 8 | **Migrations** — how does the schema change without destroying production data? |
| 9 | **Failure awareness** — when something breaks, how does anyone find out? |
| 10 | **Half-finished operations** — if the connection drops, is data corrupted? |
| 11 | **Payments and credits** — can you become premium by editing the frontend? |
| 12 | **Dead code** — what is still lying around unused? |
| 13 | **Dependencies** — is every package needed? Any known advisories? |
| 14 | **Is the code being read** — coherent architecture, or "it works, merge it" scars? |
| 15 | **Performance debugging** — when it gets slow, where do you look? |
| 16 | **Rollback** — a broken release ships. How do you get back? |
| 17 | **Backup** — has a restore ever actually been tested? |
| 18 | **Attack resistance** — rate limiting, sanitization, brute-force protection? |
| 19 | **Handover readiness** — in six months, will anyone else understand this? |

---

## Example output

```
# REPORT CARD — myapp (2026-07-28)

Architecture summary: A Next.js App Router frontend talking directly to a hosted
Postgres through a client SDK. There is no backend of your own — the database is
reached from the browser, so every rule that protects data has to live in the
database's own policies. Auth is handled by the same hosted service. Deployment
is a static build pushed to a CDN.

| #  | Topic                   | Grade | One-line status + evidence |
|----|-------------------------|-------|----------------------------|
| 1  | Architecture            | 🟢    | Next.js 15 + hosted Postgres — app/layout.tsx:1 |
| 2  | Server-side truth       | 🔴    | Plan limit checked in components/Upgrade.tsx:44 only |
| 3  | Tests                   | 🔴    | No test directory, no test script in package.json |
| 4  | Authorization           | 🟡    | RLS on 3 of 7 tables — migrations/002_rls.sql:12 |
| 5  | Secrets                 | 🔴    | Service key in .env.local, prefixed NEXT_PUBLIC_ (.env.local:4) |
| 6  | Server validation       | 🔴    | zod schemas exist client-side only — lib/schemas.ts:8 |
| 7  | Schema legibility       | 🟡    | 7 tables, no comments; relations inferred from FKs |
| 8  | Migrations              | 🟢    | migrations/ with 6 sequential files |
| 9  | Failure awareness       | 🔴    | No logging, no crash reporting, no alerting |
| 10 | Half-finished ops       | 🟡    | No transactions on the 2-step signup — app/api/signup/route.ts:31 |
| 11 | Payments                | ⚪    | No payment integration in this project |
| 12 | Dead code               | 🟡    | 4 components never imported (see list) |
| 13 | Dependencies            | 🟡    | 64 deps; audit reports 2 moderate advisories |
| 14 | Code coherence          | 🟡    | Two different fetch patterns; page.tsx is 780 lines |
| 15 | Performance debugging   | 🔴    | No timing logs, no slow-query log, no APM |
| 16 | Rollback                | 🔴    | Deploy is a manual drag-and-drop; no tags, no releases |
| 17 | Backup                  | 🔴    | Provider auto-backup only; restore never attempted |
| 18 | Attack resistance       | 🔴    | No rate limiting on any route |
| 19 | Handover readiness      | 🟡    | README covers setup only; no architecture notes |

Overall: 2 green · 7 yellow · 9 red · 1 not applicable

Top 3 risks:
1. The database key that bypasses every permission rule is in a file that ships to
   the browser. Anyone who opens the page can read and delete all your data.
2. Whether a user is allowed to see a record is only enforced on 3 of 7 tables.
   The other 4 are open to any signed-in user.
3. If a release breaks, there is no way back. There is no tagged previous version
   and no tested restore.
```

Grades are qualitative: 🟢 🟡 🔴 ⚪. No percentages. No fake precision.

---

## Non-Goals

- **Not a linter.** ESLint checks syntax in one file. Nineteen asks whether the project is finished.
- **Not a fixer.** It reads and reports. It changes nothing. What gets fixed is the owner's call.
- **Not a security scanner.** Questions 4, 5, 6, 11 and 18 touch security, but a dedicated scanner goes deeper.
- **Not a score.** You get a report card with citations, not a number to put in a slide.
- **Not deterministic.** LLM-based analysis. Two runs may word things differently. Expected.

---

## Known Limitations

1. **Evidence quality depends on reading.** On very large codebases the sweep is delegated to a subagent and depth may vary. Grades are only as good as the files that got read.
2. **No history.** Each run starts fresh. There is no trend line, no "this got worse since last month."
3. **Stack-agnostic by design, which costs depth.** It works on any stack because it asks about properties, not frameworks — but it will not know your framework's idioms the way a specialised tool would.
4. **A ⚪ needs justification.** The skill is instructed never to use "not applicable" to mean "I could not check." If you see an unexplained ⚪, treat it as a red.

---

## Security

Nineteen reads source code, including files where secrets live. It never copies a
secret into the report.

When it finds API keys, tokens, passwords, connection strings, or personal data, it
reports **only** the file path, the line number, and `[REDACTED]` — never the value.

---

## Related

**[ReserveLabs](https://github.com/reservelab/reservelabs)** — design drift detector.
Catches UI consistency loss, component duplication, spacing entropy, a11y gaps.

Nineteen asks whether the project is *finished*. ReserveLabs asks whether it is
*coherent*. Different questions, same problem: AI writes code faster than anyone
checks it.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

[MIT](LICENSE) — ReserveLab, 2026
