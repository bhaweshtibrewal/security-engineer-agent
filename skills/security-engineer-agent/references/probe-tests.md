# Writing a probe test

A probe is a test written to fail on vulnerable code and pass on fixed code. It turns a claim into evidence.

## Rules
- One property per test. Name the test as the property.
- Make it fail on today's code first. Save that run.
- Keep the happy path green in the same file.
- Build requests the way the repo's existing route tests do. Read one first and reuse its helpers.
- Use neutral fixtures: Tenant A (owner) and Tenant B (outsider).

## Example shape (TypeScript, Vitest)

```ts
import { describe, it, expect } from 'vitest'

describe('GET /api/invoices/[id]', () => {
  it('outsider_gets_404_and_no_invoice_fields', async () => {
    // Tenant A owns invoice 1. The caller is signed in as Tenant B.
    // const res = await callRoute(...)
    // expect(res.status).toBe(404)          // do not confirm the id exists
    // expect(await res.text()).not.toContain('total')
  })

  it('owner_gets_200_with_the_invoice', async () => {
    // the happy path stays green
  })
})
```

## Evidence
- `probe-run.txt`: the run before the fix, failing as expected.
- `fix-run.txt`: the run after the fix, passing.
- For a one-off finding, keep both runs and the probe in a dated folder next to the review.
