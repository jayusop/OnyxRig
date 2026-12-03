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
| パッチ | プリセット20個 + ユーザー200個（U01-1 … U50-4）、`.onyxpatch` のインポート/エクスポート、全インスタンスで共有 |
| 操作 | 6ノブ編集、BANK ▼▲ → 1–4、CTL 1–3（ブロックのトグル/タップテンポ/チューナー/AMP A·B）、エクスプレッションペダル（MIDI CC#11）、ホストテンポ同期、MIDI プログラムチェンジ |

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
