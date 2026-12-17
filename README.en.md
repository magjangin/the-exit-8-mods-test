[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> This is a translation of the Korean README. Linked documents are written in Korean.

# The Exit 8 - Integrated Master Mod (UE4SS)

[![Game](https://img.shields.io/badge/Game-The_Exit_8_(8번_출구)-orange.svg)](https://store.steampowered.com/app/2653790/)
[![Engine](https://img.shields.io/badge/Engine-Unreal_Engine_5-313131.svg?logo=unrealengine)](https://www.unrealengine.com/)
[![Framework](https://img.shields.io/badge/Modding_Framework-UE4SS_v3.0+-blue.svg)](https://github.com/UE4SS-RE/RE-UE4SS)
[![Script](https://img.shields.io/badge/Language-Lua-000080.svg?logo=lua)](https://www.lua.org/)
[![Version](https://img.shields.io/badge/Mod_Version-v2.5_(UMG_HUD)-brightgreen.svg)]()

An integrated cheat and save management mod, based on UE4SS (Unreal Engine 4/5 Scripting System), for the acclaimed indie horror game on Steam, **The Exit 8**.

It provides an **instant Exit 8 cheat (1-Press Guaranteed Auto-Sustaining Mode)** that opens the escape corridor to the surface with a single key press, and an **automatic full save/unlock reset (Clean Vanilla Reset)** that restores an existing save to a completely vanilla new-game state (0% progress, 35 undiscovered anomalies).

---

## 📌 Key Features

### 1. Instant Exit 8 with a Single Press (1-Press Guaranteed Exit 8)
* **Hotkey**: **`F8`** or the number key **`8`** on the keyboard
* **4-press bug fully fixed**: Existing mods raised the number step by step, 0 → 2 → 4 → 6 → 8 (so you had to press 4 times before you could escape). After analyzing the internal Blueprint logic, this was fixed so that a single press locks the corridor to Exit 8 immediately.
* **Guardian engine (Auto-Sustaining Loop, 150 ms interval by default)**:
  * Press the key once and just keep walking forward: even as the next passages are spawned dynamically, "Exit 8" and the "8" sign are kept in place automatically.
* **Anomaly-free clean escape (`DisableAnomaliesAtExit8`)**:
  * When Exit 8 is activated, the global anomaly manager (`BP_ChangeManager_C`) and every anomaly inside the passage are cleared immediately (`SetNoChange()`), guaranteeing a clean and safe escape corridor.
* **Surface exit (`BP_Exit`) opened immediately**:
  * The stairway exit actor ahead is spawned and opened immediately, and the sign above the exit is synced exactly to "8".

### 2. Full Reset of Save and Unlock Data (Clean Vanilla Reset)
* **Automatic run (`AutoReset = true`)**:
  * Runs automatically when the game starts and returns 100%-completed save data to the initial vanilla state (a new game).
  * Fully syncs the game level and UI so that the guide poster on the wall correctly shows **"Remaining anomalies: 35"**.
* **Reset scope**:
  * `Clear = false`, `AllAno = false`, `EndTutorial = false`
  * All 35 entries of `All Anomaly` (all anomalies) are 100% restored to the `Not Found Anomaly` (undiscovered anomalies) list
  * Step count (`WalkCount`) reset to 0, and a clean save to the `Save.sav` slot
* **Hotkey for an immediate manual reset**:
  * Press **`F7`** at any time during play to reset game progress and save state to 0% immediately.

### 3. Guardian Against the Yellow Ceiling Exit Sign Disappearing
* Detects in real time when the yellow exit sign on the ceiling (`Sign`, `Widget1`, `Sign_Number`) disappears while the cheat is triggered or while moving between passages, and forcibly restores and protects its visibility.
* However, when the passage number is not 8 and the game's regular "sign anomaly" (`BP_ChangeActor_Sign`) occurs, a precise exception keeps the guardian from interfering with the anomaly.

### 4. 🧭 Real-time Anomaly Detection HUD in the Top-left Corner (Real-time Anomaly Tracker)
* **Shown as a UMG overlay widget**:
  * Creates a `UserWidget` + `WidgetTree` (Border / VerticalBox / TextBlock) directly at runtime and attaches it to the viewport. It works in Shipping builds as well.
  * Automatically finds and uses a Korean font loaded by the game (`KoreanGD-H_Font`, etc.), so Korean text is not garbled.
  * If the widget is removed from the viewport, for example by a level transition, it is created again automatically.
* **Always shown in every corridor**:
  * Always shown in the top-left corner of the screen, from **corridor 0 (the starting passage)** where the game begins, through corridors 1–7, to the final Exit 8.
* **Real-time anomaly detection**:
  * Uses the `Change` flag of the anomaly manager (`BP_ChangeManager_C`) to decide whether the current corridor has an anomaly, and finds the anomaly type from the `CurrentChangeActor` class / `CurrentChangeTag`.
  * The moment a new anomaly is detected, a highlighted **`[★ 신규 이변 스폰! ★]`** ("New anomaly spawned!") banner is shown for about 2 seconds.
* **Korean/English mapping for all 35 anomalies**:
  * Passerby type (the grotesquely smiling man, the faceless man, the doppelgänger, the giant man, the chasing man, etc.)
  * Environment/horror type (the red flood, the blackout, the knocking on the door, the poster whose eyes follow you, the wall mimic monster, etc.)
* **Real-time guidance on what to do in each corridor**:
  * 🔵 **Corridor 0 (starting point)**: `[출구 #0] 0번 시작 복도 (이상현상 없음) >> 안전합니다. 앞으로 계속 직진하세요!` ("[Exit #0] Starting corridor 0 (no anomaly) >> Safe. Keep going straight ahead!")
  * 🟠 **When an anomaly is detected**: `[출구 #N] [★ 신규 이변 스폰! ★] 열려있는 문 >> [이상현상 감지] 즉시 뒤로 돌아가세요! (U턴)` ("[Exit #N] [★ New anomaly spawned! ★] Open door >> [Anomaly detected] Turn back immediately! (U-turn)")
  * 🔴 **On a fatal anomaly**: `[출구 #N] [이상현상 감지] ★ 붉은 홍수(바다) 밀려옴! ★ >> [긴급 경보] 치명적 이변! 즉시 뒤로 도망치세요! (U턴)` ("[Exit #N] [Anomaly detected] ★ Red flood (sea) incoming! ★ >> [Emergency alert] Fatal anomaly! Run back immediately! (U-turn)")
  * 🔵 **When no anomaly occurs**: `[출구 #N] 이상현상 없음 (정상 복도) >> 안전합니다. 앞으로 계속 직진하세요!` ("[Exit #N] No anomaly (normal corridor) >> Safe. Keep going straight ahead!")
  * 🟢 **On reaching Exit 8**: `[출구 #8] ★ 8번 출구 도달 (지상 통로) ★ >> 탈출 성공! 앞의 계단으로 나가세요!` ("[Exit #8] ★ Exit 8 reached (passage to the surface) ★ >> Escape successful! Exit by the stairs ahead!")
* **HUD on/off toggle hotkey**: **`F9`**

---

## ⌨️ Hotkeys (Default Hotkeys)

| Hotkey | Function | Description |
| :--- | :--- | :--- |
| **`F8`** or **`8`** | **Instant Exit 8** | Immediately locks the current passage and the connected passage to Exit 8 and opens the stairs to the surface |
| **`F7`** | **Manual full save reset** | Fully resets the save file and unlock state to a vanilla new game (35 undiscovered) |
| **`F9`** | **Anomaly HUD toggle** | Turns the real-time anomaly guide HUD in the top-left corner of the game screen on/off |

> 💡 Hotkeys and behavior options can be changed easily in [`Scripts/config.lua`](file:///H:/ue4ss%20mod%20test/the%20exit%208%20mods%20test/Exit8_MasterMod/Scripts/config.lua).

---

## 🛠️ Installation

### 1. Prerequisites
1. Install **The Exit 8** from your Steam library.
2. Download the latest [UE4SS (Unreal Engine 4/5 Scripting System)](https://github.com/UE4SS-RE/RE-UE4SS/releases) release (x64) and install it in the directory of the game executable.
   * Installation path: `<GameInstallPath>\Exit8\Binaries\Win64\`
   * (`UE4SS.dll`, `dwmapi.dll` or `dxgi.dll`, the `Mods` folder, etc. must be located here)

### 2. Placing the Mod Files
Copy the whole `Exit8_MasterMod` folder from this repository into the game's UE4SS mods path.

```plaintext
<GameInstallPath>\Exit8\Binaries\Win64\ue4ss\Mods\Exit8_MasterMod\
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

### 3. Enabling the Mod (mods.txt)
Open the `<GameInstallPath>\Exit8\Binaries\Win64\ue4ss\Mods\mods.txt` file and add or check the line below:

```ini
Exit8_MasterMod : 1
```

---

## ⚙️ Detailed Configuration (`config.lua`)

Open `Exit8_MasterMod/Scripts/config.lua` in a text editor to adjust the options freely.

```lua
local Config = {
    -- [Feature 1] Whether to fully reset save/unlocks when the game starts (true: restore to a clean new-game state)
    AutoReset = true,

    -- [Feature 2] Whether to start at Exit 8 right from the first corridor as soon as the game begins
    AutoExit8OnStart = false,

    -- [Feature 3] Whether to completely block anomalies at Exit 8
    DisableAnomaliesAtExit8 = true,

    -- [Feature 4] Anomaly HUD in the top-left corner of the screen
    ShowAnomalyHUD = true,
    HUD_Language = "KR",           -- "KR": Korean, "EN": English
    HUD_PositionX = 25,            -- Position relative to the top-left of the screen
    HUD_PositionY = 25,
    HUD_TitleFontSize = 20,
    HUD_AdviceFontSize = 15,
    -- Keywords for automatic Korean font selection (searched in order in the names of fonts loaded by the game)
    HUD_FontHints = { "Korean", "KR", "Noto", "CJK", "Nanum", "Gothic", "SourceHan" },

    -- [Hotkey settings] (UE4SS Key enum names)
    Key_Exit8 = "F8",
    Key_Exit8_Alt = "EIGHT",       -- The number 8 key on the keyboard is also supported
    Key_ManualReset = "F7",        -- Manual save reset key
    Key_ToggleHUD = "F9",          -- HUD on/off

    -- [Sign protection] Whether to enable the guardian that keeps the passage sign from disappearing
    ProtectCorridorSign = true,

    -- Guardian/HUD update interval (milliseconds)
    TickIntervalMs = 150,

    -- Whether to print detailed debug logs to the UE4SS console
    DebugLogging = true
}

return Config
```

---

## 🔍 Technical Analysis and Fixes (Technical Insights)

### Q. Why did existing mods require pressing 4 times, going 0 → 2 → 4 → 6 → 8?
1. Because of the endless-loop passage structure, **2 passage actors (`Path[1]`, `Path[2]`) always exist** in the Unreal level.
2. The Blueprint function `path:NextPathNumber()`, which existing cheats called to update the sign number, is not a function that forces a number; it is an internal counter function that **"increments to the next passage number by +1"**.
3. Because the code looped over the 2 passage actors (`for ipairs(allPaths)`) and called `NextPathNumber()` once on each, **the number went up by +2 with every press (0 → 2 → 4 → 6 → 8)**, so exactly 4 key presses were needed to escape.
4. **Fix**: The incremental `NextPathNumber()` call was removed, and the passage number variable (`path.Number = 8`), the sign UI text widget (`SetNumberText(8)`) and the surface exit actor (`BP_Exit`) are now synced all at once by idempotent direct assignment (Idempotent Direct Assign), so that a single press lets you escape immediately.

### Q. Why did the HUD not appear on screen in v2.4?
1. v2.4 drew the HUD in two ways: an `AHUD:ReceiveDrawHUD` hook (canvas drawing) and `KismetSystemLibrary:PrintString` (on-screen debug string).
2. This game is a **Shipping build** (UE4SS log: `Build configuration: shipping`), so the on-screen output code of `PrintString` is compiled out of the engine entirely.
3. `ReceiveDrawHUD` is a BlueprintImplementableEvent, but the HUD used by the game mode (`GM_Exit8_C`) is the default `AHUD`, which has no BP implementation. For an event with no script, `ProcessEvent` returns right away, so the hook was never called even once.
4. **Fix**: The HUD is now created directly at runtime as a UMG widget and attached with `AddToViewport` (`Scripts/exit8/hud.lua`).

---

## 📂 Project Structure

```
the-exit-8-mods-test/
├── .gitignore
├── README.md                      # Overall repository guide (this file)
└── Exit8_MasterMod/               # Mod package to apply with UE4SS
    ├── enabled.txt                # UE4SS mod enable flag
    ├── README.md                  # Mod development and patch notes
    └── Scripts/
        ├── config.lua             # Detailed mod configuration file
        ├── main.lua               # Entry point: loads config, wires hotkeys/hooks/tick loop (v2.5)
        └── exit8/
            ├── util.lua           # Logging, safe property/function access
            ├── game.lua           # Save reset, applying Exit 8, sign protection, reading corridor state
            ├── anomaly_db.lua     # Anomaly class → Korean/English name mapping
            ├── tracker.lua        # Anomaly detection → HUD text/color
            └── hud.lua            # UMG overlay widget
```

---

## 📜 License and Notes

* This project was made for personal modding research and testing.
* The copyright of the original game belongs to its creator, **KOTAKE CREATE**.
