# Vulnerability class checklist

Walk the classes the diff touches. One line on what to look for, one probe idea each.

| Class | What to look for in a diff | Probe idea |
|---|---|---|
| Broken access control | A handler that takes an id and does not check the caller owns it; admin routes without a role check | Call as another tenant's user; expect 404 and no fields |
| SQL injection | String-built queries; raw query helpers with user input | Send a quote and a boolean clause in the parameter; expect a clean 400 and an unchanged result |
| Command injection | User input reaching a shell, `exec` or a subprocess with a shell | Send `; true` style input; expect it treated as data |
| Template injection | User input rendered as a template, not into one | Send a template expression; expect it printed literally |
| SSRF | The server fetches a URL the user supplied | Ask it to fetch a private address or a metadata address; expect a refusal |
| Unsafe deserialisation | Parsing user data with a loader that can build objects | Send a crafted object payload; expect a parse error |
| File upload | No type or size check; files served from the app origin; user-chosen paths | Upload a script with an image name, and a path with `../`; expect refusal |
| Authentication and session | Tokens without expiry; sessions not rotated on login; password reset links reusable | Reuse a reset link twice; expect the second to fail |
| CSRF | State-changing GET routes; cookie auth without a token or same-site setting | Send the request from another origin; expect refusal |
| Open redirect | A redirect target taken from a parameter | Pass an outside URL; expect a redirect only to allowed hosts |
| Secrets in logs | Logging request bodies, headers or errors with tokens | Trigger the error path; grep the log for the test token |
| Rate limiting | Login, sign-up, reset and expensive endpoints with no limit | Send a burst of requests from one client; expect 429 after the limit |

Also: check that every class you skip is written down as "not touched by this diff".
