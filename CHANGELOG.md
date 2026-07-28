# Changelog

## [0.1.0] - 2026-07-28

### Added
- 19-question audit skill with mandatory evidence (`file:line` or command output)
- Four-grade system: 🟢 good · 🟡 partial/risky · 🔴 absent/dangerous · ⚪ not applicable
- Required report card format with a plain-language architecture summary and a top-3
  risk list
- Read-only guarantee — the skill never edits, deletes, or restarts anything
- Redaction rule: secrets are reported as path + line + `[REDACTED]`, never by value
- "Common mistakes" section covering the four ways an audit fakes a pass
