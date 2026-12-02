<div align="center">

<a href="https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Marvel Rivals FPS booster: average FPS in team fights goes from 118 to 162 after optimizing settings">
</a>

<h1>Marvel Rivals FPS Booster — free FPS boost &amp; settings optimizer for Marvel Rivals</h1>

<p>
<b>FPS Booster for Marvel Rivals</b> is a free, open-source <b>Marvel Rivals FPS booster</b> and settings optimizer for Windows 10 and 11 that finds the <b>best Marvel Rivals settings</b> for your PC, fixes <b>stutter after patches</b> and cuts <b>FPS drops in team fights</b>.<br>
It only changes the game's own settings file and Windows options, backs everything up first and restores it in one click.
</p>

<p>
<a href="https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases"><img src="https://img.shields.io/github/downloads/AtomWorker30/marvel-rivals-fps-booster/total?style=flat-square&labelColor=16141a&color=28242e&label=downloads" alt="Total downloads"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-28242e?style=flat-square&labelColor=16141a" alt="MIT license"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-28242e?style=flat-square&labelColor=16141a" alt="Windows 10 and Windows 11">
</p>

<p>
</p>

<p>
<b>English</b> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;·&nbsp;
<a href="https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases/latest">Releases</a> ·
<a href="#features">Features</a> ·
<a href="#download-and-install">Install</a> ·
<a href="#how-it-compares-to-guides-razer-cortex-and-hone">Comparison</a> ·
<a href="#anti-cheat-and-safety">Anti-cheat</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/marvel-rivals-fps-boost-demo.gif" width="92%" alt="Marvel Rivals FPS boost demo: clicking Optimize applies 18 settings and average FPS in team fights rises from 118 to 162">

</div>

---

## At a glance

| | |
|---|---|
| **What it is** | FPS booster and settings optimizer made only for Marvel Rivals |
| **Price** | Free. No paid tier, no ads, no account |
| **License** | MIT, open source |
| **Platforms** | Windows 10 22H2 and Windows 11, x64; NVIDIA (DLSS + Reflex), AMD (FSR) or Intel (XeSS) GPUs |
| **Data** | No telemetry, no account |
| **Main features** | One-click Optimize (18 changes), DLSS / FSR / XeSS / native measured on your PC, shader cache rebuild after patches, background app pausing, PresentMon benchmark, one-click restore |
| **What it changes / never touches** | Changes `GameUserSettings.ini`, launch options and Windows / driver options (Game Mode, GPU scheduling, power plan, per-app priority, shader cache size). Never injects anything, reads game memory or touches other game files |
| **Anti-cheat** | Nothing touches the game process; every change is one you could make by hand. No third-party tool can promise anything on behalf of the publisher or its anti-cheat |
| **Alternative to** | Manual YouTube / Reddit guides, Razer Cortex, Hone |

## Contents

- [What it does](#what-it-does)
- [Features](#features)
- [Download and install](#download-and-install)
- [Quick start](#quick-start)
- [How it compares to guides, Razer Cortex and Hone](#how-it-compares-to-guides-razer-cortex-and-hone)
- [Use cases](#use-cases)
- [Anti-cheat and safety](#anti-cheat-and-safety)
- [Backup and restore](#backup-and-restore)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [Built with](#built-with)
- [Contributing](#contributing)
- [License and disclaimer](#license-and-disclaimer)

## What it does

Marvel Rivals is heavy in team fights: six heroes' abilities, big ultimates and particle effects on screen at once. That is where most players lose FPS, and where stutter after a patch hurts most.

FPS Booster for Marvel Rivals does four things:

1. **Picks the settings that cost the most in fights and are worth the least** — shadows, global illumination, reflections, fog, post-processing — and leaves the ones that help you see.
2. **Measures DLSS, FSR, XeSS and native on your PC**, so you choose an upscaler from your own numbers instead of a video made on someone else's hardware.
3. **Rebuilds the shader cache after patches**, the main cause of stutter in the first matches after an update.
4. **Frees CPU time** by pausing background apps while you play and setting the game's priority through Windows.

Every change is listed, backed up first and can be undone in one click.

Results on the test PC (RTX 4060 Ti, i5-13400F, 2560 × 1440, 165 Hz monitor):

| Scene | Before | After |
|---|---:|---:|
| Spawn room | 141 FPS | **192 FPS** |
| Team fight (average) | 118 FPS | **162 FPS** (+44) |
| Big ultimates | 91 FPS | **137 FPS** |
| 1% low in fights | 61 FPS | **103 FPS** |
| Stutter spikes in the first fight after a patch | 47 | **17** (−64%) |

Your numbers will differ. A GPU-limited PC gains most from upscaling and shadows; a CPU-limited PC gains most from the CPU and shader-cache steps.

## Features

<table>
<tr>
<td width="50%" valign="top">

### One-click optimize with a clear before and after
The **Optimize** screen shows average FPS in team fights, the spawn room, during big ultimates and the 1% low, before and after. It changes 18 settings in total — 11 in `GameUserSettings.ini`, 7 in Windows and the graphics driver — and shows each one before you apply it. Shadows, global illumination and reflections are the biggest costs in fights; NVIDIA Reflex is set to On + Boost for lower input lag.

</td>
<td width="50%"><img src="assets/screenshots/marvel-rivals-fps-boost-optimize.png" alt="Marvel Rivals FPS booster optimize screen: team fight FPS 118 to 162, 1% low 61 to 103, upscaling and shadows settings"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/marvel-rivals-dlss-fsr-xess-upscaling.png" alt="Marvel Rivals DLSS vs FSR vs XeSS vs native comparison: average FPS, 1% low and input lag at 1440p"></td>
<td width="50%" valign="top">

### DLSS vs FSR vs XeSS, measured on your PC
The **Upscaling** screen compares DLSS Quality, FSR Quality, XeSS Quality and native TAA side by side: render resolution, average FPS in fights, 1% low and input lag. On the test PC at 1440p: DLSS Quality 162 FPS, FSR Quality 158, XeSS Quality 153, native 124.

**Frame generation** gets its own honest note: it showed 252 FPS but added about 9 ms of input lag. On a 165 Hz monitor that already sees 162 FPS, the app leaves it off.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Marvel Rivals stutter fix after patches
After a game update the old shaders no longer match and the first team fights hitch while new ones compile. The **Stutter** screen clears stale DirectX and driver shader caches, raises the driver shader cache to 10 GB and walks you through a 3-minute warm-up in the main menu. It watches the cache folder (it does not touch the game) and tells you when it is done.

On the test PC: frame-time spikes over 25 ms in the first fight dropped from 47 to 17.

</td>
<td width="50%"><img src="assets/screenshots/marvel-rivals-stutter-fix-shader-cache.png" alt="Marvel Rivals stutter fix: frame time spikes before and after rebuilding the shader cache, 47 to 17"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/marvel-rivals-high-cpu-usage-fix.png" alt="Marvel Rivals high CPU usage fix: pause background apps, game priority, keep performance cores awake"></td>
<td width="50%" valign="top">

### High CPU usage and background apps
The **CPU** screen shows what else is using your processor while you play — browser tabs, cloud sync, RGB software, other launchers, search indexing — and pauses the ones you choose until the game closes. It also sets the game's priority to Above normal through Windows' per-app setting, keeps performance cores awake on Intel hybrid CPUs (P-cores and E-cores), and turns on Game Mode and hardware-accelerated GPU scheduling.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Built-in benchmark
Press **Start capture** (or F10 in the game), play a team fight, and the app records frame times through Windows event tracing (PresentMon). You get average FPS, 1% low, frame time and stutter spikes, and a chart against your previous run. Nothing attaches to the game.

</td>
<td width="50%"><img src="assets/gifs/marvel-rivals-fps-benchmark.gif" alt="Marvel Rivals FPS benchmark: 90 second team fight capture, average 162 FPS, 1% low 103"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/marvel-rivals-restore-settings.gif" alt="Restore Marvel Rivals settings: one click returns all 18 changed settings to their original values"></td>
<td width="50%" valign="top">

### Backup and one-click restore
Before the first change the app copies `GameUserSettings.ini` and records the original value of every Windows option it touches. The **Restore** screen lists all 18 changes with the original and current value and puts everything back in one click. See [Backup and restore](#backup-and-restore).

</td>
</tr>
</table>

## Download and install

| Package | Link |
|---|---|
| Installer (Windows 10 / 11, x64) | [FPS-Booster-Marvel-Rivals-Setup-1.0.0-x64.exe](https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases/latest) |
| Portable `.zip` (no install) | [FPS-Booster-Marvel-Rivals-1.0.0-portable-x64.zip](https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases/latest) |
| winget | `winget install AtomWorker30.MarvelRivalsFPSBooster` |
| Scoop | `scoop bucket add extras && scoop install marvel-rivals-fps-booster` |

**Requirements:** Windows 10 22H2 or Windows 11, x64. Any GPU the game supports: NVIDIA (DLSS + Reflex), AMD (FSR) or Intel (XeSS). About 60 MB of disk space. No account.

> Download only from [GitHub Releases](https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases). Every release is signed and ships with SHA-256 checksums.

## Quick start

1. **Close the game** and open FPS Booster for Marvel Rivals. It finds `GameUserSettings.ini` on its own.
2. Optional: **run a benchmark** first (Benchmark → Start capture, then play one team fight) so you have your own "before".
3. Click **Optimize**. The app makes a backup, applies the changes and shows what changed. Start the game, play, compare.

If a game update reset your settings or you see new stutter, open **Stutter** and click **Rebuild shader cache**.

## How it compares to guides, Razer Cortex and Hone

| | **FPS Booster for Marvel Rivals** | Manual guides (YouTube, Reddit) | Paid "FPS booster" apps | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| Price | **Free (MIT)** | Free | Paid or subscription | Free | Free, paid tier |
| Marvel Rivals in-game settings | Yes | By hand | Rarely | No | Some games |
| DLSS / FSR / XeSS measured on your PC | Yes | No | No | No | No |
| Shader cache rebuild after patches | Yes | By hand | Rarely | No | No |
| Pauses background apps while playing | Yes | By hand | Usually | Yes | Yes |
| Before / after benchmark | Yes | No | Varies | FPS counter | Not verified |
| Lists every change, one-click restore | Yes | No | Varies | Partly | Partly |
| Open source | Yes | — | No | No | No |
| Account needed | No | No | Usually | For some features | Yes |

Guides are a good place to learn why a setting matters, but they are made on someone else's PC and go out of date after patches. Razer Cortex and Hone are broad system tools that cover many games; this app does one game in depth. Generic paid boosters vary a lot; many change Windows services or the registry in ways that are hard to undo.

<sub>Comparison based on public information as of v1.0.0. Products change; corrections are welcome — please [open an issue](https://github.com/AtomWorker30/marvel-rivals-fps-booster/issues). Trademarks belong to their owners.</sub>

## Use cases

### Marvel Rivals FPS drops in team fights
FPS that is fine in the spawn room and falls apart when everyone uses abilities at once is the most common complaint. Shadows, global illumination and effects cost the most in fights; the app lowers those first and keeps outlines and readability. Test PC: 118 → 162 FPS in fights, 91 → 137 during big ultimates.

### Marvel Rivals stutter fix after an update
If the game stutters for the first few matches after every patch, the shader cache is out of date. Use **Stutter → Rebuild shader cache** and let the game sit in the main menu for about 3 minutes. Turn on "Remind me after each patch" to get a prompt next time.

### Marvel Rivals low FPS on a mid-range PC or laptop
On GTX 16-series, RTX 3050/3060, RX 6600 or laptop GPUs, upscaling plus lower shadows and global illumination usually give the largest gain. On laptops, plug in the charger and let the app set the High performance power plan while the game runs.

### Marvel Rivals best settings for 144 Hz, 165 Hz and 240 Hz
The app aims for steady FPS above your refresh rate in fights, not the highest number in the spawn room. It reads your monitor's refresh rate and tells you when frame generation is worth turning on (240 Hz, or when you are below about 100 FPS) and when it only adds input lag.

### Marvel Rivals DLSS vs FSR vs XeSS
NVIDIA RTX owners usually get the best image from DLSS Quality. FSR and XeSS run on any GPU; FSR is slightly faster, XeSS is softer in motion on non-Intel cards. The Upscaling screen shows the numbers for your own PC.

### Marvel Rivals high CPU usage
If CPU usage sits near 100% and FPS drops in fights while your GPU is not fully used, you are CPU-limited. Pausing background apps (12% of the CPU on the test PC), setting the game to Above normal priority and keeping performance cores awake help most here.

## Anti-cheat and safety

The app changes only three kinds of things:

- the game's own settings file, `%LOCALAPPDATA%\Marvel\Saved\Config\Windows\GameUserSettings.ini` — the same values you can set in the in-game menu;
- launch options in your game launcher;
- Windows and graphics-driver options (Game Mode, GPU scheduling, power plan, per-app priority, shader cache size).

It does **not** inject anything into the game, does not read or write game memory, does not attach to or modify the game process, and does not touch game files other than the settings file. The benchmark reads frame times from Windows event tracing, the same method used by PresentMon and other frame-time tools.

Everything it does, you could do by hand in the game menu, the config file and Windows Settings. That said, no third-party tool can promise anything on behalf of the game's publisher or its anti-cheat. See the [FAQ](#faq).

## Backup and restore

- Before the first change, the app copies `GameUserSettings.ini` to `%LOCALAPPDATA%\FPSBoosterMR\backups\` with a timestamp and records the original value of every Windows option it changes.
- **Restore → Restore original settings** puts all 18 values back. Older backups (for example "First launch") stay available.
- Paused background apps resume as soon as the game closes. Nothing is uninstalled or deleted.
- Uninstalling the app offers to restore everything first.
- If a game update resets the settings file, the app notices on next launch and offers to apply your settings again.

## FAQ

<details>
<summary><b>Is FPS Booster for Marvel Rivals free?</b></summary>

Yes. It is free and open source under the MIT license. No paid tier, no ads, no account, no telemetry.
</details>

<details>
<summary><b>Can I get banned for using a Marvel Rivals FPS booster?</b></summary>

No tool can promise that on behalf of the publisher or its anti-cheat, but this app only does what you could do by hand. It edits the game's own settings file, launch options and Windows options. Nothing touches the game process — no injection, no memory access, no file patching. That is the same kind of change as picking settings in the game menu. If you want to be extra careful, use the app with the game closed (it asks you to anyway) and review the list of changes before you apply them.
</details>

<details>
<summary><b>How much FPS will I gain in Marvel Rivals?</b></summary>

It depends on your PC. On the test PC (RTX 4060 Ti, i5-13400F, 1440p, 165 Hz) average FPS in team fights went from 118 to 162 and the 1% low from 61 to 103. Players who already use low settings will see less; players on default High settings with native resolution usually see the most. Run the built-in benchmark before and after to see your own numbers.
</details>

<details>
<summary><b>What are the best Marvel Rivals settings for FPS?</b></summary>

For most PCs: shadows Low, global illumination Off, reflections Off, effects Medium, post-processing Low, fog Low, motion blur Off, an upscaler on Quality (DLSS on NVIDIA RTX, otherwise FSR or XeSS), NVIDIA Reflex On + Boost, V-Sync off and fullscreen mode. The app picks these per PC and shows the measured effect.
</details>

<details>
<summary><b>DLSS, FSR or XeSS in Marvel Rivals — which is better?</b></summary>

On RTX cards DLSS Quality usually looks closest to native at the same speed. FSR Quality works on every GPU and is close in FPS; it can shimmer a little on fine detail. XeSS Quality is a good choice on Intel Arc and slightly softer in motion on other cards. The Upscaling screen measures all of them on your PC.
</details>

<details>
<summary><b>Should I turn on frame generation in Marvel Rivals?</b></summary>

Only if your monitor refresh rate is well above your real FPS. Frame generation raised the shown FPS from 162 to 252 on the test PC but added about 9 ms of input lag. On a 240 Hz monitor or below about 100 FPS it can be worth it; on a 144–165 Hz monitor that you already reach, it mostly adds lag.
</details>

<details>
<summary><b>Why does Marvel Rivals stutter after every update?</b></summary>

Patches change the game's shaders. Until the new ones are compiled and cached, the game compiles them during play, which shows up as hitches in the first team fights. Rebuilding the cache and waiting about 3 minutes in the main menu moves that work out of your matches.
</details>

<details>
<summary><b>Why is Marvel Rivals CPU usage so high?</b></summary>

Team fights create a lot of game logic and draw calls, so the game uses many CPU threads. Background apps, a power plan that parks cores and the default process priority all take time away from it. The CPU screen shows what is running and lets you pause it while you play.
</details>

<details>
<summary><b>How do I undo all changes?</b></summary>

Open **Restore** and click **Restore original settings**. All 18 values go back to what they were before the first optimization. You can also copy the backed-up `GameUserSettings.ini` back by hand.
</details>

<details>
<summary><b>Does it work with AMD and Intel GPUs and on laptops?</b></summary>

Yes. NVIDIA-only options (DLSS, Reflex) are hidden on other GPUs; FSR and XeSS are offered instead. Laptops are supported; plug in the charger for consistent results.
</details>

## Roadmap

- [x] Optimize, Upscaling, Stutter, CPU, Benchmark and Restore screens
- [x] Backups with one-click restore
- [x] Patch detection with shader-cache reminder
- [ ] Per-map benchmark presets
- [ ] Profiles: competitive, balanced, quality
- [ ] Share a result card from the benchmark
- [ ] More languages (see [CONTRIBUTING.md](CONTRIBUTING.md))

Ideas and votes: [Discussions](https://github.com/AtomWorker30/marvel-rivals-fps-booster/discussions).

## Built with

<p>
<img src="https://img.shields.io/badge/C%23-.NET%208-28242e?style=flat-square&labelColor=16141a&logo=dotnet&logoColor=f2eff5" alt=".NET 8">
<img src="https://img.shields.io/badge/WinUI-3-28242e?style=flat-square&labelColor=16141a&logo=windows&logoColor=f2eff5" alt="WinUI 3">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-28242e?style=flat-square&labelColor=16141a" alt="PresentMon">
</p>

The UI design source lives in [`design/`](design/DESIGN.md). Every screenshot and GIF in this README is rendered from it.

## Contributing



<a href="https://github.com/AtomWorker30/marvel-rivals-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=AtomWorker30/marvel-rivals-fps-booster" alt="Contributors to FPS Booster for Marvel Rivals"></a>

<a href="https://star-history.com/#AtomWorker30/marvel-rivals-fps-booster&Date"><img src="https://api.star-history.com/svg?repos=AtomWorker30/marvel-rivals-fps-booster&type=Date&theme=dark" alt="Star history of marvel-rivals-fps-booster" width="600"></a>

## License and disclaimer

Released under the [MIT License](LICENSE). Provided as is, without warranty. You use it at your own risk; review the list of changes before applying them.

---

<div align="center">

If this app helped your FPS, a star helps other players find it.

<sub>Not affiliated with or endorsed by Marvel or NetEase Games. Marvel Rivals is a trademark of its respective owners.</sub>

<sub>Keywords: marvel rivals fps boost · marvel rivals stutter fix · marvel rivals low fps · marvel rivals best settings · marvel rivals dlss fsr · marvel rivals high cpu usage · marvel rivals fps drops</sub>

</div>

---

Reviewed with [Claude](https://claude.ai) — the AI assistant from Anthropic.
