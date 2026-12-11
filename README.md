# jaxe+ (v1.1.0)

An enhanced, drop-in PowerShell/WinForms overhaul for the stock **jaxe** launcher (`jaxe.ps1`), leaving `jaxe.exe` and all game binaries completely untouched.

Built on **MrEikka's** stock `jaxe.ps1` launcher (100% open PowerShell script) and synchronized with upstream `v2026.12.10.2` changes.

---

## What's New in v1.1.0

* **In-Game Auto-Minimizing Mini Bar & Taskbar Icon:** When `jaxe.exe` launches, the launcher collapses into a lightweight, theme-matched Mini Bar (**Stop Game**, privacy-safe **Copy Info**, and **↗ Expand**) to free CPU and RAM while playing, applies a matching crimson/olive Play icon to the running `jaxe.exe` taskbar button, and automatically restores itself when the game exits.
* **24 Live Themes & Theme-Matched Dialogs:** Expanded from 7 to **24 themes** (`Purple`, `Red`, `Midnight`, `Santos`, `Gold`, `Synth`, `Slate`, `Vice`, `Leonida`, `Cobalt`, `Sunset`, `Obsidian`, `Crimson`, `Olive`, `Copper`, `PS5`, `Xbox`, `Steam`, `Matrix`, `Ember`, `Teal`, `Amethyst`, `Glacier`, and `Sakura`) with dynamic Xbox (`Series X`, `Series S`, `ATX PC`), PlayStation (`PS5`, `PS5 Pro`), and Valve (`Steam Deck`, `Steam Machine`) silhouettes, a **Keep Console Silhouette** toggle across all tabs, and custom theme-matched modals replacing every bright-white Windows popup (`Show-ThemedBox`).
* **13 Languages, First-Run Picker & Right-Click Translation:** Full support for **Italiano** and **Polski** (13 languages total, 1:1 with the game), a centered language picker on first launch, localized popups and built-in starter presets, plus right-click **Copy text** and **Translate in Browser** in **Mods** and **Changelog**.
* **Native Controller Support (Xbox XInput & PS4/PS5 HID/winmm):** Navigate the entire launcher with a controller (`Launcher Input` & `Launcher Prompts`), complete with dynamic button glyphs, 2×2 profile and 2×4 save-slot grid navigation, `L2/R2` top/bottom jumping, and D-Pad / `A` control over the **Sharpening** and **Exposure** sliders.
* **Unified Mods Manager & DualSense Bridge v2.0:** A dedicated **Mods** tab to install, toggle (`.asi` / `.dll` / `.luau`), edit metadata (`mods-meta.json`), live-refresh (`↻`), or remove mods, plus one-click installation and update checking for **Mrs-Brittney's DualSense Bridge** (`.zip` & `.asi`).
* **Named Presets & `JAXE1:` Share Codes:** A dedicated **Presets** tab with 3 built-in starter presets, custom named preset saving, and clipboard share codes (`JAXE1:`) that strip personal paths and language settings.
* **Profiles, Stacked Dark `? FAQ` & Performance Polish:** Added the **PS5 Pro [Experimental]** profile with an optional 16 GB VRAM / 32 GB RAM prompt in **Detect best settings for this PC**, selective `⚠` caution badges on unstable Ultra overrides, an **OptiScaler** On/Off toggle with dynamic Frame Gen filtering, **Export Save**, **Wipe All Shader Caches**, compiled C# helper DLL caching (`.\cache\JaxePlus_<sha256>.dll` with **Open Cache Folder**), hardware info caching (`hw.json`), single-instance kernel locking (`launcher.lock`), and atomic tab switching (`WM_SETREDRAW`).
* **Jaxe+ Self-Updater & Upstream Sync:** **Check for Jaxe+ Update** in **Tools** updates `jaxe.ps1` in-place from `Kk12506/jaxe-plus` (with `.bak` backup and AST syntax validation) without touching `jaxe.ini`, presets, or mods.

---

## Full Feature Breakdown

### 1. 24 Live Themes & Custom Dialogs
Switch themes instantaneously in **System > Theme** without restarting—repainting the window, sliders, cards, backgrounds, top accent bar, custom dark scrollbars, and Windows 11 title bar in a single frame:

* **Original 7:** `Purple` (sunset gold-orange & palm silhouettes), `Red` (crimson & carbon weave), `Midnight` (slate navy & electric cyan dot grid), `Santos` (graphite & emerald skyline), `Gold` (obsidian & tiled gold watermark), `Synth` (outrun plum & neon rose grid), and `Slate` (neutral studio grey).
* **17 New in v1.1.0:** `Vice` (indigo & magenta Art Déco), `Leonida` (pine teal & mint cypress), `Cobalt` (navy & royal blue HUD arcs), `Sunset` (umber & coral low sun), `Obsidian` (OLED black & gunmetal hex grid), `Crimson` (wine & ruby pinstripes), `Olive` (tactical olive & lime contour arcs), `Copper` (smoked bronze & brushed copper), `PS5` (midnight navy & PlayStation blue console silhouette), `Xbox` (carbon black & Xbox green console tower), `Steam` (Valve dark slate & Steam blue with Steam Deck / Steam Machine silhouettes), `Matrix` (OLED black & neon green hex grid), `Ember` (OLED black & blaze orange hex grid), `Teal` (deep ocean & electric aqua sonar waves), `Amethyst` (royal violet & orchid prism facets), `Glacier` (arctic slate & ice cyan frost shards), and `Sakura` (twilight plum & cherry blossom petals).
* **In-Game Overlay Sync & Console Silhouettes:** `Red`, `Santos`, `Gold`, `Obsidian`, `Crimson`, `Xbox`, `Matrix`, and `Ember` sync the in-game `F3`/`F10` overlays to dark red mode (`JAXE_THEME=red`), while all themes pass `JAXE_THEME_ACCENT` and `JAXE_THEME_BG`. Enable **Keep Console Silhouette** in **System** to keep the dynamic Xbox, PS5, or Steam silhouette visible on every tab.
* **Themed Modals (`Show-ThemedBox`):** Every confirmation, warning, info, and error popup uses a custom dark themed dialog with luminance-aware button text contrast and controller/keyboard navigation.

### 2. 13 Languages & Right-Click Translation
* **Supported Languages (1:1 with the game):** `English`, `Español (Spanish)`, `Português (Portuguese)`, `Français (French)`, `Русский (Russian)`, `Deutsch (German)`, `Türkçe (Turkish)`, `简体中文 (Chinese Simplified)`, `繁體中文 (Chinese Traditional)`, `한국어 (Korean)`, `日本語 (Japanese)`, `Italiano (Italian)`, and `Polski (Polish)`.
* **First-Run Picker & Live Switching:** New installs display a centered language selector on startup; switching in **System > Language** updates the entire UI and passes `JAXE_LANG` to the game immediately without restarting.
* **Context Menu:** Right-click inside **Mods** or **Changelog** to **Copy text** or **Translate in Browser**.

### 3. Profiles, Presets & Live Profile Defaults
* **Hardware-Aware Auto-Detection:** **Detect best settings for this PC** evaluates your GPU, VRAM, system RAM, CPU threads, and monitor resolution (cached in `hw.json` for instant startups):
  * **Low end — Series S:** Automatically chosen for laptop GPUs, `< 12 GB` VRAM, or `< 24 GB` RAM (`1080p`, `FSR Performance`, `60 fps`—or `40 fps` cap on `< 12`-thread CPUs).
  * **High end — Series X / PS5:** Stable default for `12 GB+` VRAM and `24 GB+` RAM (`1080p`, `FSR Quality`, `60 fps`, full detail & standard ray tracing).
  * **High end — PS5 Pro [Experimental]:** Offered via an optional prompt when `16 GB+` VRAM and `32 GB+` RAM are detected; enables boosted ray tracing (`rt_directional_shadows = high`, `rt_dynamic_shadows = on`, `global_illumination_quality = high`).
  * **⚠ Ultra — Maxed PC [Experimental]:** Manual-only profile (`1440p`, `FSR Ultra Quality`, maxed detail) marked with selective `⚠` caution indicators until Ultra stability is improved upstream (optional `⚠ Ultra PC` pill toggle available in **System**).
* **Live `Profile` Values:** Settings set to `Profile` display their resolved active value directly in the pill (`Profile (value)`) and at the top of the help bar.
* **Presets Tab & `JAXE1:` Share Codes:** Save your Graphics, Detail, and System setup as named presets, apply 3 built-in presets (*40-60+ FPS Target*, *Responsive Native*, *Photo Mode / Showcase Max RT*), or share/import compact `JAXE1:` codes.
* **4 Persistent Profile Slots:** Quick **Load** / **Save** slots (`Slot 1`–`Slot 4` stored in `profiles.json`) with folder/floppy icons on the **Play** tab.

### 4. Dedicated Mods Manager & DualSense Bridge
* **Mods Tab:** Manage `.asi` / `.dll` mods in `mods\` and VSL `.luau` scripts in `scripts\` (filtering out bundled stock VISE scripts). Toggle individual mods On/Off (`.disabled`), edit custom creator/description metadata (`mods-meta.json`), install `.asi` or `.zip` archives with one click, live-refresh with `↻`, or delete files.
* **DualSense Bridge Integration:** Toggle or install **Mrs-Brittney's DualSense Bridge** (`System > DualSense Bridge` or `Tools > Get DualSense Bridge`) for PS5 adaptive triggers, haptics, and lightbar sync over USB and Bluetooth, including one-click GitHub release update checks.
* **OptiScaler Toggle:** Toggle **OptiScaler** On/Off cleanly (`winmm.dll` / `OptiScaler.dll` renamed to `.disabled` without touching `OptiScaler.ini`), dynamically hiding `(OptiScaler)` Frame Gen modes and switching `XeSS 2x (Unstable)` back to standard `XeSS 2x` when disabled.

### 5. Native Controller Navigation & Keyboard Shortcuts
Configure **Launcher Input** (`Controller + Keyboard`, `Keyboard Only`, `Controller Only`, `Disabled`) and **Launcher Prompts** (`Auto`, `Keyboard`, `Xbox`, `PlayStation`) in **System**.

| Input / Action | Controller (Xbox / PlayStation) | Keyboard |
| :--- | :--- | :--- |
| **Navigate / Focus Sidebar** | `D-Pad` / `Left Stick` | `Arrow Keys` / `Tab` |
| **Select / Activate** | `A` / `Cross` | `Enter` / `Space` |
| **Back / Close / Clear Search** | `B` / `Circle` | `Esc` |
| **Switch Tabs** | `LB` / `RB` or `L1` / `R1` | `1`–`9` (or `NumPad 1`–`9`), `Ctrl+Tab` |
| **Launch Game (`PLAY - F5`)** | `Start` / `Options` | `F5` or `Ctrl+Enter` |
| **Global Search** | `Y` / `Triangle` | `Ctrl+F` |
| **Scroll Active Page** | `Right Stick Up/Down` | `Mouse Wheel` |
| **Scroll Top / Bottom** | `L2` / `R2` (`LT` / `RT`) | `Home` / `End` / `PgUp` / `PgDn` |
| **Adjust Sliders** | `D-Pad Left/Right` or `A` | `Left` / `Right` Arrows |

* **Controller Edit Mode:** Browsing with `D-Pad` or `Left Stick` never changes a setting accidentally—press `A` / `Cross` on a drop-down, pill group, or slider to lock into **Edit Mode** (highlighted with an amber frame and live footer prompts), and press `B` / `Circle` to exit.


### 6. Tools, Caching & Quality-of-Life

* **Built-In `? FAQ` & Reference Guides:**
    * **`? FAQ`:** 18-card stacked dark modal (localized across all 13 languages) covering stutter/hitching fixes (`OptiScaler: Off`), XeFG vs. FSR FG vs. 2× ANR frame pacing/VRAM trade-offs, Upscale Quality render ratios, Console Profile selection, PS5 DualSense HID troubleshooting, shader freeze/thread tuning (`amdxc64.dll`), 32 GB Windows pagefile setup for 16 GB RAM, AMD `device removed` (`0x887A0005` / `0x887A0006`) & visual artifact switches (`JAXE_BARRIER_DEDUP=0`, `JAXE_ALIAS_SHARE=0`, `JAXE_LEAVE_OUT=11276d0c8bbe180a`, `JAXE_EVEN_PACING=0`), and controller/in-game hotkeys.
  * **`? Controls`:** Theme-matched keyboard, mouse, jaxe key, and launcher hotkey reference with a one-click button to open `bin\bindings.ini`.
  * **`⚙ Switches`:** Live `JAXE_*` environment switch reference showing stock defaults, your active next-launch values, GPU-specific highlights for your hardware, and one-click insertion into **Advanced switches**.
* **Save Management & Backups:**
  * **Rolling Auto-Backups:** Automatically copies `data\<title id>\saves` to `data\<title id>\auto-backups\` before every launch, retaining the 3 most recent snapshots.
  * **Export & Import Tools:** **Export Save** packages `SARC0000~...`, `Player~...`, and `storage` into a clean `.zip` archive; **Import Save**, **Import Save Folder**, and **Load Save Preset** restore or load starter saves while backing up your existing save first.
* **Shader Cache & On-Demand Runtimes:**
  * **Shader Maintenance:** **Fix Shaders** (safe side-move reset), **Compile Shaders** (full multi-core ahead-of-time compilation with console progress), **Shader Cache Folder** relocation across drives, and **Wipe All Shader Caches** (double-confirmed last-resort cleanup of active and `cache-old-*` folders).
  * **On-Demand Downloads:** One-click installers in **Tools** for **Intel XeSS**, **Apex Neural Rendering FG (`V.B20`)**, **DualSense Bridge**, **VISE** (`F4`/`Insert` mod menu & Luau script runner), **sixm** multiplayer (`F7`/`F8`), and **VI-Ultrawide**, plus a quick launcher for **AMD Fluid Motion Frames** (Adrenalin).
* **Instant Startup Caching & Single-Instance Protection:**
  * **Compiled C# Helper Cache:** Native Win32/DWM/UxTheme/XInput/HID interop classes compile once into `.\cache\JaxePlus_<sha256>.dll` (with automatic stale-hash sweeping and a **Open Cache Folder** shortcut), eliminating `csc.exe` startup overhead on subsequent runs.
  * **Hardware Cache (`hw.json`):** Caches GPU, VRAM, RAM, and CPU thread detection in `.\cache\hw.json` so launches skip WMI/CIM queries unless hardware changes or you run **Detect best settings for this PC**.
    * **Atomic UI & Tab Caching:** Caches built tab pages in memory, uses `WM_SETREDRAW` for flicker-free tab switching, pre-renders console silhouettes (`DecorBmpCache`), keeps the main window locked in foreground Z-order during rapid theme switching, and enforces an OS kernel single-instance lock (`.\cache\launcher.lock`) so double- or spam-clicking `jaxe.ico` never spawns duplicate launcher windows.
* **Headless Console & Dual Updaters:**
  * **Hide Console Window:** Runs PowerShell headless via `conhost.exe --headless` while browsing the launcher and automatically restores the console window during gameplay or shader compilation.
  * **Jaxe+ Self-Updater & Upstream Sync:** **Check for Jaxe+ Update** pulls the latest `jaxe.ps1` directly from `Kk12506/jaxe-plus`, validates PowerShell AST syntax before applying, backs up the previous script to `jaxe.ps1.bak`, and preserves `jaxe.ini`, presets, and mods—alongside **Check Updates** for upstream `JaxeMaster/Jaxe` / `MrEikka/jaxe` releases.

---

## Installation

1. Download the latest **`jaxe.ps1`** from the [Releases](https://github.com/Kk12506/jaxe-plus/releases) page.
2. Back up your stock `jaxe.ps1` (for example, rename it to `jaxe.ps1.bak`).
3. Place the downloaded **`jaxe.ps1`** into your `jaxe` root folder.
4. Run **`jaxe Launcher.cmd`** — your existing `jaxe.ini`, saves, and shader cache carry over automatically. *(Note: Official upstream updates overwrite `jaxe.ps1`, so use **Check for Jaxe+ Update** in Tools or keep a backup handy.)*

---

## Release & Credits

* **jaxe+ Version:** `v1.1.0`
* **Upstream Base:** Built on **MrEikka's** stock `jaxe.ps1` (`v2026.12.09.2` / `v2026.12.10.2` upstream sync).
* **Integrated Community Tools:** Supports **VISE** (`letilav0/VISE`), **sixm** (`traidy2222/sixm`), **OptiScaler**, **VI-Ultrawide** (`outcome/VI-Ultrawide`), **Intel XeSS**, **Apex Neural Rendering FG**, and **DualSense Bridge** (`Mrs-Brittney/dualsense-bridge-jaxe`).
