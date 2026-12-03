<p align="center">
  <a href="README.md">한국어</a> · <a href="README.en.md">English (US)</a> · <a href="README.en-GB.md">English (UK)</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <b>Français</b>
</p>

<p align="center">
  <img src="docs/icon.png" width="128" alt="Onyx Rig">
</p>

<h1 align="center">Onyx Rig</h1>

<p align="center">
  Multi-effets guitare en plug-in pour macOS · VST3 · AU · Standalone<br>
  <a href="https://github.com/jayusop/OnyxRig/releases/latest"><b>⬇ Télécharger la dernière version</b></a> ·
  <a href="https://jayusop.github.io/OnyxRig/?lang=fr">Site web</a>
</p>

<p align="center">
  <img alt="macOS 12+" src="https://img.shields.io/badge/macOS-12%2B-ff8a2e">
  <img alt="Apple Silicon / Intel" src="https://img.shields.io/badge/Apple%20Silicon%20%2F%20Intel-supported-ff3b30">
  <img alt="VST3 · AU · Standalone" src="https://img.shields.io/badge/VST3%20%C2%B7%20AU%20%C2%B7%20Standalone-plug--in-4fc3ff">
  <img alt="Gratuit · AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3fb950">
  <img alt="Release" src="https://img.shields.io/github/v/release/jayusop/OnyxRig?color=e0245e">
</p>

<p align="center">
  <img src="docs/screenshot.jpg" width="860" alt="Onyx Rig">
</p>

---

Un plug-in guitare pour macOS qui reprend la logique d'un multi-effets matériel — **chaîne de blocs**, **édition à 6 potards**, **banques de patchs**, **commutateurs CTL**, **pédale d'expression** et **accordeur** — sur un panneau noir. Tous les modèles d'amplis, de baffles et d'effets sont des conceptions DSP originales ; aucun logo, nom ni élément BOSS/Roland n'est utilisé.

> Configuration requise : macOS 12 Monterey ou ultérieur (universel Apple Silicon / Intel)<br>
> Formats : VST3 · AU · application autonome

## Installation

1. Téléchargez `OnyxRig-macOS.zip` depuis [Releases](https://github.com/jayusop/OnyxRig/releases/latest) et décompressez-le.
2. Copiez les formats que vous utilisez dans ces dossiers. (Dans le Finder, <kbd>⌘</kbd><kbd>⇧</kbd><kbd>G</kbd> ouvre directement un chemin.)
   ```
   Onyx Rig.vst3       →  ~/Library/Audio/Plug-Ins/VST3/
   Onyx Rig.component  →  ~/Library/Audio/Plug-Ins/Components/
   Onyx Rig.app        →  /Applications/
   ```
3. Ce plug-in distribué à titre personnel n'est pas notarié par Apple : macOS peut le bloquer. Les plug-ins s'ouvrent dans la STAN, où le bouton **Ouvrir quand même** peut ne jamais apparaître — retirez plutôt l'attribut de quarantaine dans le Terminal :
   ```bash
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"Onyx Rig.vst3"
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/"Onyx Rig.component"
   xattr -dr com.apple.quarantine /Applications/"Onyx Rig.app"
   ```
4. Relancez l'analyse des plug-ins dans votre STAN et insérez **Onyx Audio › Onyx Rig** sur une piste guitare. L'application autonome demande l'accès au **Microphone** au premier lancement (pour l'entrée de l'interface audio) → **Autoriser**.

> Après une mise à jour, les nouveaux bundles reçoivent de nouveau l'attribut de quarantaine : relancez les commandes de l'étape 3.

## Fonctionnalités

| Domaine | Fonctionnalités |
|---|---|
| Chaîne de blocs | WAH · COMP · OD1 · OD2 · AMP(1‖2) · NS · EQ1 · EQ2 · FX1–3 · DLY1–2 · REV · FV — réorganisation par glisser-déposer, activation et changement de modèle sans clic |
| Amplis | 11 modèles (Crystal Clean à Ultra Metal), double ampli en parallèle avec panoramique et balance A/B, BRIGHT · SAG |
| Baffles | 8 modèles + IR utilisateur (WAV/AIFF), 4 micros · position · distance · pièce |
| OD/DS | 12 modèles × 2 blocs (Boost, Blues OD, Classic Dist, Muff Fuzz, Octa Fuzz…) |
| FX | 14 modèles × 3 blocs (Chorus, Dimension, Flanger, Phaser, Rotary, Uni-V, Pitch Shift, Slicer…) |
| Delay · Réverb | 6 delays × 2 (Digital/Analog/Tape/Ping-Pong/Modulate/Reverse), 5 réverbs, spillover |
| Autres blocs | 4 compresseurs, 4 wahs, noise gate, 2 égaliseurs paramétriques, pédale de volume, accordeur |
| Patchs | 270 patchs d'usine (P01–P68 : 20 de base + une liste de 250 sons, dont 15 pour basse et 5 pour jammer) + 200 emplacements utilisateur (U01-1 … U50-4), import/export `.onyxpatch`, partagés par toutes les instances |
| Affichage | Écran LCD rétroéclairé bleu (halo, matrice de pixels) et bandeaux de noms éclairés au-dessus des commutateurs |
| Commandes | Édition à 6 potards, BANK ▼▲ → 1–4, CTL 1–3 (bloc / tap tempo / accordeur / AMP A·B), pédale d'expression (MIDI CC#11), synchro tempo de l'hôte, Program Change MIDI |

## Presets d'usine (270)

P01–P05 sont les banques de base, P06–P68 la liste de sons. P63-3 à P67-1 sont des patchs pour basse ; P67-2 à P68-2 des patchs pour jammer.

<details>
<summary>Afficher la liste complète</summary>

| Banque | 1 | 2 | 3 | 4 |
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

## Moteur sonore

- **Modélisation de circuits à lampes** : étages triodes en cascade, tone stack TMB analytique, ampli de puissance push-pull et transformateur de sortie. Étages non linéaires suréchantillonnés à environ 384 kHz.
- **IR de baffle à phase minimale** : synthétisées à partir de modèles de haut-parleur, de caisson et de micro, traitées par convolution partitionnée sans latence.
- **Niveaux alignés** : tous les amplis à −18 dBFS RMS à GAIN 50. Repliement sous −55 dB en high-gain, −64 dB en clair/crunch.
- **Charge légère** : même un patch double ampli n'utilise qu'environ 9 % d'un cœur Apple série M. Validé par `auval` ; aucun accès réseau, aucune donnée personnelle collectée.

## Remarques / Limites

- Les patchs GT-1000 (.tsl) de BOSS Tone Studio ne sont pas lus — la ressemblance porte sur la disposition des blocs et la logique de jeu.
- Pas de looper, d'harmoniseur ni de SEND/RETURN externe.
- L'AU est déclaré comme simple effet (`aufx`) : Logic ne lui transmet pas le MIDI (PC/CC) (VST3/Standalone fonctionnent).
- Les baffles intégrés sont des IR de synthèse. Chargez de vraies IR via MENU › Load User IR.

## Licence

Onyx Rig est un logiciel libre sous **GNU AGPL v3 (ou toute version ultérieure)**. Il utilise le framework JUCE sous AGPLv3.

- Utilisation gratuite pour tout usage — personnel, professionnel ou production musicale commerciale. Ce que vous enregistrez avec vous appartient entièrement.
- Vous pouvez obtenir le code source, l'étudier, le modifier et le redistribuer. Les versions modifiées que vous distribuez doivent être publiées sous la même AGPL avec leur code source.
- Fourni « tel quel », sans aucune garantie.

Texte intégral : [LICENSE](LICENSE) (original en anglais) · Code source : [jayusop/OnyxRig-Dev](https://github.com/jayusop/OnyxRig-Dev)<br>
BOSS et GT-1000 sont des marques de Roland Corporation. Ce projet n'est pas affilié à Roland/BOSS.

## Crédits et contact

- Framework : [JUCE](https://juce.com) (AGPLv3) · mentions tierces dans chaque bundle, sous `Contents/Resources/THIRD_PARTY_NOTICES.txt`
- Signaler un bug : [Issues](https://github.com/jayusop/OnyxRig/issues) · e-mail jayusop@gmail.com
