# Fuse 1.0.8 — Max for Live Dynamics, EQ & Mix-Bus Suite

> **Latest Release:** [Fuse v1.0.8](https://github.com/seanlimailbox-coder/Fuse/releases/tag/v1.0.8) · [Download `Fuse-MaxForLive-v1.0.8.zip`](https://github.com/seanlimailbox-coder/Fuse/releases/download/v1.0.8/Fuse-MaxForLive-v1.0.8.zip) (`18,494,003` B, SHA-256 `29894b84a50892911bf64169058e93fe0349d0a3ae33c458359c44d47383b76b`) · [Technical Reference](https://github.com/seanlimailbox-coder/Fuse/releases/download/v1.0.8/Fuse-Technical-Reference.md)

**Fuse 1.0.8** is a nine-device Max for Live dynamics, EQ, and mix-bus suite for Ableton Live 12 (Max 9), complete with **117 tagged Live 12 presets**. Use **`Fuse Pro`** for a full five-module mastering and mix-bus strip, **`Fuse`** for a compact three-stage strip, **`Fuse EQ`** for 24-band dynamic and spectral equalization, or drop **`Fuse Comp`**, **`Fuse Color`**, **`Fuse Limit`**, **`Fuse Clip`**, **`Fuse Gate`**, and **`Fuse De-ess`** individually anywhere in a session with expanded controls.

Every `.amxd` is self-contained and cross-platform, bundling universal macOS (Apple silicon + Intel) and Windows x64 externals along with all UI scripts.

### New Features and Improvements in 1.0.8

- **Expanded View & Vertical Band Strip (Fuse EQ):** Added an **Expand** toggle in the Settings panel (replacing the visible **Spectrum Tilt** menu while keeping **Spectrum Tilt** automatable in Live). When expanded, the spectrum grows to a wider view and the eight band cards stack vertically beside it with L/R/M/S channels arranged in the top four slots. The expanded state saves and recalls with your device inside Live Sets, duplicates, and copy-paste.
- **Three Per-Band Sidechain Inputs (Fuse EQ):** Added **In1**, **In2**, and **In3** sidechain input routing colored with the theme's Low, Mid, and High accents so each of the 24 bands can listen to its own external key source.
- **Keyboard & Interaction Polish (Fuse EQ):** Press Backspace/Delete while the spectrum display or band strip is focused to disable the selected band(s). Range dragging now clamps smoothly at the display edges without leaving cursor residue, and the **Band Listen**, **Settings**, **SC Listen**, and drawer toggle buttons support full keyboard focus with crisp Live-matched focus rings.
- **Smoother Automation & Lower CPU Overhead:** Reduced background UI redraws and state saves during heavy **Fuse EQ** automation, decoupled **Fuse De-ess** HPF/LPF controls so automation envelopes never overwrite each other, and added further **Fuse EQ** CPU optimizations for extra sidechains, mono L/R spectral keys, and linear-phase processing.
- **Visual Polish Across the Suite:** Improved dimming behavior on **Fuse EQ**'s bottom/vertical band strip and filter type menu to match EQ Eight, aligned and centered the `Threshold` header in **Fuse EQ**'s Dynamics drawer, kept **Fuse EQ**'s Free Filter controls editable (and dimmed) in Spectral mode, and made drawer triangles and **SC Listen** buttons focusable across the suite.

### Bug Fixes in 1.0.8

- **Smoother Oversampling & Mode Switching:** Eliminated audio-thread stalls when automating **Oversampling** in **Fuse**, **Fuse Pro**, and **Fuse Comp**; bridged **Oversampling** resets in **Fuse De-ess** and **Fuse Clip** to prevent sharp dropouts; and added smooth crossfading for rapid mode changes and stage enable/disable toggles in **Fuse Pro**'s EQ.
- **Aligned & Fresh Sidechain Audition:** Delay-aligned **SC Listen** across **Fuse**, **Fuse Pro**, **Fuse Comp**, **Fuse Color**, **Fuse Gate**, **Fuse Limit**, and **Fuse De-ess** so monitored keys line up with reported device latency, and cleared old audio from the audition buffer whenever listening is re-enabled.
- **Fuse EQ Reliability Fixes:** Fixed a bandwidth drift bug in **Link Q** during gain round trips, reset **Spectral** Auto Threshold references when switching between In1 / In2 / In3, resolved stale linear-phase resolution after rapid High → Low → Med switching, improved sidechain routing menu updates when switching slots or missing tracks, and added nonfinite-input protection across all nine devices.
- **Fuse De-ess Cutoff Handling:** Removed reciprocal feedback between **HPF** and **LPF** controls so automated envelopes remain independent while the detector continues to enforce a valid upper bound internally.
- **Restored Controls & Clean Parameter Ordering:** Resolved all parameter-order collisions across the suite and ensured every device ships with matching versioned UI scripts and refreshed preset size references.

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
Powered by the Open EQ engine with an **Expand** view toggle (wider spectrum + vertical 8-band strip), 24 independent bands across **Stereo** (8 bands) and **Left** / **Right** / **Mid** / **Side** (4 bands each), **Zero**, **Analog**, and **Linear** phase modes (`Low` / `Med` / `High`), dynamic and spectral modes, per-band **Link Q** and stepped cut slopes (`6 dB/oct` to `Brick`), collapsible **Sidechain** drawer (three per-band inputs **In1/In2/In3**, external-only `Mix` / `Gain`, and per-band `Free Filter` with `12 | 24` slope), collapsible **Dynamics / Spectral** drawer, decoupled **Auto Threshold** with manual **Attack** / **Release**, separated **SC Listen** and **Band Listen**, and a 60 Hz true-stereo Pre/Post spectrum analyzer (`Low` / `Med` / `High`).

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
