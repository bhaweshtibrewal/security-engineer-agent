# Read-only exposure and firewall checks

**Only on hosts you own or are authorised to test.** Write the list of hosts first. No request goes anywhere else.

## Exposure check

For each host, request a fixed list of internal paths and one made-up control path. HEAD first, GET only on a 200 and
only the first 2 KB. Follow no redirects.

```bash
host=https://app.example.com
for p in /.env /.git/config /config.json /server-status /made-up-control-path-7f3; do
  printf '%s ' "$p"; curl -s -o /dev/null -I -w '%{http_code}\n' --max-redirs 0 "$host$p"
done
```

Expected: every internal path returns the same answer as the control path (usually 404). A 200 on an internal path is
a finding. Record status codes only, never the body.

## Content security policy check

```bash
curl -s -D - -o /dev/null https://app.example.com/ | grep -i '^content-security-policy'
```

Expected: a per-request nonce that changes between two requests, no `unsafe-inline` for scripts and no nonce echoed
from a header the client sent.

## Firewall smoke check

Run before and after any firewall or bot rule change. Compare the two tables.

| Request | Command | Expected |
|---|---|---|
| A person in a browser | `curl -s -o /dev/null -w '%{http_code}' -A 'Mozilla/5.0 (Macintosh; Intel Mac OS X 14_0) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.0 Safari/605.1.15' https://www.example.com/` | 200 |
| A link preview fetch | `curl -s -o /dev/null -w '%{http_code}' -A 'Mozilla/5.0 (compatible; LinkPreviewBot/1.0)' https://www.example.com/blog/post` | 200 |
| An API call with a key | `curl -s -o /dev/null -w '%{http_code}' -H "Authorization: Bearer $TEST_KEY" https://api.example.com/v1/health` | 200, never a challenge page |
| An API call with no key | `curl -s -o /dev/null -w '%{http_code}' https://api.example.com/v1/health` | 401, never a challenge page |

Use a test key with no real data behind it. Never print the key. Crawlers are checked with the engines' own
inspection tools, never by spoofing a crawler user agent.
