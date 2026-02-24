# Mini-Ledger

A design for a high-performance, distributed financial ledger. This repository contains the architectural RFC; there is no application code.

## What this is

A thin double-entry ledger designed to handle 100,000+ transactions per second with five-nines availability. The design targets the core write path — the journal, the balance engine, and the transaction protocol — without trying to own adjacent concerns like fraud detection, FX conversion, or identity.

## Design approach

The central idea is simple: **the journal is the only truth.** Every balance change is an immutable append to a double-entry journal. Account balances are a derived cache. If they ever disagree, the journal wins.

Scalability comes from partitioning accounts across independent PostgreSQL shards. There's no distributed transaction protocol on the hot path — same-shard transfers are a single PostgreSQL transaction, and cross-shard transfers use a saga pattern with a recovery worker for completion.

The technology choices are deliberately conservative: Go, PostgreSQL, Patroni, Envoy. The failure modes of these systems are known. I'd rather operate known complexity than discover the edge cases of a newer distributed database in production.

## Key decisions

- **PostgreSQL over NewSQL** — battle-tested ACID guarantees, known failure modes, mature operational tooling
- **Append-only journal, not mutable balance rows** — correctness, auditability, and the ability to reconstruct state at any point in time
- **Saga pattern over 2PC for cross-shard transfers** — avoids coordinator as single point of failure; visible-but-recoverable over invisible-but-blocking
- **BIGINT for money** — integer arithmetic, no rounding errors, store amounts in smallest currency unit (cents)
- **Idempotency keys required on all writes** — safe retries without double-processing

## Repository layout

```
design/
  rfc-001-mini-ledger.md   — Full architectural RFC (start here)
```

## How to read the RFC

If you're short on time, the sections that represent the most deliberate thinking are:

1. **Section 4 (The Transaction Engine)** — the hot path and cross-shard protocol
2. **Section 7 (Scaling to 100k+ TPS)** — concrete math, not hand-waving
3. **Section 8 (Consistency and Correctness)** — what the guarantees actually are
4. **Section 13 (Failure Scenarios)** — specific failures and specific responses
5. **Section 15 (What I'd Tackle Next)** — honest about what's missing

The other sections are thorough but less novel — data model, API design, security, observability are important but follow patterns that will be familiar if you've operated production services before.
