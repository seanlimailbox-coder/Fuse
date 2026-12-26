# Fuse 1.0.6 — Max for Live Dynamics & Mix-Bus Suite

> **Latest Release:** [Fuse v1.0.6](https://github.com/seanlimailbox-coder/Fuse/releases/tag/v1.0.6) · [Download `Fuse-MaxForLive-v1.0.6.zip`](https://github.com/seanlimailbox-coder/Fuse/releases/download/v1.0.6/Fuse-MaxForLive-v1.0.6.zip) (`16,085,191` B, SHA-256 `74ce0aefec92285b92d7e3556ab7e62b85d80cf7bcdd7d02ca4e8fda0ddb43ce`) · [Technical Reference](https://github.com/seanlimailbox-coder/Fuse/releases/download/v1.0.6/Fuse-Technical-Reference.md)

**Fuse 1.0.6** is an eight-device Max for Live dynamics and mix-bus suite for Ableton Live 12 (Max 9), complete with **104 tagged Live 12 presets**. Use **`Fuse Pro`** for a full five-module mastering and mix-bus strip, **`Fuse`** for a compact three-stage strip, or drop **`Fuse Comp`**, **`Fuse Color`**, **`Fuse Limit`**, **`Fuse Clip`**, **`Fuse Gate`**, and **`Fuse De-ess`** individually anywhere in a session with expanded controls.

Every `.amxd` is self-contained and cross-platform, bundling universal macOS (Apple silicon + Intel) and Windows x64 externals along with all UI scripts.

### New Features and Improvements in 1.0.6

- **New Device — Fuse De-ess (+12 presets):** Added a dedicated stereo de-esser powered by the Open De-esser engine, featuring 6 modes (**Vocal**, **Vocal Mid**, **Vocal Side**, **Allround**, **Mid**, **Side**), a **Split** band toggle (default off for Wide Band processing), separate remembered **Link**, **Mid Only**, and **Side Only** controls per mode placement, **Thresh**, exponential **Range** (`0–24 dB`, softer low-range curve), **Output**, **Look** (`0–15 ms`), **Input**, **Mix**, and **Speed** (`±100%` subtle timing scale). Includes a redesigned sidechain drawer with **HP/LP** (`12` / `24 dB/oct`) and resonant **Band** (`12` / `24 dB/oct`) filtering, a **Trigger** listen toggle (**T**) coupled to **SC Listen**, and **External** sidechain input.
- **Sidechain Listen & Refined Sidechain Rail:** Added a Live-matched **SC Listen** headphone button and redesigned the disclosure button and status light across all sidechain-equipped devices. Active colors now adapt cleanly in both light and dark Live themes, and **Fuse** / **Fuse Pro** automatically highlight the active listened button (**Color Ext.** or **Comp Filt.**) in solo blue.
- **Right-Click Oversampling:** Right-click the main mode selector on standalone devices (or the module enable button in **Fuse** / **Fuse Pro**) to enable oversampling: **Off / 2× / 4×** on **Comp**, **Clip** (default 4×), and **De-ess**, and **Off / 2× / 4× / 8×** on **Limit**. Exposed as automatable parameters in Live and kept out of presets.
- **Expanded Sidechain Filter:** Raised the regular sidechain filter **Freq** range from `20 Hz–10 kHz` to **`20 Hz–20 kHz`** and upgraded the **Slp** toggle to a clean **`12 | 24`** tab selector across all devices.
- **Preset-Controlled Sidechain Drawer:** The sidechain drawer open/close state now saves inside Live Sets and `.adv` presets without adding an automation lane (automatically opening for dedicated external-sidechain presets and **Fuse De-ess** presets).
- **Clearer Automation & Push Shortnames:** Disambiguated duplicate shortnames across **Fuse** and **Fuse Pro** with module prefixes (`Comp`, `EQ`, `Color`, `Clip`, `Limit`), renamed sidechain gains to **`Ext Gain`** and **`Filter Gain`**, and renamed `24 dB` to **`SC Slope`** — while preserving the clean original on-screen dial labels inside every device.
- **Performance Improvements:** Reduced unnecessary filtering and dry-delay blending work in **Fuse De-ess** when Mix is at 100%, cached gain calculations, and optimized key-delay handling in **Comp**.

### Bug Fixes in 1.0.6

- Fixed an issue where switching the regular sidechain filter slope to **`24 dB/oct`** had no effect on devices with the standard sidechain drawer.
- Fixed overdamped **`Low Cut` / `High Cut`** (`12` and `24 dB/oct`) sidechain filter rolloff across **Fuse**, **Fuse Pro**, **Fuse Comp**, **Fuse Color**, **Fuse Limit**, **Fuse Gate**, and **`HP/LP 12`** in **Fuse De-ess**, restoring flat Butterworth passband response (`-3 dB` at cutoff).
- Fixed an edge case where external key delay could be slightly under-compensated at high oversampling rates combined with maximum lookahead in **Comp**.

---

## Included Devices (`Fuse/` folder)

### 1. `Fuse Pro.amxd` — Five-Module Mix-Bus & Mastering Strip
Chains five independently bypassable processing stages (`Comp → EQ → Color → Clip → Limit`, or `EQ → Comp → Color → Clip → Limit` when **Pre** is enabled) with an expandable **Sidechain** drawer (`Color Ext.` + `Comp Filt.` + **SC Listen**):

- **Comp**: 9-mode Open Compressor (`Master`, `Bus`, `Clean`, `Punch`, `Level`, `Vocal`, `Vari-Mu`, `Pumping`, `Parallel`), `LA` toggle, right-click `Off/2×/4×` OS, `Thresh`, `Mix`, and `0–12 dB` mono GR meter with 3-second peak hold.
- **EQ**: 9-mode mastering EQ (`Shelves`, `Silk Air`, `Pultec Low`, `Tilt`, `Mid Bell`, `Filters`, `Contour`, `M/S Air`, `Magic`) with `Pre` routing toggle and `-48` to `0 dB` mono post-EQ **Out** meter (2-sig-fig unsigned peak readout, 3-second peak hold; latches above `0 dB` until clicked to reset).
- **Color**: 3-band dynamics and harmonic saturation (`Amount`, `Input`, `Color`, L/M/H meters). Releases its 151-sample latency at 48 kHz when bypassed.
- **Clip**: 9-mode oversampled clipper (`Hard`, `Punch`, `Soft`, `Smooth`, `Tight`, `Glue`, `MB Punch`, `MB Master`, `MB Velvet`) with right-click `Off/2×/4×` OS (default 4×), `TP` toggle, `Thresh`, `Limit`, and `0–12 dB` mono GR meter.
- **Limit**: 9-mode True Peak limiter (`Impact`, `Contour`, `Force`, `Clear`, `Guard`, `Balance`, `Density`, `Glue`, `Instant`) with right-click `Off/2×/4×/8×` OS, `TP` toggle, `Gain`, `Ceiling`, and `0–12 dB` mono GR meter.

### 2. `Fuse.amxd` — Combined Mix-Bus Strip
Three independently bypassable stages (**Comp**, **Color**, **Limit**) with right-click oversampling on **Comp** and **Limit**, plus an expandable **Sidechain** drawer (`Color Ext.` routing for Color, `Comp Filt.` for Comp, and **SC Listen**).

### 3. `Fuse Comp.amxd` — Standalone Compressor
Expanded 9-mode compressor (`Master`, `Bus`, `Clean`, `Punch`, `Level`, `Vocal`, `Vari-Mu`, `Pumping`, `Classic`) with dedicated lightweight engine, **RMS** detection toggle, right-click `Off/2×/4×` OS, mode-independent `0–20 ms` `Look` (`1 ms` stepped compensation), `Ratio`, `Knee` (Auto/dimmed in `Vocal`), `Attack`, `Release`, `Thresh`, `Mix`, `Output`, `0–24 dB` stereo L/R GR meter, and **Sidechain** drawer.

### 4. `Fuse Color.amxd` — Standalone Three-Band Color
Compact three-band dynamics and harmonic saturation device with `Amount`, `Color`, `Input`, `Mix`, `Trim`, L/M/H dynamics meters with 3-second peak markers, and **Sidechain** drawer.

### 5. `Fuse Limit.amxd` — Standalone True Peak Limiter
Expanded 9-mode True Peak limiter with dedicated lightweight engine, right-click `Off/2×/4×/8×` OS, `TP` toggle, `Gain`, `Ceiling`, `Output`, `Attack`, `Release`, `Look`, split `Trans. Link` / `Rel. Link`, `0–12 dB` stereo L/R GR metering, and **Sidechain** drawer.

### 6. `Fuse Clip.amxd` — Standalone Oversampled Stereo Clipper
Built on the Open Clipper engine with right-click `Off/2×/4×` OS (default 4×) and no Sidechain drawer. Features 3 single-band modes (`Hard`, `Smooth Cla`, `Smooth Cub`) and 3 multiband modes (`MB Punch`, `MB Master`, `MB Velvet`) with tailored macro LCDs, `TP`, `Thresh`, `Limit`, `Input`, `Mix`, `Output`, and `0–12 dB` GR metering (mono in `Hard`, stereo L/R in Smooth and MB modes).

### 7. `Fuse Gate.amxd` — Standalone Stereo Gate
Built on the Open Gate engine with 4 modes (`Smooth`, `Peak`, `Expand`, `Tight`), `Flip`, `Thresh`, `Return` (hysteresis), `Output`, `Look` (default `1.0 ms`, `1 ms` stepped compensation), `Attack`, `Hold`, `Release`, `Range` (default `72 dB`), `0–72 dB` stereo L/R GR metering, and **Sidechain** drawer.

### 8. `Fuse De-ess.amxd` — Standalone Stereo De-esser
Built on the Open De-esser engine with right-click `Off/2×/4×` OS, 6 modes (`Vocal`, `Vocal Mid`, `Vocal Side`, `Allround`, `Mid`, `Side`), **Split** band toggle (default off = Wide Band), separate remembered `Link` / `Mid Only` / `Side Only`, `Look` (`0–15 ms`), `Input`, `Mix`, `Speed` (`±100%`), `Thresh`, exponential `Range` (`0–24 dB`), `Output`, `0–12 dB` GR meter, and **Sidechain** drawer (`HP/LP` & resonant `Band` with `12 | 24` slope, `Trigger` listen coupled to `SC Listen`, and `External`).

---

## Included Presets (`Fuse/Presets/`)

Includes **104 tagged Ableton Live 12 `.adv` presets** organized by device (with browser tag sidecars):
- **Fuse Pro**: 17 presets
- **Fuse Comp**: 14 presets
- **Fuse Clip**: 13 presets
- **Fuse**: 12 presets
- **Fuse Color**: 12 presets
- **Fuse Limit**: 12 presets
- **Fuse Gate**: 12 presets
- **Fuse De-ess**: 12 presets

See **`Fuse-Technical-Reference.md`** for full signal flow, latency tables, mode parameters, multiband clipper macro formulas, metering details, and engine specifications.

---

## Installation

Unzip and copy the **`Fuse`** folder (containing all 8 `.amxd` devices and `Presets/`) into your Ableton User Library:

- **macOS:** `~/Music/Ableton/User Library/Presets/Audio Effects/Max Audio Effect/Fuse/`
- **Windows:** `%USERPROFILE%\Documents\Ableton\User Library\Presets\Audio Effects\Max Audio Effect\Fuse\`

Requires **Ableton Live 12** with **Max for Live (Max 9)**. Restart Ableton Live after updating to reload bundled externals and index presets.
