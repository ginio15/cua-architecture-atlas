# 05 — Transactional MicroVM Checkpoint & Rollback with `@vercel/sandbox`

## Why MicroVM Isolation Changes Computer-Use Safety

When a Computer-Use Agent runs directly on a developer's host laptop, destructive mutations (deleting files, revoking credentials, running broken migrations) are irreversible. Running the browser/desktop loop inside an isolated Firecracker microVM via **`@vercel/sandbox`** (`vercel/sandbox`) unlocks **transactional execution**:

```mermaid
sequenceDiagram
    participant Agent as CUA Planner (OpenAI / UI-TARS)
    participant Orch as SkySandboxOrchestrator
    participant VM1 as Firecracker VM #1
    participant VM2 as Firecracker VM #2 (Resumed)

    Agent->>Orch: Propose risky action (click "@s8f3k2p9:e4" Delete / rm config.json)
    Orch->>VM1: sandbox.snapshot({ expiration: "7d" })
    VM1-->>Orch: snapshotId = "snap_0001" (VM #1 stops per @vercel/sandbox contract)
    Orch->>VM2: Sandbox.create({ source: { type: "snapshot", snapshotId: "snap_0001" } })
    Orch->>VM2: Execute guarded command inside VM #2
    alt Post-check fails or user cancels
        Orch->>VM2: stop() + Sandbox.create({ source: "snap_0001" }) -> Clean state restored!
    end
```

---

## Key `@vercel/sandbox` Lifecycle & `agent-desktop` v2.7 Contracts

1. **Snapshot-Stops-Session Semantics:** Calling `await sandbox.snapshot({ expiration: "7d" })` snapshots the microVM filesystem and stops the running session. A transactional orchestrator must immediately mint a resumed microVM via `Sandbox.create({ source: { type: "snapshot", snapshotId } })` and record `snapshotId` in a SHA-256 hash-chained `CheckpointRecord` ledger.
2. **`vercel-labs/agent-desktop` v2.7 Recursive `RefMap` & Retry Semantics:**
   - Every `snapshot` envelope returns a recursive `data.tree` where each interactive node has an ETag-scoped `ref_id` (`@s8f3k2p9:e8`) and explicit `available_actions` (`["Click", "Focus"]`).
   - Every error envelope declares deterministic delivery semantics:
     - `{ delivery: "not_delivered", retry: "safe" }` for `STALE_REF` / `INVALID_ARGS` (safe to re-snapshot and retry automatically).
     - `{ delivery: "delivered_unverified", retry: "unsafe" }` after dispatching input (never blindly retry without inspecting live state!).
3. **Reference Implementation:** See [`ginio15/skysandbox`](https://github.com/ginio15/skysandbox) for a zero-dependency TypeScript implementation pairing `@vercel/sandbox` checkpoint-rollback with `agent-desktop` v2.7 validation and OpenAI Responses `computer_call` pixel-to-`@ref` promotion.
