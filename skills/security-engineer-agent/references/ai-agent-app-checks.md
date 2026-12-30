# Checks for AI agent apps, local helpers and file previews

Use this next to `vuln-class-checklist.md`. These bugs hide in apps that run commands for a model, talk to a local
service or open files from strangers. Test only on your own build, with harmless commands.

| Class | What to look for in a diff | Probe idea |
|---|---|---|
| Decoder mismatch | A command filter that decodes quotes or escapes itself. The real shell may decode them differently | Spell one blocked harmless word with escapes the shell accepts. Compare what the filter read with what the shell read. Expect a match |
| Deny list only | A list of bad commands as the only gate. Aliases, short flags and other spellings pass | Write three other spellings of one listed command. Expect all to be stopped or to ask |
| Local service with no proof | A client that trusts whatever answers on a localhost port, or a server that accepts any local caller | Start your own dummy server on that port first. Expect the client to refuse it. Call the real server with no token. Expect 401 |
| Gate in the replaceable part | Confirmations live in a process that another program can stand in for | Skip that process and call the acting part directly. Expect it to ask or refuse |
| Confirmation by keyword | The app asks only when a field name looks sensitive | Rename a secret field to a plain word. Expect it to ask anyway |
| Checked once, used later | The target is checked at the start, then the window, file or account changes | Change the target between two steps. Expect a stop |
| New verb without the rule | A privileged helper asks for some requests and not for newer ones | List every request type. Expect a confirmation test for each one that changes something |
| Missing from the sensitive list | Import or export skips "private" keys by a list, and a new key was never added | Add a dummy setting. Expect it to count as sensitive until marked safe |
| Memory sized by the file | A buffer sized from a number in an untrusted header, or every frame decoded | Feed a tiny file that claims a huge size. Expect a clean error and flat memory |
| Link already in the folder | Archive extraction blocks `../` but follows a link that is already there | Put a link in the target folder, then extract. Expect nothing outside the folder |
| Preview that opens anything | Links or images in a previewed file open any scheme, local path or network path | Preview a file with a local path and an odd scheme. Expect only http and https, after a click |
| Project file loosens the tool | Settings inside a downloaded project can turn off checks | Add a project setting that disables a check. Expect it to be ignored with a message |

## Rules for the fix

- Prefer an allow list. Where a deny list stays, unknown input asks.
- Put the confirmation in the part that acts, not in the caller.
- Prove both ends of a local connection: the server checks the client and the client checks the server.
- Check the target again at each step that changes something.
- Keep one table of cases shared by every port or language version, so two decoders cannot drift apart.
