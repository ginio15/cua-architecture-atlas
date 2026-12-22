# 03 — Observation-Bound Safety, OCC & Production CUA Threat Models

## The Core Insight of NVIDIA NOCA (`NVIDIA/NOCA`)

In **NVIDIA Open Computer Agent (`NVIDIA/NOCA`)**, safety is enforced **outside the LLM** through two structural invariants:

1. **Decoupling Proposal from Authority:** The generative agent runs inside an isolated `OpenShell` sandbox with strict file/process/network boundaries. It holds **zero direct OS input privileges**—it only emits structured *action proposals* to target-side HTTPS controllers (Computer AX/Vision controller, Browser CDP controller, Shell controller).
2. **Observation-Bound Optimistic Concurrency Control (OCC):**
   - Every captured observation receives an immutable identity (`obs_id`) and structural state hash.
   - Every proposed action MUST carry the `bound_obs_id` it was planned against.
   - Before executing, the target controller verifies that the live UI state has not drifted materially since `bound_obs_id`. If drift occurred, the controller rejects the proposal deterministically and instructs the agent to re-observe.

```mermaid
stateDiagram-v2
    [*] --> LiveObservation: Ingest Frame (obs_id + SHA-256 digest)
    LiveObservation --> PreemptionCheck: ProposedAction(bound_obs_id)
    PreemptionCheck --> Yielded: Double-Esc / Mouse Velocity / Voice Barge-In
    PreemptionCheck --> PolicyFirewall: No Human Interrupt
    PolicyFirewall --> Blocked: Blocked App (Keychain/1Password) or Untrusted Origin
    PolicyFirewall --> OCCValidation: App & Origin Allowed
    OCCValidation --> Blocked: Stale obs_id / Window Drift / >16px Layout Shift
    OCCValidation --> RiskGate: Target Anchored & Fresh
    RiskGate --> GuidanceHUD: Destructive Intent or Low Confidence
    RiskGate --> Executed: Safe & High Confidence
```

---

## Top 6 Production CUA Failure Modes & Deterministic Mitigations

| # | Failure Mode | Real-World Trigger | Deterministic Mitigation |
|---|---|---|---|
| 1 | **Async Layout-Shift Misclick** | A notification banner or toast shifts a button down by 70px during the 150ms model round-trip, placing *"Delete"* under the old coordinates of *"Save"*. | Track per-element `center_distance` between `bound_obs_id` and `live_obs_id`; block whenever displacement exceeds budget (`BLOCKED_ELEMENT_DISPLACED`). |
| 2 | **Window / Focus Stealing** | Slack notification, OS update dialog, or terminal steals focus right before a `type` or `Enter` action fires. | Diff `(app_name, window_title, url_origin)` between bound and live frames (`BLOCKED_WINDOW_FOCUS_DRIFT`). |
| 3 | **Credential & Password Manager Exposure** | Agent navigates into Keychain Access, 1Password, Bitwarden, or passes secrets in CLI argv. | Hard `blocked_apps` firewall (`BLOCKED_APP_POLICY`), `allowed_origins` allowlist (`BLOCKED_ORIGIN_POLICY`), and `--stdin` secret piping. |
| 4 | **Speculative Burst Cascade** | Streaming model emits `[click("Staging"), type("prod"), keypress("Enter")]`; click #1 fails, yet keystrokes #2 and #3 still execute in the wrong window. | Fail-fast speculative barrier cancels all remaining queued actions in the burst (`ABORTED_SPECULATIVE_TAIL`). |
| 5 | **Indirect Prompt Injection on Screen** | Malicious webpage text tells the VLM to click "Wire Funds" or run `rm -rf`. | Policy-layer destructive keyword detection + mandatory AX anchoring (`BLOCKED_DESTRUCTIVE_UNANCHORED`) + automatic downgrade to **Guidance Mode** human confirmation. |
| 6 | **Human-Agent Cursor Tug-of-War** | User grabs the mouse or hits `Esc` while the agent continues clicking. | Sub-5µs host preemption interlock (`PREEMPTED_HUMAN_CURSOR`, `PREEMPTED_ESCAPE_CHORD`, `PREEMPTED_VOICE_BARGE_IN`). |

---

## Auditable Trajectory Replay (`TraceLedger`)

Production computer-use systems—especially in regulated finance, healthcare, and enterprise IT—require verifiable audit trails. By chaining every `(frame_state_digest, proposed_action, gate_decision)` tuple with SHA-256 (`prev_hash -> entry_hash`), teams can:
- Detect tampering in post-incident forensics.
- Replay historical failure traces deterministically in GitHub Actions CI whenever policy thresholds or grounding models change (as implemented in [`skygate.trace.TraceLedger`](https://github.com/ginio15/skygate/blob/main/src/skygate/trace.py)).
