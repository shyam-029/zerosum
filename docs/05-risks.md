# Zerosum: risk register

Status: v1, Sprint 0. Reviewed every Sunday in the sprint review; update status and add a line to the review log.

**Scoring:** Likelihood (L) and Impact (I) are each 1 (low) to 3 (high). Score = L × I. Score 6–9 = act now, 3–4 = watch, 1–2 = accept.

## 1. Register

| ID | Risk | Cat. | L | I | Score | Early warning | Mitigation (now) | Contingency (if it happens) | Status |
|---|---|---|---|---|---|---|---|---|---|
| R-1 | Java/Spring learning curve eats weeks | Technical | 3 | 3 | 9 | Sprint 1 "done when" not met by 13 Dec | Spring Academy course first half in Sprint 0; read IoC and `@Transactional` docs in Sprint 2 | **Tripwire 20 Dec:** if `docker compose up` + curl does not create and read an account, switch to FastAPI and keep the same design | Open |
| R-2 | Exams (CAT/FAT) squeeze hours | Schedule | 3 | 2 | 6 | Exam timetable published; two sprints in a row under 6 h | Mark exam weeks as buffer weeks at half the hours (dates in `00-inception.md`) | Apply the cut order (section 2) | Open |
| R-3 | Code I cannot defend in an interview | Quality | 2 | 3 | 6 | I cannot explain a block line by line in the Sunday review | Hand-write `TransferService`, idempotency check, outbox relay, consumer dedupe; explain-or-delete rule; defence drill in Sprint 12 | Rewrite the block from scratch; book a mock defence | Open |
| R-4 | Scope creep (extra features before v0.1) | Scope | 2 | 3 | 6 | Work on anything after Sprint 6 before 17 Jan | Checkpoint v0.1 before Kafka; MoSCoW labels on every story | If v0.1 slips past 31 Jan, skip Kafka entirely | Open |
| R-5 | v0.1 checkpoint (17 Jan) slips | Schedule | 2 | 3 | 6 | Sprint 4 or 5 goal missed | Weekly sprint log; keep sprints small | Drop Kafka (R-4 contingency); v0.1 alone is résumé-ready | Open |
| R-6 | Concurrency tests are flaky (pass sometimes) | Technical | 2 | 3 | 6 | A test fails then passes on rerun | Race hunter prints its seed; every failure must replay from the seed | Log as a bug in `BUGS.md`; never "fix" by retrying the test | Open |
| R-7 | Testcontainers or Docker problems on Windows/WSL2 | Environment | 2 | 2 | 4 | Tests cannot start containers; Docker Desktop not running | Docker Desktop on WSL2 already working; start it before running tests | Run tests with Docker started manually; check Testcontainers' Windows troubleshooting | Open |
| R-8 | Kafka + 2 JVMs + Postgres too heavy for the laptop | Environment | 1 | 2 | 2 | Swap use, test timeouts, laptop unusable during runs | Docker capped at 8 GB (`.wslconfig`); each JVM `-Xmx512m` (NFR-32) | Run consumer only for event tests; reduce Kafka heap | Open |
| R-9 | Overfitting the design to the demo (over-engineering) | Quality | 2 | 2 | 4 | Adding components the SRS does not require | Every component needs an FR/NFR ID or an ADR | Remove it; note the rejected idea in an ADR | Open |
| R-10 | Measured numbers are misleading (wrong hardware, warm-up, contention) | Quality | 2 | 2 | 4 | Results vary a lot between runs | State hardware, run warm-up, repeat 3 times, report spread | Re-measure; report honestly with caveats | Open |
| R-11 | Work lost (disk failure, accidental delete) | Environment | 1 | 3 | 3 | Unpushed commits older than a day | Push at the end of every session; repo is on GitHub | Re-clone from GitHub | Open |
| R-12 | Placement season or other commitments start early | Schedule | 2 | 2 | 4 | Placement dates announced before Feb | v0.1 is already résumé-ready on 17 Jan | Stop after v0.1; finish v1.0 later | Open |
| R-13 | Client time zone breaks JDBC connections (`Asia/Calcutta`) | Environment | 3 | 1 | 3 | `FATAL: invalid value for parameter "TimeZone"` | Fixed in DBeaver; app runs with `-Duser.timezone=Asia/Kolkata` (C-6) | See BUG-000 | **Mitigated** |
| R-14 | Aborted transaction or open DBeaver session blocks schema changes | Environment | 2 | 1 | 2 | `current transaction is aborted`; migrations hang | Roll back after any error; close DBeaver transactions before running Flyway | Find the session with `pg_stat_activity` and roll it back | Open |
| R-15 | Free hosting tiers change or disappear (optional deploy) | External | 2 | 1 | 2 | Provider changes limits | Deploy is optional and last in the cut order | Skip deploy; demo video instead | Open |

## 2. Cut order (if behind)

1. B2B features (FR-50 to FR-52)
2. Optional deploy
3. Retry topics (keep the DLT)
4. Consumer app
5. Kafka entirely: ship v0.1

**Never cut:** invariant suite, race hunter, idempotency, ADRs, defence week.

## 3. Review log

| Date | Sprint | Changes |
|---|---|---|
| 2026-12-05 | 0 | Register created. R-13 mitigated (BUG-000). R-14 added after the aborted-transaction issue during the Day 2 experiment. |
