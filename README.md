<p align="center">
  <b>한국어</b> · <a href="README.en.md">English (US)</a> · <a href="README.en-GB.md">English (UK)</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.fr.md">Français</a>
</p>

<p align="center">
  <img src="docs/icon.png" width="128" alt="Onyx Rig">
</p>

<h1 align="center">Onyx Rig</h1>

<p align="center">
  macOS 기타 멀티 이펙트 플러그인 · VST3 · AU · Standalone<br>
  <a href="https://github.com/jayusop/OnyxRig/releases/latest"><b>⬇ 최신 버전 다운로드</b></a> ·
  <a href="https://jayusop.github.io/OnyxRig/">소개 페이지</a>
</p>

<p align="center">
  <img alt="macOS 12+" src="https://img.shields.io/badge/macOS-12%2B-ff8a2e">
  <img alt="Apple Silicon / Intel" src="https://img.shields.io/badge/Apple%20Silicon%20%2F%20Intel-supported-ff3b30">
  <img alt="VST3 · AU · Standalone" src="https://img.shields.io/badge/VST3%20%C2%B7%20AU%20%C2%B7%20Standalone-plug--in-4fc3ff">
  <img alt="무료 · AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3fb950">
  <img alt="Release" src="https://img.shields.io/github/v/release/jayusop/OnyxRig?color=e0245e">
</p>

<p align="center">
  <img src="docs/screenshot.jpg" width="860" alt="Onyx Rig">
</p>

---

하드웨어 멀티 이펙터의 조작 체계 — **블록 체인**, **6노브 에디트**, **패치 뱅크**, **CTL 스위치**, **익스프레션 페달**, **튜너** — 를 블랙 패널로 옮긴 macOS 기타 플러그인입니다. 앰프·캐비닛·이펙트 모델은 모두 독자 DSP로 설계했으며, BOSS/Roland의 로고·명칭·자산은 사용하지 않습니다.

> 요구 사항: macOS 12 Monterey 이상 (Apple Silicon / Intel 유니버설)<br>
> 형식: VST3 · AU · Standalone 앱

## 설치

1. [Releases](https://github.com/jayusop/OnyxRig/releases/latest)에서 `OnyxRig-macOS.zip`을 내려받아 압축을 풉니다.
2. 사용하는 형식을 아래 폴더로 복사합니다. (Finder에서 <kbd>⌘</kbd><kbd>⇧</kbd><kbd>G</kbd>로 경로를 바로 열 수 있습니다.)
   ```
   Onyx Rig.vst3       →  ~/Library/Audio/Plug-Ins/VST3/
   Onyx Rig.component  →  ~/Library/Audio/Plug-Ins/Components/
   Onyx Rig.app        →  /Applications/
   ```
3. Apple 공증을 받지 않은 개인 배포 플러그인이라 macOS가 차단할 수 있습니다. 플러그인은 DAW 안에서 열려 **그래도 열기** 버튼이 나오지 않을 수 있으니, 터미널에서 격리 속성을 지워 주세요.
   ```bash
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"Onyx Rig.vst3"
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/"Onyx Rig.component"
   xattr -dr com.apple.quarantine /Applications/"Onyx Rig.app"
   ```
4. DAW에서 플러그인을 다시 스캔하고 기타 트랙 인서트에 **Onyx Audio › Onyx Rig**를 넣습니다. 단독 실행 앱은 처음 실행할 때 **마이크** 권한(오디오 인터페이스 입력용)을 요청합니다 → **허용**.

> 새 버전으로 업데이트한 뒤에는 새 번들에 다시 격리 속성이 붙으므로 3단계 명령을 한 번 더 실행하세요.

## 기능

| 영역 | 기능 |
|---|---|
| 블록 체인 | WAH · COMP · OD1 · OD2 · AMP(1‖2) · NS · EQ1 · EQ2 · FX1–3 · DLY1–2 · REV · FV — 드래그로 순서 변경, 클릭 없는 ON/OFF·모델 전환 |
| 앰프 | 11종 (Crystal Clean ~ Ultra Metal), 듀얼 앰프 병렬 + 팬/A·B 밸런스, BRIGHT · SAG |
| 캐비닛 | 8종 + 사용자 IR(WAV/AIFF), 마이크 4종 · 위치 · 거리 · 룸 |
| OD/DS | 12종 × 2블록 (Boost, Blues OD, Classic Dist, Muff Fuzz, Octa Fuzz 등) |
| FX | 14종 × 3블록 (Chorus, Dimension, Flanger, Phaser, Rotary, Uni-V, Pitch Shift, Slicer 등) |
| 딜레이 · 리버브 | 딜레이 6종 × 2 (Digital/Analog/Tape/Ping-Pong/Modulate/Reverse), 리버브 5종, 스필오버 |
| 기타 블록 | 컴프 4종, 와우 4종, 노이즈 서프레서, 파라메트릭 EQ × 2, 풋 볼륨, 튜너 |
| 패치 | 팩토리 270개(P01–P68: 기본 뱅크 20개 + 사운드 리스트 250개, 베이스 기타용 15개·잼 5개 포함) + 사용자 200개(U01-1 … U50-4), `.onyxpatch` 가져오기/내보내기, 모든 인스턴스가 공유 |
| 디스플레이 | 푸른 백라이트 LCD(글로우·픽셀 매트릭스), 조명이 들어간 풋스위치 이름표 |
| 조작 | 6노브 에디트, BANK ▼▲ → 1–4, CTL 1–3(블록 토글/탭 템포/튜너/AMP A·B), 익스프레션 페달(MIDI CC#11), 호스트 템포 싱크, MIDI 프로그램 체인지 |

## 팩토리 프리셋 (270개)

P01–P05는 기본 뱅크, P06–P68은 사운드 리스트입니다. P63-3 ~ P67-1은 베이스 기타용, P67-2 ~ P68-2는 잼 연주용 패치입니다.

<details>
<summary>전체 목록 펼치기</summary>

| 뱅크 | 1 | 2 | 3 | 4 |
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

## 사운드 엔진

- **진공관 회로 모델링**: 3극관 캐스케이드, 해석적 TMB 톤스택, 푸시풀 파워앰프·출력 트랜스. 비선형부는 내부 약 384 kHz로 오버샘플링.
- **최소위상 캐비닛 IR**: 스피커·인클로저·마이크 모델로 합성하고 제로 레이턴시 분할 컨볼루션으로 처리.
- **정렬된 레벨**: 모든 앰프가 GAIN 50에서 −18 dBFS RMS. 하이게인 앨리어싱 −55 dB 이하, 클린/크런치 −64 dB 이하.
- **가벼운 부하**: 듀얼 앰프 패치도 Apple M 시리즈 1코어의 약 9%. `auval` 통과, 네트워크 연결·개인정보 수집 없음.

## 참고 / 제한

- BOSS Tone Studio의 GT-1000 패치(.tsl)는 읽지 않습니다 — "호환"은 블록 구성/조작 방식 기준입니다.
- 루퍼, 하모니스트, 외부 SEND/RETURN은 없습니다.
- AU는 일반 이펙트(`aufx`)로 등록되어 Logic에서는 MIDI(PC/CC)가 전달되지 않습니다(VST3/Standalone은 동작).
- 내장 캐비닛은 합성 IR입니다. 실제 마이킹 IR은 MENU › Load User IR로 불러오세요.

## 라이선스

Onyx Rig는 **GNU AGPL v3 (또는 그 이후 버전)** 으로 배포되는 자유 소프트웨어입니다. JUCE 프레임워크를 AGPLv3로 사용합니다.

- 개인·업무·상업 음악 제작 등 어떤 목적으로든 무료로 사용할 수 있고, Onyx Rig로 만든 녹음·음악은 온전히 여러분의 것입니다.
- 소스 코드를 받아 연구·수정·재배포할 수 있습니다. 수정본을 배포할 때는 같은 AGPL로 소스 코드를 함께 공개해야 합니다.
- "있는 그대로" 제공되며 어떠한 보증도 하지 않습니다.

전문: [LICENSE](LICENSE) (영어 원문) · [LICENSE.ko.md](LICENSE.ko.md) (한국어 안내) · 소스 코드: [jayusop/OnyxRig-Dev](https://github.com/jayusop/OnyxRig-Dev)<br>
BOSS, GT-1000은 Roland Corporation의 상표이며, 본 프로젝트는 Roland/BOSS와 무관합니다.

## 크레딧 & 문의

- 프레임워크: [JUCE](https://juce.com) (AGPLv3) · 서드파티 고지는 각 번들의 `Contents/Resources/THIRD_PARTY_NOTICES.txt`
- 버그 신고: [Issues](https://github.com/jayusop/OnyxRig/issues) · 메일 jayusop@gmail.com
