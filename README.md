# Fuse

**Fuse** is a seven-device Max for Live dynamics and mix-bus suite for **Ableton Live 12 (Max 9)**. This repository is a release hub for compiled packages and documentation.

## Download

- **Latest release:** [Fuse 1.0.5 (`Fuse-MaxForLive-v1.0.5.zip`)](https://github.com/seanlimailbox-coder/Fuse/releases/tag/v1.0.5) — ~15.4 MB
- **SHA-256:** `5a39ab54fe5a019067dc3f4f9300e62a8a596cbb44f9ab2f6d3918c502a4d306`
- **Technical Reference:** [`Fuse-Technical-Reference.md`](https://github.com/seanlimailbox-coder/Fuse/releases/download/v1.0.5/Fuse-Technical-Reference.md) — detailed signal flow, latency compensation, mode tables, multiband clipper formulas, DSP, and metering guide.
- **Platforms:** Self-contained cross-platform `.amxd` devices with universal macOS (Apple silicon + Intel) and Windows x64 externals.

## Included Devices (`Fuse/` folder)

- **`Fuse Pro.amxd`** — Five-module mix-bus and mastering strip chaining **Comp**, **EQ** (9 modes with `Pre`/`Post` routing toggle and `-48` to `0 dB` mono post-EQ `Out` meter), **Color**, **Clip** (9-mode 4× oversampled clipper: 6 single-band + 3 multiband), and **Limit**, with expandable **Sidechain** drawer (`Color Ext.` + `Comp Filt.`). Every bypassed stage releases its latency (`0` samples all bypassed, `3150` samples at 48 kHz all active).
- **`Fuse.amxd`** — Compact three-stage mix-bus strip chaining **Comp** (9 modes, sample-exact `LA`), **Color** (3-band dynamics & saturation; releases latency when bypassed), and **Limit** (9 modes), with expandable **Sidechain** drawer (`Color Ext.` + `Comp Filt.`).
- **`Fuse Comp.amxd`** — Standalone 9-mode compressor (`Master`, `Bus`, `Clean`, `Punch`, `Level`, `Vocal`, `Vari-Mu`, `Pumping`, `Classic`) on a dedicated lightweight engine, with **RMS** detection toggle, mode-independent `0–20 ms` `Look` (`1 ms` stepped compensation), `Ratio`/`Knee` (`Auto` and dimmed in `Vocal`), `Attack`, `Release`, `0–24 dB` stereo L/R gain-reduction metering, and **Sidechain** drawer.
- **`Fuse Color.amxd`** — Standalone 3-band dynamics and harmonic saturation device with `Amount`, `Color`, `Input`, `Mix`, `Trim`, L/M/H dynamics meters, and **Sidechain** drawer.
- **`Fuse Limit.amxd`** — Standalone 9-mode True Peak limiter on a dedicated lightweight engine (`Impact`, `Contour`, `Force`, `Clear`, `Guard`, `Balance`, `Density`, `Glue`, `Instant`) with `TP`, `Gain`, `Ceiling`, `Output`, `Attack`, `Release`, `Look`, split `Trans. Link` / `Rel. Link`, `0–12 dB` stereo L/R gain-reduction metering, and **Sidechain** drawer.
- **`Fuse Clip.amxd`** — Standalone 4× oversampled stereo clipper with 3 single-band modes (`Hard`, `Smooth Cla`, `Smooth Cub`) and 3 multiband modes (`MB Punch`, `MB Master`, `MB Velvet`) featuring tailored macro LCDs, `TP`, `Thresh`, `Limit`, `Input`, `Mix`, `Output`, and `0–12 dB` gain-reduction metering (mono in `Hard`, stereo L/R in Smooth and MB modes).
- **`Fuse Gate.amxd`** — Standalone stereo gate (`Smooth`, `Peak`, `Expand`, `Tight`) with `Flip`, `Thresh`, `Return`, `Output`, `Look` (default `1.0 ms`, `1 ms` stepped compensation), `Attack`, `Hold`, `Release`, `Range` (default `72 dB`), `0–72 dB` stereo L/R gain-reduction metering, and **Sidechain** drawer.

## Presets (`Fuse/Presets/`)

Includes **92 tagged Ableton Live 12 `.adv` presets** organized by device (all unique names, accurate exponential parameter encoding): **Fuse Pro** (17), **Fuse Comp** (14), **Fuse Clip** (13), **Fuse** (12), **Fuse Color** (12), **Fuse Limit** (12), and **Fuse Gate** (12).

## Installation

Unzip `Fuse-MaxForLive-v1.0.5.zip` and copy the **`Fuse`** folder into your Ableton User Library:

- **macOS:** `~/Music/Ableton/User Library/Presets/Audio Effects/Max Audio Effect/Fuse/`
- **Windows:** `%USERPROFILE%\Documents\Ableton\User Library\Presets\Audio Effects\Max Audio Effect\Fuse\`

Requires **Ableton Live 12** with **Max for Live (Max 9)**. Restart Ableton Live after updating to reload bundled externals and index presets.
