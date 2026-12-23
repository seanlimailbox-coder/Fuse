# Fuse

**Fuse** is a six-device Max for Live dynamics and mix-bus suite for **Ableton Live 12 (Max 9)**. This repository is a release hub for compiled packages only.

## Download

- **Latest release:** [Fuse 1.0.1 (`Fuse-MaxForLive-v1.0.1.zip`)](https://github.com/seanlimailbox-coder/Fuse/releases/tag/v1.0.1) — ~15 MB
- **SHA-256:** `2a96579c80de3b8fc779b95f9c5ba051f2c9239b419748ad3374f0fe875173c8`
- **Platforms:** Self-contained cross-platform `.amxd` devices with universal macOS (Apple silicon + Intel) and Windows x64 externals.

## Included Devices (`Fuse/` folder)

- **`Fuse.amxd`** — Combined mix-bus strip chaining 9-mode Compression, 3-band Character dynamics & saturation, and 9-mode True Peak Limiting, with an expandable Sidechain drawer (`External` routing + `Com Filter`).
- **`Fuse Compressor.amxd`** — Standalone compressor with 9 modes (`Master`, `Bus`, `Clean`, `Punch`, `Level`, `Vocal`, `Vari-Mu`, `Pumping`, `Classic`), per-mode stereo link and lookahead defaults, 1 ms stepped lookahead compensation, `Ratio`/`Knee`/`Attack`/`Release` controls, stereo L/R gain-reduction metering (`0–24 dB`), and Sidechain drawer.
- **`Fuse Color.amxd`** — Standalone 3-band Character dynamics & harmonic saturation module with `Amount`, `Color`, `Input`, `Mix`, `Trim`, L/M/H dynamics meters, and Sidechain drawer.
- **`Fuse Limiter.amxd`** — Standalone 9-mode True Peak limiter (`Impact`, `Contour`, `Force`, `Clear`, `Guard`, `Balance`, `Density`, `Glue`, `Instant`) with `TP`, `Gain`, `Ceiling`, `Output`, `Attack`, `Release`, `Look`, split `Trans. Link` / `Rel. Link`, stereo L/R gain-reduction metering (`0–12 dB`), and Sidechain drawer.
- **`Fuse Clipper.amxd`** — Standalone 4× oversampled stereo clipper (`Hard`, `Smooth Cla`, `Smooth Cub`) built on the Open Clipper engine with `TP`, `Thresh`, `Limit`, `Input`, independent `Knee` / `Softness` memory, `Release`, `Link`, `Mix`, and `Output`. Gain-reduction metering is mono in `Hard` mode and stereo L/R in Smooth modes.
- **`Fuse Gate.amxd`** — Standalone stereo gate (`Smooth`, `Peak`) built on the Open Gate engine with `Flip`, `Thresh`, `Return`, `Output`, `Look` (default `1.0 ms`, 1 ms stepped compensation), `Attack`, `Hold`, `Release`, `Range` (default `72 dB`), stereo L/R gain-reduction metering (`0–72 dB`, live tracking), and Sidechain drawer.

## Installation

Extract `Fuse-MaxForLive-v1.0.1.zip` and copy the `Fuse` folder into your Ableton User Library:

- **macOS:** `~/Music/Ableton/User Library/Presets/Audio Effects/Max Audio Effect/Fuse/`
- **Windows:** `%USERPROFILE%\Documents\Ableton\User Library\Presets\Audio Effects\Max Audio Effect\Fuse\`

Requires **Ableton Live 12** with **Max for Live (Max 9)**.
