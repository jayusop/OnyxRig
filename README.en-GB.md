<p align="center">
  <a href="README.md">한국어</a> · <a href="README.en.md">English (US)</a> · <b>English (UK)</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.fr.md">Français</a>
</p>

<p align="center">
  <img src="docs/icon.png" width="128" alt="Onyx Rig">
</p>

<h1 align="center">Onyx Rig</h1>

<p align="center">
  Guitar multi-effects plug-in for macOS · VST3 · AU · Standalone<br>
  <a href="https://github.com/jayusop/OnyxRig/releases/latest"><b>⬇ Download Latest</b></a> ·
  <a href="https://jayusop.github.io/OnyxRig/?lang=en-GB">Website</a>
</p>

<p align="center">
  <img alt="macOS 12+" src="https://img.shields.io/badge/macOS-12%2B-ff8a2e">
  <img alt="Apple Silicon / Intel" src="https://img.shields.io/badge/Apple%20Silicon%20%2F%20Intel-supported-ff3b30">
  <img alt="VST3 · AU · Standalone" src="https://img.shields.io/badge/VST3%20%C2%B7%20AU%20%C2%B7%20Standalone-plug--in-4fc3ff">
  <img alt="Free · AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3fb950">
  <img alt="Release" src="https://img.shields.io/github/v/release/jayusop/OnyxRig?color=e0245e">
</p>

---

A macOS guitar plug-in that puts the workflow of a hardware multi-effects unit — **block chain**, **6-knob editing**, **patch banks**, **CTL switches**, **expression pedal** and **tuner** — on a black panel. Every amp, cabinet and effect model is an original DSP design; no BOSS/Roland logos, names or assets are used.

> Requirements: macOS 12 Monterey or later (Apple Silicon / Intel universal)<br>
> Formats: VST3 · AU · Standalone app

## Installation

1. Download `OnyxRig-macOS.zip` from [Releases](https://github.com/jayusop/OnyxRig/releases/latest) and unzip it.
2. Copy the formats you use into these folders. (In Finder, <kbd>⌘</kbd><kbd>⇧</kbd><kbd>G</kbd> jumps straight to a path.)
   ```
   Onyx Rig.vst3       →  ~/Library/Audio/Plug-Ins/VST3/
   Onyx Rig.component  →  ~/Library/Audio/Plug-Ins/Components/
   Onyx Rig.app        →  /Applications/
   ```
3. This personally distributed plug-in isn't notarised by Apple, so macOS may block it. Plug-ins open inside your DAW, where an **Open Anyway** button may never appear — remove the quarantine flag in Terminal instead:
   ```bash
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"Onyx Rig.vst3"
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/"Onyx Rig.component"
   xattr -dr com.apple.quarantine /Applications/"Onyx Rig.app"
   ```
4. Rescan plug-ins in your DAW and insert **Onyx Audio › Onyx Rig** on a guitar track. The standalone app asks for **Microphone** access on first launch (for your audio interface input) → **Allow**.

> After updating, the new bundles carry the quarantine flag again, so run the step 3 commands once more.

## Features

| Area | Features |
|---|---|
| Block chain | WAH · COMP · OD1 · OD2 · AMP(1‖2) · NS · EQ1 · EQ2 · FX1–3 · DLY1–2 · REV · FV — drag to reorder, click-free on/off and model switching |
| Amps | 11 models (Crystal Clean to Ultra Metal), parallel dual amps with pan and A/B balance, BRIGHT · SAG |
| Cabinets | 8 models + user IRs (WAV/AIFF), 4 mics · position · distance · room |
| OD/DS | 12 models × 2 blocks (Boost, Blues OD, Classic Dist, Muff Fuzz, Octa Fuzz and more) |
| FX | 14 models × 3 blocks (Chorus, Dimension, Flanger, Phaser, Rotary, Uni-V, Pitch Shift, Slicer and more) |
| Delay · Reverb | 6 delays × 2 (Digital/Analog/Tape/Ping-Pong/Modulate/Reverse), 5 reverbs, spillover |
| Other blocks | 4 compressors, 4 wahs, noise suppressor, 2 parametric EQs, foot volume, tuner |
| Patches | 20 presets + 200 user slots (U01-1 … U50-4), `.onyxpatch` import/export, shared by every instance |
| Controls | 6-knob editing, BANK ▼▲ → 1–4, CTL 1–3 (block toggle / tap tempo / tuner / AMP A·B), expression pedal (MIDI CC#11), host tempo sync, MIDI program change |

## Sound engine

- **Tube circuit modelling**: cascaded triode stages, an analytic TMB tone stack, push-pull power amp and output transformer. Non-linear stages are oversampled at about 384 kHz internally.
- **Minimum-phase cabinet IRs**: synthesised from speaker, enclosure and mic models and run through zero-latency partitioned convolution.
- **Matched levels**: every amp sits at −18 dBFS RMS at GAIN 50. Aliasing below −55 dB on high-gain amps, −64 dB on clean/crunch.
- **Light load**: even a dual-amp patch uses about 9% of one Apple M-series core. Passes `auval`; no network access, no personal data collected.

## Notes / Limitations

- GT-1000 patch files (.tsl) from BOSS Tone Studio aren't read — the similarity is in block layout and workflow.
- There's no looper, harmonist or external SEND/RETURN.
- The AU registers as a plain effect (`aufx`), so Logic doesn't pass MIDI (PC/CC) to it (VST3/Standalone work).
- The built-in cabinets are synthesised IRs. Load real miked IRs via MENU › Load User IR.

## Licence

Onyx Rig is free software under the **GNU AGPL v3 (or any later version)**. It uses the JUCE framework under the AGPLv3.

- Use it free for any purpose — personal, professional or commercial music production. Anything you record with it is entirely yours.
- Get the source code, study it, change it and redistribute it. Modified versions you distribute must be released under the same AGPL with their source code.
- Provided "as is", without warranty of any kind.

Full text: [LICENSE](LICENSE) · Source code: [jayusop/OnyxRig-Dev](https://github.com/jayusop/OnyxRig-Dev)<br>
BOSS and GT-1000 are trademarks of Roland Corporation. This project is not affiliated with Roland/BOSS.

## Credits & Contact

- Framework: [JUCE](https://juce.com) (AGPLv3) · third-party notices in each bundle at `Contents/Resources/THIRD_PARTY_NOTICES.txt`
- Bug reports: [Issues](https://github.com/jayusop/OnyxRig/issues) · email jayusop@gmail.com
