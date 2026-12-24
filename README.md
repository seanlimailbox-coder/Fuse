# Fuse

**Fuse** is a seven-device Max for Live dynamics and mix-bus suite for **Ableton Live 12 (Max 9)**. This repository is a release hub for compiled packages and documentation.

## Download

- **Latest release:** [Fuse 1.0.3 (`Fuse-MaxForLive-v1.0.3.zip`)](https://github.com/seanlimailbox-coder/Fuse/releases/tag/v1.0.3) — ~19.4 MB
- **SHA-256:** `6569a29faa55e9f8d12c1b2522afd0ffdb8e7beadab17cd136b5f3a105c67a9c`
- **Technical Reference:** [`Fuse-Technical-Reference.md`](https://github.com/seanlimailbox-coder/Fuse/releases/download/v1.0.3/Fuse-Technical-Reference.md) — detailed signal flow, latency compensation, mode tables, DSP, and metering guide.
- **Platforms:** Self-contained cross-platform `.amxd` devices with universal macOS (Apple silicon + Intel) and Windows x64 externals.

## Included Devices (`Fuse/` folder)

- **`Fuse Pro.amxd`** — Five-module mix-bus and mastering strip chaining **Comp**, **EQ** (9 modes with `Pre`/`Post` routing toggle and `-48` to `0 dB` mono post-EQ `Out` meter), **Color**, **Clip** (9-mode 4× oversampled clipper), and **Limit**, with expandable **Sidechain** drawer. Every bypassed stage releases its latency (`0` samples all bypassed, `3150` samples at 48 kHz all active).
- **`Fuse.amxd`** — Compact three-stage mix-bus strip chaining **Comp** (9 modes, sample-exact `LA`), **Color** (3-band dynamics & saturation; releases latency when bypassed), and **Limit** (9 modes), with expandable **Sidechain** drawer.
- **`Fuse Comp.amxd`** — Standalone 9-mode compressor (`Master`, `Bus`, `Clean`, `Punch`, `Level`, `Vocal`, `Vari-Mu`, `Pumping`, `Classic`) with `0–24 dB` stereo L/R gain-reduction metering, editable `Look`/`Ratio`/`Knee`/`Attack`/`Release`, persistent per-mode **Lookahead** memory (`1 ms` stepped compensation), and **Sidechain** drawer.
- **`Fuse Color.amxd`** — Standalone 3-band dynamics and harmonic saturation device with `Amount`, `Color`, `Input`, `Mix`, `Trim`, L/M/H dynamics meters, and **Sidechain** drawer.
- **`Fuse Limit.amxd`** — Standalone 9-mode True Peak limiter (`Impact`, `Contour`, `Force`, `Clear`, `Guard`, `Balance`, `Density`, `Glue`, `Instant`) with `TP`, `Gain`, `Ceiling`, `Output`, `Attack`, `Release`, `Look`, split `Trans. Link` / `Rel. Link`, `0–12 dB` stereo L/R gain-reduction metering, and **Sidechain** drawer.
- **`Fuse Clip.amxd`** — Standalone 4× oversampled stereo clipper (`Hard`, `Smooth Cla`, `Smooth Cub`) with `TP`, `Thresh`, `Limit`, `Input`, independent remembered `Knee` / `Softness`, `Release`, `Link`, `Mix`, `Output`, and `0–12 dB` gain-reduction metering (mono in `Hard`, stereo L/R in Smooth).
- **`Fuse Gate.amxd`** — Standalone stereo gate (`Smooth`, `Peak`) with `Flip`, `Thresh`, `Return`, `Output`, `Look` (default `1.0 ms`, `1 ms` stepped compensation), `Attack`, `Hold`, `Release`, `Range` (default `72 dB`), `0–72 dB` stereo L/R gain-reduction metering, and **Sidechain** drawer.

## Presets (`Fuse/Presets/`)

Includes **86 tagged Ableton Live 12 `.adv` presets** organized by device: **Fuse Pro** (14) and **Fuse**, **Fuse Comp**, **Fuse Color**, **Fuse Limit**, **Fuse Clip**, **Fuse Gate** (12 each).

## Installation

Extract `Fuse-MaxForLive-v1.0.3.zip` and copy the `Fuse` folder into your Ableton User Library:

- **macOS:** `~/Music/Ableton/User Library/Presets/Audio Effects/Max Audio Effect/Fuse/`
- **Windows:** `%USERPROFILE%\Documents\Ableton\User Library\Presets\Audio Effects\Max Audio Effect\Fuse\`

Requires **Ableton Live 12** with **Max for Live (Max 9)**. Restart Ableton Live after updating to reload bundled externals and index presets.
