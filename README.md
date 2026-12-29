# MotDe

**MotDe** (Motion Design) is a standalone, project-agnostic engineering and motion-design specification built for **autonomous AI agents** to produce smooth, beat-synchronized showcase videos using deterministic headless Chromium rendering, high-resolution multi-band audio analysis, and FFmpeg or GStreamer encoding.

> **Start here:** [`MOTION_DESIGN_PLAYBOOK.md`](./MOTION_DESIGN_PLAYBOOK.md) — completely self-contained with zero external project dependencies.

---

## Why MotDe?

Most automated video edits fall back to repetitive flash cuts, stiff linear animations, or off-beat screencast crops. **MotDe** gives AI agents a complete, deterministic blueprint for **fluid motion design** where:

- **Motion flows continuously *between* beats** using exponential, overshoot, and damped-spring physics.
- **Key events lock physically *on* beats, kicks, and snares** (quantized within `≤ ±0.5 frame`).
- **Every frame is reproducible** via a pure `window.renderAt(t)` renderer — no CSS timers, no dropped frames, no randomness.
- **Real UI assets look handcrafted** inside 3D glassmorphic frames, dashed design-tool selection boxes, fluted frosted-glass lenses, and blueprint-to-real SVG match cuts.

---

## What's Inside [`MOTION_DESIGN_PLAYBOOK.md`](./MOTION_DESIGN_PLAYBOOK.md)

| Section | Coverage |
|---|---|
| **Input Contract** | YAML schema for canvas, FPS, duration, trimmed audio, branding, clean UI screenshots, palette, and banned-string checks |
| **8 Motion Archetypes (`P1–P8`)** | Nested portal zooms, single-thread orb continuity, bento morphs, grid multiplication + anticipation dips, fluted-glass & selection-handle UI metaphors, blueprint-to-real SVG draw-ons, radial mandalas, and 3D tunnel → spotlight wordmark outros |
| **Audio Analysis (`~2.9 ms`)** | Multi-band STFT (`hop=128`) extraction for kicks (`35–130 Hz`), snares (`180–2500 Hz`), hi-hats (`5–14 kHz`), RMS, snapped beat grid, and exact `beats.json` schema |
| **Audio Mastering & Loudness** | Phrase trimming, `-14.0 LUFS` target, `≤ -5.0 dBTP` pre-AAC headroom, and exact `48 kHz` ITU-R BS.1770-4 K-weighting + 4× oversampled true-peak code |
| **Deterministic Engine** | Layered DOM z-index stack, easing/spring/`impulse()`/`beatStep()` JS library, restrained audio-reactive amplitudes, and CSS effect recipes |
| **Exact Transition Wipe Math** | Horizontal shutter wipes with opaque backdrops & centered beams, unified-slope diagonal slash wipes with exact `-atan2(0.25·W, H)` beam angles, persistent layers beneath circular irises, and delayed HUD contrast flips |
| **Capture & Muxing** | Headless Chromium CDP capture loop (Node built-in WebSocket + `≤ 8 GiB` RAM HW-GPU guidance), plus both **FFmpeg** and **GStreamer** encoding/decoding commands |
| **QA & Verification Gates** | 12-item bug-prevention table, 8 mandatory pre- and post-render verification gates (keyframe sheets, 3-frame mid-wipe triplets, post-encode loudness, beat audit, playback check) |

---

## Pipeline Overview

```mermaid
flowchart LR
  A["Audio + Clean UI Assets"] --> B["Trim & Master (-14 LUFS)"]
  B --> C["2.9 ms Multi-Band Analysis (beats.json)"]
  C --> D["Single-File HTML Engine: window.renderAt(t)"]
  D --> E["Pre-Render Checks (Keyframes + Mid-Wipe Triplets)"]
  E --> F["Headless Chromium CDP Capture (JPEG Sequence)"]
  F --> G["FFmpeg / GStreamer Mux (H.264 + AAC 256k)"]
  G --> H["Post-Encode Audits (Specs, LUFS, Beat Sync, Playback)"]
```

---

## How to Use With an AI Agent

1. Give your agent [`MOTION_DESIGN_PLAYBOOK.md`](./MOTION_DESIGN_PLAYBOOK.md) (upload it directly, include it in your repo's context, or install it as a skill file).
2. Provide your **music track**, **UI screenshots / brand icon**, **canvas target** (`1080×1920` vertical or `1920×1080` widescreen), and **palette / key features**.
3. Ask the agent to follow the playbook end-to-end — including pre-render keyframe + mid-wipe inspection and post-encode ITU-R BS.1770-4 loudness verification.

---

## Recommended Specs

- **Vertical Shorts:** `1080×1920`, `30` or `60 fps`, `40–60 s` on musical phrases
- **Video:** H.264 (`crf 18` / `quantizer=18`), `yuv420p`, `faststart`
- **Audio:** AAC stereo, `48 kHz`, `256 kbps`, `-14.0 ± 0.5 LUFS`, `≤ -1.0 dBTP`, `0` clipped samples

---

## Repository Structure

```text
MotDe/
├── README.md
└── MOTION_DESIGN_PLAYBOOK.md   # Standalone AI-agent specification
```
