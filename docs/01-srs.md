# Zerosum: software requirements specification (SRS)

Status: v1, Sprint 0. Structure loosely follows ISO/IEC/IEEE 29148.
Related: `00-inception.md` (problem, scope, glossary), `05-risks.md`, `04-rtm.md` (requirement to test, from Sprint 6).

## 1. Introduction

### 1.1 Purpose
This document states what Zerosum must do and how well it must do it, in testable terms. Every requirement has an ID so it can be traced to a test in the RTM.

### 1.2 Scope
Zerosum is a multi-tenant wallet and double-entry ledger service exposed as an HTTP API. It holds and moves money between accounts of the same tenant and publishes an event for every completed transfer. It does not move real money between banks. Full in-scope and out-of-scope lists are in `00-inception.md`, section 4.

### 1.3 Definitions
See the glossary in `00-inception.md`, section 10. In this document:
- **MUST** = required for the release named; **SHOULD** = expected but cuttable; **MAY** = optional.
- **v0.1** = checkpoint on 17 Jan 2027; **v1.0** = release on 28 Feb 2027.
- Amounts are integer **paise** (₹1 = 100 paise).

## 2. Overall description

### 2.1 Product perspective
A backend service: tenants' backends call the API; Zerosum stores state in PostgreSQL; transfer events flow through a transactional outbox to Kafka, where a separate consumer app performs side effects (audit, notifications).

### 2.2 User classes
| Class | Access |
|---|---|
| Tenant backend | API with its own API key; sees only its own data |
| Operator / auditor | Reconciliation and health endpoints |
| Downstream consumer | Reads transfer events from Kafka |

### 2.3 Operating environment
Java 21, Spring Boot 3, PostgreSQL 16, Kafka (KRaft, single node), Docker Compose. Development and measurement hardware: laptop, Intel i5-13420H, 16 GB RAM, Docker capped at 8 GB.

### 2.4 Constraints
- C-1: Money is stored as `BIGINT` paise. No floating point for amounts anywhere.
- C-2: Integration tests use real PostgreSQL via Testcontainers, not an in-memory database.
- C-3: Schema changes only through Flyway migrations; an applied migration is never edited.
- C-4: The whole system starts with one command: `docker compose up`.
- C-5: ₹0 cost; free tools and free tiers only.
- C-6: Client JVMs run with `-Duser.timezone=Asia/Kolkata` (see BUG-000).

### 2.5 Assumptions
- A-1: One PostgreSQL primary is enough for the target load (section 5).
- A-2: Transfers are only between accounts of the same tenant.
- A-3: Single currency (INR).

## 3. Functional requirements

### 3.1 Tenants and accounts
| ID | Requirement | Priority | Release |
|---|---|---|---|
| FR-1 | The system MUST create a tenant and return its ID. | Must | v0.1 |
| FR-2 | The system MUST create an account for a tenant with a zero balance and return its ID. | Must | v0.1 |
| FR-3 | The system MUST return an account's current balance and metadata by ID. | Must | v0.1 |
| FR-4 | The system MUST reject requests for an account that does not exist or belongs to another tenant, with 404. | Must | v0.1 |
| FR-5 | The system SHOULD support funding an account (a credit from a tenant-level source account) so balances can be non-zero without direct database edits. | Should | v0.1 |

### 3.2 Transfers
| ID | Requirement | Priority | Release |
|---|---|---|---|
| FR-10 | The system MUST transfer a positive amount between two different accounts of the same tenant in a single database transaction. | Must | v0.1 |
| FR-11 | Each transfer MUST create exactly two ledger entries, a debit and a credit, that sum to zero. | Must | v0.1 |
| FR-12 | The system MUST reject a transfer that would make the source balance negative, with 422 and no ledger change. | Must | v0.1 |
| FR-13 | The system MUST reject an amount ≤ 0 or a transfer to the same account, with 400. | Must | v0.1 |
| FR-14 | Concurrent transfers on the same account MUST NOT lose updates (see BUG-001). | Must | v0.1 |
| FR-15 | Concurrent transfers in opposite directions MUST NOT deadlock (see BUG-002). | Must | v0.1 |
| FR-16 | The system MUST return a transfer by ID, and list an account's ledger entries in time order, paginated. | Must | v0.1 |

### 3.3 Idempotency
| ID | Requirement | Priority | Release |
|---|---|---|---|
| FR-20 | `POST /transfers` MUST require an `Idempotency-Key` header. | Must | v0.1 |
| FR-21 | A repeated request with the same key and same body MUST return the original response without creating a new transfer. | Must | v0.1 |
| FR-22 | A repeated request with the same key and a different body MUST be rejected with 422. | Must | v0.1 |
| FR-23 | Idempotency keys MUST be scoped per tenant. | Must | v0.1 |

### 3.4 Reconciliation
| ID | Requirement | Priority | Release |
|---|---|---|---|
| FR-30 | `GET /reconcile` MUST rebuild every account's balance from its ledger entries and report any account whose stored balance differs (drift). | Must | v0.1 |
| FR-31 | Reconciliation MUST report the total of all ledger entries, which must be 0. | Must | v0.1 |

### 3.5 Events
| ID | Requirement | Priority | Release |
|---|---|---|---|
| FR-40 | Every committed transfer MUST produce a `TransferCompleted` event, written to an outbox table in the same transaction. | Must | v1.0 |
| FR-41 | A relay MUST publish outbox events to Kafka, keyed by account ID, and mark them sent. | Must | v1.0 |
| FR-42 | The consumer MUST perform each event's side effect at most once, even if the event is delivered more than once. | Must | v1.0 |
| FR-43 | Events that keep failing MUST go to a dead-letter topic after a bounded number of retries with backoff, and MUST be replayable. | Should | v1.0 |

### 3.6 Multi-tenancy and security (optional B2B)
| ID | Requirement | Priority | Release |
|---|---|---|---|
| FR-50 | Each tenant MAY authenticate with its own API key. | Could | v1.0 |
| FR-51 | Row-level security MAY enforce tenant isolation in the database as well as the application. | Could | v1.0 |
| FR-52 | Tenants MAY receive signed webhooks for completed transfers. | Could | v1.0 |

### 3.7 API summary
| Method and path | Purpose | Requirements |
|---|---|---|
| `POST /tenants` | Create tenant | FR-1 |
| `POST /accounts` | Create account | FR-2 |
| `GET /accounts/{id}` | Balance and metadata | FR-3, FR-4 |
| `GET /accounts/{id}/entries` | Ledger history | FR-16 |
| `POST /transfers` (with `Idempotency-Key`) | Transfer | FR-10 – FR-15, FR-20 – FR-23 |
| `GET /transfers/{id}` | Read a transfer | FR-16 |
| `GET /reconcile` | Rebuild balances, report drift | FR-30, FR-31 |
| `GET /actuator/health`, `/actuator/metrics` | Operations | NFR-30 |

Errors use one JSON shape with a stable code, a message and the request ID.

### 3.8 Example acceptance criteria
- **FR-10/11:** Given account A has 50000 and B has 0, when I transfer 20000 from A to B, then A is 30000, B is 20000, and two entries exist for the transfer, −20000 and +20000.
- **FR-12:** Given A has 10000, when I transfer 20000 from A, then I get 422 and no entries or balance changes exist.
- **FR-21:** Given a transfer succeeded with key K, when the same request is sent again with K, then the same response body is returned and only one transfer exists.
- **FR-22:** Given key K was used for 20000, when K is sent with 30000, then I get 422.
- **FR-42:** Given the whole topic is replayed, when the consumer finishes, then each event's side effect exists exactly once.

## 4. Non-functional requirements

### 4.1 Correctness (the core of the project)
| ID | Requirement | Verified by |
|---|---|---|
| NFR-1 | Money is conserved: the sum of all ledger entries is always 0. | Invariant suite |
| NFR-2 | No balance is ever negative (also enforced by a `CHECK` constraint). | Invariant suite, ablation |
| NFR-3 | Every stored balance equals the sum of that account's ledger entries. | Invariant suite, `/reconcile` |
| NFR-4 | 0 duplicate transfers under concurrent requests and retries. | Race hunter, idempotency tests |
| NFR-5 | Invariants hold for at least 50 threads × 200 random transfers across 20 accounts, and for every race-hunter seed run. | Invariant suite, race hunter |

### 4.2 Reliability
| ID | Requirement | Verified by |
|---|---|---|
| NFR-10 | 0 lost events after a crash of the app, relay or consumer at any transaction boundary. | Crash-point verifier |
| NFR-11 | 0 duplicated side effects when events are redelivered or the topic is replayed. | Replay test |
| NFR-12 | With Kafka stopped for 60 s under load, after recovery: outbox rows = published = consumed. | `chaos.sh` |
| NFR-13 | A transaction that fails for any reason MUST leave no partial changes. | Integration tests |

### 4.3 Performance
| ID | Requirement | Verified by |
|---|---|---|
| NFR-20 | p95 transfer latency < **[target, e.g. 100] ms** at **[N, e.g. 500] transfers/s** on the hardware in 2.3. Targets are set from the first measurement in Sprint 6 and stated with the hardware. | k6 load test |
| NFR-21 | Throughput and p95 are reported for low and high contention (many accounts vs a few hot accounts). | k6, locking benchmark |

### 4.4 Security
| ID | Requirement | Verified by |
|---|---|---|
| NFR-25 | A tenant cannot read or modify another tenant's data. | Tenant isolation test |
| NFR-26 | No secrets are committed to the repository. | Review, `.gitignore` |

### 4.5 Operability and maintainability
| ID | Requirement | Verified by |
|---|---|---|
| NFR-30 | Health and metrics are exposed: transfers/s, p95, outbox lag, DLT size, reconcile drift. | Actuator endpoints |
| NFR-31 | CI builds, runs all tests and checks formatting (Google Java Style via Spotless) on every push. | GitHub Actions |
| NFR-32 | Each JVM runs with at most 512 MB heap so the full stack fits in 8 GB. | Compose config |
| NFR-33 | Every major design decision has an ADR, including rejected options. | `docs/adr/` |

## 5. Capacity estimate

All inputs are assumptions for a plausible small-to-medium tenant base; they size the design, not a real customer.

```
Tenants x wallets       50 x 100,000          = 5,000,000 accounts
Active per day          10%                   =   500,000 wallets
Transfers per active    2 per day             = 1,000,000 transfers/day
Average TPS             1,000,000 / 86,400    = ~12 TPS
Peak TPS                payments are spiky, use 10x average = ~120 TPS

Rows per transfer: 1 transfer + 2 ledger entries + 1 outbox + 1 idempotency key = 5
Size per transfer: ~1 KB including indexes (estimate)
Storage growth:    1,000,000 x 1 KB = ~1 GB/day = ~365 GB/year
```

**Conclusion:** a single, well-indexed PostgreSQL primary handles this comfortably. The laptop load-test target (NFR-20) is set well above the 120 TPS peak. Read replicas and sharding by `tenant_id` are discussed in `02-design.md` but not built.

## 6. Verification approach
Detailed in `03-test-plan.md` (Sprint 3). In summary: unit tests for rules; Testcontainers integration tests for every FR; invariant suite and race hunter for NFR-1 to NFR-5; ablation to show each safeguard is needed; crash-point verifier and chaos script for NFR-10 to NFR-12; k6 for NFR-20 and NFR-21. The RTM (`04-rtm.md`) maps every ID above to at least one test.

## 7. Change log
| Version | Date | Change |
|---|---|---|
| v1 | 2026-12-05 | First version (Sprint 0) |
