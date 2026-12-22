# 06 — Perceptual ROI Hashing (`dHash`) for Non-AX Canvas, WebGL & Video Surfaces

## Closing the Accessibility-Tree Blind Spot

Accessibility-first drivers (`vercel-labs/agent-desktop`, Chromium CDP `Accessibility.getFullAXTree`, macOS AX) provide deterministic semantic identity for standard native and web widgets, but return **zero child nodes** inside:
- `<canvas>` and WebGL applications (Figma, Miro, trading charts, 3D editors)
- Rendered PDF viewers and remote VNC / noVNC / RDP video streams
- Legacy desktop apps lacking OS accessibility instrumentation

When a streaming agent (e.g., Skydive, `UI-TARS-2`, `Holo1.5`) proposes a pixel click `(x, y)` on a canvas surface, structural AX OCC alone cannot detect whether an animation, tooltip, or pan/zoom altered the visual pixels under `(x, y)` during the 150ms inference round-trip.

---

## 128-Bit Dual-Gradient Perceptual ROI Verification

Instead of storing full multi-megabyte screenshots or running heavy neural image encoders on every frame, a deterministic **128-bit Dual-Gradient Difference Hash (`dHash`)** over a local square Region of Interest (`64×64` px around `(x, y)`) catches visual drift in **`<40 µs` on CPU with zero dependencies**:

1. **ROI Extraction:** Crop a clamped square patch `[x - r, x + r] × [y - r, y + r]` around the target coordinate and convert RGB/RGBA to integer luma `(77·R + 150·G + 29·B) >> 8`.
2. **9×9 Area Resampling:** Downsample the patch onto a `9×9` luminance matrix (invariant to sub-pixel anti-aliasing and minor JPEG/WebP compression artifacts).
3. **128-Bit Gradient Fingerprint:**
   - **64 horizontal bits:** `grid[y][x] < grid[y][x+1]` across `8×8` pairs.
   - **64 vertical bits:** `grid[y][x] < grid[y+1][x]` across `8×8` pairs.
4. **OCC Drift Gate:** Compare the 32-char hex digest captured at `bound_obs_id` against `live_obs_id` via bitwise XOR popcount (`hamming / 128.0`). If normalized drift exceeds `0.22`, reject with `BLOCKED_VISUAL_PATCH_DRIFT` and cancel remaining speculative burst tail actions.

---

## Combining Perceptual ROI Guards with *Eidolon* Speculative Speedup Scoring

In [`ginio15/skygate`](https://github.com/ginio15/skygate) (`v0.2.0`), `skygate.perceptual` integrates directly with `SkyGateController` and `skygate.osworld_eval`:
- Multi-action speculative bursts achieve `1.5x–3.0x` round-trip reduction on static UI segments while failing closed on the exact step where either an AX node shifts (`BLOCKED_ELEMENT_DISPLACED`) or canvas pixels mutate (`BLOCKED_VISUAL_PATCH_DRIFT`).
- Every step is chained in `TraceLedger` and rendered visually in `skygate inspect` (standalone HTML5 time-travel debugger).
