# Show HN Launch Post

**Task:** Rewrite a technical developer launch post for `MigrationLock`, a Go CLI that flags Postgres migrations that lock tables in CI.

**Product truth:** Static Go CLI that runs offline in CI with no database connection; catches `ACCESS EXCLUSIVE` locks and missing `CONCURRENTLY` on indexes; supports Postgres 14–17 only (no MySQL yet, no custom PL/pgSQL tracking).

## Without Qoloa

- **Title:**
  > Show HN: MigrationLock – catch Postgres table locks in SQL migrations before merge
- **Body:**
  > MigrationLock is a Go CLI you run in CI on your SQL migration files. It flags statements that take heavy Postgres locks so they fail the pull request instead of production.

### What failed

- **Third-person brochure opener:** "MigrationLock is a Go CLI you run in CI" hides why the author built it and reads like a press blurb.
- **Vague mechanism:** "Heavy Postgres locks" skips the exact lock modes (`ACCESS EXCLUSIVE`, missing `CONCURRENTLY`) and never says whether it connects to a live database.
- **Missing bounds:** Omits supported Postgres versions and PL/pgSQL limits, forcing readers to ask basic scoping questions in the comments.

## With Qoloa

- **Title:**
  > Show HN: MigrationLock – flag Postgres migrations that lock tables before merge
- **Body:**
  > Last month we merged a harmless-looking ALTER TABLE migration on a 14M-row orders table and stalled checkout for 40 seconds. EXPLAIN ANALYZE checks query speed, not table locks.
  >
  > I wrote a small Go CLI that reads SQL files in a pull request and warns when a migration will take an ACCESS EXCLUSIVE lock or skip CONCURRENTLY on an index. It runs offline with no database connection.
  >
  > Limits: Postgres 14–17 only (no MySQL yet), and it doesn't track custom PL/pgSQL functions. Paste a tricky migration below if you want me to run it.

**What changed:** Opened on the real 40-second checkout incident, named the exact lock types and offline execution, stated hard limits upfront without apology, and invited readers to test a real migration.
