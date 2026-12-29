# Scanning for secret-shaped strings

Use extended regex (`grep -E` or ripgrep). On some systems `grep "a\|b"` matches nothing and exits quietly, so a scan
written that way passes falsely.

## Shape of the scan

```bash
# one pattern per kind; print file:line only, never the matched value
for kind in 'private-key:-----BEGIN [A-Z ]*PRIVATE KEY' \
            'jwt:eyJhbGciOi[A-Za-z0-9_-]{10,}' \
            'provider-key:<provider-key-prefix>[A-Za-z0-9_-]{8,}' \
            'webhook-secret:<webhook-secret-prefix>[A-Za-z0-9]{8,}'; do
  name=${kind%%:*}; pattern=${kind#*:}
  rg -n --hidden -g '!node_modules' -g '!.next' -g '!dist' -e "$pattern" <path> \
    | cut -d: -f1,2 | sort -u | sed "s/$/ $name/"
done
```

Fill the prefixes from the providers you use. Prefer a dedicated scanner (for example gitleaks) for the full rule set.

## Reporting
- Report `<file>:<line> <kind>` with the value masked. Never paste the value.
- A match in a test fixture, or a doc that names only a public prefix, is a note, not a finding.

## Public history
- Clone the public repo into a scratch folder and scan every commit: `git log -p --all | rg ...`.
- Delete the scratch copy afterwards.
- A real secret in history is Critical: rotate it first, then decide with a human whether to rewrite history.
