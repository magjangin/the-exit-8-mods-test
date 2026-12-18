[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> This is a translation of the Korean document.

# The Exit 8 - Full Save Reset & Instant Exit 8 Cheat Mod
**Exit8 MasterMod (v2.5 - UMG Anomaly HUD & Auto-Sustaining Exit 8)**

---

## 0. v2.5 Changes

* **Fixed missing HUD bug**: In Shipping builds, `PrintString` screen output is compiled out, and the game's HUD Blueprint does not implement `ReceiveDrawHUD`, so canvas hooks were never called either. Replaced the HUD by creating a UMG widget (`UserWidget` + `WidgetTree`) at runtime and attaching it to the viewport. Automatically finds and uses the game's Korean font (`KoreanGD-H_Font`).
* **Improved anomaly detection accuracy**: Determines anomaly presence using the `BP_ChangeManager_C.Change` flag. Because `CurrentChangeActor` / `CurrentChangeTag` retain previous values even when no anomaly is active, relying on them alone caused normal corridors to be misidentified as anomalies. Also displays anomalies if present in corridor #0 or #8.
* **Refactoring**: Split the single ~900-line `main.lua` file into modules inside the `exit8/` folder (`util` / `game` / `anomaly_db` / `tracker` / `hud`).
* **Performance**: Cached the `FindAllOf` full-object scans that previously ran 5–7 times every tick, re-scanning only about once per second or when an object disappears.

---

## 1. Root Cause Analysis of the 0, 2, 4, 6, 8 Bug

* **Symptom**: Pressing `F8` once incremented the sign number by 2 (`0 → 2 → 4 → 6 → 8`), requiring 4 consecutive key presses to reach Exit 8.
* **Root Cause**:
  1. Due to the infinite-loop corridor layout, **2 corridor actors (`Path[1]`, `Path[2]`) always exist simultaneously** in the level.
  2. The Blueprint function `path:NextPathNumber()` called inside the cheat function to sync floor numbers did not set a specific number—it **incremented to the next corridor number by +1**.
  3. As the `for idx, path in ipairs(allPaths)` loop iterated over both corridor actors:
     * `Path[1]` ran `NextPathNumber` → number +1
     * `Path[2]` ran `NextPathNumber` → number +1
     * **Each single key press added +2 (`0 → 2 → 4 → 6 → 8`)**
  4. Therefore, reaching 8 required exactly 4 key presses.
* **Solution**:
  * Completely removed the `NextPathNumber()` calls that caused incremental additions.
  * Updated the logic to **immediately force-assign `Number = 8` and the sign number on all corridor and exit actors with a single key press (Idempotent Direct Assign)**.

---

## 2. Key Mod Features

### [Feature 1] 1-Press Instant Exit 8
* **Hotkey**: **`F8`** or number key **`8`**
* **No more pressing 4 times—a single press immediately switches to Exit 8!**
  * The current corridor and all connected corridors are locked to `8` immediately.
  * The surface escape corridor (`BP_Exit`) opens immediately, and the ceiling sign stays on `8`.
  * All anomalies in the corridor are cleared immediately (`SetNoChange`), allowing a clean Exit 8 escape.

### [Feature 2] Auto Full Save / Unlock Reset (No Key Press Needed)
* Automatically triggers on game launch to keep the save in a clean New Game state (0% progress):
  * `Clear = false`, `AllAno = false`, `EndTutorial = false`
  * The wall poster properly displays **"Anomalies remaining: 35"** (in the game's active language).

### [Feature 3] Corridor Sign Preservation & Anomaly-Free Guardian
* Keeps the yellow ceiling exit sign (`Sign`) visible without disappearing during cheat activation or corridor transitions.
* Continuously blocks any anomaly from appearing while Exit 8 is active.

### [Feature 4] Manual Full Save Reset Hotkey
* **Hotkey**: **`F7`**
* Press at any time during play to immediately reset the save file and all progress back to New Game.

### [Feature 5] Top-Left Real-Time Anomaly Tracker HUD
* **Hotkey**: **`F9`** (toggle HUD On/Off)
* **UMG overlay widget**: Displays a semi-transparent box + status color bar + two-line guidance in the top-left corner of the screen. Position, font size, and language can be changed via the `HUD_*` settings in `config.lua`.
* **Always visible in all corridors**: Shown continuously right from game start, from **starting corridor #0 through Exit #8**.
* **Real-time anomaly detection**: Polls the anomaly manager state every 150ms by default and displays guidance on screen; when a new anomaly is detected, a **`[★ NEW ANOMALY SPAWNED! ★]`** banner is highlighted for ~2 seconds.
  * 🔵 **Corridor #0 (Start corridor)**: `[Exit #0] Corridor #0 (No anomaly) >> Safe. Keep walking straight ahead!`
  * 🟠 **Anomaly detected**: `[Exit #N] [★ NEW ANOMALY SPAWNED! ★] Open door >> [Anomaly Detected] Turn back immediately! (U-turn)`
  * 🔴 **Lethal anomaly**: `[Exit #N] [Anomaly Detected] ★ Red Flood Approaching! ★ >> [URGENT] Lethal anomaly! Run back immediately! (U-turn)`
  * 🔵 **No anomaly**: `[Exit #N] No anomaly (Normal corridor) >> Safe. Keep walking straight ahead!`
  * 🟢 **Exit #8 reached**: `[Exit #8] ★ Exit 8 Reached (Surface Passage) ★ >> Escape ready! Go up the stairs ahead!`
* If non-ASCII characters render as squares (`□`), check the `Loaded fonts` list in `UE4SS.log` and add matching keywords to `HUD_FontHints`.

---

## 3. Installation & File Locations

1. Source workspace folder:
   `h:\ue4ss mod test\the exit 8 mods test\Exit8_MasterMod`
2. Game installation directory:
   `H:\steam\steamapps\common\Exit8\Exit8\Binaries\Win64\ue4ss\Mods\Exit8_MasterMod`
3. Load order registration:
   `H:\steam\steamapps\common\Exit8\Exit8\Binaries\Win64\ue4ss\Mods\mods.txt` (`Exit8_MasterMod : 1`)
