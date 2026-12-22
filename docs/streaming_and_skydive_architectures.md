# 01 — Continuous Streaming & Skydive-Class Computer-Use Architectures

## From Screenshot-Polling Loops to Continuous Video/Audio Streams

First-generation Computer-Use Agents followed a rigid synchronous turn loop:

```text
capture_png -> base64 upload -> VLM decode (2–6s) -> execute 1 click -> wait 1s -> repeat
```

On December 14, 2026 (macOS) and December 18, 2026 (Windows), **OpenAI Skydive** crystallized the transition to **Generation 3 streaming computer use**:

- **Continuous Live Perception:** Instead of discrete post-action screenshots, the agent ingests a live desktop video feed alongside full-duplex microphone audio, enabling 10x–26x faster task completion and allowing execution to begin before a spoken instruction finishes.
- **Proactive Perception Research:** Parallel academic work such as *Don't Sleep, Keep Watch: Proactive Perception for Computer-Use Agents* (`arXiv:2611.28947`, Nov 2026) demonstrates why continuous background monitoring catches asynchronous UI transitions (loading spinners, popups, toast alerts) that blind turn-based agents miss.
- **Speculative Multi-Action Bursts:** *Eidolon: Accelerating OS Agent Serving with Speculative Action Execution* (`arXiv:2612.21689`, Dec 14, 2026) formalizes predicting and streaming multi-step action sequences ahead of round-trip confirmation—requiring a deterministic runtime verifier to **cancel queued speculative tail actions** the instant an earlier step encounters UI drift.

---

## Dual-Mode Execution: Autonomous Action vs. Interactive Guidance

A defining UX breakthrough of Skydive is **Dual-Mode operation**:

```mermaid
sequenceDiagram
    participant U as Human User
    participant M as Streaming VLM
    participant G as Control Plane (SkyGate)
    participant OS as Target Desktop / HUD

    U->>M: "Clean up stale deployments and rotate prod keys"
    M->>G: Stream Action #1 (click "Deployments", conf=0.95)
    G->>OS: APPROVED_ACTION -> Execute click
    M->>G: Stream Action #2 (click "Revoke API Keys", destructive)
    G->>OS: DOWNGRADED_TO_GUIDANCE -> Render SVG Spotlight HUD
    M->>G: Stream Action #3 (keypress Enter, speculative)
    G-->>M: ABORTED_SPECULATIVE_TAIL (wait for human confirmation)
    U->>OS: Reviews highlighted control & confirms manually
```

1. **Action Mode:** Low-risk navigation, scrolling, reading, and verified form entry execute directly with minimal latency.
2. **Guidance / Tutor Mode:** Ambiguous, low-confidence, or irreversible actions (payments, deletions, key revocations, credential screens) downgrade into visual overlays—spotlighting the bounding rectangle and displaying step instructions so the human retains final authority.

---

## Open-Source Post-Skydive Wave (December 2026)

Within days of Skydive's debut, several open-source architectures emerged to provide cross-platform, bring-your-own-model (BYOM) streaming desktop automation:

| Project | Host Capture & Execution | Model Layer | Safety & Preemption Primitives |
|---|---|---|---|
| **Freefall** (`walidboulanouar/freefall`) | Native Swift menu-bar app using `ScreenCaptureKit` + local WebSocket | Local Python brain supporting OpenAI, Anthropic, Gemini Live duplex, OpenRouter, Ollama/vLLM | Dry-run default (`--live` opt-in), double-`Esc` emergency stop releasing modifiers, per-app consent, MCP integration |
| **Spacedive** (`abuzar0013/spacedive`) | Native Swift + macOS Accessibility + on-device OCR | Gemini Live (`gemini-4-live`) bidirectional voice/video | Conversational voice interruption & local AX verification |
| **OpenSkydive** | Cross-platform desktop annotation + local ASR/OCR | Multi-provider VLM backends | Click-approval overlays and visual callouts |
| **SkyGate** (`ginio15/skygate`) | Model-agnostic deterministic runtime + `stdio` MCP server | Adapters for OpenAI `computer_call`, Vercel `@ref`, NOCA, `UI-TARS`/`Holo1.5` | Sub-20µs OCC drift guard, mouse-velocity / double-`Esc` / voice preemption, SVG Guidance downgrade, NDJSON speculative tail-cancellation |

---

## Key Engineering Takeaways for Streaming CUAs

1. **Preemption Must Live Below the Model:** Waiting for a remote VLM to hear "stop" takes 300–800 ms—long enough to click a destructive button. Preemption checks (double-`Esc`, physical mouse velocity `>180 px/s`, local VAD barge-in) must run synchronously on the host in `<10 µs`.
2. **Speculative Streams Require Barrier Semantics:** Never execute step `k+1` (`Enter` or `Type`) from a speculative burst if step `k` (`Click`) was blocked or downgraded to Guidance Mode.
3. **Change-Gated Frame Ingestion:** Hashing structural AX geometry + active window/origin into a canonical `state_digest` avoids wasting video tokens on idle frames while giving every action an exact version stamp.
