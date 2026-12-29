# Severity scale and findings format

Use the same three words as the code reviewer and the platform lead, so all findings read as one list.

| Severity | Meaning | Examples | Response |
|---|---|---|---|
| Critical | An outsider can read, change or delete data they should not or run code; or a real secret is exposed | Cross-tenant read; injection; a live key in history | Stop. Tell the lead now. Fix before anything else ships. |
| Major | A real weakness that needs a condition, an insider or a second bug to exploit | Missing rate limit on login; a guard that fails open on error | Fix before merge unless the owner accepts in writing with a date |
| Minor | Defence in depth, hardening or hygiene | A missing header; a verbose error message | Fix or note in the backlog |

Pick the lower level when unsure, and say what would raise it.

## Findings format

```
ID: F-<n>        SEVERITY: Critical | Major | Minor
WHERE: <file:line>
HOW TO REACH IT: <caller type and the request, in one or two lines>
IMPACT: <what the caller can do>
EVIDENCE: <probe file, probe-run.txt line, fix-run.txt line>
FIX: <the smallest change that closes it>
CHECKED AND FINE: <related paths you checked that are safe>
```
