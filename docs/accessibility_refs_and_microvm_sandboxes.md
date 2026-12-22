# 02 — Structural Accessibility Trees, `@ref` Engines & MicroVM Sandboxes

## Why Vision-Only Pixel Loops Break in Production

Sending full 1440p/4K screenshots on every step introduces three compounding failure modes:
- **Token & Latency Tax:** High-resolution image tiling inflates prompt costs and time-to-first-token.
- **Coordinate Brittleness:** DPI scaling, Retina 2x backing stores, scroll offsets, and responsive CSS reflows cause off-by-10px misclicks.
- **Lack of Semantic Identity:** Raw `(x, y)` coordinates cannot distinguish *"Deploy Staging"* from *"Delete Production"* without re-running OCR/VLM verification.

Two complementary 2026 breakthroughs address this directly: **Vercel Labs' accessibility-first CLIs** and **Hybrid AX + Vision Fusion** (echoed in *LUMOS: A Semantic Operating-System Layer for Accessibility-Grounded AI Agents*, `arXiv:2606.30697`, and *Hybrid Computer Use*, `arXiv:2610.41432`).

---

## Vercel Labs: `agent-desktop` & `agent-browser`

| Dimension | `vercel-labs/agent-desktop` | `vercel-labs/agent-browser` |
|---|---|---|
| **Target Surface** | Native OS applications (macOS AX, Windows UIA, Linux AT-SPI) | Chromium / Electron web apps via Chrome DevTools Protocol (CDP) |
| **Addressing Scheme** | ETag-scoped semantic refs (`@s8f3k2p9:e8`) tied to `snapshot_id` | Compact interactive tree snapshots (`agent-browser snapshot -i` -> `@e1`) |
| **Error Dispositions** | Structured JSON envelopes (`STALE_REF`, `AMBIGUOUS_TARGET`, `INVALID_ARGS`) | Deterministic selector/ref validation |
| **Input & Privacy** | Headless OS dispatch (no physical cursor hijack); `--stdin` for secrets | Dynamic versioned skill injection (`agent-browser skills get core`) |
| **Agent Interface** | CLI, C library, and `stdio` MCP (`desktop_snapshot`, etc.) | CLI + Agent Skills |

### ETag-Style Snapshot Locking Pattern

```json
{
  "snapshot_id": "s8f3k2p9",
  "app": "Arc",
  "origin": "https://vercel.com",
  "nodes": [
    {
      "ref": "@s8f3k2p9:e1",
      "role": "button",
      "name": "Promote to Staging",
      "bounds": { "x": 200, "y": 260, "w": 180, "h": 40 },
      "enabled": true
    }
  ]
}
```

When an agent references `@s8f3k2p9:e1`, the controller validates that snapshot `s8f3k2p9` is still live (or the control has not disappeared/moved materially) before dispatching the click—eliminating blind clicks on stale layouts.

---

## Hybrid Grounding: When Accessibility Trees Are Not Enough

Pure AX pipelines still hit blind spots on:
- `<canvas>`, WebGL, Figma, PDF viewers, remote VNC/RDP streams, and custom game/CAD engines.
- Poorly instrumented legacy desktop apps lacking ARIA labels.

**Production Best Practice (Hybrid Fusion):**
1. Prefer **scoped AX `@ref`** whenever the target widget exists in the OS/CDP accessibility tree.
2. When a vision model (`UI-TARS`, `Holo1.5`, OpenAI `computer_call`) emits pixel coordinates `(x, y)`, **fuse `(x, y)` against the live AX tree** via smallest-area leaf hit-testing + proximity snapping (`skygate.fusion.fuse_target`) to recover semantic role/name/bounds.
3. Reject ambiguous coordinates landing equidistantly between adjacent controls (`BLOCKED_AMBIGUOUS_TARGET`).
4. Permit `raw_pixel_fallback` ONLY for non-destructive canvas interactions, while **requiring an explicit AX anchor for destructive actions**.

---

## Sandboxing & Background Execution: `@vercel/sandbox` and `trycua/cua`

- **Firecracker MicroVMs (`vercel/sandbox` / `@vercel/sandbox`):** Isolates untrusted agent commands, browser sessions (Xvnc + openbox + noVNC + Chrome for Testing), and filesystem mutations with fast snapshot/restore and port exposition—making every agent session disposable and reproducible.
- **Background Desktop Drivers (`trycua/cua`):** Enables parallel OS/browser automation over CLI and MCP without forcibly stealing focus or fighting the human's physical cursor, paired with Apple Silicon cloud sandboxes for macOS workloads.
- **Hybrid Code + GUI Execution:** Papers like *CoAct-1* (`arXiv:2508.03923`) and *OS-Helix* (`arXiv:2610.22234`) show that combining shell/code execution inside microVMs with GUI actions dramatically outperforms pure GUI clicking on long-horizon tasks.
