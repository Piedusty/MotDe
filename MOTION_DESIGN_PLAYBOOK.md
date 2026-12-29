---
name: fluid-motion-beat-sync-video
description: End-to-end engineering and motion-design specification for creating deterministic, beat-synchronized, fluid vertical (9:16) or widescreen product showcase videos using headless Chromium (HTML/CSS/SVG/Canvas), multi-band audio analysis, and FFmpeg or GStreamer encoding. Fully self-contained for autonomous AI agents.
---

# Fluid Motion-Design & Beat-Sync Video Specification

## 1. Role & Execution Objective

Produce a smooth, high-craft, music-synchronized motion-design showcase video for **any software product, brand, or UI concept** without relying on flash-cut montages or non-deterministic screen recording.

### Core Principle
- **Continuous fluid motion *between* beats**: every element travels along eased or spring-damped curves; nothing freezes abruptly or teleports arbitrarily.
- **Sharp physical lock *on* beats**: act transitions, morph completions, mode switches, tile multiplications, camera micro-breathes, specular sheens, and typography bounces land on measured kick, snare, onset, or beat-grid timestamps (quantized within `≤ ±0.5 frame`).
- **Deterministic frame rendering**: the entire visual timeline MUST be implemented as a pure function `window.renderAt(t)` (where `t` is elapsed seconds as a float). Do **not** use wall-clock `requestAnimationFrame` deltas, `setTimeout`, CSS `@keyframes`, or CSS `transition` properties.

---

## 2. Required Input Contract

Before generating scenes, collect or normalize these inputs inside an isolated working directory (`./work/{music,assets,scenes,frames,verify,scripts}`):

```yaml
inputs:
  canvas:
    width: 1080          # 9:16 vertical default (swap to 1920x1080 for 16:9)
    height: 1920
    fps: 30              # 30 or 60
  target_duration_s: [40, 60]  # trim audio cleanly on musical phrase boundaries
  audio_source: "path/to/track.{mp3,wav,m4a}"
  brand:
    name: "Product Name"
    mark_asset: "assets/logo-icon.png"   # square transparent/rounded PNG >= 256px
    banned_strings: []                   # legacy names to assert 0 matches against
  ui_assets:
    - id: "feature_a"
      path: "assets/clean_feature_a.png" # cropped outer OS borders + rounded alpha mask
  palette:
    bg_dark: "#0d0b0a"
    bg_light: "#f6f1eb"
    accent_primary: "#f3ad90"
    accent_secondary: "#2dd4a4"
    accent_technical: "#7dd3fc"          # optional: reserved for blueprint/code chapters
    ink_dark: "#171311"
    ink_light: "#f8f5f1"
    muted: "#b8aea4"
```

### Asset Hygiene Rules
1. Crop window title-bar shadows, desktop margins, and stray OS borders from screenshots before compositing.
2. Apply consistent rounded alpha corners (`18–24 px` radius at `920 px` display width) so screenshots float cleanly on dark, light, and colored backgrounds.
3. Verify zero banned/legacy strings appear in any script, scene HTML, or visible asset text.

---

## 3. Archetypal Fluid Motion Patterns (Design Grammar)

Combine these 8 composable visual archetypes instead of hard cuts or screen-flash spam:

| Pattern ID | Name | Visual Mechanic | Best Used For |
|---|---|---|---|
| **P1** | **Nested Portal Zoom** | Concentric rounded-square frames rotating inversely in alternate layers, with an orbiting dot triggering an exponential scale-through blast (`scale: 1 → 4.4`) | Opening hook (`0–4 s`) & act-entry portal transitions |
| **P2** | **Single-Thread Hero Continuity** | One persistent emblem or glowing accent orb (`~28 px` radial gradient + soft halo) travels across scene boundaries, carrying eye focus and triggering UI flips | Gluing disparate acts into one continuous film |
| **P3** | **Editorial Bento Morph** | One container smoothly subdivides (`1 → 2 → 3 → 4` panes) via interpolated `left/top/width/height`, settling with a glowing intersection crosshair before revealing real UI | Multi-pane layouts, dashboards, split views |
| **P4** | **Grid Multiplication Wave** | Cards or dots multiply exponentially (`1 → 4 → 8 → 12` or `1 → 9 → 100`) on consecutive beats, briefly pull back inward on a breakdown dip (anticipation), then collapse behind a hero modal slam on the strongest snare/drop | Feature/integration breadth, ecosystems, plugin counts |
| **P5** | **Design-Tool UI Metaphor** | Real UI screenshot framed by a dashed selection rectangle with white corner vertex handles, swept by a vertical **fluted frosted-glass lens** (`backdrop-filter: blur(10px)` + vertical ribbed gradient) and angled specular sheen | Editors, optimizers, AI tools, inspection workflows |
| **P6** | **Blueprint-to-Real Match Cut** | Technical grid backdrop (`60 px` white lines @ `12%` alpha) where an SVG wireframe (`pathLength="1000"`, `stroke-dashoffset: 1000 → 0`) matches the exact bounding box of the real UI screenshot, then dissolves seamlessly into the real lit UI on a heavy bass beat | Architecture, developer tools, APIs, local agents, hardware |
| **P7** | **Radial Mandala / Theme Wheel** | Cards/swatches bloom radially around a centered brand emblem inside dashed concentric rings, step-rotate sharply on each beat (`+38°` per beat via `beatStep`), then pull inward and zoom `4–5×` into the core on a silence dip | Theme galleries, presets, color systems, feature orbits |
| **P8** | **3D Tunnel + Perspective Floor → Spotlight Outro** | Receding rounded-square neon tunnel rings pulsing with kicks above a `rotateX(68deg)` scrolling grid, handing off to a metric modal + animated radial SVG gauge; ending on a vertical spotlight beam with a dropping icon, squash-and-stretch wordmark with layered cast shadows, pill badge, and velvet fade-out | Performance benchmarks, big drops, brand end card |

### Pacing & Contrast Rules
- **Dark ↔ Light chapter breathing**: alternate deep low-luminance ink chapters with 1–2 crisp daylight cream or soft pastel chapters (entered via circular iris wipes) to prevent visual fatigue.
- **One idea per act** (`3–7 s` per act, `6–10` acts total for a `40–60 s` video).
- **Anticipation before impact**: precede major slams or drops with a brief `0.3–0.6 s` inward pull-back, slight scale-down (`1.0 → 0.86`), or zoom wind-up synced to an energy dip.
- **Safe zones (`1080×1920`)**:
  - Top HUD / meta bar: `top: 64–80 px`, `left/right: 64–72 px`.
  - Section kicker: `top: 190–210 px` (`22–26 px` uppercase, `0.24–0.30 em` tracking).
  - Primary headline: `top: 250–270 px` (`68–80 px` bold, `line-height: 1.04`, masked line-reveal via `overflow: hidden`).
  - Hero UI stage: vertically centered around `y = 920–980 px`, width `880–960 px` (`≤ 90%` canvas width).
  - Supporting pills/gauges/chips: `y = 1300–1470 px` (keeps text above platform Shorts bottom overlays).
  - Optional thin progress bar: `bottom: 84–90 px`, `left/right: 110 px`, faded out before the end card.

---

## 4. High-Resolution Audio Analysis Pipeline

Do **not** rely solely on coarse beat grids (default `hop=512` smears transients by `12–23 ms` and misses sub-beat hits). Analyze mastered audio at **`~2.9 ms` resolution (`hop=128` at `44.1 kHz`)**.

### 4.1 Algorithm (`analyze_music.py`, using `librosa`, `numpy`, `scipy`, `soundfile`)
1. Load trimmed audio phrase (`duration_s` between `40` and `60 s`, cut on musical phrase boundaries) as mono float32 at `sr=44100`.
2. Compute multi-band STFT (`n_fft=2048`, `hop_length=128`, power spectrogram `S`):
   - **Kick / Sub-bass band**: `35–130 Hz` spectral flux (positive half-wave rectified diff) + band RMS energy (`bass`).
   - **Snare / Mid-transient band**: `180–2500 Hz` positive spectral flux (or HPSS percussive component filtered `180–2500 Hz`).
   - **Hi-hat / Air band**: `5000–14000 Hz` RMS energy (`hi`).
   - **Broadband onset strength**: `librosa.onset.onset_strength(sr=sr, hop_length=128)`.
   - **Overall RMS**: `librosa.feature.rms(y=y, frame_length=1024, hop_length=128)`.
3. Track global tempo & raw beat grid (`bpm`, `t_raw`) with `librosa.beat.beat_track`.
4. For each raw beat `t_raw`, **snap `t`** to the strongest local transient peak within `±60 ms` across weighted normalized kick/snare/onset envelopes. Preserve both `t_raw` and snapped `t`, plus `f30 = round(t * fps)`.
5. Extract discrete peak lists via `scipy.signal.find_peaks` (with min distance `~120–180 ms` and adaptive percentile threshold):
   - `kick_times`: normalized kick peaks
   - `snare_times`: normalized snare peaks
   - `strong_hits`: union of high-energy onset peaks
6. Resample smoothed `bass`, `rms`, and `hi` envelopes (normalized `[0, 1]`) onto the exact video frame rate (`length = round(duration_s * fps)`).

### 4.2 Required Output Schema (`beats.json`)
```json
{
  "duration_s": 44.1,
  "bpm": 98.0,
  "beats": [
    {
      "idx": 0,
      "t_raw": 0.052,
      "t": 0.046,
      "f30": 1,
      "t_kick": 0.061,
      "kick": 0.004,
      "snare": 0.071,
      "onset": 0.497,
      "bass": 0.19,
      "rms": 0.031
    }
  ],
  "kick_times": [1.277, 3.698],
  "snare_times": [3.080, 12.878],
  "strong_hits": [1.277, 3.080],
  "env30": {
    "bass": [0.01, 0.02],
    "rms": [0.05, 0.06],
    "hi": [0.02, 0.04]
  }
}
```

### 4.3 Mapping Music Structure to Acts (Decision Rules)
Inspect `beats[]` energy columns (`kick`, `snare`, `onset`, `bass`, `rms`) before assigning scenes:
1. **Intro (`b0 → first drop kick`)**: sparse energy → use P1 nested frames; slam brand mark on first real kick, snap title pill on pre-drop snare, blast out on first heavy drop (`kick >= 0.8` & sharp `bass` jump).
2. **Feature build-ups**: assign P3/P4 morph steps to every 1–2 beats matching bar phrasing.
3. **Breakdown dip (`bass` drops drastically, `onset` sharpens)**: trigger inward pull-back anticipation on the dip beat, then slam the hero modal on the highest-`onset` snare beat.
4. **Heavy bass peak**: dissolve wireframe into real UI (P6) or trigger primary active pill / metric arrival.
5. **Melodic bridge (`bass` fades low, steady `rms`)**: transition via circular iris into a bright daylight canvas (light/dark toggle, workflow cards, radial theme wheel P7).
6. **Deepest silence / RMS hole right before a big return**: hold brief calm pull-in and execute a `4–5×` zoom dive into the hero emblem, launching straight into P8's tunnel on the drop.
7. **Outro (`last 6–8 beats + 2 s tail`)**: step letter reveals onto quarter/eighth notes; hold final end card briefly with subtle kick breathing; fade smoothly to black over the final `~1.0 s`.

**Audit Distinction**: Always distinguish beat-grid snapped cues (`beats[i].t`) from filtered transient lists (`kick_times` / `snare_times`). Never claim a visual cue hit a `kick_times` entry if it only hit `beats[i].t` while the nearest peak in `kick_times` differs by `> 1 frame`.

---

## 5. Audio Mastering Target (Do This *Before* Analysis & Muxing)

1. Trim source music cleanly on musical phrase boundaries (`40–60 s`), applying short micro-fades (`10–30 ms` fade-in, `1.0–1.5 s` outro fade-out) to prevent clicks.
2. Convert to `48000 Hz`, stereo PCM WAV (`PCM_16` or `F32LE`).
3. Normalize to **ITU-R BS.1770-4 integrated loudness `-14.0 LUFS`**, keeping headroom at **`≤ -5.0 dBTP`** pre-AAC so lossy AAC encoding (`+0.5` to `+1.0 dB` overshoot) never approaches `0 dBTP`.
4. Use exact `48 kHz` BS.1770-4 K-weighting biquad coefficients for measurement:
   ```python
   b1 = np.array([1.53512485958697, -2.69169618940638, 1.19839281085285])
   a1 = np.array([1.0, -1.69065929318241, 0.73248077421585])
   b2 = np.array([1.0, -2.0, 1.0])
   a2 = np.array([1.0, -1.99004745483398, 0.99007225036621])
   # 1. Filter both channels with (b1, a1) then (b2, a2).
   # 2. Compute mean-square energy over 400 ms blocks (100 ms hop), sum L+R.
   # 3. Block loudness: L_i = -0.691 + 10*log10(max(ms_i, 1e-12)).
   # 4. Absolute gate: keep L_i > -70.0; compute L_rel = loudness(mean(kept)) - 10.0.
   # 5. Relative gate: keep L_i > -70.0 AND L_i > L_rel; report final integrated LUFS.
   # 6. True peak: 4x oversample via scipy.signal.resample_poly(x, 4, 1, axis=0).
   ```

---

## 6. Deterministic HTML/CSS/SVG/Canvas Engine

Inject compact `beats.json` data (`bpm`, `beats[]`, `kicks[]`, `snares[]`, `envBass[]`, `envRms[]`, `envHi[]`) directly as an inline `<script>` constant `const M = ...;` inside a single self-contained HTML file to avoid async `fetch` races during headless capture.

### 6.1 Required DOM Layering Stack
```html
<div id="stage">            <!-- fixed width×height, overflow:hidden, perspective:1400px -->
  <canvas id="bgCanvas"/>   <!-- z-index: 1  | radial glow + bass-reactive dot matrix -->
  <div id="hud"/>           <!-- z-index: 82 | mini 3-bar EQ + brand + chapter counter -->
  <div id="cam">            <!-- z-index: 10 | transform-style: preserve-3d | kick/snare camera breathe -->
    <div id="act1" class="layer"/>  <!-- ALL .layer elements MUST have position:absolute; inset:0; z-index:10 -->
    <div id="act2" class="layer"/>
    <!-- ... -->
  </div>
  <div id="wipeBeam"/>      <!-- z-index: 75 | independently positioned white-core beam strip -->
  <div id="orb"/>           <!-- z-index: 65 | persistent hero accent dot -->
  <div id="curtain"/>       <!-- z-index: 88 | final velvet fade-to-black overlay -->
  <div id="hudProgress"/>   <!-- z-index: 82 | bottom progress bar -->
  <canvas id="fx"/>         <!-- z-index: 90 | beat-reactive bokeh overlay (disabled on light chapters) -->
</div>
```

### 6.2 Core Math & Audio-Reactive Primitives
```js
const clamp = (x, a = 0, b = 1) => Math.max(a, Math.min(b, x));
const seg   = (t, t0, t1) => clamp((t - t0) / Math.max(1e-6, t1 - t0));
const lerp  = (a, b, p) => a + (b - a) * p;

// Smooth easing curves (never animate hero transforms linearly)
const easeOutCubic   = (x) => 1 - Math.pow(1 - x, 3);
const easeInCubic    = (x) => x * x * x;
const easeInOutCubic = (x) => x < 0.5 ? 4*x*x*x : 1 - Math.pow(-2*x + 2, 3)/2;
const easeOutExpo    = (x) => x >= 1 ? 1 : 1 - Math.pow(2, -10*x);
const easeInExpo     = (x) => x <= 0 ? 0 : Math.pow(2, 10*x - 10);
const easeInOutExpo  = (x) => x <= 0 ? 0 : x >= 1 ? 1
  : x < 0.5 ? Math.pow(2, 20*x - 10)/2 : (2 - Math.pow(2, -20*x + 10))/2;
const easeOutBack    = (x, s = 1.65) => 1 + (s + 1)*Math.pow(x - 1, 3) + s*Math.pow(x - 1, 2);
const spring         = (x, freq = 10.5, decay = 5.2) =>
  x <= 0 ? 0 : x >= 1 ? 1 : 1 - Math.exp(-decay*x) * Math.cos(freq*x);

// Fast-attack, exponential-decay impulse driven by physical kick/snare arrays
function impulse(t, arr, decay = 10.0) {
  let v = 0;
  for (let i = 0; i < arr.length; i++) {
    const dt = t - arr[i];
    if (dt >= 0 && dt < 0.6) {
      const x = Math.exp(-dt * decay);
      if (x > v) v = x;
    }
    if (dt < 0) break;
  }
  return v;
}

// Smooth discrete step counter advancing +1 with subtle overshoot on each beat index
function beatStep(t, idxs) {
  let total = 0;
  for (const bi of idxs) total += easeOutBack(seg(t, B[bi], B[bi] + 0.34), 1.2);
  return total;
}
```

### 6.3 Recommended Subtle Audio-Reactive Amplitudes
Over-driving these looks cheap and amateur; keep them physically felt but visually restrained:
- **Camera wrapper (`#cam`)**: `scale = 1 + 0.028 * kp + 0.008 * sp`; `rotate = sin(t * 1.1) * 0.28 + sp * 0.45 * (±1)` (`kp` decay `10.5`, `sp` decay `12.0`).
- **HUD 3-bar mini equalizer**: heights `5 + 17 * eBass`, `5 + 17 * eRms`, `5 + 17 * min(1, eHi * 1.4)`.
- **Background dot matrix (`#bgCanvas`)**: vertical drift `(t * 28 + eBass * 10) % 64`, dot size `2.2 + kp * 1.4`, alpha `0.055 + 0.065 * kp`; subtle warm lift on radial center when `kp > 0.3`.
- **Bokeh particles (`#fx`)**: radius `r * (1 + 0.28 * kp)`, alpha scaled `0.65 + 0.65 * kp`. Skip rendering bokeh on light/cream/pastel chapters.
- **Hero UI cards / badges**: subtle scale breathe `1 + 0.02–0.05 * kp`.
- **Specular sheen sweep**: animate `.sheen::after` via CSS custom property `--sx: -350px → 1180px` (`linear-gradient(105deg, transparent, rgba(255,255,255,0.24) 50%, transparent)`, skewed `-18deg`, width `240 px`).

### 6.4 CSS Visual Effect Recipes
- **Fluted frosted-glass lens**: `backdrop-filter: blur(10px) saturate(1.25)` + `repeating-linear-gradient(90deg, rgba(255,255,255,0.17) 0px, rgba(255,255,255,0.02) 8px, rgba(0,0,0,0.10) 14px, rgba(255,255,255,0.12) 20px)` + `1.5px solid rgba(255,255,255,0.36)`.
- **Figma-style selection box**: `position: absolute; inset: -16px; border: 2px dashed <accent>; border-radius: 26px;` with 4 corner handles (`14×14px`, `#fff` fill, `2.5px solid <accent>`, `border-radius: 3px`, `transform: translate(-50%, -50%)`).
- **3D wordmark layered cast shadow**: stack a tinted near offset (`4px 6px 0`), a crisp dark offset (`12px 18px 0`), a soft ambient cast (`22px 34px 48px`), and a subtle glow halo (`0 0 60px`); animate `scaleX(1.32 → 1.0)`, `scaleY(0.52 → 1.0)`, `translateY(115px → 0)`, and alternating `±15° → 0°`.
- **Masked headline entrance**: wrap each line in `<span class="mask-line" style="overflow:hidden;display:block"><span class="mask-inner" style="display:inline-block">...</span></span>` and animate `translateY(110% → 0%)`.

---

## 7. Exact Transition Wipe Math (Zero Gaps, Zero Ghost Text)

**Forbidden pattern**: Never cross-fade opacity between two acts that share headline/kicker Y-coordinates — doubled translucent text looks muddy. Always use hard geometric boundaries below.

### 7.1 Horizontal Shutter Wipe + Centered Glowing Seam Beam
For transition progress `p = easeInOutExpo(seg(t, tStart, tEnd))`:
- **Outgoing act**: `clip-path: inset(0% 0% ${(p * 100).toFixed(2)}% 0%)` (bottom retreats upward).
- **Incoming act**:
  - **MUST** contain its own **opaque full-bleed background element** (never rely on stage transparency).
  - **MUST** begin unveiling its headline and primary card slightly early (`tStart + 0.08..0.12s`) so the rising shutter never reveals an empty dark void.
  - `clip-path: inset(${((1 - p) * 100).toFixed(2)}% 0% 0% 0%)`.
- **Beam positioning (CRITICAL)**: Do **NOT** apply `clip-path` to a full-screen `linear-gradient` — that pins the bright `#ffffff` core at `y = 50%` of the stage rather than on the moving edge! Instead, move an explicit strip div:
  ```js
  const yPx = lerp(H, 0, p); // H = 1920
  beam.style.cssText = `opacity:0.96; inset:auto; left:0; top:${(yPx - 29).toFixed(1)}px; width:${W}px; height:58px; transform:none; clip-path:none; background:linear-gradient(180deg, transparent 0%, rgba(243,173,144,0.88) 32%, #ffffff 50%, rgba(243,173,144,0.88) 68%, transparent 100%);`;
  ```

### 7.2 Diagonal Slash Wipe + Matched Beam Rotation
Compute **one shared pair of edge X-percentages** so outgoing and incoming polygons can never slant in opposite directions or open a dark wedge gap:
```js
const topX = lerp(112, -30, p);  // top edge % at y=0
const botX = lerp(137, -5,  p);  // bottom edge % at y=100%  (dx = +25% of W)
outgoing.style.clipPath = `polygon(0% 0%, ${topX.toFixed(2)}% 0%, ${botX.toFixed(2)}% 100%, 0% 100%)`;
incoming.style.clipPath = `polygon(${topX.toFixed(2)}% 0%, 130% 0%, 130% 100%, ${botX.toFixed(2)}% 100%)`;

// Angle math: dx = +0.25 * W downward over dy = +H.
// CSS rotate(+) tilts clockwise (top RIGHT, bottom LEFT).
// Therefore top-LEFT -> bottom-RIGHT requires NEGATIVE angle:
const angleDeg = -Math.atan2(0.25 * W, H) * 180 / Math.PI; // -8.005deg for 1080×1920
const midPx = ((topX + botX) * 0.5) * (W / 100);
const bh = Math.ceil(Math.hypot(W, H)); // >= 2200px so rotated bar spans all corners
beam.style.cssText = `opacity:0.96; inset:auto; left:${(midPx - 34).toFixed(1)}px; top:${((H - bh) / 2).toFixed(1)}px; width:68px; height:${bh}px; transform-origin:50% 50%; transform:rotate(${angleDeg.toFixed(3)}deg); clip-path:none; background:linear-gradient(90deg, transparent 0%, rgba(125,211,252,0.9) 30%, #ffffff 50%, rgba(125,211,252,0.9) 70%, transparent 100%);`;
```

### 7.3 Circular Iris Transitions (Dark ↔ Light or Palette Shifts)
- **Keep the outgoing act mounted (`display: block`) until the incoming act's iris finishes expanding** (`tEnd + 0.03s`). Hiding it early causes the iris to expand over blank canvas instead of the live previous scene!
- Expand incoming act with `clip-path: circle(${(ease * 125).toFixed(2)}% at 50% 50%)` (`125%` guarantees corners are covered on `9:16`).
- **HUD contrast flip delay**: When wiping from a dark scene to a light scene, delay switching HUD text from light ink to dark ink until the iris radius reaches the HUD top edge (`~50–55%` of the transition, typically `tStart + 0.24s`).

### 7.4 Collapse-and-Expand Iris vs. Zoom Dive
- **Match iris (same center)**: outgoing act collapses `circle(120% → 0%)` from `b_n` to `b_{n+1}`; incoming act expands `circle(0% → 125%)` starting `b_{n+1} - 0.04s`.
- **Silence zoom dive**: on the lowest-RMS beat before a major drop, animate parent `scale(1 → 5.2)` with `easeInExpo` centered on the hero emblem, fading out strictly across the last `~0.11 s` into the drop burst.

---

## 8. Deterministic Headless Rendering & Muxing Pipeline

### 8.1 Browser Capture Worker (Headless Chromium / Brave via CDP)
Use Chrome DevTools Protocol over Node built-in `WebSocket` (Node 22+):
- Flags: `--headless=new --no-sandbox --disable-dev-shm-usage --allow-file-access-from-files --remote-debugging-port=<PORT> --window-size=1080,1920`.
- **Concurrency vs. RAM rule**:
  - On hosts with `~7–8 GiB RAM` and a hardware GPU (`/dev/dri/renderD*`), run **1 hardware-GPU worker** (`~1.6–2.3 fps` sustained, low RAM).
  - Do **not** spawn 4 parallel software SwiftShader workers on `≤ 8 GiB RAM` — they thrash swap down to `~0.12 fps` each.
- Protocol sequence:
  1. `Emulation.setDeviceMetricsOverride({ width, height, deviceScaleFactor: 1, mobile: false })`
  2. `Page.navigate({ url: 'file:///abs/path/scene.html' })`
  3. Wait for all `document.images` to resolve `complete` / `onload` / `onerror`.
  4. Assert `typeof window.renderAt === 'function'`.
  5. For each frame `f = 0 .. N-1` (`t = f / fps`):
     - Skip if `f_00000.jpg` already exists with `size > 5000` (resume-safe).
     - `Runtime.evaluate("window.renderAt(" + t.toFixed(5) + "); void 0;")`
     - `Runtime.evaluate("new Promise(r => requestAnimationFrame(r))", { awaitPromise: true })`
     - `Page.captureScreenshot({ format: 'jpeg', quality: 91 })` → write base64 to `frames/f_%05d.jpg`.
  6. Always kill the browser process inside `finally { browser.kill(); }` (never leave orphaned processes or kill unrelated browser sessions).

### 8.2 Encoding & Muxing Commands
Choose whichever backend is installed:

**Option A — FFmpeg (if available)**:
```bash
ffmpeg -y -framerate 30 -i frames/f_%05d.jpg -i music/audio_master.wav \
  -c:v libx264 -preset slow -crf 18 -pix_fmt yuv420p \
  -c:a aac -b:a 256k -ar 48000 -ac 2 \
  -movflags +faststart -shortest final.mp4
```

**Option B — GStreamer (verified fallback when `ffmpeg`/`ffprobe` are absent)**:
- Note: some minimal GStreamer builds lack `h264parse` — connect `x264enc` directly to `mux.`.
```bash
gst-launch-1.0 -q -e mp4mux name=mux faststart=true ! filesink location=final.mp4 \
  multifilesrc location=frames/f_%05d.jpg caps="image/jpeg,framerate=30/1" \
  ! jpegdec ! videoconvert ! video/x-raw,format=I420 \
  ! x264enc bitrate=9000 speed-preset=slow pass=quant quantizer=18 ! mux. \
  filesrc location=music/audio_master.wav ! wavparse ! audioconvert ! audioresample \
  ! avenc_aac bitrate=256000 ! mux.
```
- Probe: `gst-discoverer-1.0 final.mp4`
- Decode audio back to `48 kHz` float WAV for post-encode loudness check *(bind `qtdemux` pad explicitly — unlinked `qtdemux ! decodebin` fails with `not-linked (-1)`)*:
```bash
gst-launch-1.0 -q -e filesrc location=final.mp4 \
  ! qtdemux name=d d.audio_0 ! queue ! aacparse ! avdec_aac \
  ! audioconvert ! audioresample ! audio/x-raw,rate=48000,channels=2,format=F32LE \
  ! wavenc ! filesink location=verify/decoded.wav
```

---

## 9. Common Bugs & Prevention Checklist

| Symptom | Root Cause | Exact Fix |
|---|---|---|
| Acts disappear behind background canvas | `.layer` missing `z-index` above `#bgCanvas` | Set `.layer { position: absolute; inset: 0; z-index: 10; }` |
| Centered nested shapes spin off-pivot | Missing `position: absolute; left: 0; top: 0;` on child squares inside centered container | Explicitly anchor every child at `0,0` with negative half-size margins |
| Row of pills drifts off-center | Hardcoded absolute `left` coordinates ignoring text width | Use a flex container: `display:flex; flex-wrap:wrap; justify-content:center; gap:18px` |
| Wireframe doesn't line up with real UI | SVG `viewBox` / position mismatch against scaled image | Match SVG pixel width, height, and `(left, top)` directly to the rendered screenshot box |
| Blank dark screen mid-shutter wipe | Incoming act lacks opaque backdrop and waits until `B[i]` to reveal content | Add full-bleed opaque gradient background inside incoming act; start reveals at `B[i-1] + 0.08..0.12s` |
| Moving laser beam loses bright white center | Applying `clip-path` to a full-screen gradient leaves `#ffffff` stuck at stage `50%` | Render a thin dedicated bar div positioned directly on the moving seam edge |
| Dark triangular gap during diagonal wipe | Outgoing and incoming `clip-path: polygon(...)` use different slopes | Derive both polygons AND beam `midPx`/`angleDeg` from a single `(topX, botX)` pair |
| Circular iris opens over empty canvas | Outgoing act unmounts (`display: none`) before incoming iris finishes | Extend outgoing visibility condition to `t < tIrisEnd + 0.03s` |
| HUD text unreadable during dark→light wipe | `isLight` flips immediately at transition start while top corners are still dark | Delay `isLight` flip until iris clears top HUD (`~tStart + 0.24s`) |
| Faint doubled headlines during scene change | Cross-fading opacity of two acts sharing `top: 256px` | Replace opacity cross-fades with hard geometric iris, shutter, or diagonal wipes |
| Parallel browser render stalls | Multiple SwiftShader processes thrash swap on `≤ 8 GiB` RAM | Run 1 hardware-GPU worker with resume-safe frame skipping |
| Python dependency mismatch | Audio venv lacks `PIL`; system Python lacks `numpy`/`librosa`/`scipy` | Separate audio/math scripts (`venv` python) from image contact-sheet scripts (`system` python) |

---

## 10. Mandatory Verification Gates (Do Not Skip)

Execute every gate **in order** before declaring a video complete:

1. **Pre-render keyframe preview**: Render 16–20 representative timestamps spanning every act, tile into a labeled contact sheet, and inspect visually for framing, contrast, clipping, margins, and typography.
2. **Pre-render mid-transition wipe audit**: For **every** shutter, slash, and iris transition, render a 3-frame triplet (`tMid - 0.09s`, `tMid`, `tMid + 0.09s`), tile into a grid, and inspect for gaps, beam alignment, opaque coverage, ghost text, and HUD legibility.
3. **Full render integrity check**: Assert `frame_count == round(duration_s * fps)` and no zero-byte/corrupt JPEGs exist before muxing.
4. **Container & stream probe**: Confirm exact width, height, frame rate, duration (`within ±0.05 s` of trimmed audio), H.264 High/Main profile, AAC stereo `48 kHz`, and `faststart` metadata.
5. **Post-encode loudness audit**: Decode audio **out of the final MP4** (not just the pre-AAC WAV) and verify:
   - Integrated loudness: **`-14.0 ± 0.5 LUFS`**
   - True peak (4× oversampled): **`≤ -1.0 dBTP`**
   - Clipped samples (`|x| >= 1.0`): **`0`**
6. **Beat-quantization audit**: Programmatically check every major visual cue timestamp `t` against its target beat/kick/snare timestamp: `abs(round(t * fps) / fps - t) <= 0.5 / fps` (≤ `16.7 ms` at `30 fps`). Explicitly flag any cue aligned to the beat grid rather than a filtered transient array.
7. **Banned-string & workspace check**: Confirm `0` matches for banned/legacy names in scene HTML, scripts, and config JSON. Confirm untouched source/prior directories remain unmodified.
8. **End-to-end visual + audio playback review**: Watch and listen to the final MP4 across sequential non-overlapping time windows (e.g., `0–15 s`, `15–30 s`, `30–end` at `2 FPS` with audio enabled) to verify pacing, sync, visual clarity, and clean outro fade. Always disclose the sampled FPS honestly (e.g., `2 FPS` review windows plus explicit mid-wipe triplets rather than claiming every individual frame at `30/60 FPS` was viewed).

---

## 11. End-to-End Agent Workflow

1. Create isolated workspace folders (`music/`, `assets/`, `scenes/`, `frames/`, `verify/`, `scripts/`).
2. Clean/crop UI PNGs, check branding hygiene, and confirm target canvas/FPS.
3. Trim music on musical phrases (`40–60 s`), master to `-14.0 LUFS` (`≤ -5.0 dBTP` pre-AAC), and save `audio_master.wav`.
4. Run `~2.9 ms` multi-band analysis → export `beats.json`; inspect peak energy columns to map 6–10 acts onto natural drops, dips, snares, bridges, and silence holes.
5. Generate deterministic single-file `scene.html` embedding `beats.json`, easing/spring/impulse helpers, P1–P8 motion choreography, and exact geometric wipe math.
6. Run **Verification Gates 1–2** (keyframe sheet + mid-wipe triplets); fix every visual/math flaw and re-inspect before committing to the full render.
7. Clear stale frame files, render full JPEG sequence with resume-safe HW-GPU worker, assert exact frame count, and mux with FFmpeg or GStreamer.
8. Run **Verification Gates 4–8** on the rendered MP4. Fix and re-render if any gate fails; report exact measured metrics, verified caveats, and output paths.
