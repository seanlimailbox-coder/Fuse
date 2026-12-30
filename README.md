# Fuse 1.0.7 — Max for Live Dynamics, EQ & Mix-Bus Suite

> **Latest Release:** [Fuse v1.0.7](https://github.com/seanlimailbox-coder/Fuse/releases/tag/v1.0.7) · [Download `Fuse-MaxForLive-v1.0.7.zip`](https://github.com/seanlimailbox-coder/Fuse/releases/download/v1.0.7/Fuse-MaxForLive-v1.0.7.zip) (`18,469,068` B, SHA-256 `b0bb074ad890cb80080b187908f2dd882fafabbf2a1694f077537e13758c5410`) · [Technical Reference](https://github.com/seanlimailbox-coder/Fuse/releases/download/v1.0.7/Fuse-Technical-Reference.md)

**Fuse 1.0.7** is a nine-device Max for Live dynamics, EQ, and mix-bus suite for Ableton Live 12 (Max 9), complete with **117 tagged Live 12 presets**. Use **`Fuse Pro`** for a full five-module mastering and mix-bus strip, **`Fuse`** for a compact three-stage strip, **`Fuse EQ`** for 24-band dynamic and spectral equalization, or drop **`Fuse Comp`**, **`Fuse Color`**, **`Fuse Limit`**, **`Fuse Clip`**, **`Fuse Gate`**, and **`Fuse De-ess`** individually anywhere in a session with expanded controls.

Every `.amxd` is self-contained and cross-platform, bundling universal macOS (Apple silicon + Intel) and Windows x64 externals along with all UI scripts.

### New Features and Improvements in 1.0.7

- **New Device — Fuse EQ (+13 presets):** Added a compact, EQ Eight-inspired 24-band dynamic and spectral EQ powered by the Open EQ engine, available for both macOS (Apple silicon + Intel) and Windows x64. Includes **Stereo** (8 bands) plus independent **Left**, **Right**, **Mid**, and **Side** placements (4 bands each), **Zero**, **Analog**, and **Linear** phase modes (`Low` / `Med` / `High`), per-band **Link Q** and stepped cut slopes (`6 dB/oct` to `Brick`), collapsible **Sidechain** (`Source` / `Tap`, external-only **Mix** / **Gain**, per-band **Free Filter** with `12 | 24` slope) and **Dynamics / Spectral** drawers, decoupled **Auto Threshold** with manual **Attack** / **Release**, separated **SC Listen** and **Band Listen**, `Cmd`-drag range editing, `Opt`-drag Q, double-click reset, and a 60 Hz true-stereo Pre/Post spectrum analyzer (`Low` / `Med` / `High` resolution) that freezes when bypassed.
- **Native Sidechain Selectors:** Upgraded external sidechain **Source** and **Tap** popups to native Ableton Live selectors across all sidechain-equipped devices, widened slightly to align cleanly with surrounding controls.
- **Redesigned Magic EQ (Fuse Pro & Fuse EQ):** Reworked **Fuse Pro**'s **Magic** EQ mode and **Fuse EQ**'s `Master Magic` preset into a balanced 8-band stereo + Mid/Side curve with both low cuts removed for more natural low-end weight and a flat response at `Scale = 0%`.
- **Expanded Fuse Limit Timing Ranges:** Widened **Attack** (`0–10000 ms`) and **Release** (`20–2000 ms`) ranges in **Fuse Limit** to match Open Limiter while keeping manual values intact across mode switches.
- **Smooth Clipper Bypass (Fuse Pro):** Added a smooth `5 ms` bypass fade for the **Clip** stage in **Fuse Pro** and ensured zero-latency release when bypassed.
- **UI & Label Polish:** Aligned **Fuse EQ**'s **Band Listen** and **Settings** buttons flush with the **Dynamic** header and right-lane controls with refined vector icons, lifted and centered dial labels across **Fuse** and **Fuse Pro** (including **Amount**), kept knob and **Color** labels readable without double-dimming, and refreshed `ms` readouts for clean 3-significant-figure display.
- **Performance Improvements:** Significantly reduced **Fuse EQ** CPU usage in **Analog** dynamic mode (up to ~70% faster in multi-band dynamic tests), added fast paths for silent/flat bands and mono/flat-EQ spectrum analysis, and kept analyzer buffers lazily allocated until needed.

### Bug Fixes in 1.0.7

- Fixed sidechain **Source** / **Tap** dimming behavior across all sidechain devices so section-dimmed selectors remain clickable with legible text and arrows, and removed double-dimming on device bypass.
- Fixed an issue in **Fuse Pro** where non-external **SC Listen** in **EQ Pre Comp** mode did not capture the post-EQ signal before compression.
- Fixed a preset-generation bug in **Fuse EQ** where several static presets carried over stray dynamic/spectral flags; all 13 factory presets are now clean.
- Fixed **Fuse EQ** negative-**Scale** `Cmd`-drag direction, **Link Q** double-click Q restoration, single-channel Mid/Side spectral curve depth display, and undo analyzer flashing.

---

## Included Devices (`Fuse/` folder)

### 1. `Fuse Pro.amxd` — Five-Module Mix-Bus & Mastering Strip
Chains five independently bypassable processing stages (`Comp → EQ → Color → Clip → Limit`, or `EQ → Comp → Color → Clip → Limit` when **Pre** is enabled) with an expandable **Sidechain** drawer (`Color Ext.` + `Comp Filt.` + **SC Listen**):

- **Comp**: 9-mode Open Compressor (`Master`, `Bus`, `Clean`, `Punch`, `Level`, `Vocal`, `Vari-Mu`, `Pumping`, `Parallel`), `LA` toggle, automatable `Off/2×/4×` OS, `Thresh`, `Mix`, and `0–12 dB` mono GR meter with 3-second peak hold.
- **EQ**: 9-mode mastering EQ (`Shelves`, `Silk Air`, `Pultec Low`, `Tilt`, `Mid Bell`, `Filters`, `Contour`, `M/S Air`, `Magic`) with `Pre` routing toggle and `-48` to `0 dB` mono post-EQ **Out** meter (2-sig-fig unsigned peak readout, 3-second peak hold; latches above `0 dB` until clicked to reset).
- **Color**: 3-band dynamics and harmonic saturation (`Amount`, `Input`, `Color`, L/M/H meters). Releases its 151-sample latency at 48 kHz when bypassed.
- **Clip**: 9-mode oversampled clipper (`Hard`, `Punch`, `Soft`, `Smooth`, `Tight`, `Glue`, `MB Punch`, `MB Master`, `MB Velvet`) with automatable `Off/2×/4×` OS (default 4×), smooth `5 ms` bypass fade, `TP` toggle, `Thresh`, `Limit`, and `0–12 dB` mono GR meter.
- **Limit**: 9-mode True Peak limiter (`Impact`, `Contour`, `Force`, `Clear`, `Guard`, `Balance`, `Density`, `Glue`, `Instant`) with automatable `Off/2×/4×/8×` OS, `TP` toggle, `Gain`, `Ceiling`, and `0–12 dB` mono GR meter.

### 2. `Fuse.amxd` — Combined Mix-Bus Strip
Three independently bypassable stages (**Comp**, **Color**, **Limit**) with automatable oversampling on **Comp** and **Limit**, plus an expandable **Sidechain** drawer (`Color Ext.` routing for Color, `Comp Filt.` for Comp, and **SC Listen**).

### 3. `Fuse EQ.amxd` — 24-Band Dynamic & Spectral EQ
Powered by the Open EQ engine with 24 independent bands across **Stereo** (8 bands) and **Left** / **Right** / **Mid** / **Side** (4 bands each), **Zero**, **Analog**, and **Linear** phase modes (`Low` / `Med` / `High`), dynamic and spectral modes, per-band **Link Q** and stepped cut slopes (`6 dB/oct` to `Brick`), collapsible **Sidechain** drawer (external-only `Mix` / `Gain` and per-band `Free Filter` with `12 | 24` slope), collapsible **Dynamics / Spectral** drawer, decoupled **Auto Threshold** with manual **Attack** / **Release**, separated **SC Listen** and **Band Listen**, and a 60 Hz true-stereo Pre/Post spectrum analyzer (`Low` / `Med` / `High`).

### 4. `Fuse Comp.amxd` — Standalone Compressor
Expanded 9-mode compressor (`Master`, `Bus`, `Clean`, `Punch`, `Level`, `Vocal`, `Vari-Mu`, `Pumping`, `Classic`) with dedicated lightweight engine, **RMS** detection toggle, automatable `Off/2×/4×` OS, mode-independent `0–20 ms` `Look` (`1 ms` stepped compensation), `Ratio`, `Knee` (Auto/dimmed in `Vocal`), `Attack`, `Release`, `Thresh`, `Mix`, `Output`, `0–24 dB` stereo L/R GR meter, and **Sidechain** drawer.

### 5. `Fuse Color.amxd` — Standalone Three-Band Color
Compact three-band dynamics and harmonic saturation device with `Amount`, `Color`, `Input`, `Mix`, `Trim`, L/M/H dynamics meters with 3-second peak markers, and **Sidechain** drawer.

### 6. `Fuse Limit.amxd` — Standalone True Peak Limiter
Expanded 9-mode True Peak limiter with dedicated lightweight engine, automatable `Off/2×/4×/8×` OS, `TP` toggle, `Gain`, `Ceiling`, `Output`, `Attack` (`0–10000 ms`), `Release` (`20–2000 ms`), `Look`, split `Trans. Link` / `Rel. Link`, `0–12 dB` stereo L/R GR metering, and **Sidechain** drawer.

### 7. `Fuse Clip.amxd` — Standalone Oversampled Stereo Clipper
Built on the Open Clipper engine with automatable `Off/2×/4×` OS (default 4×) and no Sidechain drawer. Features 3 single-band modes (`Hard`, `Smooth Cla`, `Smooth Cub`) and 3 multiband modes (`MB Punch`, `MB Master`, `MB Velvet`) with tailored macro LCDs, `TP`, `Thresh`, `Limit`, `Input`, `Mix`, `Output`, and `0–12 dB` GR metering (mono in `Hard`, stereo L/R in Smooth and MB modes).

### 8. `Fuse Gate.amxd` — Standalone Stereo Gate
Built on the Open Gate engine with 4 modes (`Smooth`, `Peak`, `Expand`, `Tight`), `Flip`, `Thresh`, `Return` (hysteresis), `Output`, `Look` (default `1.0 ms`, `1 ms` stepped compensation), `Attack`, `Hold`, `Release`, `Range` (default `72 dB`), `0–72 dB` stereo L/R GR metering, and **Sidechain** drawer.

### 9. `Fuse De-ess.amxd` — Standalone Stereo De-esser
Built on the Open De-esser engine with automatable `Off/2×/4×` OS, 6 modes (`Vocal`, `Vocal Mid`, `Vocal Side`, `Allround`, `Mid`, `Side`), **Split** band toggle (default off = Wide Band), separate remembered `Link` / `Mid Only` / `Side Only`, `Look` (`0–15 ms`), `Input`, `Mix`, `Speed` (`±100%`), `Thresh`, exponential `Range` (`0–24 dB`), `Output`, `0–12 dB` GR meter, and **Sidechain** drawer (`HP/LP` & resonant `Band` with `12 | 24` slope, `Trigger` listen coupled to `SC Listen`, and `External`).

---

## Included Presets (`Fuse/Presets/`)

Includes **117 tagged Ableton Live 12 `.adv` presets** organized by device (with browser tag sidecars):
- **Fuse Pro**: 17 presets
- **Fuse Comp**: 14 presets
- **Fuse Clip**: 13 presets
- **Fuse EQ**: 13 presets
- **Fuse**: 12 presets
- **Fuse Color**: 12 presets
- **Fuse Limit**: 12 presets
- **Fuse Gate**: 12 presets
- **Fuse De-ess**: 12 presets

See **`Fuse-Technical-Reference.md`** for full signal flow, latency tables, mode parameters, multiband clipper macro formulas, metering details, and engine specifications.

---

## Installation

Unzip and copy the **`Fuse`** folder (containing all 9 `.amxd` devices and `Presets/`) into your Ableton User Library:

- **macOS:** `~/Music/Ableton/User Library/Presets/Audio Effects/Max Audio Effect/Fuse/`
- **Windows:** `%USERPROFILE%\Documents\Ableton\User Library\Presets\Audio Effects\Max Audio Effect\Fuse/`

Requires **Ableton Live 12** with **Max for Live (Max 9)**. Restart Ableton Live after updating to reload bundled externals and index presets.
