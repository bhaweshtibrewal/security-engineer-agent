# Five questions for every changed caller path

1. **Who can reach this code?** Name each caller type. A generic list to start from: anonymous, a signed-in user,
   another tenant's user, an admin, an API key and a background job. Add the caller types your product has. For
   example, a collaboration app also has invited guests, pending guests and removed members.
2. **What does it read, and with which client?** A client that runs as the caller (database checks apply) or an admin
   or service client (database checks are skipped, so the code must authorise the caller itself).
3. **What does it return or change,** and may this caller see each field? Look for names, emails, counts or ids of
   records the caller does not own.
4. **What happens when a read fails?** A permission check must refuse. A publish flag must publish nothing. Silence
   that turns into "allowed" is a finding.
5. **Can a user race it?** A state change must be conditional on the state it replaces, for example
   `update ... where status = 'pending'`.

Also check:
- Who may act is checked before the body is read, and the body size is capped.
- No rule is read from data the caller controls.
- Unauthenticated links are signed, expiring, single use and re-checked when used.

## Untrusted input questions

- Is a regular expression built from request data or repository text?
- Does any pattern have nested or overlapping quantifiers, or an unbounded repeat over input?
- Does the app parse the input again after the security check inspected it, instead of using the check's parse?
- Can a full worker pool, a timeout or a failed worker start skip the check instead of running it inline?
- Is every value of a repeated header read, or only the first?

For the fix patterns and the tests to add, hand off to Backend Hardening Engineer Agent
(`backend-hardening-engineer-agent`).
