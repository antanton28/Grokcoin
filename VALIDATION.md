# GrokChain: validation baseline

Status: experimental; not approved for real funds or mainnet. Existing source snapshots are preserved.

## Evidence from main

- Root contains multiple Rust snapshots and dependency fragments, but no Cargo.toml or Cargo.lock. A reproducible build is not established.
- README.md describes 640 shards and Argon2d; Combined code uses 1000 shards; Important read me describes Blake3. Select a canonical implementation before combining features.
- Combined code estimates throughput from block count times maximum block capacity, rather than actual finalized transactions. Do not publish this as measured TPS.
- Grok update uses a shared mutex across shard workers. Parallel scalability is not established.
- grokchain_sim.rs is an initialization-only simulator, not a complete network node.

## Acceptance gates

1. Select one canonical source snapshot, establish pinned dependencies and a reproducible build; preserve legacy files.
2. Verify deterministic ledger transitions, conservation of supply, transaction authorization, atomic state changes and restart consistency using synthetic balances only.
3. Verify agreement and recovery across three isolated nodes with synthetic transactions; no real funds or public deployment.
4. Measure unique successfully finalized transactions divided by elapsed wall-clock seconds, excluding rejected and duplicate transactions. Report hardware, node count, transaction size, latency percentiles, CPU, RAM, disk and network usage. Separate local execution from distributed finality.
5. Independently review consensus and wallet security before any public testnet. Mainnet requires a separate approval and legal review.

## Claims policy

1M/1.54M TPS, 10M TPS projections, 1 GB RAM and 0.5 Mbps full-node operation are unverified targets, not release guarantees. Mining income is not guaranteed. At 100 bytes per transaction, 1M TPS represents 800 Mbps of raw aggregate payload before overhead; per-node bandwidth depends on shard assignment and replication.

## Validation status

Static inspection only, 2026-12-24. No compilation, benchmark, security audit or network deployment performed. No source behavior changed.
