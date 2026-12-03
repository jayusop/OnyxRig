<p align="center">
  <a href="README.md">한국어</a> · <a href="README.en.md">English (US)</a> · <a href="README.en-GB.md">English (UK)</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>日本語</b> · <a href="README.fr.md">Français</a>
</p>

<p align="center">
  <img src="docs/icon.png" width="128" alt="Onyx Rig">
</p>

<h1 align="center">Onyx Rig</h1>

<p align="center">
  macOS 用ギター・マルチエフェクト・プラグイン · VST3 · AU · Standalone<br>
  <a href="https://github.com/jayusop/OnyxRig/releases/latest"><b>⬇ 最新版をダウンロード</b></a> ·
  <a href="https://jayusop.github.io/OnyxRig/?lang=ja">紹介ページ</a>
</p>

<p align="center">
  <img alt="macOS 12+" src="https://img.shields.io/badge/macOS-12%2B-ff8a2e">
  <img alt="Apple Silicon / Intel" src="https://img.shields.io/badge/Apple%20Silicon%20%2F%20Intel-supported-ff3b30">
  <img alt="VST3 · AU · Standalone" src="https://img.shields.io/badge/VST3%20%C2%B7%20AU%20%C2%B7%20Standalone-plug--in-4fc3ff">
  <img alt="無料 · AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3fb950">
  <img alt="Release" src="https://img.shields.io/github/v/release/jayusop/OnyxRig?color=e0245e">
</p>

<p align="center">
  <img src="docs/screenshot.jpg" width="860" alt="Onyx Rig">
</p>

---

ハードウェア・マルチエフェクターの操作体系 — **ブロックチェーン**、**6ノブ編集**、**パッチバンク**、**CTL スイッチ**、**エクスプレッションペダル**、**チューナー** — をブラックパネルに移した macOS ギタープラグインです。アンプ・キャビネット・エフェクトのモデルはすべて独自設計の DSP で、BOSS/Roland のロゴ・名称・素材は使用していません。

> 動作環境: macOS 12 Monterey 以降（Apple シリコン / Intel ユニバーサル）<br>
> 形式: VST3 · AU · スタンドアロンアプリ

## インストール

1. [Releases](https://github.com/jayusop/OnyxRig/releases/latest) から `OnyxRig-macOS.zip` をダウンロードして展開します。
2. 使う形式を次のフォルダにコピーします。（Finder で <kbd>⌘</kbd><kbd>⇧</kbd><kbd>G</kbd> を押すとパスを直接開けます。）
   ```
   Onyx Rig.vst3       →  ~/Library/Audio/Plug-Ins/VST3/
   Onyx Rig.component  →  ~/Library/Audio/Plug-Ins/Components/
   Onyx Rig.app        →  /Applications/
   ```
3. Apple の公証を受けていない個人配布のプラグインのため、macOS がブロックすることがあります。プラグインは DAW の中で開くので**このまま開く**ボタンが出ない場合があります。ターミナルで隔離属性を外してください。
   ```bash
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"Onyx Rig.vst3"
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/"Onyx Rig.component"
   xattr -dr com.apple.quarantine /Applications/"Onyx Rig.app"
   ```
4. DAW でプラグインを再スキャンし、ギタートラックのインサートに **Onyx Audio › Onyx Rig** を挿します。スタンドアロンアプリは初回起動時に**マイク**へのアクセス（オーディオインターフェース入力用）を求めます → **許可**。

> アップデート後は新しいバンドルに再び隔離属性が付くので、手順3のコマンドをもう一度実行してください。

## 機能

| 項目 | 機能 |
|---|---|
| ブロックチェーン | WAH · COMP · OD1 · OD2 · AMP(1‖2) · NS · EQ1 · EQ2 · FX1–3 · DLY1–2 · REV · FV — ドラッグで並べ替え、クリックノイズのない ON/OFF・モデル切り替え |
| アンプ | 11種（Crystal Clean 〜 Ultra Metal）、デュアルアンプ並列 + パン/A·B バランス、BRIGHT · SAG |
| キャビネット | 8種 + ユーザー IR（WAV/AIFF）、マイク4種 · 位置 · 距離 · ルーム |
| OD/DS | 12種 × 2ブロック（Boost、Blues OD、Classic Dist、Muff Fuzz、Octa Fuzz など） |
| FX | 14種 × 3ブロック（Chorus、Dimension、Flanger、Phaser、Rotary、Uni-V、Pitch Shift、Slicer など） |
| ディレイ · リバーブ | ディレイ6種 × 2（Digital/Analog/Tape/Ping-Pong/Modulate/Reverse）、リバーブ5種、スピルオーバー |
| その他のブロック | コンプ4種、ワウ4種、ノイズサプレッサー、パラメトリック EQ × 2、フットボリューム、チューナー |
| パッチ | ファクトリー270個（P01–P68：基本20個 + サウンドリスト250個、ベースギター用15個・ジャム用5個を含む）+ ユーザー200個（U01-1 … U50-4）、`.onyxpatch` のインポート/エクスポート、全インスタンスで共有 |
| ディスプレイ | 青いバックライト LCD（グロー、ピクセルマトリクス）、光るフットスイッチのネームストリップ |
| 操作 | 6ノブ編集、BANK ▼▲ → 1–4、CTL 1–3（ブロックのトグル/タップテンポ/チューナー/AMP A·B）、エクスプレッションペダル（MIDI CC#11）、ホストテンポ同期、MIDI プログラムチェンジ |

## ファクトリープリセット（270個）

P01–P05 は基本バンク、P06–P68 はサウンドリストです。P63-3 〜 P67-1 はベースギター用、P67-2 〜 P68-2 はジャム用のパッチです。

<details>
<summary>全リストを表示</summary>

| バンク | 1 | 2 | 3 | 4 |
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

## サウンドエンジン

- **真空管回路のモデリング**: 三極管カスケード、解析的 TMB トーンスタック、プッシュプル・パワーアンプと出力トランス。非線形部は内部で約 384 kHz にオーバーサンプリング。
- **最小位相キャビネット IR**: スピーカー・エンクロージャー・マイクのモデルから合成し、ゼロレイテンシーの分割畳み込みで処理。
- **揃ったレベル**: すべてのアンプが GAIN 50 で −18 dBFS RMS。ハイゲインのエイリアシング −55 dB 以下、クリーン/クランチ −64 dB 以下。
- **軽い負荷**: デュアルアンプのパッチでも Apple M シリーズ1コアの約9%。`auval` 合格、ネットワーク接続・個人情報の収集なし。

## 注意事項 / 制限

- BOSS Tone Studio の GT-1000 パッチ（.tsl）は読み込みません — 「互換」はブロック構成と操作方法の話です。
- ルーパー、ハーモニスト、外部 SEND/RETURN はありません。
- AU は通常のエフェクト（`aufx`）として登録されるため、Logic では MIDI（PC/CC）が渡されません（VST3/Standalone は動作）。
- 内蔵キャビネットは合成 IR です。実際のマイク録り IR は MENU › Load User IR で読み込んでください。

## ライセンス

Onyx Rig は **GNU AGPL v3（またはそれ以降のバージョン）** で配布されるフリーソフトウェアです。JUCE フレームワークを AGPLv3 で使用しています。

- 個人・業務・商用の音楽制作など、どんな目的でも無料で使えます。Onyx Rig で録音した音楽は完全にあなたのものです。
- ソースコードを入手して研究・改変・再配布できます。改変版を配布する場合は、同じ AGPL でソースコードも公開する必要があります。
- 「現状のまま」提供され、いかなる保証もありません。

全文: [LICENSE](LICENSE)（英語原文） · ソースコード: [jayusop/OnyxRig-Dev](https://github.com/jayusop/OnyxRig-Dev)<br>
BOSS、GT-1000 は Roland Corporation の商標であり、本プロジェクトは Roland/BOSS とは無関係です。

## クレジット & お問い合わせ

- フレームワーク: [JUCE](https://juce.com)（AGPLv3） · サードパーティの表示は各バンドルの `Contents/Resources/THIRD_PARTY_NOTICES.txt`
- バグ報告: [Issues](https://github.com/jayusop/OnyxRig/issues) · メール jayusop@gmail.com
