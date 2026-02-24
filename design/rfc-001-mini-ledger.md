# RFC-001: Mini-Ledger

**Author:** Raphael Okere  **Status:** Draft  **Updated:** 2026-02-19

High-performance distributed financial ledger targeting 100k+ TPS at 99.999% availability. Out of scope: FX/multi-currency, regulatory reporting, KYC.

---

## Design Principles

- **Journal is source of truth.** Balances are a derived view; journal wins on any disagreement.
- **Idempotency everywhere.** Every write must be safe to retry.
- **Boring technology.** PostgreSQL over newer distributed SQL — known failure modes over novel ones.
- **Scale by sharding.** Partition accounts across independent PG instances; add shards to scale.

---

## Architecture

```
API Gateway (auth, rate-limit, TLS)
       │
Transaction Service (stateless Go — validation, idempotency, routing)
       ├── Shard 0: PG primary + 2 sync standbys  (accounts hash % N == 0)
       ├── Shard 1: PG primary + 2 sync standbys
       └── Shard N ...
       │
Async Workers (balance reconciliation, cross-shard recovery, event publishing)
```

Shard assignment: `shard = fnv32a(account_id) % num_shards`. Random UUIDs distribute uniformly — no consistent hashing needed.

---

## Transaction Engine

**Same-shard (common case):**
Lock source account row → check funds → insert DEBIT + CREDIT journal entries → update both balances → commit. Atomic, strongly consistent.

**Cross-shard (saga):**
1. Shard A: write DEBIT, set status `DEBIT_COMMITTED`
2. Shard B: write CREDIT, set status `COMMITTED`
3. Recovery worker: polls `DEBIT_COMMITTED` rows older than 5s → retries step 2 (idempotent) or writes reversal if step 1 was partial

Once `DEBIT_COMMITTED`, no rollback — credit completes or debit reverses. Funds are never lost; recipient sees a seconds-long delay only on the failure path.

2PC rejected: coordinator failure blocks all participants indefinitely. Saga is more operationally resilient (same pattern as Stripe).

---

## Data Model

```sql
-- Append-only source of truth. Never updated.
CREATE TABLE journal_entries (
    id BIGINT GENERATED ALWAYS AS IDENTITY, transaction_id UUID NOT NULL,
    account_id UUID NOT NULL, entry_type SMALLINT NOT NULL, -- 1=DEBIT 2=CREDIT
    amount BIGINT NOT NULL CHECK (amount > 0),              -- cents; no float rounding
    currency CHAR(3) NOT NULL, created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (account_id, id)  -- clusters history by account
);

CREATE TABLE account_balances (
    account_id UUID PRIMARY KEY, currency CHAR(3) NOT NULL,
    balance BIGINT NOT NULL DEFAULT 0 CHECK (balance >= 0), version BIGINT NOT NULL DEFAULT 0
);

CREATE TABLE transactions (
    id UUID PRIMARY KEY, idempotency_key VARCHAR(255) NOT NULL UNIQUE,
    status SMALLINT NOT NULL, -- 1=PENDING 2=DEBIT_COMMITTED 3=COMMITTED 4=REVERSED 5=FAILED
    source_account UUID NOT NULL, dest_account UUID NOT NULL,
    amount BIGINT NOT NULL CHECK (amount > 0), currency CHAR(3) NOT NULL,
    metadata JSONB, created_at TIMESTAMPTZ NOT NULL DEFAULT now(), settled_at TIMESTAMPTZ
);
CREATE INDEX idx_txn_inflight ON transactions (status) WHERE status IN (1, 2);

CREATE TABLE accounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(), owner_id UUID NOT NULL,
    account_type SMALLINT NOT NULL, -- 1=CHECKING 2=SAVINGS 3=INTERNAL
    currency CHAR(3) NOT NULL CHECK (currency ~ '^[A-Z]{3}$'),
    status SMALLINT NOT NULL DEFAULT 1 -- 1=ACTIVE 2=FROZEN 3=CLOSED
);
```

---

## API

REST/HTTPS externally; gRPC internally. All lists use cursor pagination.

```
POST  /v1/accounts                                   POST  /v1/transactions          (Idempotency-Key required)
GET   /v1/accounts/{id}/balance                      GET   /v1/transactions/{id}
PATCH /v1/accounts/{id}                              GET   /v1/accounts/{id}/transactions?cursor=&limit=
```

Errors: `{"error": {"code": "INSUFFICIENT_FUNDS", "message": "...", "request_id": "..."}}`.
Status codes: 400 bad request · 409 idempotency conflict · 422 business rule · 500 server fault.

---

## Scaling

~15–20k TPS per shard (PG on NVMe + PgBouncer, sync commit on). **8 shards → 120–160k TPS.**

2ms micro-batch window amortizes fsync across ~200 entries at 100k TPS (configurable to 0). History reads go to standbys; balance reads for pre-transfer checks always go to primary.

---

## Consistency & Availability

**Same-shard:** strong consistency via PG serializable isolation + synchronous WAL replication to both standbys.
**Cross-shard:** eventual (seconds in failure path); funds never lost.

**HA per shard (Patroni):** primary in AZ-A, standbys in AZ-B + AZ-C. Commit requires WAL ack from all three. Failover in ~15–30s via etcd. One node lost = zero data loss; two nodes lost = writes block (durability over availability).

**Availability is per-account.** A shard failure affects 1/N accounts; the rest are unaffected. On outage: return 503 `Retry-After: 30` — no in-memory queuing.

**Integrity checks:**
- *Nightly:* recompute balances from journal per account; diff against `account_balances` → alert on mismatch.
- *Hourly:* `SELECT SUM(CASE WHEN entry_type=2 THEN amount ELSE -amount END) FROM journal_entries` must equal 0.

---

## Security & Observability

**Security:** RS256 JWT auth; own-or-delegated account authz; mTLS between services; TLS 1.3 everywhere; dm-crypt at rest with HSM/KMS; token-bucket rate limiting per API key; immutable journal as audit trail.

**Metrics (Prometheus):** `ledger_transactions_total{status}`, `ledger_transaction_duration_seconds{type,quantile}`, `ledger_shard_replication_lag_seconds`, `ledger_recovery_debit_committed_transactions`.

**Alerts (page):** p99 latency > 200ms · error rate > 0.1% · replication lag > 500ms · PENDING age > 60s · double-entry net ≠ 0 (CRITICAL) · balance mismatch (CRITICAL).

**Tracing:** W3C TraceContext → OpenTelemetry → Jaeger. **Logs:** structured JSON; 90d hot / 7yr cold.

---

## Operations

App tier on Kubernetes (rolling deploys). PG on dedicated VMs managed by Patroni. Schema migrations always additive (`golang-migrate`). Backups: continuous WAL archiving + daily base backup (30d) + weekly logical dump (1yr). PITR RTO ~1h; standby promotion RTO ~30s.

**Key failure modes:** Transaction Service crash → LB routes around it, clients retry. Shard crash mid-write → rolls back, standby promoted, clients retry. Shard crash post-`DEBIT_COMMITTED` → recovery worker completes CREDIT after failover. Network partition → Patroni fences primary, promotes standby, no split-brain.

---

## Technology

**Go** — goroutine-per-shard connection pools; mature pgx/gRPC/OTel ecosystem; single static binary.
**PostgreSQL** — 30yr track record; CockroachDB/TiDB rejected (distributed tx latency); Cassandra rejected (lightweight transactions too weak for financial correctness).
**No MQ on hot path** — saga + recovery worker covers cross-shard async; Kafka used downstream only.
**Envoy** — API Gateway; xDS dynamic config; JWT via external auth filter.

---

## Future Work

- **Online resharding** — consistent hashing + virtual nodes to avoid offline migration
- **Per-account velocity controls** — daily spend limits via Redis + Lua counters
- **FX/multi-currency** — conversion accounts + external rate feed
- **Streaming balances** — WebSocket/SSE push from journal → Kafka pipeline
- **Multi-region active-active** — cross-region sync adds ~100ms+ per write; hard without consistency compromises

---

*Full schema: `/design/schema.sql` · Diagrams: `/design/diagrams/`*
