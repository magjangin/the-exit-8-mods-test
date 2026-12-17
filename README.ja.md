[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> この文書は韓国語 README の翻訳です。リンク先のドキュメントは韓国語で書かれています。

# 8番出口 (The Exit 8) - 統合マスター MOD (UE4SS)

[![Game](https://img.shields.io/badge/Game-The_Exit_8_(8번_출구)-orange.svg)](https://store.steampowered.com/app/2653790/)
[![Engine](https://img.shields.io/badge/Engine-Unreal_Engine_5-313131.svg?logo=unrealengine)](https://www.unrealengine.com/)
[![Framework](https://img.shields.io/badge/Modding_Framework-UE4SS_v3.0+-blue.svg)](https://github.com/UE4SS-RE/RE-UE4SS)
[![Script](https://img.shields.io/badge/Language-Lua-000080.svg?logo=lua)](https://www.lua.org/)
[![Version](https://img.shields.io/badge/Mod_Version-v2.5_(UMG_HUD)-brightgreen.svg)]()

Steam のインディーホラーの名作 **『8番出口 (The Exit 8)』** 向けの、UE4SS (Unreal Engine 4/5 Scripting System) ベースの統合チート・セーブ管理 MOD です。

たった 1 回のキー入力で地上への脱出通路を即座に開く **即時 8番出口生成チート (1-Press Guaranteed Auto-Sustaining Mode)** と、既存のセーブを完全なバニラの新規ゲーム状態 (進行度 0%、未発見の異変 35 個) に戻す **セーブ/解放状態の自動完全初期化 (Clean Vanilla Reset)** 機能を提供します。

---

## 📌 主な機能

### 1. たった 1 回の入力で即座に 8番出口を生成 (1-Press Guaranteed Exit 8)
* **ショートカットキー**: **`F8`** またはキーボードの数字 **`8`**
* **4 連打バグを完全に解決**: 既存の MOD では 0 → 2 → 4 → 6 → 8 と段階的に増えていく現象 (4 回押さないと脱出できない問題) がありましたが、内部のブループリントのロジックを解析し、1 回の入力で即座に 8番出口に固定されるよう修正しました。
* **ガーディアンエンジン (Auto-Sustaining Loop、既定 150ms 周期)**:
  * キーを 1 回押して前だけを見て歩けば、次の通路が動的にスポーンされても「8番出口」と「8番の看板」を自動で維持し続けます。
* **異変なしのクリーンな脱出 (`DisableAnomaliesAtExit8`)**:
  * 8番出口の有効化時に、グローバルの異変マネージャー (`BP_ChangeManager_C`) と通路内のすべての異変を即座に消去 (`SetNoChange()`) し、クリーンで安全な脱出通路を保証します。
* **地上出口 (`BP_Exit`) を即座に開放**:
  * 前方の階段出口アクターを即座にスポーンして開放し、出口上部の看板も正確に「8」に同期されます。

### 2. セーブと解放データの完全初期化 (Clean Vanilla Reset)
* **自動実行 (`AutoReset = true`)**:
  * ゲーム起動時に自動で動作し、100% オールクリア済みのセーブデータを最初のバニラ状態 (新規ゲーム) に戻します。
  * 壁の案内ポスターが正しく **「残りの異変: 35 個」** と表示されるよう、ゲームのレベルと UI を完全に同期します。
* **初期化の範囲**:
  * `Clear = false`、`AllAno = false`、`EndTutorial = false`
  * `All Anomaly` (全異変) 35 個を `Not Found Anomaly` (未発見の異変) リストへ 100% 復元
  * 歩数 (`WalkCount`) を 0 に初期化し、`Save.sav` スロットにクリーンに保存
* **手動の即時初期化ショートカットキー**:
  * プレイ中いつでも **`F7`** キーを押すと、ゲームの進行とセーブ状態が即座に 0% にリセットされます。

### 3. 天井の黄色い出口看板の消失を防ぐガーディアン
* チート発動時や通路の移動時に天井の黄色い出口看板 (`Sign`、`Widget1`、`Sign_Number`) が消える現象をリアルタイムで検知し、表示状態を強制的に復元・保護します。
* ただし、通路番号が 8 番ではないときにゲーム内の正規の「看板の異変 (`BP_ChangeActor_Sign`)」が発生した場合は、異変の演出を妨げないよう精密に例外処理されています。

### 4. 🧭 画面左上の異変リアルタイム検知 HUD (Real-time Anomaly Tracker)
* **UMG オーバーレイウィジェットで表示**:
  * ランタイムに `UserWidget` + `WidgetTree` (Border / VerticalBox / TextBlock) を直接生成してビューポートに追加します。Shipping ビルドでも動作します。
  * ゲームに読み込まれたハングルフォント (`KoreanGD-H_Font` など) を自動で探して使うため、ハングルが文字化けしません。
  * レベル遷移などでウィジェットがビューポートから外れると、自動で作り直します。
* **すべての通路で常時表示**:
  * ゲームを開始した **0 番通路 (開始通路)** から 1〜7 番通路、最後の 8番出口まで、画面の左上に常時表示されます。
* **異変のリアルタイム検知**:
  * 異変マネージャー (`BP_ChangeManager_C`) の `Change` フラグで今回の通路に異変があるかを判定し、`CurrentChangeActor` クラス / `CurrentChangeTag` で異変の種類を特定します。
  * 新しい異変を検知した瞬間、約 2 秒間 **`[★ 신규 이변 스폰! ★]`** (新規異変スポーン!) の強調バナーを表示します。
* **全 35 種の異変の韓国語/英語マッピング**:
  * 通行人系 (不気味に笑うおじさん、顔のないおじさん、ドッペルゲンガー、巨大なおじさん、追いかけてくるおじさん など)
  * 環境/恐怖系 (赤い洪水、停電による暗転、ドアをノックする音、視線で追ってくるポスター、壁に擬態する怪物 など)
* **通路ごとの行動指示をリアルタイムで案内**:
  * 🔵 **0 番通路 (開始地点)**: `[출구 #0] 0번 시작 복도 (이상현상 없음) >> 안전합니다. 앞으로 계속 직진하세요!` (「[出口 #0] 0 番の開始通路 (異変なし) >> 安全です。このまま前へ直進してください!」)
  * 🟠 **異変を検知したとき**: `[출구 #N] [★ 신규 이변 스폰! ★] 열려있는 문 >> [이상현상 감지] 즉시 뒤로 돌아가세요! (U턴)` (「[出口 #N] [★ 新規異変スポーン! ★] 開いているドア >> [異変を検知] すぐに引き返してください! (U ターン)」)
  * 🔴 **致命的な異変のとき**: `[출구 #N] [이상현상 감지] ★ 붉은 홍수(바다) 밀려옴! ★ >> [긴급 경보] 치명적 이변! 즉시 뒤로 도망치세요! (U턴)` (「[出口 #N] [異変を検知] ★ 赤い洪水 (海) が押し寄せてくる! ★ >> [緊急警報] 致命的な異変! すぐに後ろへ逃げてください! (U ターン)」)
  * 🔵 **異変が発生していないとき**: `[출구 #N] 이상현상 없음 (정상 복도) >> 안전합니다. 앞으로 계속 직진하세요!` (「[出口 #N] 異変なし (正常な通路) >> 安全です。このまま前へ直進してください!」)
  * 🟢 **8番出口に到達したとき**: `[출구 #8] ★ 8번 출구 도달 (지상 통로) ★ >> 탈출 성공! 앞의 계단으로 나가세요!` (「[出口 #8] ★ 8番出口に到達 (地上への通路) ★ >> 脱出成功! 前方の階段から出てください!」)
* **HUD のオン/オフ切り替えショートカットキー**: **`F9`**

---

## ⌨️ ショートカットキー一覧 (Default Hotkeys)

| ショートカットキー | 機能名 | 説明 |
| :--- | :--- | :--- |
| **`F8`** または **`8`** | **即時 8番出口生成** | 現在の通路と接続通路を即座に 8番出口に固定し、地上への階段を開放 |
| **`F7`** | **セーブの手動完全初期化** | セーブファイルと解放状態をバニラの新規ゲーム (未発見 35 個) に完全リセット |
| **`F9`** | **異変 HUD の切り替え** | ゲーム画面左上のリアルタイム異変案内 HUD のオン/オフ |

> 💡 ショートカットキーと動作オプションは [`Scripts/config.lua`](file:///H:/ue4ss%20mod%20test/the%20exit%208%20mods%20test/Exit8_MasterMod/Scripts/config.lua) で簡単に変更できます。

---

## 🛠️ インストールと適用方法 (Installation)

### 1. 事前に必要なもの
1. Steam ライブラリから **『8番出口 (The Exit 8)』** をインストールします。
2. [UE4SS (Unreal Engine 4/5 Scripting System)](https://github.com/UE4SS-RE/RE-UE4SS/releases) の最新リリース (x64) をダウンロードし、ゲームの実行ファイルがあるディレクトリにインストールします。
   * インストール先: `<ゲームのインストールパス>\Exit8\Binaries\Win64\`
   * (`UE4SS.dll`、`dwmapi.dll` または `dxgi.dll`、`Mods` フォルダなどがここにある必要があります)

### 2. MOD ファイルの配置
このリポジトリの `Exit8_MasterMod` フォルダを丸ごと、ゲーム内の UE4SS MOD パスにコピーします。

```plaintext
<ゲームのインストールパス>\Exit8\Binaries\Win64\ue4ss\Mods\Exit8_MasterMod\
├── enabled.txt
├── README.md
└── Scripts/
    ├── config.lua
    ├── main.lua
    └── exit8/
        ├── anomaly_db.lua
        ├── game.lua
        ├── hud.lua
        ├── tracker.lua
        └── util.lua
```

### 3. MOD の有効化 (mods.txt)
`<ゲームのインストールパス>\Exit8\Binaries\Win64\ue4ss\Mods\mods.txt` ファイルを開き、以下の行を追加するか、あることを確認します:

```ini
Exit8_MasterMod : 1
```

---

## ⚙️ 詳細な環境設定 (`config.lua`)

`Exit8_MasterMod/Scripts/config.lua` ファイルをテキストエディタで開き、オプションを自由に調整できます。

```lua
local Config = {
    -- [機能 1] ゲーム起動時にセーブ/解放状態を完全初期化するかどうか (true: クリーンな新規ゲーム状態に復元)
    AutoReset = true,

    -- [機能 2] ゲーム開始直後、最初の通路から即座に 8番出口として始めるかどうか
    AutoExit8OnStart = false,

    -- [機能 3] 8番出口で異変を完全に遮断するかどうか
    DisableAnomaliesAtExit8 = true,

    -- [機能 4] 画面左上の異変 HUD
    ShowAnomalyHUD = true,
    HUD_Language = "KR",           -- "KR": 韓国語、"EN": 英語
    HUD_PositionX = 25,            -- 画面左上を基準とした位置
    HUD_PositionY = 25,
    HUD_TitleFontSize = 20,
    HUD_AdviceFontSize = 15,
    -- ハングルフォント自動選択用キーワード (ゲームに読み込まれたフォント名から先頭の順に探す)
    HUD_FontHints = { "Korean", "KR", "Noto", "CJK", "Nanum", "Gothic", "SourceHan" },

    -- [ショートカットキー設定] (UE4SS Key enum の名前)
    Key_Exit8 = "F8",
    Key_Exit8_Alt = "EIGHT",       -- キーボードの数字 8 キーにも対応
    Key_ManualReset = "F7",        -- セーブの手動リセットキー
    Key_ToggleHUD = "F9",          -- HUD オン/オフ

    -- [看板の保護] 通路の看板の消失を防ぐガーディアンを有効にするかどうか
    ProtectCorridorSign = true,

    -- ガーディアン/HUD の更新周期 (ミリ秒)
    TickIntervalMs = 150,

    -- UE4SS コンソールに詳細なデバッグログを出力するかどうか
    DebugLogging = true
}

return Config
```

---

## 🔍 技術解析と問題解決の記録 (Technical Insights)

### Q. なぜ既存の MOD では 0 → 2 → 4 → 6 → 8 と 4 回連打する必要があったのか?
1. 無限ループする通路の構造上、Unreal のレベルには **2 つの通路アクター (`Path[1]`、`Path[2]`) が常に存在** します。
2. 既存のチートが看板の番号を更新するために呼び出していたブループリント関数 `path:NextPathNumber()` は、番号を強制的に設定する関数ではなく、**「次の通路番号へ +1 増やす」** 内部カウンター関数でした。
3. 2 つの通路アクターをループ (`for ipairs(allPaths)`) で巡回し、それぞれに `NextPathNumber()` を 1 回ずつ呼び出していたため、**1 回押すたびに番号が +2 ずつ増え (0 → 2 → 4 → 6 → 8)**、脱出までにちょうど 4 回のキー入力が必要だったのです。
4. **解決方法**: 段階的に加算する `NextPathNumber()` の呼び出しを取り除き、通路番号の変数 (`path.Number = 8`)、看板 UI のテキストウィジェット (`SetNumberText(8)`)、地上出口アクター (`BP_Exit`) を冪等な直接代入 (Idempotent Direct Assign) 方式で一括同期することで、1 回の入力で即座に脱出できるよう設計しました。

### Q. なぜ v2.4 では HUD が画面に表示されなかったのか?
1. v2.4 は `AHUD:ReceiveDrawHUD` フック (キャンバス描画) と `KismetSystemLibrary:PrintString` (画面上のデバッグ文字列) の 2 つの方法で HUD を描画していました。
2. このゲームは **Shipping ビルド** (UE4SS ログ: `Build configuration: shipping`) であるため、`PrintString` の画面出力コードがエンジンからまるごとコンパイル対象外になっています。
3. `ReceiveDrawHUD` は BlueprintImplementableEvent ですが、ゲームモード (`GM_Exit8_C`) が使う HUD は既定の `AHUD` なので BP の実装がありません。スクリプトのないイベントでは `ProcessEvent` がすぐに戻るため、フックは一度も呼ばれません。
4. **解決方法**: HUD を UMG ウィジェットとしてランタイムに直接生成し、`AddToViewport` で追加しました (`Scripts/exit8/hud.lua`)。

---

## 📂 プロジェクト構成

```
the-exit-8-mods-test/
├── .gitignore
├── README.md                      # リポジトリ全体の案内書 (このファイル)
└── Exit8_MasterMod/               # UE4SS 適用用の MOD パッケージ
    ├── enabled.txt                # UE4SS MOD 有効化フラグ
    ├── README.md                  # MOD の開発とパッチノート
    └── Scripts/
        ├── config.lua             # MOD の詳細設定ファイル
        ├── main.lua               # エントリーポイント: 設定の読み込み、ショートカットキー/フック/ティックループの接続 (v2.5)
        └── exit8/
            ├── util.lua           # ログ、プロパティ/関数への安全なアクセス
            ├── game.lua           # セーブリセット、8番出口の適用、看板の保護、通路の状態の読み取り
            ├── anomaly_db.lua     # 異変クラス → 韓国語/英語名のマッピング
            ├── tracker.lua        # 異変の検知 → HUD の文言/色
            └── hud.lua            # UMG オーバーレイウィジェット
```

---

## 📜 ライセンスと注意事項

* 本プロジェクトは個人的な MOD 研究およびテスト目的で制作されました。
* ゲーム本編の著作権は原作者 **KOTAKE CREATE** に帰属します。
