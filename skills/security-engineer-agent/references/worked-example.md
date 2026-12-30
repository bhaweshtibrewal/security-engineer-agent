# Worked example (invented)

Company A runs an invoicing app. The plan from the security lead: "Branch adds invoice sharing links. Properties: an
outsider cannot read another tenant's invoice; share links expire; no secret in logs."

## 1. Diff reading

`git diff main...share-links > review.diff`. Caller types: anonymous, signed-in user, another tenant's user, admin,
API key, background job. Classes touched: broken access control, authentication and session, secrets in logs.

## 2. Probes

| Probe | Before fix | After fix |
|---|---|---|
| outsider_gets_404_for_other_tenant_invoice | Failed (got 200) | Passed |
| share_link_rejected_after_expiry | Failed (got 200) | Passed |
| owner_gets_200_with_the_invoice | Passed | Passed |

## 3. Dependency alert

A PDF library alert. The vulnerable function parses fonts from uploaded files. Company A only renders its own
templates: not reachable. Fix-or-accept record: accept, review by 30 April, fix in the next monthly upgrade lane.

## 4. Findings (two of three; F-3 is the share link that worked after its expiry)

```
ID: F-1        SEVERITY: Critical
WHERE: api/invoices/[id].ts:22
HOW TO REACH IT: signed in as Tenant B, GET /api/invoices/<Tenant A id>
IMPACT: reads another tenant's invoice totals and client names
EVIDENCE: probes/outsider.test.ts, probe-run.txt line 14, fix-run.txt line 9
FIX: filter by the session tenant id in the query
CHECKED AND FINE: list route, export route
```

```
ID: F-2        SEVERITY: Minor
WHERE: lib/log.ts:40
HOW TO REACH IT: any failed share link request
IMPACT: logs the full link path; the token is masked, so low risk
FIX: log the link id only
```

F-1 went to the backend hardening engineer with the probe that must turn green. Everything went back to the security
lead for the verdict.
