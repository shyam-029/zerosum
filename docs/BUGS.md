## BUG-001: Lost update on concurrent debits

Date Found: 05-12-26 (Tested manually using two open database windows in DBeaver)
What Happened: Two ₹300 withdrawals ran at the exact same time on an account with ₹500. Both went through, leaving ₹200 instead of blocking the second one—meaning ₹300 went missing.
Steps to Repeat: <paste your exact steps and results from Part 1>
Why It Happened: <explain the cause in simple words, e.g., both requests read the ₹500 balance at the same time before either could update it>
How We Fixed It: <paste Part 2 steps and what happened when the second request had to wait>
Other Option We Looked At: <describe the Part 3 conditional update and why you chose or skipped it>
How We Prevent This Later: Automated test for simultaneous withdrawals coming in Sprint 4.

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