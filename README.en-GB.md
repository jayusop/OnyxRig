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

<p align="center">
  <img src="docs/screenshot.jpg" width="860" alt="Onyx Rig">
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
| Patches | 270 factory patches (P01–P68: 20 core + a 250-patch sound list, including 15 bass guitar and 5 jam patches) + 200 user slots (U01-1 … U50-4), `.onyxpatch` import/export, shared by every instance |
| Display | Blue backlit LCD (glow, pixel matrix) and lit footswitch scribble strips |
| Controls | 6-knob editing, BANK ▼▲ → 1–4, CTL 1–3 (block toggle / tap tempo / tuner / AMP A·B), expression pedal (MIDI CC#11), host tempo sync, MIDI program change |

## Factory presets (270)

P01–P05 are the core banks and P06–P68 the sound list. P63-3 to P67-1 are bass guitar patches; P67-2 to P68-2 are jam patches.

<details>
<summary>Show the full list</summary>

| Bank | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| **P01** | CRYSTAL CHORUS | BLACK PANEL SPRING | ROTARY CLEAN | FUNK WAH |
| **P02** | TWEED BLUES | BRIT CHIME | PLEXI CRUNCH | VIBE BLUES |
| **P03** | BRIT 800 ROCK | BOUTIQUE LEAD | MARK SOLO | PITCH OCTAVE LEAD |
| **P04** | HI-GAIN RHYTHM | MODERN METAL | RECTO DOOM | DUAL AMP STACK |
| **P05** | AMBIENT SWELL | FUZZ ROYALE | OCTA FUZZ LEAD | SHOEGAZE WALL |
| **P06** | PREMIUM DRIVE | DEEP SHIMMER REV | POWER OF X-DRIVE | MODERN LD-CL |
| **P07** | MULTIBAND CRUNCH | 3D CRYSTAL CHORUS | FUZZ LEAD | RECT 57 SL PN TW |
| **P08** | COUNTRY TWANG | GUITAR PAD 01 | ROTATOR | CLEAN & AG MIX |
| **P09** | BURNING VIOLET | PHAT GAINER | MILD ORGAN SPACE | DIAMOND/CRUNCH |
| **P10** | PEDAL POWER | PATTERN DELAY X | SINGLE COIL AC | CRYSTAL CLOUDS |
| **P11** | TREMOLO REVERB | JAZZ HOLLOW | DRY MAX-DRIVE | BASS+GUITAR MIX |
| **P12** | FOOT VOL DRV CTL | SIMPLE TWEED 87 | DOUBLE AMP | CLEAN CHO/DLY |
| **P13** | 12 STRUNG | SHRED LEAD | CRUNCHED | CTL2:WARP LEAD |
| **P14** | JUGGER FLAT LD | BRIT ROCK 1978 | CLEAN COMBO | DRIVEN DELUXE |
| **P15** | MS CLEAN | RICH ACOUSTIC | TWO SPEED TREM | BOOSTED MAX |
| **P16** | OCTFUZZ LEAD | PSYCHEDELIC BLUES | BRITISH CRUNCH | FUNKY RHYTHM |
| **P17** | LOW AND DIRTY | WAH SOLO | FUSION LEAD | OVERTONES |
| **P18** | MONO SYNTH LEAD | ROCKABILLY CUTZ | CRUNCH VIB/CHO-1 | MAXIMUM 451 BEND |
| **P19** | MELLOW JAZZ CLN | CRYSTAL OCT FUZZ | BRIT STACK 57 | VINTAGE SPACE |
| **P20** | BRIT WALL | WILD STEREO | SPRINGY BLUES | VINTAGE VIBE |
| **P21** | GIG READY | GREEN STEW | EDGY DELAY | ORCHESTRAL STACK |
| **P22** | DELUXE CRUNCH | DEFRETTER | STEREO TREMOLO | FLYING WAH |
| **P23** | JAZZ OF TODAY | BLUES GUITAR TX | SHOEGAZER | OVERTONE LEAD |
| **P24** | PRE REVERB RETRO | LATE 60s > VIB | STEP PHASER | ORGANISH DELAY |
| **P25** | SP PAN CTL2:BPM | DOUBLE MAX-DRIVE | FILTERED DELAY | MULTIPLE EFFECTS |
| **P26** | CTL1:DIMINISH DL | P.SHIFT DELAY | SITAR+AG STEREO | TRADITIONAL RT |
| **P27** | PROG METAL | SWELLING AMBIENCE | TR SPEED CHANGES | BUTTERSMOOTH LD |
| **P28** | TEXAS TRIO LP | SCRIPT PHASED MS | COLD SHOOTING>ST | AC GTR'S LOVE IT |
| **P29** | BRIDGE OF VIBES | DREADNOUGHT SLIDE | BROWN ON STEROIDS | ROTO VIBES |
| **P30** | HEMISPHERICAL | RINGMOD BASS | FRETLESS GUITAR | MEAN CLEAN |
| **P31** | SLICE AND DICE | OCTFUZZ>NECK PU | HEAVY PARKING | CLEAN + PAD |
| **P32** | MAX HI-GAIN LEAD | DRIVE + BASS | PRIME SHIMMER | AETHER SHIMMER |
| **P33** | FLANGER REVERB | PANNING DELAY | DRIVE + ORGAN | PRIME MAX-CRUNCH |
| **P34** | HEAVY MAX-METAL | +1OCT CHORUS | CLEAN + DRIVE | SUPER OCTAVE |
| **P35** | TIGHT ECHO LEAD | DIST + CLEAN REV | CRYSTAL CLEAN | PANNING PHASE |
| **P36** | DEEP PAD ECHO | FAST MOD PHASE | VIBRATREMOLO | LIGHT CHORUS LD |
| **P37** | RINGMOD BELL | FOR NYLON STRING | GROOVY FUNK | THINLINE JAZZ |
| **P38** | ACO/DRIVE MIX | LEAD DELAY | DELAYED CLEAN | DELAYED FLANGER |
| **P39** | HI-GAIN CRYSTAL | 4-STEP CRUNCH | FRETLESS BALLAD | FUZZY RING MOD |
| **P40** | SITAR FANTASY | BASS HOLD:CTL1 | PULSE WAVE | STEP FUZZ |
| **P41** | COMP DRIVE | SLICE+EXP FILTER | CLEAN<>LEAD VARI | EXP OUTER SPACE |
| **P42** | WANTED: ALIVE | JAZZ FUNK CHORUS | NEW CHAPTER JAZZ | VELVET LEAD |
| **P43** | PEDAL SEARING LD | BITING STACK LD | DUAL TONALITY | OVERTONAL DRIVE |
| **P44** | WEST COAST OD | ST CORE METAL | CLN+DIST+DLY=YEAH | MIXTURE ROCK MOD |
| **P45** | STEREO MAX | INFINITE THING | BRITIFIER | CRESCENT DELAY |
| **P46** | FLEXIBLE RIG | DJENTY CORE | CLASSIC METAL | TWIN CRIMSON LD |
| **P47** | PLEXI CRUNCH SOLO | PLEXI SOLO | ROTARY PHAZE | SUPER SLICER |
| **P48** | FAT FLANGER | AC RESO STANDARD | RETRO RING SEQ | 7TH WONDER |
| **P49** | MOVING CHORDS | CRYSTAL FLAT | BOUTIQUE 87 PH | MAX-MOD 451 OT |
| **P50** | TWIN ST FLAT PH | DIAMOND 421 DLY | SYNTH S-BEND RES | JUGGERNAUT FLAT |
| **P51** | NATURAL 451 AETHER | MAX-CRUNCH 57 TR | SUPREME 421 OVER | S-BEND DRIVE LD |
| **P52** | DELUXE 57 FZ | SOULFUL CLEAN | AUSSIE ROCK | SWAMPY BAYOU |
| **P53** | STARRY ANTHEM | ARLINGTON COWBOY | DJENTLEMAN | LOFI BLUES |
| **P54** | CREAMY | SE MIX | FAT COMP LEAD | SPACED OUT |
| **P55** | ELECTRIC SPANISH | FLYING CARPET | TALK 4 NOTHING | ORGANIC FOOD |
| **P56** | ULTRA STRAIGHT | ULTRA CLEAR | ULTRA RHYTHM | ULTRA LEAD |
| **P57** | ULTRA FULL RIG | OPTIMAL BLENDED | OPTIMAL EPIC | OPTIMAL FEED |
| **P58** | OPTIMAL DUAL OC | OPTIMAL AMBIENT | TITANIUM BROWN | TITANIUM GRITTY |
| **P59** | TITANIUM THRASH | TITANIUM LEAD | TITANIUM PRIME | THIRTY ROCKS |
| **P60** | CITRUS JUICE | BEEN HERE BEFORE? | DEATH BY SWEDEN | PLEX PICKIN' |
| **P61** | QUAD RIDER | ECHO CRUNCH | 100 PERCENTA | AMBIENT TRIADS |
| **P62** | UBER METAL | CLASSIC ROCKER | POP ROCK RHYTHM | BRUTAL UBERCORE |
| **P63** | BIG BOTTOM | MOLTEN CORE | STUDIO BASS | ROCK BASS CRUNCH |
| **P64** | MAX-DRIVE BASS | CLEAN ROCK BASS | T WAH BASS | SLAP BASS CHORUS |
| **P65** | KINGS BASS | DEEP FUZZ BASS | DIST ROCK BASS | MONO BASS CLOUD |
| **P66** | FLANGE BASS | RAGE BASS | SYNTHY OCT BASS | FUZZ BASS |
| **P67** | AETHER BASS | JAM CLEAN | JAM CRUNCH | JAM DRIVE |
| **P68** | JAM SOLO | JAM -1OCT |  |  |

</details>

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
