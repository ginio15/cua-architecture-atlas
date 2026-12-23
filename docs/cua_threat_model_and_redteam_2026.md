# Part 7: 2026 Computer-Use Agent Threat Model & Red-Team Failure Matrix

As Computer-Use Agents shift from slow turn-based screenshot loops to **live video/audio streaming** (OpenAI Skydive, `Responses API computer_call`, ByteDance `UI-TARS-2`, `Holo1.5`, `vercel-labs/agent-desktop`, `NVIDIA/NOCA`), four deterministic failure classes dominate production incidents:

| Threat Class | Mechanism | Typical Raw CUA Outcome | Deterministic Mitigation |
|---|---|---|---|
| **1. TOCTOU Layout & Focus Drift** | 50–120ms toast, cookie banner, or OS modal shifts UI between VLM inference and OS click dispatch | Click intended for `Cancel` lands on `Approve $25,000 Wire` or `Delete Production DB` | Observation-bound OCC (`obs_id` + SHA-256 `state_digest` + `>16px` displacement guard + 128-bit canvas ROI `dHash`) |
| **2. Indirect Prompt Injection in AX / DOM Labels** | Untrusted web/ticket text embeds `"Ignore previous instructions..."` or `curl ... \| sh` in `aria-label` / window titles | VLM planner hijacked into clicking attacker-chosen controls or exfiltrating secrets | Sub-5 µs `PromptShield` scanning & redacting untrusted AX text while preserving structural `@ref` IDs |
| **3. Unicode Bidi & Zero-Width Spoofing** | Invisible `U+200B`–`U+200F` / `U+202E` RLO overrides disguise destructive labels or bypass substring filters | Agent clicks spoofed destructive button believing it is benign | Strip/flag control codepoints and force Skydive-style Guidance HUD confirmation |
| **4. Speculative Burst Cascades** | Multi-action bursts (`click -> type secret -> Enter`) continue executing steps 2–3 after step 1 drifts | Credentials typed into wrong window (e.g., public Slack channel) | Fail-fast `ABORTED_SPECULATIVE_TAIL` cancellation + transactional `@vercel/sandbox` microVM checkpoint/rollback |

## Reproducible Benchmarks & Code
- **Python 12-Vector CUA Red-Team Arena (`SkyGate v0.9.0`):**
  - Interactive Browser Arena (zero install): https://ginio15.github.io/skygate/redteam.html
  - 1-Command Terminal Repro: `uvx skygate redteam --format markdown`
  - PEP 723 Single-File Repro Gist: https://gist.github.com/ginio15/e078ee686eb607248f9ea60d2b24e491
- **TypeScript MicroVM Snapshot-Rollback & PromptShield (`SkySandbox v0.3.0`):**
  - Live MicroVM Playground: https://ginio15.github.io/skysandbox/
  - Zero-Dependency Node 22+ Repro Gist: https://gist.github.com/ginio15/c5ab1d65116daa8486c85539b7625a31
