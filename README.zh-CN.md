<p align="center">
  <a href="README.md">한국어</a> · <a href="README.en.md">English (US)</a> · <a href="README.en-GB.md">English (UK)</a> · <b>简体中文</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.fr.md">Français</a>
</p>

<p align="center">
  <img src="docs/icon.png" width="128" alt="Onyx Rig">
</p>

<h1 align="center">Onyx Rig</h1>

<p align="center">
  macOS 吉他综合效果器插件 · VST3 · AU · Standalone<br>
  <a href="https://github.com/jayusop/OnyxRig/releases/latest"><b>⬇ 下载最新版本</b></a> ·
  <a href="https://jayusop.github.io/OnyxRig/?lang=zh">介绍页面</a>
</p>

<p align="center">
  <img alt="macOS 12+" src="https://img.shields.io/badge/macOS-12%2B-ff8a2e">
  <img alt="Apple Silicon / Intel" src="https://img.shields.io/badge/Apple%20Silicon%20%2F%20Intel-supported-ff3b30">
  <img alt="VST3 · AU · Standalone" src="https://img.shields.io/badge/VST3%20%C2%B7%20AU%20%C2%B7%20Standalone-plug--in-4fc3ff">
  <img alt="免费 · AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3fb950">
  <img alt="Release" src="https://img.shields.io/github/v/release/jayusop/OnyxRig?color=e0245e">
</p>

<p align="center">
  <img src="docs/screenshot.jpg" width="860" alt="Onyx Rig">
</p>

---

一款 macOS 吉他插件，把硬件综合效果器的操作方式——**模块链**、**6 旋钮编辑**、**音色库**、**CTL 开关**、**表情踏板**和**调音器**——搬到黑色面板上。所有音箱、箱体和效果模型均为原创 DSP 设计，未使用 BOSS/Roland 的标志、名称或素材。

> 系统要求：macOS 12 Monterey 或更高版本（Apple Silicon / Intel 通用）<br>
> 格式：VST3 · AU · Standalone 独立程序

## 安装

1. 从 [Releases](https://github.com/jayusop/OnyxRig/releases/latest) 下载 `OnyxRig-macOS.zip` 并解压。
2. 把你使用的格式复制到以下文件夹。（在 Finder 中按 <kbd>⌘</kbd><kbd>⇧</kbd><kbd>G</kbd> 可直接打开路径。）
   ```
   Onyx Rig.vst3       →  ~/Library/Audio/Plug-Ins/VST3/
   Onyx Rig.component  →  ~/Library/Audio/Plug-Ins/Components/
   Onyx Rig.app        →  /Applications/
   ```
3. 这是未经 Apple 公证的个人发布插件，macOS 可能会拦截。插件在 DAW 内打开，可能不会出现“仍要打开”按钮，请在终端中移除隔离属性：
   ```bash
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"Onyx Rig.vst3"
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/"Onyx Rig.component"
   xattr -dr com.apple.quarantine /Applications/"Onyx Rig.app"
   ```
4. 在 DAW 中重新扫描插件，并在吉他音轨插入 **Onyx Audio › Onyx Rig**。独立程序首次启动时会请求**麦克风**权限（用于声卡输入）→ **允许**。

> 更新到新版本后，新的插件包会再次带上隔离属性，请再执行一次第 3 步的命令。

## 功能

| 类别 | 功能 |
|---|---|
| 模块链 | WAH · COMP · OD1 · OD2 · AMP(1‖2) · NS · EQ1 · EQ2 · FX1–3 · DLY1–2 · REV · FV —— 拖动调整顺序，无爆音的开关与模型切换 |
| 音箱 | 11 种（Crystal Clean ~ Ultra Metal），双音箱并联 + 声像/A·B 平衡，BRIGHT · SAG |
| 箱体 | 8 种 + 用户 IR（WAV/AIFF），4 种话筒 · 位置 · 距离 · 房间 |
| 过载/失真 | 12 种 × 2 模块（Boost、Blues OD、Classic Dist、Muff Fuzz、Octa Fuzz 等） |
| 效果 | 14 种 × 3 模块（Chorus、Dimension、Flanger、Phaser、Rotary、Uni-V、Pitch Shift、Slicer 等） |
| 延迟 · 混响 | 6 种延迟 × 2（Digital/Analog/Tape/Ping-Pong/Modulate/Reverse），5 种混响，余音保留 |
| 其他模块 | 4 种压缩、4 种哇音、噪声抑制、2 个参数均衡器、音量踏板、调音器 |
| 音色 | 270 个出厂音色（P01–P68：20 个基础音色 + 250 个音色列表，含 15 个贝斯音色和 5 个即兴音色）+ 200 个用户位置（U01-1 … U50-4），`.onyxpatch` 导入/导出，所有实例共享 |
| 显示 | 蓝色背光 LCD（辉光、像素点阵），带照明的踏板名称条 |
| 操作 | 6 旋钮编辑、BANK ▼▲ → 1–4、CTL 1–3（模块开关/Tap Tempo/调音器/AMP A·B）、表情踏板（MIDI CC#11）、宿主速度同步、MIDI 程序变更 |

## 出厂音色（270 个）

P01–P05 为基础音色库，P06–P68 为音色列表。P63-3 ~ P67-1 为贝斯音色，P67-2 ~ P68-2 为即兴演奏音色。

<details>
<summary>展开完整列表</summary>

| 音色库 | 1 | 2 | 3 | 4 |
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

## 声音引擎

- **电子管电路建模**：三极管级联、解析式 TMB 音色堆栈、推挽功放与输出变压器。非线性部分在内部以约 384 kHz 过采样。
- **最小相位箱体 IR**：由扬声器、箱体和话筒模型合成，以零延迟分段卷积处理。
- **电平对齐**：所有音箱在 GAIN 50 时为 −18 dBFS RMS。高增益混叠低于 −55 dB，清音/轻失真低于 −64 dB。
- **负载轻**：双音箱音色也只占 Apple M 系列单核约 9%。通过 `auval` 验证；不联网，不收集个人信息。

## 注意事项 / 限制

- 不读取 BOSS Tone Studio 的 GT-1000 音色文件（.tsl）——“兼容”指模块结构与操作方式。
- 没有乐句循环器、和声器和外部 SEND/RETURN。
- AU 以普通效果器（`aufx`）注册，Logic 中不会传递 MIDI（PC/CC）（VST3/Standalone 可用）。
- 内置箱体为合成 IR。真实话筒拾音的 IR 请通过 MENU › Load User IR 载入。

## 许可证

Onyx Rig 是以 **GNU AGPL v3（或更高版本）** 发布的自由软件，并以 AGPLv3 使用 JUCE 框架。

- 可出于任何目的免费使用，包括个人、职业和商业音乐制作；用它录制的作品完全归你所有。
- 可以获取源代码进行研究、修改和再分发。分发修改版时必须以相同的 AGPL 一并公开源代码。
- 按“原样”提供，不作任何保证。

全文：[LICENSE](LICENSE)（英文原文） · 源代码：[jayusop/OnyxRig-Dev](https://github.com/jayusop/OnyxRig-Dev)<br>
BOSS、GT-1000 是 Roland Corporation 的商标，本项目与 Roland/BOSS 无关。

## 致谢与联系

- 框架：[JUCE](https://juce.com)（AGPLv3）· 第三方声明见各插件包的 `Contents/Resources/THIRD_PARTY_NOTICES.txt`
- 问题反馈：[Issues](https://github.com/jayusop/OnyxRig/issues) · 邮箱 jayusop@gmail.com
