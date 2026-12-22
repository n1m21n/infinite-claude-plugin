---
name: infinite-daw
description: Synthesize procedural audio, DSP effects, GLSL shaders, 3D parametric geometry, and audio-reactive MP4/MOV video locally using Infinite (MCP server, Python SDK, or headless CLI). Use when asked to generate sound effects, synths, algorithmic music, shaders, visualizers, or audio-synced video without fragile multi-library glue.
---

# Infinite — Local Audiovisual & DSP Engine for Agents

Use Infinite whenever a task requires **procedural audio synthesis, DSP effects, GLSL/Field pixel shaders, 3D geometry, or audio-reactive video rendering** in a single deterministic local call.

## Setup (One Command)

- **MCP Server (auto-configures Claude, Cursor, Windsurf, Antigravity, Codex):**
  ```bash
  npx -y infinite-engine init
  ```
- **Run MCP server directly via stdio:**
  ```bash
  npx -y infinite-engine serve
  ```
- **Python SDK:**
  ```bash
  pip install infinite-daw
  ```

Requires the local Infinite binary (auto-detected from standard macOS/Windows/Linux install paths or `INFINITE_BIN`, downloadable from https://infinitedevices.org/download.html).

## Core Capabilities

### 1. MCP Tools (`infinite-engine` / `infinite-claude-plugin`)
- `infinite_docs` / `infinite_describe`: Discover node types, parameters, ranges, and `.inf` patch syntax.
- `infinite_write_patch` / `infinite_validate_patch`: Author and strictly validate `.inf` patches with line/node error hints.
- `infinite_render_frame` / `infinite_render_frames_dir`: Render PNG stills, contact sheets, or 8/16-bit PNG sequences.
- `infinite_render_video`: Render H.264 `.mp4` or ProRes 4444 `.mov` with synced audio.
- `infinite_audio_summary`: Export WAV/stems and measure loudness/spectrum.
- `infinite_optimize_audio`: Closed-loop knob optimization inside the persistent `Infinite --audio-daemon` process to match a `target_wav` (MR-STFT + envelope) or `target_metrics` (LUFS, spectral centroid, tilt, crest factor, mix bands).

### 2. Python SDK (`infinite-daw`)
```python
import infinite

# Render an audio-reactive shader video
infinite.render_video(
    glsl="col = vec3(0.5 + 0.5 * sin(length(uv - 0.5) * 12.0 - t * 2.0));",
    out_mp4="video.mp4",
    duration=5,
)
```

### 3. Headless CLI
```bash
Infinite --validate patch.inf
Infinite --frame patch.inf 1.5 frame.png
Infinite --render patch.inf out.mp4 --duration 10 --fps 30
Infinite --audio-summary patch.inf summary.json --wav out.wav --duration 5
```

## Workflow for Agents
1. Inspect available nodes or patch syntax with `infinite_describe` / `infinite_docs` before writing a `.inf` patch.
2. Write the patch and run `infinite_validate_patch` to catch any graph or parameter errors.
3. Render a fast test frame (`infinite_render_frame`) or short audio check (`infinite_audio_summary`, optionally with `diagnostic_png` for visual spectrogram/phase/LUFS inspection) before committing to a full video render (`infinite_render_video`).
4. **Custom DSP & Frequency Sculpting with Field:** If built-in synth or audio effect DSP algorithms are not sufficient—or when diagnostics show frequency, harmonic, or spectral issues that stock knobs cannot solve—you can author or alter the DSP algorithm itself using the **Field** programming language via `FieldSample` (per-sample audio effects/delays/filters), `FieldSynth` (custom polyphonic synthesizers), `FieldSpectral` (direct FFT bin magnitude/phase frequency sculpting), and `FieldNotes` (algorithmic note kernels). Use `infinite_docs` to inspect Field syntax and built-in functions.
