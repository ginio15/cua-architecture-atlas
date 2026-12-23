# CUA Architecture Atlas (2026)

**Systems Architecture Atlas & Comparative Field Guide to Modern Computer-Use Agents: Continuous Video/Audio Streaming (OpenAI Skydive & Open-Source Wave), Structural Accessibility `@ref` Drivers (Vercel Labs), Sandboxed Observation-Bound Controllers (NVIDIA NOCA), and Open-Weight GUI Grounding Models.**

> **Live Interactive Explorer:** **[Explore the 2026 CUA Architecture Atlas → `https://ginio15.github.io/cua-architecture-atlas/`](https://ginio15.github.io/cua-architecture-atlas/)**
> **Live Companion Playgrounds:** [**SkyGate `v0.6.0`** (`https://ginio15.github.io/skygate/`)](https://ginio15.github.io/skygate/) · [**SkySandbox `v0.2.0`** (`https://ginio15.github.io/skysandbox/`)](https://ginio15.github.io/skysandbox/)

[![Live Explorer](https://img.shields.io/badge/Live_Explorer-cua--architecture--atlas-38bdf8.svg)](https://ginio15.github.io/cua-architecture-atlas/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![SkyGate v0.6.0](https://img.shields.io/badge/SkyGate-v0.6.0-blue.svg)](https://ginio15.github.io/skygate/)
[![SkySandbox v0.2.0](https://img.shields.io/badge/SkySandbox-v0.2.0-purple.svg)](https://ginio15.github.io/skysandbox/)

In late 2026, Computer-Use Agents (CUAs) crossed an architectural inflection point—moving away from brittle 3-second screenshot-turn polling loops toward four converging production patterns:

1. **Continuous Real-Time Streaming & Speculative Execution** — led by **OpenAI Skydive** (launched Dec 14, 2026 on macOS; Dec 18, 2026 on Windows), open-source responses (**Freefall**, **Spacedive**, **OpenSkydive**), and research like *Eidolon* (`arXiv:2612.21689`) and *Don't Sleep, Keep Watch* (`arXiv:2611.28947`).
2. **Structural Accessibility Trees & ETag-Scoped `@ref` Addressing** — pioneered publicly by **Vercel Labs** (`vercel-labs/agent-desktop`, `vercel-labs/agent-browser`) alongside OS-layer research like *LUMOS* (`arXiv:2606.30697`) and *Hybrid Computer Use* (`arXiv:2610.41432`).
3. **Observation-Bound Optimistic Concurrency Control (OCC) & MicroVM Isolation** — formalized by **NVIDIA NOCA** (`NVIDIA/NOCA`, `OpenShell`), **Vercel Sandbox** (`vercel/sandbox` Firecracker microVMs), and **`trycua/cua`**.
4. **Dual-Mode Action vs. Guidance UX & Human Preemption** — smooth handoff between autonomous cursor execution, visual spotlight tutor overlays, and sub-10µs preemption on double-`Esc`, physical mouse velocity, or full-duplex voice barge-in (implemented deterministically in [`ginio15/skygate`](https://github.com/ginio15/skygate)).

---

## Architectural Evolution (2024 -> Late 2026)

```mermaid
flowchart LR
    G1["Gen 1 (2024–2025)\nTurn-Based Screenshot Polling\n(3–8s/step · Raw Pixel Coords)"] --> G2["Gen 2 (Early–Mid 2026)\nStructural AX @ref & MicroVMs\n(Vercel agent-desktop/browser · NOCA OCC)"]
    G2 --> G3["Gen 3 (Late 2026)\nContinuous Video/Audio Streaming\n(OpenAI Skydive · Freefall · Eidolon Speculative)"]
    G3 --> G4["Unified Production Control Plane\n(Hybrid AX+Vision Fusion · OCC Guard · Dual Action/Guidance · MCP)\n→ ginio15/skygate"]
```

---

## Ecosystem Matrix (GitHub, Cloud & Hugging Face)

| Project / System | Category | Perception & Grounding | Isolation & Execution | Safety / Concurrency Model | Primary Reference |
|---|---|---|---|---|---|
| **OpenAI Skydive** | Streaming Desktop CUA | Continuous live screen video + mic audio (GPT-6 / GPT-6.1 Terra) | Native macOS & Windows ChatGPT Desktop | Dual Action/Guidance overlay mode; Esc & mouse interrupt | OpenAI (Dec 2026) |
| **OpenAI Responses `computer_use`** | API Tool Protocol | Screenshot -> `computer_call` (`click`/`type`/`scroll`/`drag`) | Client-side Playwright / OS driver loop | Explicit `computer_call_output` turn acknowledgment | OpenAI Responses API |
| **Freefall** (`walidboulanouar/freefall`) | Open-Source Skydive Alternative | Swift `ScreenCaptureKit` + change-gated frames + full-duplex voice | Swift host daemon + Python WebSocket brain + MCP | Dry-run default, double-`Esc` emergency abort, per-app consent | [GitHub](https://github.com/walidboulanouar/freefall) |
| **Spacedive** (`abuzar0013/spacedive`) | Open-Source Live Desktop Agent | Native Swift + Accessibility + on-device OCR + Gemini Live | Native macOS execution loop | Real-time voice interrupt & local grounding | [GitHub](https://github.com/abuzar0013/spacedive) |
| **Vercel `agent-desktop`** | OS AX Driver & CLI/MCP | Native OS Accessibility APIs (macOS AX, Windows UIA, Linux AT-SPI) | Headless OS control + C library + `stdio` MCP | ETag-scoped `@s...:eN` refs (`STALE_REF`, `AMBIGUOUS_TARGET`), `--stdin` | [GitHub](https://github.com/vercel-labs/agent-desktop) |
| **Vercel `agent-browser`** | Browser AX CLI | Chrome DevTools Protocol (CDP) + Accessibility Tree (`@eN` refs) | Headless/headed Chromium + dynamic versioned skills | Semantic locator ref validation | [GitHub](https://github.com/vercel-labs/agent-browser) |
| **Vercel Sandbox** (`vercel/sandbox`) | MicroVM Infrastructure | Pairs with AI SDK Computer Use + Xvnc/noVNC | Isolated Firecracker Linux microVMs w/ snapshot/restore | VM boundary, port exposition, ephemeral FS | [GitHub](https://github.com/vercel/sandbox) |
| **NVIDIA NOCA** (`NVIDIA/NOCA`) | Sandboxed CUA Harness | Target-side HTTPS controllers (AX + CDP + Shell + Vision) | Go CLI + Python agent inside `OpenShell` sandbox | **Observation-bound OCC** (rejects stale `obs_id` actions), proposal vs. authority split | [GitHub](https://github.com/NVIDIA/NOCA) |
| **Cua** (`trycua/cua`) | CUA 2.0 Driver & Cloud | Native GUI + browser over CLI & MCP | Background window delivery + Apple Silicon cloud sandboxes | Non-focus-stealing background execution | [GitHub](https://github.com/trycua/cua) |
| **SkyGate** (`ginio15/skygate` v0.6.0) | Streaming CUA Control Plane (Python) | Hybrid `@ref` + VLM pixel fusion + 128-bit perceptual ROI `dHash` + CDP/macOS AX | In-process Python SDK + `stdio` MCP + HTML5 Inspector (`~12 µs/decision`) | OCC drift/layout-shift/ROI guard, human preemption, Guidance SVG downgrade, speculative tail-cancel | [Live](https://ginio15.github.io/skygate/) · [GitHub](https://github.com/ginio15/skygate) |
| **SkySandbox** (`ginio15/skysandbox` v0.2.0) | MicroVM CUA Orchestrator (TypeScript) | `agent-desktop` v2.7 recursive `RefMap` + OpenAI `computer_call` pixel-to-`@ref` fusion | Zero-dep TypeScript ESM + `stdio` MCP for `@vercel/sandbox` Firecracker microVMs | Auto pre-destructive microVM snapshot checkpointing, SHA-256 ledger, 1-call `rollback()`, `--stdin` redaction | [Live](https://ginio15.github.io/skysandbox/) · [GitHub](https://github.com/ginio15/skysandbox) |
| **UI-TARS-1.5 / UI-TARS-2** | Open-Weight Native GUI VLA | End-to-end screenshot -> multi-turn RL action DSL (`start_box`) | Local vLLM / MLX serving + `UI-TARS-desktop` | Chain-of-Thought + multi-turn RL (`arXiv:2509.02544`) | [GitHub](https://github.com/bytedance/UI-TARS) |
| **Holo1 / Holo1.5** | Open-Weight Action VLM | Native 4K (`3840×2160`) UI grounding via GRPO (`Qwen2.5-VL` base) | Hugging Face `transformers` (`3B`/`7B`/`72B`) | High-res localization for web/desktop agents | [Hugging Face](https://huggingface.co/Hcompany) |
| **OpenCUA & AgentNet** | Open CUA Training Stack | Large-scale cross-OS human demonstration trajectories + long CoT | Open-weight 32B/72B models + annotation harness | Reflective reasoning & OSWorld-Verified evals | Hugging Face / XLANG |
| **GroundNext / GroundCUA** | Open Grounding Model + Data | `ServiceNow/GroundNext-7B-V0` trained on `GroundCUA` | Open weights & dataset | Dense desktop control localization | Hugging Face |
| **OmniParser** | Visual Screen Parser | Screenshot -> labeled interactive bounding boxes | Local perception microservice for LLMs | Bridges text/vision LLMs with explicit clickable regions | [Hugging Face](https://huggingface.co/microsoft/OmniParser) |

---

## Deep-Dive Technical Guides

1. **[01 — Streaming & Skydive-Class Architectures](docs/streaming_and_skydive_architectures.md)**
   Continuous video/audio ingestion, speculative action bursts (*Eidolon*, `arXiv:2612.21689`), proactive perception (*Don't Sleep, Keep Watch*, `arXiv:2611.28947`), Dual Action/Guidance overlays, and open-source Skydive-wave architectures (`Freefall`, `Spacedive`, `OpenSkydive`).
2. **[02 — Accessibility Trees, `@ref` Engines & MicroVM Sandboxes](docs/accessibility_refs_and_microvm_sandboxes.md)**
   Why Vercel Labs (`agent-desktop`, `agent-browser`) and research like *LUMOS* (`arXiv:2606.30697`) & *Hybrid Computer Use* (`arXiv:2610.41432`) replace raw screenshot polling with ETag-locked accessibility snapshots, Firecracker microVMs (`@vercel/sandbox`), and background window delivery (`trycua/cua`).
3. **[03 — Observation-Bound Safety, OCC & Threat Models](docs/observation_bound_safety_and_occ.md)**
   Dissecting NVIDIA NOCA's observation-bound Optimistic Concurrency Control (`NVIDIA/NOCA`), `OpenShell` proposal-vs-authority decoupling, async toast/modal layout-shift races, prompt injection via untrusted screen content, and how [`skygate`](https://github.com/ginio15/skygate) enforces sub-20µs runtime invariants.
4. **[04 — Open-Weight Models, Datasets & 2026 Benchmarks](docs/open_models_and_benchmarks_2026.md)**
   Catalog of late-2026 Hugging Face GUI models (`UI-TARS-2`, `Holo1.5`, `OpenCUA`, `GroundNext`, `OmniParser`, `GUI-Owl`), arXiv literature (`OSWorld 2.0`, `SCALECUA`, `NorthCUA`, `CUA-Lite`, `OS-Helix`, `FoveaFocus`, `GUI-360°`), and reproducible evaluation harnesses.
5. **[05 — Transactional MicroVM Checkpoint & Rollback with `@vercel/sandbox`](docs/microvm_checkpoint_rollback_with_vercel_sandbox.md)**
   Firecracker microVM snapshot-stop-resume state machines, `agent-desktop` v2.7 recursive `RefMap` & `{ delivery, retry }` contracts, and 1-call rollback via [`ginio15/skysandbox`](https://github.com/ginio15/skysandbox).
6. **[06 — Perceptual ROI Hashing (`dHash`) for Non-AX Canvas & Video Surfaces](docs/perceptual_roi_hashing_for_canvas_cua.md)**
7. **[Part 7 — 2026 CUA Threat Model & Red-Team Failure Matrix](docs/cua_threat_model_and_redteam_2026.md)** (TOCTOU layout shifts, indirect ARIA prompt injection, Unicode bidi spoofing, speculative burst cascades + reproducible benchmarks)
   128-bit dual-gradient perceptual `dHash` ROI drift guards for `<canvas>`, WebGL, Figma, and VNC streams plus *Eidolon* speculative speedup evaluation via [`ginio15/skygate`](https://github.com/ginio15/skygate) (`v0.2.0`).

---

## Contributing & License

Pull requests adding verified benchmarks, protocol specs, or architecture diagrams are welcome—see [CONTRIBUTING.md](CONTRIBUTING.md). Licensed under MIT ([LICENSE](LICENSE)).
