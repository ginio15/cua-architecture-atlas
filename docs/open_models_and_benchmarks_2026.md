# 04 — Open-Weight Models, Datasets & 2026 CUA Benchmarks

## Leading Open-Weight GUI Grounding & Action Models (Hugging Face)

| Model Family | Organization | Architecture & Training Highlights | Typical Deployment |
|---|---|---|---|
| **UI-TARS-1.5 / UI-TARS-2** (`arXiv:2509.02544`) | ByteDance Seed | Native multimodal GUI agent trained with multi-turn RL & DPO (`7B-SFT`, `72B-DPO`); outputs normalized `[0..1000]` `start_box` action DSL directly | vLLM, Hugging Face Inference Endpoints, Apple Silicon MLX, `UI-TARS-desktop` |
| **Holo1 / Holo1.5** | H Company | Action VLMs (`3B`, `7B`, `72B`) built on `Qwen2.5-VL` with native 4K (`3840×2160`) grounding via SFT + online GRPO | Hugging Face `transformers` (`AutoModelForImageTextToText`), Surfer-H web agents |
| **OpenCUA / AgentNet** | XLANG Lab | Generalist cross-OS CUA models (`32B`/`72B`) trained on reflective long-CoT human demonstrations across Ubuntu, macOS, and Windows | Local GPU clusters, OSWorld-Verified pipelines |
| **GroundNext** (`ServiceNow/GroundNext-7B-V0`) | ServiceNow | Grounding model trained on the large-scale `ServiceNow/GroundCUA` desktop demonstration dataset | Cross-platform element localization |
| **Mobile-Agent-v3 / GUI-Owl** (`arXiv:2508.15144`) | Alibaba / X-PLUG | Foundational end-to-end GUI agent evaluated across 10 desktop and mobile benchmarks | Unified desktop + mobile automation |
| **OmniParser** (`microsoft/OmniParser`) | Microsoft | Dedicated visual screen parser converting raw UI screenshots into labeled interactive bounding boxes | Perception preprocessor for general LLMs |

---

## Key 2025–2026 Research Papers Shaping CUA Systems

| Paper | Identifier | Date | Core Systems Contribution |
|---|---|---|---|
| **Eidolon: Accelerating OS Agent Serving with Speculative Action Execution** | `arXiv:2612.21689` | Dec 2026 | Speculative multi-action execution and rollback/cancellation for low-latency OS agent serving. |
| **FoveaFocus: Foveated Width-and-Depth Visual Test-Time Scaling for GUI Grounding** | `arXiv:2612.05094` | Dec 2026 | Adaptive visual zoom/test-time compute scaling for high-density desktop interfaces. |
| **Don't Sleep, Keep Watch: Proactive Perception for Computer-Use Agents** | `arXiv:2611.28947` | Nov 2026 | Continuous proactive screen monitoring vs. passive turn-based observation. |
| **NorthCUA Technical Report** | `arXiv:2611.02102` | Nov 2026 | Experience-driven scaling of long-horizon computer-use workflows. |
| **Hybrid Computer Use: A Unified Programmatic, Semantic, and Visual Interface** | `arXiv:2610.41432` | Oct 2026 | Combining programmatic APIs, semantic accessibility trees, and visual pixels in a single interface. |
| **CUA-Lite: An Open Platform for Computer Use Agents** | `arXiv:2610.26071` | Oct 2026 | Standardized open environment, dataset, SFT, and RL evaluation platform. |
| **OS-Helix: Unifying GUI Interaction and Code Execution** | `arXiv:2610.22234` | Oct 2026 | Interleaving shell/code actions with native GUI control inside one agent loop. |
| **Work2Skill: Capturing Human GUI Experience for Reusable Skill Induction** | `arXiv:2610.12984` | Oct 2026 | Distilling human desktop workflows into modular reusable agent skills. |
| **SCALECUA: Verifiable Task Synthesis and Efficient Online RL** | `arXiv:2607.11185` | Jul 2026 | Online reinforcement learning with verifiable rewards (RLVR) for desktop CUAs. |
| **LUMOS: A Semantic Operating-System Layer for Accessibility-Grounded AI Agents** | `arXiv:2606.30697` | Jun 2026 | OS-level semantic abstraction tailored specifically for AI agents rather than human pixels. |
| **OSWorld 2.0: Benchmarking Computer Use Agents on Long-Horizon Real-World Tasks** | `arXiv:2606.29537` | Jun 2026 | Next-generation long-horizon, multi-app OS evaluation suite. |
| **GUI-360°: A Comprehensive Dataset and Benchmark for Computer-Using Agents** | `arXiv:2511.04307` | Nov 2025 | Large-scale multi-dimensional grounding, action, and trajectory benchmark. |
| **CoAct-1: Computer-using Multi-Agent System with Coding Actions** | `arXiv:2508.03923` | Aug 2025 | Delegating programmatic subtasks to coding subagents alongside GUI operators. |
| **Agent S2: A Compositional Generalist-Specialist Framework** | `arXiv:2504.00906` | Apr 2025 | Separating high-level planning from specialized GUI grounding models. |

---

## Standard Evaluation Benchmarks

- **OSWorld / OSWorld-Verified / OSWorld 2.0 (`arXiv:2606.29537`):** End-to-end Ubuntu/desktop real-world multi-application tasks with deterministic execution-based evaluators.
- **Windows Agent Arena:** Containerized Windows desktop workflows across productivity, browser, and coding suites.
- **ScreenSpot / ScreenSpot-Pro:** Pure visual UI element localization accuracy across desktop, web, and high-resolution professional apps.
- **WebVoyager & WebClick:** Live web navigation and fine-grained DOM/visual click grounding.
- **AndroidWorld:** Reproducible mobile OS task benchmark with programmatic state verification.
- **SkyGate Streaming CUA Safety Benchmark (`ginio15/skygate`):** 36 deterministic micro-scenarios measuring OCC drift rejection, layout-shift interception, human preemption latency, dual-mode Guidance downgrades, and speculative burst tail-cancellation (`~8–11 µs/decision`).
