# Dependency alerts: reachability and fix-or-accept

## Reachability first

1. Read the advisory. Note the vulnerable function or input and the fixed version.
2. Search your code for calls to that function, directly or through a wrapper.
3. Check whether user input can reach it.
4. Write the answer: reachable, not reachable or unknown. Unknown counts as reachable.

## Fix

- Upgrade within the allowed range, or add a scoped override for that one package.
- Install with install scripts off. Read the lockfile diff for unexpected new packages.
- Run the tests of every place the package reaches.

## Fix-or-accept record

One per alert. Accepting is allowed only when the function is not reachable or the fix breaks something you cannot
fix yet.

```
ALERT: <advisory id>     PACKAGE: <name@version>     DATE: <date>
REACHABLE: yes | no | unknown      EVIDENCE: <file:line or "no calls found by <search>">
DECISION: fix | accept
IF ACCEPT: why, who accepted, REVIEW BY: <date, at most 90 days>
IF FIX: version or override, tests run, lockfile diff checked
```
