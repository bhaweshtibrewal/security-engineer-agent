# Grants and row security, proven off production

Production catalogue reads need a human's yes. Prove on a throwaway database first: a local Postgres or an
in-process one. Create the same roles your API uses. The queries below use
two example role names, `anon` and `authenticated`, as some hosted Postgres platforms do. Replace them with your API
roles.

## Apps with a single database user

Many apps connect as one database user and check access in application code. Then grants and row security protect
little: the one user can read everything. Prove access in the app instead. Write probe tests per caller type against
the route or service (see `probe-tests.md`), and check that every query that takes a tenant id filters by it. Still
run the matrix once to confirm the app user has no rights it does not need (no superuser, no owner of tables it only
reads).

## A migration proof shows
- it applies twice without error;
- it passes its own verification queries;
- it rolls back with its rollback script;
- it re-applies after the rollback.

## The privilege matrix
Run before and after the migration. Diff the two outputs.

```sql
-- tables and views the data API can reach
SELECT n.nspname, c.relname,
       has_table_privilege('anon', c.oid, 'SELECT')          AS anon_select,
       has_table_privilege('authenticated', c.oid, 'SELECT') AS auth_select,
       has_table_privilege('authenticated', c.oid, 'UPDATE') AS auth_update
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname IN ('public') AND c.relkind IN ('r', 'v', 'm')
ORDER BY 1, 2;

-- functions: who may execute
SELECT p.oid::regprocedure AS fn,
       has_function_privilege('anon', p.oid, 'EXECUTE')          AS anon_exec,
       has_function_privilege('authenticated', p.oid, 'EXECUTE') AS auth_exec
FROM pg_proc p JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE n.nspname IN ('public')
ORDER BY 1;

-- a hidden column must stay hidden
SELECT has_column_privilege('authenticated', 'public.<table>', '<column>', 'SELECT') AS should_be_false;
```

## Remember
- A column-level REVOKE does nothing while a table-level grant exists. To hide a column, revoke the table and
  re-grant the other columns.
- Row security hides rows. Column hiding and function access rest on grants alone.
- Two row-security policies must never read each other's table. Route cross-table checks through a definer function
  in a schema the API cannot reach.
- A restore into a fresh database can hand back default grants that production removed. Lift the defaults first and
  fail the restore on any extra privilege.
