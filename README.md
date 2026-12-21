# TikTok LIVE Studio Toolkit (v2.0.2)

PowerShell toolkit for TikTok LIVE Studio on Windows. Lets you toggle fixes for the 60-second gamefreeze, `AISDK_Server.exe` GPU spikes and crashes, auto-updates, the Windows 11 blank-screen bug, and back up your scenes.

![Before vs After Frametime](assets/before_after_frametime.png)

## Quick Start

1. Close TikTok LIVE Studio completely (tray icon -> **Quit**).
2. Download the latest **Release** (or `Code -> Download ZIP`) and extract it.
3. Double-click **`RUN_TOOLKIT.bat`** and press the key you want (`[1]` for just the 60s freeze fix, or `[A]` for all 3 fixes).

If TTLS is in `Program Files` (or you want to run `[4]`), right-click `RUN_TOOLKIT.bat` -> **Run as administrator**.

> If Windows SmartScreen pops up on unsigned scripts, click **More info -> Run anyway** (or run `Unblock-File .\RUN_TOOLKIT.bat, .\ttls-toolkit.ps1` in PowerShell).

## Menu

| Key | Option | What it does |
| :---: | --- | --- |
| `[1]` | 60s Freeze Fix | Changes TTLS's 60-second monitor poll to 6 hours. Doesn't disable any features. |
| `[2]` | Disable AISDK  | Stops `AISDK_Server.exe` from launching/respawning, spiking GPU usage, or causing AISDK `0xc0000142` popups. |
| `[3]` | Block Auto-Updates | Stops forced startup updates and 5-minute background checks so patches aren't wiped on launch. Resets any pre-staged `need_update` flag in `launcher_config.json`. |
| `[A]` | Apply All 3 | Turns `[1]`, `[2]`, and `[3]` on together. |
| `[R]` | Undo All | Restores the original `main-bundle.js` from backup. |
| `[4]` | Fix Blank/White Screen | Repairs the Windows 11 `.json` registry entry (`application/json`). Saves a `.reg` backup first. |
| `[5]` | Backup Scenes | Saves `services.json` and `localStore.json` (leaves `login.json` alone). |
| `[6]` | Restore Scenes | Restores the latest scene/settings backup (close TTLS first). |
| `[7]` | Status Report | Read-only check of patch status, registry, and configs. |
| `[8]` | Change Folder | Choose a different TTLS path or drag and drop the folder, `.exe`, shortcut, or `main-bundle.js`. |

### What `[2]` turns off vs. keeps

Normal streaming and webcam filters don't depend on `AISDK_Server.exe`.

| Turned off (local AISDK features) | Still works |
| --- | --- |
| Local Auto-Bleep / profanity mute | Going LIVE, NVENC/H264/H265 & RTMP streaming |
| Local AI/OCR auto-highlights | Webcam beauty/AR filters & virtual background |
| Hand & body gesture triggers | Manual Instant Replay & server-side LIVE Highlights |
| Local VAD, Language ID, singing/emotion detection | Mic noise suppression, echo cancellation & AGC |
| Local Co-Host recommender & AISDK face helper | Cloud Bleep (when active), capture sources, chat & alerts |

## Notes & FAQ

- **Undo / updates:** A backup (`main-bundle.js.bak`) is saved before any edit, so `[R]` puts everything back. With `[3]` on, TTLS won't auto-update. If TikTok ever requires a newer version to Go LIVE (`status_code 4014257`) or use specific gifts/matches (`version_too_low`), turn `[3]` off (or press `[R]`), let TTLS update, and re-run the toolkit.
- **Not every PC hits the freeze:** The 60-second poll runs in every install, but whether you feel a 50-80 ms stutter depends on your GPU, drivers, and monitor setup. If TTLS already runs fine for you, skip this.
- **`0xc0000142` errors:** `[2]` stops these when `AISDK_Server.exe` is the process crashing. If another binary like `MediaSDK_Server.exe` is crashing, that's usually a VC++ runtime, GPU driver, or overlay/antivirus issue.
- **"Files may have been lost - Try reinstalling":** Can show up after any TTLS crash (even unpatched) because of a one-time `.flag` file in `%TEMP%\TikTok LIVE Studio\`. Don't reinstall; just close the popup and reopen TTLS (or press `[R]`).
- **Extra GPU tip:** Click **Turn Off LIVE Preview** on the bottom bar of TTLS while gaming. In testing, that cut `MsRenderPresentLatency` P99 from `0.56 ms` to `0.21 ms` (same as minimized at `0.22 ms`).

<details>
<summary>Benchmark data (PresentMon A / B / E)</summary>

Intel PresentMon 2.6.1, 180s continuous gameplay per run (`t >= 4.0 s`), Ryzen 7 5700X, RTX 5070 12GB, 32 GB RAM, Windows 10 22H2, 165 Hz + 60 Hz, osu! Stable (OpenGL, `Hardware: Legacy Flip`):

| Metric (180s, `t >= 4.0 s`) | A: Baseline (no TTLS) | B: Stock TTLS (idle preview)\* | E: Patched TTLS (LIVE 1080p60 H265)\*\* |
| --- | ---: | ---: | ---: |
| Dropped frames | 0 | 0 | 0 |
| Avg / Median frametime | 0.365 / 0.322 ms (~2742 FPS) | 0.428 / 0.388 ms (~2334 FPS) | 0.495 / 0.430 ms (~2019 FPS) |
| Worst freeze (`MsBetweenDisplayChange`) | 3.63 ms | 62.90 ms | 17.13 ms |
| Freezes > 18 ms | 0 | 3 (every 60.00 s) | 0 |
| Freezes > 50 ms | 0 | 3 | 0 |
| `MediaSDK_Server.exe` `OnFrameEnd > 50ms` | N/A | 3 | 0 |
| GPU queue stalls (`> 2 ms`) | 0 | 84 (max 13.38 ms) | 19 (max 6.60 ms) |

\* Run B had TTLS open with default preview and a 30 FPS camera source loaded (explains the smaller ~30 Hz spikes). The three 60.00 s / ~63 ms freezes came from the `ls_config.GetMonitorInfos` timer and also happened minimized with no capture sources.

\*\* Run E was a real 1080p60, 5500 kbps NVENC H265 stream with game capture, webcam, overlay, Discord in background, main window minimized, and floating chat on the 2nd monitor.

</details>

<details>
<summary>How it works</summary>

Patches live inside `<version>\resources\app\electron\main-bundle.js`. Targets are matched dynamically by stable strings (no hardcoded minified names) and require an exact single match (`count == 1`) before writing.

- **`[1]` 60s freeze:** Finds the `setInterval` calling `ls_config.GetMonitorInfos` (`1e3 * 60`) and bumps it to `216e5` (6 hours).
  ```js
  // Example from v1.41.2 (names vary per build):
  function sGn() {
    cxe(), $Z(), uvt = setInterval(() => { cxe(), $Z() }, 1e3 * 60);
  }
  ```
- **`[2]` AISDK:** Uses TTLS's own macOS `< 13.4` no-op stub for `AISDK_Client.node` (`AI_API_IsServerAlive` / `AI_API_Initialize`) to short-circuit initialization with `/*TTLS_FIX_AISDK_OFF*/`, so `AISDK_Server.exe` doesn't spawn.
- **`[3]` Auto-updates:** Adds `/*TTLS_FIX_NO_UPDATE*/return!1;` at the start of `UpdateService.checkUpdate()` (covers both `--front-update` and `--back-update`). Cleans up legacy `/*TTLS_FIX_NO_SILENT_UPDATE*/` markers from v2.0.0/v2.0.1 and resets `"need_update": true` in `launcher_config.json` (with a `.bak`).

Writes happen via temp file replacement in UTF-8 without BOM while checking that no TTLS process is running. Tested on TTLS `v1.41.2`, `v1.42.2`, and `v1.42.4` with PowerShell 5.1 and 7+.

</details>

<details>
<summary>CLI flags (optional)</summary>

Not needed for normal use. Run via `RUN_TOOLKIT.bat <flags>` or `powershell -NoProfile -ExecutionPolicy Bypass -File .\ttls-toolkit.ps1 <flags>`.

| Flag | Action |
| --- | --- |
| `-Check` | Read-only check of patch anchors and diagnostics |
| `-Apply` / `-All` / `-Revert` | Apply `[1]` / apply `[1]`+`[2]`+`[3]` / restore stock |
| `-DisableAISDK` / `-EnableAISDK` | Toggle `[2]` |
| `-BlockAutoUpdate` / `-AllowAutoUpdate` | Toggle `[3]` *(legacy aliases: `-BlockSilentUpdate` / `-AllowSilentUpdate`)* |
| `-DisableFreeze60s` | Turn off `[1]` only |
| `-Diagnostics` | Read-only registry and `TTStore` JSON check |
| `-FixJsonMime` | Repair `.json` registry `Content Type` (`[4]`) |
| `-BackupConfig` / `-RestoreConfig` | Backup or restore `services.json` & `localStore.json` |
| `-BundlePath "<path>"` | Custom TTLS folder, `.exe`, `.lnk`, or `main-bundle.js` |
| `-ConfigDir "<path>"` | Custom `TTStore` folder |

```powershell
.\ttls-toolkit.ps1 -All -BackupConfig
.\ttls-toolkit.ps1 -Check -Diagnostics
.\ttls-toolkit.ps1 -Apply -BundlePath "C:\Path\To\TikTok LIVE Studio"
```

</details>

## License & Note

[MIT License](LICENSE). Unofficial tool that edits TikTok LIVE Studio's local `main-bundle.js` (plus `launcher_config.json` if an update was already staged, and the `.json` registry key only if you run `[4]`). Modifying client files may violate TikTok's Terms of Service, so use at your own risk. It doesn't touch games, GPU drivers, or `login.json`, and won't fix unrelated GPU, encoder, or network drops.

If a new TTLS update breaks a patch, open an issue with your TTLS version, GPU, and Windows version.
