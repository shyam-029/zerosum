# Bug log

## BUG-000: DBeaver cannot connect: invalid TimeZone "Asia/Calcutta"

Date Found: 05-12-26 (first DBeaver connection to the local Postgres container)
Environment: Windows 11 (time zone "India Standard Time"), DBeaver 26.3 (Java), Postgres 16.16 in Docker (`postgres:16`)

What Happened: Test Connection failed with:
```
FATAL: invalid value for parameter "TimeZone": "Asia/Calcutta"
```
The database itself was healthy: `psql` inside the container ran `select version();` fine.

Steps to Repeat:
1. `docker compose up -d` (Postgres 16).
2. On Windows set to India Standard Time, create a DBeaver PostgreSQL connection to `localhost:5432/ledger`.
3. Click Test Connection.

Why It Happened: The PostgreSQL JDBC driver sends the JVM's default time zone to the server when it connects. Java maps Windows "India Standard Time" to the old IANA name `Asia/Calcutta`. This Postgres build only knows the current name: checked with `pg_timezone_names`, which has `Asia/Kolkata` but not `Asia/Calcutta`. The server rejects the unknown name and refuses the connection.

How We Fixed It: Set the client time zone to `Asia/Kolkata` in DBeaver (Window > Preferences > User Interface > Client timezone). Fallback: add `-Duser.timezone=Asia/Kolkata` to `dbeaver.ini`.

Other Option We Looked At: Patching the container so the server accepts the old name. Rejected: the change is lost whenever the container is recreated, and it hides a client-side problem.

How We Prevent This Later: The Spring Boot app is also Java and will hit the same error. Run it with `-Duser.timezone=Asia/Kolkata` (IntelliJ run configuration, and the same JVM option in Docker/CI). Store timestamps as `timestamptz` so the session time zone only affects display.

## BUG-001: Lost update on concurrent debits

Date Found: 05-12-26 (reproduced by hand in two DBeaver sessions, manual commit mode)
Environment: Postgres 16, default isolation (READ COMMITTED), no row locks

What Happened: Two ₹300 withdrawals were made on an account holding ₹500. Both went through, leaving ₹200 instead of rejecting the second one, so ₹300 went missing. They did not need to happen at the exact same instant: the steps below were seconds apart. What matters is the order: both sessions read the balance before either one wrote it.

Steps to Repeat:
1. `create table accounts(id int primary key, balance bigint); insert into accounts values (1, 50000);` then commit (₹500 in paise).
2. Session A: `select balance from accounts where id=1;` returns 50000.
3. Session B: `select balance from accounts where id=1;` returns 50000.
4. Session B: "app" computes 50000 - 30000, runs `update accounts set balance = 20000 where id=1;` and commits.
5. Session A: "app" also computes 50000 - 30000 from its stale read, runs `update accounts set balance = 20000 where id=1;` and commits.
6. `select balance from accounts where id=1;` returns 20000. Two debits of 30000 left 20000, not -10000 or a rejection: one debit was silently overwritten.

Why It Happened: The decision ("is there enough money, and what is the new balance?") was made in the application from a value read earlier. READ COMMITTED lets each statement see committed data but does not stop two transactions from reading the same row and then both writing. The second write replaced the first instead of building on it (read, read, write, write).

How We Fixed It: Lock the row when reading it: `select balance from accounts where id=1 for update;`
- Session A takes the lock and gets 50000.
- Session B's `select ... for update` blocks until A finishes.
- A updates to 20000 and commits, which releases the lock.
- B unblocks and now reads 20000, not 50000. Its check 20000 >= 30000 fails, so the second debit is correctly rejected and B rolls back.

Other Option We Looked At: A single conditional update: `update accounts set balance = balance - 30000 where id = 1 and balance >= 30000;` The first one updates 1 row; the second updates 0 rows, meaning insufficient funds. It is correct for a single balance and needs no explicit lock. Not chosen as the main design: a transfer must lock two accounts, write two ledger entries, an outbox row and an idempotency record in one transaction, and needs the current balances to validate. Explicit `FOR UPDATE` in ascending ID order covers all of that (see BUG-002). Kept as an ADR alternative.

Related Lesson: In manual-commit mode an error inside a transaction aborts it; Postgres rejects every later statement ("current transaction is aborted") until a rollback. The service layer must roll back on any exception.

How We Prevent This Later: Sprint 4 test runs many concurrent debits on one account and asserts no negative balance and money conserved. The Sprint 7 ablation removes `FOR UPDATE` to show the lost update returns.

## BUG-002: Deadlock on opposite-direction transfers

Date Found: 05-12-26 (reproduced by hand in two DBeaver sessions, then re-run with two psql sessions to capture the exact error)
Environment: Postgres 16, default isolation (READ COMMITTED), row locks via `SELECT ... FOR UPDATE`

What Happened: Transfer A (account 1 -> 2) and transfer B (account 2 -> 1) ran at the same time. Each locked its "from" account first. A then waited for account 2, which B held, and B waited for account 1, which A held. Neither could ever finish, so after about 1 second Postgres killed one of them.

Steps to Repeat:
1. Table with accounts 1 and 2, both 50000 paise, committed.
2. Session A: `begin; select * from accounts where id=1 for update;` (A holds lock on row 1)
3. Session B: `begin; select * from accounts where id=2 for update;` (B holds lock on row 2)
4. Session A: `select * from accounts where id=2 for update;` (A blocks, waiting for B)
5. Session B: `select * from accounts where id=1 for update;` (B blocks, waiting for A: a cycle)
6. After `deadlock_timeout` (1 s by default), one session fails; the other unblocks and can commit.

Actual Error (SQLSTATE 40P01):
```
ERROR:  deadlock detected
DETAIL:  Process 5300 waits for ShareLock on transaction 759; blocked by process 5302.
Process 5302 waits for ShareLock on transaction 758; blocked by process 5300.
HINT:  See server log for query details.
CONTEXT:  while locking tuple (0,2) in relation "dl_demo"
```
(The capture ran on a throwaway copy of the table named `dl_demo`.)

Why It Happened: Both transactions took the same two locks in opposite orders. Each held one lock and waited for the other's, so the waits formed a cycle. No timeout or retry inside the transaction can break a cycle; only aborting one side can. Postgres detects the cycle and aborts a victim.

How We Fixed It: Always lock accounts in ascending ID order, whichever way the money moves. A transfer 2 -> 1 still locks account 1 first. Then the second transfer simply waits for the first to commit, and a cycle cannot form because nobody ever holds a higher ID while waiting for a lower one. In code this is one statement:
`select * from accounts where id in (:from, :to) order by id for update;`

Other Option We Looked At: Catch SQLSTATE 40P01 and retry the whole transaction. Kept only as a safety net, not the main fix: it still wastes work, adds latency, and under heavy contention can keep failing. Ordered locking prevents the deadlock instead of recovering from it.

How We Prevent This Later: Sprint 4 test runs A -> B and B -> A transfers concurrently in many threads and asserts no 40P01 errors and that money is conserved. The ablation study in Sprint 7 removes the ordering to show the deadlock comes back.