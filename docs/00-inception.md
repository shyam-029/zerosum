# Zerosum: inception

Status: v1, Sprint 0 (3–6 Dec 2026)

## 1. Problem statement

Many products hold money on behalf of their users: wallets, gig-worker earnings, prepaid credits, in-app currency. Each of them needs an internal ledger that answers "who has how much, and why" correctly.

Getting this wrong is easy and expensive. The failures are not exotic; they appear as soon as there is real concurrency:

- **Lost updates:** two debits read the same balance and both succeed, so money disappears (reproduced as BUG-001).
- **Deadlocks:** transfers in opposite directions block each other until one is killed (BUG-002).
- **Double charges:** a client times out, retries, and the same payment is applied twice.
- **Lost or duplicated events:** the money moves but the "payment done" message is lost in a crash, or delivered twice.

Zerosum is a multi-tenant wallet and ledger service that businesses call through an API to hold and move their users' money, where every one of these failures is prevented by design and **proven by a test**.

## 2. Vision

> For businesses that hold money for their users, Zerosum is a ledger API that never loses, creates or double-posts money, even under concurrent requests, retries and crashes. Unlike a balance column updated in place, every movement is a pair of ledger entries that sum to zero, and every guarantee is backed by an automated test.

The name comes from the core invariant: the entries of every transfer sum to zero.

## 3. Users and stakeholders

| Who | What they need |
|---|---|
| **Tenant (business)**, e.g. a food-delivery or college-fest app | Create wallets for its users, move money between them, read balances and history through an API |
| **Tenant's end user** (indirect) | Never charged twice, never loses money; does not call Zerosum directly |
| **Auditor / operator** | Rebuild any balance from the ledger and detect drift |
| **Downstream services** (notifications, audit, analytics) | Receive every transfer event, without missing or duplicating side effects |
| **Developer (me)** | A system I can explain line by line and defend in interviews |

## 4. Scope

### In scope
- Tenants and accounts (wallets) within a tenant
- Transfers between two accounts of the same tenant, with idempotency keys
- Double-entry ledger, balances, transfer history
- Reconciliation: rebuild balances from the ledger and report drift
- Transfer events through a transactional outbox to Kafka, with an idempotent consumer, retries and a dead-letter topic
- Test suites proving the guarantees: invariants, race hunter, ablation, crash points, chaos, load
- Optional: per-tenant API keys, Postgres row-level security, signed webhooks

### Out of scope
- Moving real money between banks (UPI, cards, NPCI rails); Zerosum is the internal books, not a payment gateway
- Multi-currency and FX
- Transfers across tenants
- Multi-region deployment and sharding (discussed in the design doc, not built)
- KYC, compliance and regulatory reporting
- A user-facing UI

## 5. Feasibility

### Technical
- **Stack:** Java 21, Spring Boot 3, PostgreSQL 16, Flyway, Testcontainers, Kafka (KRaft, single node), k6. All free and well documented.
- **Hardware:** laptop with an i5-13420H and 16 GB RAM. Docker is capped at 8 GB (`.wslconfig`); two JVMs at 512 MB heap each plus Postgres and Kafka fit inside that.
- **Proven so far:** Postgres runs in Docker and the two core concurrency bugs were reproduced by hand (BUG-001, BUG-002), so the locking approach is understood before any code is written.
- **Main technical risk:** learning Spring and `@Transactional` behaviour. Mitigation: tripwire on 20 Dec (see section 8).

### Time
- 3 Dec 2026 – 28 Feb 2027, 13 weeks at about 8 h/week, roughly 105 h, kept separate from DSA practice.
- Exam weeks (CAT/FAT) become buffer weeks at half the hours. <!-- TODO: add the actual exam dates -->

### Cost
- ₹0. Local Docker for everything. Optional free tiers only: Neon (Postgres) and Render or Koyeb (app) for a live API link; GitHub Actions on a public repo.

### Operational
- One command (`docker compose up`) must start the whole system, so anyone reviewing the repo can run it.

## 6. Assumptions and constraints

- Single Postgres primary; scale is laptop-sized (see the estimate in `01-srs.md`).
- Money is stored as integer paise (`BIGINT`); no floating point anywhere.
- Default isolation is READ COMMITTED; correctness comes from explicit row locks in ascending ID order.
- Integration tests run against real Postgres via Testcontainers, never H2, because locking behaviour differs.
- I hand-write `TransferService`, the idempotency check, the outbox relay and the consumer dedupe. Config, DTOs and test scaffolding may be generated, but anything I cannot explain line by line gets rewritten or deleted.

## 7. Success criteria

The project is done when:
- CI is green and `docker compose up` runs the whole system.
- Invariant suite and race hunter pass: money conserved, no negative balances, 0 duplicates.
- Crash-point verifier and chaos script show 0 lost or duplicated events.
- README has a results table with numbers I measured (throughput, p95 latency, locking benchmark, ablation), with hardware stated.
- ADRs exist for every major decision, including what was rejected, and BUGS.md records the real bugs found.
- I can rewrite `TransferService` from memory and answer the defence question bank aloud.

## 8. Milestones

| Date | Milestone |
|---|---|
| 3–6 Dec | Sprint 0: setup, hand-run experiments, inception, SRS, risks, backlog |
| 7 Dec | Sprint 1 starts: Spring Boot skeleton |
| 20 Dec | **Tripwire:** if Spring Boot is not working, switch to FastAPI and keep the same design |
| 17 Jan | **v0.1 checkpoint**, résumé-ready (core ledger, idempotency, proof suites, CI) |
| 31 Jan | If v0.1 is not done, skip Kafka entirely |
| 28 Feb | v1.0 (outbox, Kafka, crash and chaos proofs, demo video) |

## 9. Top risks

Full register in `05-risks.md`.

| Risk | Mitigation |
|---|---|
| Java/Spring learning curve eats weeks | 20 Dec tripwire, FastAPI fallback |
| Exams squeeze hours | Exam weeks are buffer weeks |
| Code I cannot defend | Hand-write rule; explain-or-delete |
| Scope creep | Fixed cut order; checkpoint before Kafka |

## 10. Glossary

| Term | Meaning here |
|---|---|
| Tenant | A business using Zerosum; owns accounts and API keys |
| Account | A wallet holding a balance for one of the tenant's users |
| Transfer | Movement of an amount between two accounts of one tenant |
| Ledger entry | One signed line (debit or credit) of a transfer; a transfer has two that sum to zero |
| Paise | 1/100 of a rupee; all amounts are stored as integer paise |
| Idempotency key | Client-supplied ID that makes a retried request return the original result instead of running again |
| Outbox | Table written in the same transaction as the transfer, holding events to publish |
| DLT | Dead-letter topic: where messages go after retries are exhausted |
