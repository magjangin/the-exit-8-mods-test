[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> 本文是韩文 README 的翻译。链接的文档均为韩文。

# 8号出口 (The Exit 8) - 综合主模组 (UE4SS)

[![Game](https://img.shields.io/badge/Game-The_Exit_8_(8번_출구)-orange.svg)](https://store.steampowered.com/app/2653790/)
[![Engine](https://img.shields.io/badge/Engine-Unreal_Engine_5-313131.svg?logo=unrealengine)](https://www.unrealengine.com/)
[![Framework](https://img.shields.io/badge/Modding_Framework-UE4SS_v3.0+-blue.svg)](https://github.com/UE4SS-RE/RE-UE4SS)
[![Script](https://img.shields.io/badge/Language-Lua-000080.svg?logo=lua)](https://www.lua.org/)
[![Version](https://img.shields.io/badge/Mod_Version-v2.5_(UMG_HUD)-brightgreen.svg)]()

这是为 Steam 独立恐怖名作 **《8号出口 (The Exit 8)》** 制作的、基于 UE4SS（Unreal Engine 4/5 Scripting System）的综合作弊与存档管理模组。

它提供只需按 1 次键即可立即开启通往地面的逃脱通道的 **即时生成 8号出口作弊（1-Press Guaranteed Auto-Sustaining Mode）**，以及将现有存档恢复为完全原版新游戏状态（进度 0%，35 个未发现的异变）的 **存档/解锁数据自动完全重置（Clean Vanilla Reset）** 功能。

---

## 📌 主要核心功能

### 1. 只需输入 1 次即可立即生成 8号出口 (1-Press Guaranteed Exit 8)
* **快捷键**：**`F8`** 或键盘数字键 **`8`**
* **彻底解决 4 连按 bug**：现有模组存在 0 → 2 → 4 → 6 → 8 逐步递增的现象（需要按 4 次才能逃脱的问题）。通过分析内部蓝图逻辑，现已修正为只需输入 1 次即可立即固定为 8号出口。
* **守护引擎（Auto-Sustaining Loop，默认周期 150ms）**：
  * 只需按 1 次键然后一直向前走，即使下一段通道被动态生成，也会持续自动保持“8号出口”和“8号标识牌”。
* **无异变的干净逃脱（`DisableAnomaliesAtExit8`）**：
  * 激活 8号出口时，会立即清除（`SetNoChange()`）全局异变管理器（`BP_ChangeManager_C`）以及通道内的所有异变，确保逃脱通道干净、安全。
* **立即开启地面出口（`BP_Exit`）**：
  * 立即生成并开启前方的楼梯出口 Actor，出口上方的标识牌也会准确同步为“8”。

### 2. 存档与解锁数据完全重置 (Clean Vanilla Reset)
* **自动执行（`AutoReset = true`）**：
  * 在游戏启动时自动运行，将 100% 全通关的存档数据恢复为最初的原版状态（新游戏）。
  * 完整同步游戏关卡与 UI，使墙上的指引海报正确显示 **“剩余异变：35 个”**。
* **重置范围**：
  * `Clear = false`、`AllAno = false`、`EndTutorial = false`
  * 将 `All Anomaly`（全部异变）的 35 个 100% 恢复到 `Not Found Anomaly`（未发现异变）列表
  * 步数（`WalkCount`）重置为 0，并干净地保存到 `Save.sav` 槽位
* **手动立即重置快捷键**：
  * 游戏过程中随时按下 **`F7`** 键，游戏进度和存档状态会立即重置为 0%。

### 3. 防止天花板黄色出口标识牌消失的守护功能
* 实时检测在触发作弊或穿过通道时天花板上的黄色出口标识牌（`Sign`、`Widget1`、`Sign_Number`）消失的现象，并强制恢复和保护其可见性。
* 但是，当通道编号不是 8 号、且游戏中发生正规的“标识牌异变（`BP_ChangeActor_Sign`）”时，经过精确的例外处理，不会干扰异变的演出。

### 4. 🧭 屏幕左上角异常现象实时检测 HUD (Real-time Anomaly Tracker)
* **以 UMG 叠加控件显示**：
  * 在运行时直接创建 `UserWidget` + `WidgetTree`（Border / VerticalBox / TextBlock）并添加到视口。在 Shipping 构建中同样可用。
  * 会自动查找并使用游戏已加载的韩文字体（如 `KoreanGD-H_Font`），因此韩文不会出现乱码。
  * 如果控件因关卡切换等原因从视口中移除，会自动重新创建。
* **在所有通道中常驻显示**：
  * 从游戏开始时的 **0 号通道（起始通道）** 起，到 1～7 号通道，直至最后的 8号出口，都会常驻显示在屏幕左上角。
* **异常现象实时检测**：
  * 通过异变管理器（`BP_ChangeManager_C`）的 `Change` 标志判断当前通道是否存在异变，并通过 `CurrentChangeActor` 类 / `CurrentChangeTag` 找出异变的种类。
  * 检测到新异变的瞬间，会显示约 2 秒的 **`[★ 신규 이변 스폰! ★]`**（新异变生成！）强调横幅。
* **全部 35 种异变的韩文/英文映射**：
  * 路人类（诡异地笑着的大叔、没有脸的大叔、二重身、巨大的大叔、追赶的大叔等）
  * 环境/恐怖类（红色洪水、停电变暗、敲门声、视线跟随的海报、墙面拟态怪物等）
* **实时提示每个通道的行动指引**：
  * 🔵 **0 号通道（起点）**：`[출구 #0] 0번 시작 복도 (이상현상 없음) >> 안전합니다. 앞으로 계속 직진하세요!`（“[出口 #0] 0 号起始通道（无异常现象）>> 安全。请继续向前直走！”）
  * 🟠 **检测到异变时**：`[출구 #N] [★ 신규 이변 스폰! ★] 열려있는 문 >> [이상현상 감지] 즉시 뒤로 돌아가세요! (U턴)`（“[出口 #N] [★ 新异变生成！★] 开着的门 >> [检测到异常现象] 请立即掉头返回！（U 形转弯）”）
  * 🔴 **出现致命异变时**：`[출구 #N] [이상현상 감지] ★ 붉은 홍수(바다) 밀려옴! ★ >> [긴급 경보] 치명적 이변! 즉시 뒤로 도망치세요! (U턴)`（“[出口 #N] [检测到异常现象] ★ 红色洪水（大海）涌来！★ >> [紧急警报] 致命异变！请立即向后逃跑！（U 形转弯）”）
  * 🔵 **未发生异变时**：`[출구 #N] 이상현상 없음 (정상 복도) >> 안전합니다. 앞으로 계속 직진하세요!`（“[出口 #N] 无异常现象（正常通道）>> 安全。请继续向前直走！”）
  * 🟢 **到达 8号出口时**：`[출구 #8] ★ 8번 출구 도달 (지상 통로) ★ >> 탈출 성공! 앞의 계단으로 나가세요!`（“[出口 #8] ★ 到达 8号出口（地面通道）★ >> 逃脱成功！请从前方的楼梯出去！”）
* **HUD 开/关切换快捷键**：**`F9`**

---

## ⌨️ 快捷键说明 (Default Hotkeys)

| 快捷键 | 功能名称 | 说明 |
| :--- | :--- | :--- |
| **`F8`** 或 **`8`** | **即时生成 8号出口** | 立即将当前通道和相连通道固定为 8号出口，并开启通往地面的楼梯 |
| **`F7`** | **手动完全重置存档** | 将存档文件和解锁状态完全重置为原版新游戏（35 个未发现） |
| **`F9`** | **切换异常现象 HUD** | 开启/关闭游戏画面左上角的实时异常现象提示 HUD |

> 💡 快捷键和行为选项可以在 [`Scripts/config.lua`](file:///H:/ue4ss%20mod%20test/the%20exit%208%20mods%20test/Exit8_MasterMod/Scripts/config.lua) 中轻松修改。

---

## 🛠️ 安装与应用方法 (Installation)

### 1. 前置要求
1. 从 Steam 库中安装 **《8号出口 (The Exit 8)》**。
2. 下载 [UE4SS (Unreal Engine 4/5 Scripting System)](https://github.com/UE4SS-RE/RE-UE4SS/releases) 的最新发行版（x64），并安装到游戏可执行文件所在的目录。
   * 安装路径：`<游戏安装路径>\Exit8\Binaries\Win64\`
   * （`UE4SS.dll`、`dwmapi.dll` 或 `dxgi.dll`、`Mods` 文件夹等必须位于此处）

### 2. 放置模组文件
将本仓库中的 `Exit8_MasterMod` 文件夹整个复制到游戏的 UE4SS 模组路径中。

```plaintext
<游戏安装路径>\Exit8\Binaries\Win64\ue4ss\Mods\Exit8_MasterMod\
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

### 3. 启用模组 (mods.txt)
打开 `<游戏安装路径>\Exit8\Binaries\Win64\ue4ss\Mods\mods.txt` 文件，添加或确认以下这一行：

```ini
Exit8_MasterMod : 1
```

---

## ⚙️ 详细环境设置 (`config.lua`)

用文本编辑器打开 `Exit8_MasterMod/Scripts/config.lua` 文件，即可自由调整选项。

```lua
local Config = {
    -- [功能 1] 游戏启动时是否完全重置存档/解锁（true：恢复为干净的新游戏状态）
    AutoReset = true,

    -- [功能 2] 游戏一开始是否从第一个通道起就直接作为 8号出口开始
    AutoExit8OnStart = false,

    -- [功能 3] 是否在 8号出口完全屏蔽异常现象（异变）
    DisableAnomaliesAtExit8 = true,

    -- [功能 4] 屏幕左上角的异常现象 HUD
    ShowAnomalyHUD = true,
    HUD_Language = "KR",           -- "KR"：韩语，"EN"：英语
    HUD_PositionX = 25,            -- 以屏幕左上角为基准的位置
    HUD_PositionY = 25,
    HUD_TitleFontSize = 20,
    HUD_AdviceFontSize = 15,
    -- 自动选择韩文字体的关键词（在游戏已加载的字体名称中按从前到后的顺序查找）
    HUD_FontHints = { "Korean", "KR", "Noto", "CJK", "Nanum", "Gothic", "SourceHan" },

    -- [快捷键设置]（UE4SS Key enum 名称）
    Key_Exit8 = "F8",
    Key_Exit8_Alt = "EIGHT",       -- 也支持键盘数字 8 键
    Key_ManualReset = "F7",        -- 手动重置存档键
    Key_ToggleHUD = "F9",          -- HUD 开/关

    -- [标识牌保护] 是否启用防止通道标识牌消失的守护功能
    ProtectCorridorSign = true,

    -- 守护功能/HUD 的刷新周期（毫秒）
    TickIntervalMs = 150,

    -- 是否在 UE4SS 控制台输出详细调试日志
    DebugLogging = true
}

return Config
```

---

## 🔍 技术分析与问题解决记录 (Technical Insights)

### Q. 为什么现有模组必须按 0 → 2 → 4 → 6 → 8 连按 4 次？
1. 由于无限循环的通道结构，虚幻关卡中 **始终存在 2 个通道 Actor（`Path[1]`、`Path[2]`）**。
2. 现有作弊为了更新标识牌编号而调用的蓝图函数 `path:NextPathNumber()` 并不是强制设置编号的函数，而是 **“将通道编号 +1 递增到下一个”** 的内部计数器函数。
3. 由于代码用循环（`for ipairs(allPaths)`）遍历 2 个通道 Actor，并对每个各调用 1 次 `NextPathNumber()`，**每按一次编号就增加 +2（0 → 2 → 4 → 6 → 8）**，因此逃脱前恰好需要 4 次按键输入。
4. **解决方法**：移除逐步累加式的 `NextPathNumber()` 调用，改为以幂等直接赋值（Idempotent Direct Assign）的方式，将通道编号变量（`path.Number = 8`）、标识牌 UI 文本控件（`SetNumberText(8)`）和地面出口 Actor（`BP_Exit`）一并同步，从而实现只需输入 1 次即可立即逃脱。

### Q. 为什么 v2.4 中 HUD 没有显示在屏幕上？
1. v2.4 使用 `AHUD:ReceiveDrawHUD` Hook（画布绘制）和 `KismetSystemLibrary:PrintString`（屏幕调试字符串）两种方式绘制 HUD。
2. 本游戏是 **Shipping 构建**（UE4SS 日志：`Build configuration: shipping`），因此 `PrintString` 的屏幕输出代码在引擎中被整体排除在编译之外。
3. `ReceiveDrawHUD` 是 BlueprintImplementableEvent，但游戏模式（`GM_Exit8_C`）使用的 HUD 是默认的 `AHUD`，没有 BP 实现。对于没有脚本的事件，`ProcessEvent` 会直接返回，因此 Hook 一次也不会被调用。
4. **解决方法**：在运行时直接将 HUD 创建为 UMG 控件，并用 `AddToViewport` 添加到视口（`Scripts/exit8/hud.lua`）。

---

## 📂 项目结构

```
the-exit-8-mods-test/
├── .gitignore
├── README.md                      # 仓库综合说明（本文件）
└── Exit8_MasterMod/               # 用于 UE4SS 的模组包
    ├── enabled.txt                # UE4SS 模组启用标志
    ├── README.md                  # 模组开发与补丁说明
    └── Scripts/
        ├── config.lua             # 模组详细设置文件
        ├── main.lua               # 入口：加载设置，连接快捷键/Hook/Tick 循环 (v2.5)
        └── exit8/
            ├── util.lua           # 日志，安全的属性/函数访问
            ├── game.lua           # 存档重置、应用 8号出口、标识牌保护、读取通道状态
            ├── anomaly_db.lua     # 异变类 → 韩文/英文名称映射
            ├── tracker.lua        # 异变检测 → HUD 文本/颜色
            └── hud.lua            # UMG 叠加控件
```

---

## 📜 许可与注意事项

* 本项目为个人模组研究与测试目的而制作。
* 游戏原作的版权归原作者 **KOTAKE CREATE** 所有。
