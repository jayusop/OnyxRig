<p align="center">
  <a href="README.md">한국어</a> · <a href="README.en.md">English (US)</a> · <a href="README.en-GB.md">English (UK)</a> · <a href="README.zh-CN.md">简体中文</a> · <b>繁體中文</b> · <a href="README.ja.md">日本語</a> · <a href="README.fr.md">Français</a>
</p>

<p align="center">
  <img src="docs/icon.png" width="128" alt="Onyx Rig">
</p>

<h1 align="center">Onyx Rig</h1>

<p align="center">
  macOS 吉他綜合效果器外掛 · VST3 · AU · Standalone<br>
  <a href="https://github.com/jayusop/OnyxRig/releases/latest"><b>⬇ 下載最新版本</b></a> ·
  <a href="https://jayusop.github.io/OnyxRig/?lang=zh-Hant">介紹頁面</a>
</p>

<p align="center">
  <img alt="macOS 12+" src="https://img.shields.io/badge/macOS-12%2B-ff8a2e">
  <img alt="Apple Silicon / Intel" src="https://img.shields.io/badge/Apple%20Silicon%20%2F%20Intel-supported-ff3b30">
  <img alt="VST3 · AU · Standalone" src="https://img.shields.io/badge/VST3%20%C2%B7%20AU%20%C2%B7%20Standalone-plug--in-4fc3ff">
  <img alt="免費 · AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3fb950">
  <img alt="Release" src="https://img.shields.io/github/v/release/jayusop/OnyxRig?color=e0245e">
</p>

<p align="center">
  <img src="docs/screenshot.jpg" width="860" alt="Onyx Rig">
</p>

---

一款 macOS 吉他外掛，把硬體綜合效果器的操作方式——**模組鏈**、**6 旋鈕編輯**、**音色庫**、**CTL 開關**、**表情踏板**和**調音器**——搬到黑色面板上。所有音箱、箱體和效果模型均為原創 DSP 設計，未使用 BOSS/Roland 的標誌、名稱或素材。

> 系統要求：macOS 12 Monterey 或更高版本（Apple Silicon / Intel 通用）<br>
> 格式：VST3 · AU · Standalone 獨立程式

## 安裝

1. 從 [Releases](https://github.com/jayusop/OnyxRig/releases/latest) 下載 `OnyxRig-macOS.zip` 並解壓。
2. 把你使用的格式複製到以下資料夾。（在 Finder 中按 <kbd>⌘</kbd><kbd>⇧</kbd><kbd>G</kbd> 可直接開啟路徑。）
   ```
   Onyx Rig.vst3       →  ~/Library/Audio/Plug-Ins/VST3/
   Onyx Rig.component  →  ~/Library/Audio/Plug-Ins/Components/
   Onyx Rig.app        →  /Applications/
   ```
3. 這是未經 Apple 公證的個人釋出外掛，macOS 可能會攔截。外掛在 DAW 內開啟，可能不會出現「仍要開啟」按鈕，請在終端機中移除隔離屬性：
   ```bash
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"Onyx Rig.vst3"
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/"Onyx Rig.component"
   xattr -dr com.apple.quarantine /Applications/"Onyx Rig.app"
   ```
4. 在 DAW 中重新掃描外掛，並在吉他音軌插入 **Onyx Audio › Onyx Rig**。獨立程式首次啟動時會請求**麥克風**許可權（用於音效卡輸入）→ **允許**。

> 更新到新版本後，新的外掛包會再次帶上隔離屬性，請再執行一次第 3 步的命令。

## 功能

| 類別 | 功能 |
|---|---|
| 模組鏈 | WAH · COMP · OD1 · OD2 · AMP(1‖2) · NS · EQ1 · EQ2 · FX1–3 · DLY1–2 · REV · FV —— 拖動調整順序，無爆音的開關與模型切換 |
| 音箱 | 11 種（Crystal Clean ~ Ultra Metal），雙音箱並聯 + 聲像/A·B 平衡，BRIGHT · SAG |
| 箱體 | 8 種 + 使用者 IR（WAV/AIFF），4 種話筒 · 位置 · 距離 · 房間 |
| 過載/失真 | 12 種 × 2 模組（Boost、Blues OD、Classic Dist、Muff Fuzz、Octa Fuzz 等） |
| 效果 | 14 種 × 3 模組（Chorus、Dimension、Flanger、Phaser、Rotary、Uni-V、Pitch Shift、Slicer 等） |
| 延遲 · 混響 | 6 種延遲 × 2（Digital/Analog/Tape/Ping-Pong/Modulate/Reverse），5 種混響，餘音保留 |
| 其他模組 | 4 種壓縮、4 種哇音、噪聲抑制、2 個引數均衡器、音量踏板、調音器 |
| 音色 | 270 個出廠音色（P01–P68：20 個基礎音色 + 250 個音色列表，含 15 個貝斯音色和 5 個即興音色）+ 200 個使用者位置（U01-1 … U50-4），`.onyxpatch` 匯入/匯出，所有例項共享 |
| 顯示 | 藍色背光 LCD（輝光、畫素點陣），帶照明的踏板名稱條 |
| 操作 | 6 旋鈕編輯、BANK ▼▲ → 1–4、CTL 1–3（模組開關/Tap Tempo/調音器/AMP A·B）、表情踏板（MIDI CC#11）、宿主速度同步、MIDI 程式變更 |

## 出廠音色（270 個）

P01–P05 為基礎音色庫，P06–P68 為音色列表。P63-3 ~ P67-1 為貝斯音色，P67-2 ~ P68-2 為即興演奏音色。

<details>
<summary>展開完整列表</summary>

| 音色庫 | 1 | 2 | 3 | 4 |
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

## 聲音引擎

- **電子管電路建模**：三極體級聯、解析式 TMB 音色堆疊、推輓功放與輸出變壓器。非線性部分在內部以約 384 kHz 過取樣。
- **最小相位箱體 IR**：由揚聲器、箱體和話筒模型合成，以零延遲分段卷積處理。
- **電平對齊**：所有音箱在 GAIN 50 時為 −18 dBFS RMS。高增益混疊低於 −55 dB，清音/輕失真低於 −64 dB。
- **負載輕**：雙音箱音色也只佔 Apple M 系列單核約 9%。透過 `auval` 驗證；不聯網，不收集個人資訊。

## 注意事項 / 限制

- 不讀取 BOSS Tone Studio 的 GT-1000 音色檔案（.tsl）——「相容」指模組結構與操作方式。
- 沒有樂句迴圈器、和聲器和外部 SEND/RETURN。
- AU 以普通效果器（`aufx`）註冊，Logic 中不會傳遞 MIDI（PC/CC）（VST3/Standalone 可用）。
- 內建箱體為合成 IR。真實話筒拾音的 IR 請透過 MENU › Load User IR 載入。

## 許可證

Onyx Rig 是以 **GNU AGPL v3（或更高版本）** 釋出的自由軟體，並以 AGPLv3 使用 JUCE 框架。

- 可出於任何目的免費使用，包括個人、職業和商業音樂製作；用它錄製的作品完全歸你所有。
- 可以獲取原始碼進行研究、修改和再分發。分發修改版時必須以相同的 AGPL 一併公開原始碼。
- 按「原樣」提供，不作任何保證。

全文：[LICENSE](LICENSE)（英文原文） · 原始碼：[jayusop/OnyxRig-Dev](https://github.com/jayusop/OnyxRig-Dev)<br>
BOSS、GT-1000 是 Roland Corporation 的商標，本專案與 Roland/BOSS 無關。

## 致謝與聯絡

- 框架：[JUCE](https://juce.com)（AGPLv3）· 第三方宣告見各外掛包的 `Contents/Resources/THIRD_PARTY_NOTICES.txt`
- 問題反饋：[Issues](https://github.com/jayusop/OnyxRig/issues) · 郵箱 jayusop@gmail.com
