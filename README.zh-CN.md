<div align="center">

<a href="https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="漫威争锋（Marvel Rivals）FPS 提升工具：优化设置后，团战平均帧数从 118 提高到 162">
</a>

<h1>Marvel Rivals FPS Booster — 免费的漫威争锋（Marvel Rivals）FPS 提升与设置优化工具</h1>

<p>
<b>FPS Booster for Marvel Rivals</b> 是一款适用于 Windows 10 和 11 的免费开源<b>漫威争锋（Marvel Rivals）FPS 提升工具</b>和设置优化器，能为你的电脑找出<b>漫威争锋最佳设置</b>，解决<b>更新补丁后的卡顿</b>，减少<b>团战掉帧</b>。<br>
它只修改游戏自身的设置文件和 Windows 选项，修改前会先完整备份，并支持一键恢复。
</p>

<p>
<a href="https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases"><img src="https://img.shields.io/github/downloads/AtomWorker30/marvel-rivals-fps-booster/total?style=flat-square&labelColor=16141a&color=28242e&label=downloads" alt="总下载量"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-28242e?style=flat-square&labelColor=16141a" alt="MIT 许可证"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-28242e?style=flat-square&labelColor=16141a" alt="Windows 10 和 Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <b>简体中文</b> · <a href="README.th.md">ไทย</a> &nbsp;·&nbsp;
<a href="https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases/latest">版本发布</a> ·
<a href="#features">功能</a> ·
<a href="#download-and-install">安装</a> ·
<a href="#how-it-compares-to-guides-razer-cortex-and-hone">对比</a> ·
<a href="#anti-cheat-and-safety">反作弊</a> ·
<a href="#faq">常见问题</a>
</p>

<img src="assets/gifs/marvel-rivals-fps-boost-demo.gif" width="92%" alt="漫威争锋（Marvel Rivals）FPS 提升演示：点击 Optimize 应用 18 项设置，团战平均帧数从 118 提高到 162">

</div>

---

<a id="at-a-glance"></a>
## 一览

| | |
|---|---|
| **这是什么** | 专为漫威争锋（Marvel Rivals）打造的 FPS 提升与设置优化工具 |
| **价格** | 免费。没有付费版，没有广告，无需注册账号 |
| **许可证** | MIT，开源 |
| **平台** | Windows 10 22H2 和 Windows 11，x64；支持 NVIDIA（DLSS + Reflex）、AMD（FSR）或 Intel（XeSS）显卡 |
| **数据** | 不收集遥测数据，无需账号 |
| **主要功能** | 一键 Optimize（18 项改动）、在你的电脑上实测 DLSS / FSR / XeSS / 原生分辨率、补丁后重建着色器缓存、暂停后台程序、PresentMon 帧数测试、一键恢复 |
| **会改什么 / 绝不碰什么** | 修改 `GameUserSettings.ini`、启动选项以及 Windows / 显卡驱动选项（游戏模式、GPU 计划、电源计划、单应用优先级、着色器缓存大小）。绝不注入任何东西、不读取游戏内存、不改动其他游戏文件 |
| **反作弊** | 不触碰游戏进程；每一项改动你都可以手动完成。任何第三方工具都无法代表发行商或其反作弊系统做出任何承诺 |
| **可替代** | YouTube / Reddit 上的手动优化教程、Razer Cortex、Hone |

<a id="contents"></a>
## 目录

- [它能做什么](#what-it-does)
- [功能](#features)
- [下载与安装](#download-and-install)
- [快速上手](#quick-start)
- [与教程、Razer Cortex 和 Hone 的对比](#how-it-compares-to-guides-razer-cortex-and-hone)
- [使用场景](#use-cases)
- [反作弊与安全](#anti-cheat-and-safety)
- [备份与恢复](#backup-and-restore)
- [常见问题](#faq)
- [路线图](#roadmap)
- [技术栈](#built-with)
- [参与贡献](#contributing)
- [许可证与免责声明](#license-and-disclaimer)

<a id="what-it-does"></a>
## 它能做什么

漫威争锋（Marvel Rivals）的团战非常吃配置：六名英雄的技能、大招和粒子特效同时出现在屏幕上。大多数玩家就是在这时掉帧，补丁后的卡顿也在这时最要命。

FPS Booster for Marvel Rivals 主要做四件事：

1. **找出团战中最耗性能、收益却最低的设置**——阴影、全局光照、反射、雾效、后期处理——同时保留有助于看清战场的设置。
2. **在你的电脑上实测 DLSS、FSR、XeSS 和原生分辨率**，让你根据自己的实测数据选择超分辨率技术，而不是参考别人硬件上录的视频。
3. **补丁后重建着色器缓存**，这是更新后前几局卡顿的主要原因。
4. **释放 CPU 时间**：游戏时暂停后台程序，并通过 Windows 设置游戏的进程优先级。

每一项改动都会列出来，事先备份，并可一键撤销。

测试电脑上的结果（RTX 4060 Ti、i5-13400F、2560 × 1440、165 Hz 显示器）：

| 场景 | 优化前 | 优化后 |
|---|---:|---:|
| 出生点 | 141 FPS | **192 FPS** |
| 团战（平均） | 118 FPS | **162 FPS**（+44） |
| 大招齐放 | 91 FPS | **137 FPS** |
| 团战 1% low | 61 FPS | **103 FPS** |
| 补丁后第一场团战中的卡顿尖峰 | 47 | **17**（−64%） |

你的数据会有所不同。GPU 瓶颈的电脑从超分辨率和阴影设置中收益最大；CPU 瓶颈的电脑从 CPU 和着色器缓存相关步骤中收益最大。

<a id="features"></a>
## 功能

<table>
<tr>
<td width="50%" valign="top">

### 一键优化，前后对比一目了然
**Optimize**（优化）界面会显示团战、出生点、大招齐放时的平均帧数以及 1% low，并给出优化前后的对比。它总共修改 18 项设置——11 项在 `GameUserSettings.ini` 中，7 项在 Windows 和显卡驱动中——并在你应用之前逐项列出。阴影、全局光照和反射是团战中最耗性能的设置；NVIDIA Reflex 会设为 On + Boost，以降低输入延迟。

</td>
<td width="50%"><img src="assets/screenshots/marvel-rivals-fps-boost-optimize.png" alt="漫威争锋（Marvel Rivals）FPS 提升工具 Optimize 界面：团战帧数 118 到 162，1% low 61 到 103，超分辨率和阴影设置"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/marvel-rivals-dlss-fsr-xess-upscaling.png" alt="漫威争锋（Marvel Rivals）DLSS、FSR、XeSS 与原生分辨率对比：1440p 下的平均帧数、1% low 和输入延迟"></td>
<td width="50%" valign="top">

### DLSS、FSR、XeSS 对比，在你的电脑上实测
**Upscaling**（超分辨率）界面并排比较 DLSS Quality、FSR Quality、XeSS Quality 和原生 TAA：渲染分辨率、团战平均帧数、1% low 和输入延迟。测试电脑 1440p 下：DLSS Quality 162 FPS，FSR Quality 158，XeSS Quality 153，原生 124。

**帧生成**也有一条如实的说明：它显示 252 FPS，但增加了约 9 ms 的输入延迟。在已经跑到 162 FPS 的 165 Hz 显示器上，本应用会保持关闭。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 漫威争锋（Marvel Rivals）补丁后卡顿修复
游戏更新后，旧的着色器不再匹配，新的着色器编译时，最初几场团战就会卡顿。**Stutter**（卡顿）界面会清除过期的 DirectX 和驱动着色器缓存，把驱动着色器缓存提高到 10 GB，并引导你在主菜单中完成 3 分钟的预热。它监视缓存文件夹（不触碰游戏），完成后会提醒你。

测试电脑上：第一场团战中超过 25 ms 的帧时间尖峰从 47 次降到 17 次。

</td>
<td width="50%"><img src="assets/screenshots/marvel-rivals-stutter-fix-shader-cache.png" alt="漫威争锋（Marvel Rivals）卡顿修复：重建着色器缓存前后的帧时间尖峰，从 47 降到 17"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/marvel-rivals-high-cpu-usage-fix.png" alt="漫威争锋（Marvel Rivals）CPU 占用高修复：暂停后台程序、游戏优先级、保持性能核心唤醒"></td>
<td width="50%" valign="top">

### CPU 占用高与后台程序
**CPU** 界面会显示你玩游戏时还有哪些程序在占用处理器——浏览器标签页、云同步、RGB 灯效软件、其他启动器、搜索索引——并按你的选择将其暂停，直到游戏关闭。它还会通过 Windows 的单应用设置把游戏优先级设为 Above normal（高于正常），在 Intel 混合架构 CPU（P 核和 E 核）上保持性能核心唤醒，并开启游戏模式和硬件加速 GPU 计划。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 内置帧数测试
点击 **Start capture**（开始录制，或在游戏中按 F10），打一场团战，应用就会通过 Windows 事件跟踪（PresentMon）记录帧时间。你会得到平均帧数、1% low、帧时间和卡顿尖峰，以及与上一次测试对比的图表。不会附加到游戏上。

</td>
<td width="50%"><img src="assets/gifs/marvel-rivals-fps-benchmark.gif" alt="漫威争锋（Marvel Rivals）帧数测试：录制 90 秒团战，平均 162 FPS，1% low 103"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/marvel-rivals-restore-settings.gif" alt="恢复漫威争锋（Marvel Rivals）设置：一键把全部 18 项改动恢复为原始值"></td>
<td width="50%" valign="top">

### 备份与一键恢复
在第一次改动之前，应用会复制 `GameUserSettings.ini`，并记录它要改动的每个 Windows 选项的原始值。**Restore**（恢复）界面列出全部 18 项改动及其原始值和当前值，一键即可全部还原。详见[备份与恢复](#backup-and-restore)。

</td>
</tr>
</table>

<a id="download-and-install"></a>
## 下载与安装

| 安装包 | 链接 |
|---|---|
| 安装程序（Windows 10 / 11，x64） | [FPS-Booster-Marvel-Rivals-Setup-1.0.0-x64.exe](https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases/latest) |
| 便携版 `.zip`（免安装） | [FPS-Booster-Marvel-Rivals-1.0.0-portable-x64.zip](https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases/latest) |
| winget | `winget install AtomWorker30.MarvelRivalsFPSBooster` |
| Scoop | `scoop bucket add extras && scoop install marvel-rivals-fps-booster` |

**系统要求：** Windows 10 22H2 或 Windows 11，x64。游戏支持的任意显卡：NVIDIA（DLSS + Reflex）、AMD（FSR）或 Intel（XeSS）。约 60 MB 磁盘空间。无需账号。

> 请只从 [GitHub Releases](https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases) 下载。每个版本都经过签名，并附带 SHA-256 校验值。

<a id="quick-start"></a>
## 快速上手

1. **关闭游戏**，打开 FPS Booster for Marvel Rivals。它会自动找到 `GameUserSettings.ini`。
2. 可选：先**跑一次帧数测试**（Benchmark → Start capture，然后打一场团战），留下你自己的“优化前”数据。
3. 点击 **Optimize**。应用会先备份，再应用改动，并显示改了什么。启动游戏，开玩，对比效果。

如果游戏更新重置了你的设置，或者又出现了新的卡顿，打开 **Stutter** 并点击 **Rebuild shader cache**（重建着色器缓存）。

<a id="how-it-compares-to-guides-razer-cortex-and-hone"></a>
## 与教程、Razer Cortex 和 Hone 的对比

| | **FPS Booster for Marvel Rivals** | 手动教程（YouTube、Reddit） | 付费“FPS 加速”软件 | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| 价格 | **免费（MIT）** | 免费 | 付费或订阅 | 免费 | 免费，有付费版 |
| 漫威争锋游戏内设置 | 是 | 手动 | 很少 | 否 | 部分游戏 |
| 在你的电脑上实测 DLSS / FSR / XeSS | 是 | 否 | 否 | 否 | 否 |
| 补丁后重建着色器缓存 | 是 | 手动 | 很少 | 否 | 否 |
| 游戏时暂停后台程序 | 是 | 手动 | 通常有 | 是 | 是 |
| 优化前 / 后帧数测试 | 是 | 否 | 不一定 | FPS 计数器 | 未验证 |
| 列出每项改动，一键恢复 | 是 | 否 | 不一定 | 部分 | 部分 |
| 开源 | 是 | — | 否 | 否 | 否 |
| 需要账号 | 否 | 否 | 通常需要 | 部分功能需要 | 是 |

教程很适合用来了解某个设置为什么重要，但它们是在别人的电脑上做的，而且补丁一来就会过时。Razer Cortex 和 Hone 是覆盖很多游戏的通用系统工具；本应用只专注于一款游戏，做得更深入。通用的付费加速软件良莠不齐，很多会以难以撤销的方式修改 Windows 服务或注册表。

<sub>以上对比基于 v1.0.0 时的公开信息。产品会变化，欢迎指正——请[提交 issue](https://github.com/AtomWorker30/marvel-rivals-fps-booster/issues)。商标归其各自所有者所有。</sub>

<a id="use-cases"></a>
## 使用场景

### 漫威争锋（Marvel Rivals）团战掉帧
在出生点帧数正常，一到大家同时放技能就崩，这是最常见的抱怨。阴影、全局光照和特效在团战中最耗性能；本应用会优先降低这些设置，同时保留描边和画面辨识度。测试电脑：团战 118 → 162 FPS，大招齐放时 91 → 137 FPS。

### 漫威争锋（Marvel Rivals）更新后卡顿修复
如果每次补丁后前几局都会卡顿，说明着色器缓存已经过期。使用 **Stutter → Rebuild shader cache**，然后让游戏在主菜单停留约 3 分钟。开启 “Remind me after each patch”（每次补丁后提醒我），下次就会收到提示。

### 漫威争锋（Marvel Rivals）中端电脑或笔记本帧数低
在 GTX 16 系列、RTX 3050/3060、RX 6600 或笔记本显卡上，开启超分辨率并降低阴影和全局光照，通常提升最大。笔记本请插上电源，并让应用在游戏运行时切换到“高性能”电源计划。

### 漫威争锋（Marvel Rivals）144 Hz、165 Hz、240 Hz 最佳设置
本应用的目标是让团战中的帧数稳定高于你的刷新率，而不是追求出生点里的最高数字。它会读取显示器的刷新率，并告诉你什么时候值得开启帧生成（240 Hz，或帧数低于约 100 FPS 时），什么时候它只会增加输入延迟。

### 漫威争锋（Marvel Rivals）DLSS、FSR、XeSS 怎么选
NVIDIA RTX 用户通常用 DLSS Quality 画质最好。FSR 和 XeSS 在任何显卡上都能用；FSR 略快一些，XeSS 在非 Intel 显卡上运动时画面偏软。Upscaling 界面会显示你自己电脑上的数据。

### 漫威争锋（Marvel Rivals）CPU 占用高
如果 CPU 占用接近 100%，团战掉帧，而显卡却没有跑满，那就是 CPU 瓶颈。这时最有效的是暂停后台程序（测试电脑上占 12% 的 CPU）、把游戏设为 Above normal 优先级，以及保持性能核心唤醒。

<a id="anti-cheat-and-safety"></a>
## 反作弊与安全

本应用只修改三类内容：

- 游戏自身的设置文件 `%LOCALAPPDATA%\Marvel\Saved\Config\Windows\GameUserSettings.ini`——与你在游戏内菜单中能设置的数值相同；
- 游戏启动器中的启动选项；
- Windows 和显卡驱动选项（游戏模式、GPU 计划、电源计划、单应用优先级、着色器缓存大小）。

它**不会**向游戏注入任何东西，不读写游戏内存，不附加到或修改游戏进程，除设置文件外也不触碰任何游戏文件。帧数测试通过 Windows 事件跟踪读取帧时间，与 PresentMon 及其他帧时间工具使用的方法相同。

它做的每一件事，你都可以在游戏菜单、配置文件和 Windows 设置中手动完成。尽管如此，任何第三方工具都无法代表游戏发行商或其反作弊系统做出任何承诺。详见[常见问题](#faq)。

<a id="backup-and-restore"></a>
## 备份与恢复

- 在第一次改动之前，应用会把 `GameUserSettings.ini` 带时间戳复制到 `%LOCALAPPDATA%\FPSBoosterMR\backups\`，并记录它要改动的每个 Windows 选项的原始值。
- **Restore → Restore original settings**（恢复原始设置）会把全部 18 项数值还原。更早的备份（例如 “First launch”，即首次启动）仍然可用。
- 被暂停的后台程序会在游戏关闭后立即恢复运行。不会卸载或删除任何东西。
- 卸载本应用时，会先询问是否恢复所有设置。
- 如果游戏更新重置了设置文件，应用会在下次启动时发现，并提示你重新应用设置。

<a id="faq"></a>
## 常见问题

<details>
<summary><b>FPS Booster for Marvel Rivals 免费吗？</b></summary>

是的。它基于 MIT 许可证免费开源。没有付费版，没有广告，无需账号，不收集遥测数据。
</details>

<details>
<summary><b>用漫威争锋（Marvel Rivals）FPS 提升工具会被封号吗？</b></summary>

任何工具都无法代表发行商或其反作弊系统做出这种承诺，但本应用只做你手动也能做的事。它修改游戏自身的设置文件、启动选项和 Windows 选项。不触碰游戏进程——不注入、不访问内存、不修补文件。这和在游戏菜单里调设置属于同一类改动。如果你想格外谨慎，请在关闭游戏的状态下使用本应用（它本来也会要求你这样做），并在应用之前查看改动列表。
</details>

<details>
<summary><b>漫威争锋能提高多少 FPS？</b></summary>

这取决于你的电脑。在测试电脑上（RTX 4060 Ti、i5-13400F、1440p、165 Hz），团战平均帧数从 118 提高到 162，1% low 从 61 提高到 103。已经在用低画质的玩家提升会小一些；使用默认“高”画质加原生分辨率的玩家通常提升最大。用内置帧数测试在优化前后各跑一次，就能看到你自己的数据。
</details>

<details>
<summary><b>漫威争锋（Marvel Rivals）提高帧数的最佳设置是什么？</b></summary>

对大多数电脑来说：阴影低、全局光照关、反射关、特效中、后期处理低、雾效低、动态模糊关，超分辨率设为 Quality（NVIDIA RTX 用 DLSS，其他显卡用 FSR 或 XeSS），NVIDIA Reflex 设为 On + Boost，关闭垂直同步，使用全屏模式。本应用会按每台电脑选择这些设置，并显示实测效果。
</details>

<details>
<summary><b>漫威争锋用 DLSS、FSR 还是 XeSS 更好？</b></summary>

在 RTX 显卡上，DLSS Quality 通常在相同速度下最接近原生画质。FSR Quality 适用于所有显卡，帧数也接近；在细节处可能会有轻微闪烁。XeSS Quality 在 Intel Arc 上是不错的选择，在其他显卡上运动时画面略软。Upscaling 界面会在你的电脑上把它们全部实测一遍。
</details>

<details>
<summary><b>漫威争锋要不要开帧生成？</b></summary>

只有在显示器刷新率明显高于你的实际帧数时才值得开。在测试电脑上，帧生成把显示帧数从 162 提高到 252，但增加了约 9 ms 的输入延迟。在 240 Hz 显示器上，或帧数低于约 100 FPS 时，它可能值得一开；如果你用的是 144–165 Hz 显示器且帧数已经跑满，它多半只会增加延迟。
</details>

<details>
<summary><b>为什么漫威争锋每次更新后都会卡顿？</b></summary>

补丁会改动游戏的着色器。在新着色器编译并缓存好之前，游戏会在对局中边玩边编译，表现为最初几场团战的卡顿。重建缓存并在主菜单等待约 3 分钟，就能把这部分工作挪到对局之外。
</details>

<details>
<summary><b>为什么漫威争锋 CPU 占用这么高？</b></summary>

团战会产生大量游戏逻辑和绘制调用，所以游戏会占用很多 CPU 线程。后台程序、会让核心休眠（core parking）的电源计划以及默认的进程优先级，都会抢走它的 CPU 时间。CPU 界面会显示正在运行的程序，并让你在游戏时将其暂停。
</details>

<details>
<summary><b>怎样撤销所有改动？</b></summary>

打开 **Restore**，点击 **Restore original settings**。全部 18 项数值都会恢复到第一次优化之前的状态。你也可以手动把备份的 `GameUserSettings.ini` 复制回去。
</details>

<details>
<summary><b>支持 AMD 和 Intel 显卡以及笔记本吗？</b></summary>

支持。NVIDIA 专属选项（DLSS、Reflex）在其他显卡上会隐藏，改为提供 FSR 和 XeSS。笔记本也受支持；为了结果稳定，请插上电源。
</details>

<a id="roadmap"></a>
## 路线图

- [x] Optimize、Upscaling、Stutter、CPU、Benchmark 和 Restore 界面
- [x] 备份与一键恢复
- [x] 补丁检测与着色器缓存提醒
- [ ] 按地图的帧数测试预设
- [ ] 配置方案：竞技、均衡、画质
- [ ] 从帧数测试分享结果卡片
- [ ] 更多语言（参见 [CONTRIBUTING.md](CONTRIBUTING.md)）

想法和投票：[Discussions](https://github.com/AtomWorker30/marvel-rivals-fps-booster/discussions)。

<a id="built-with"></a>
## 技术栈

<p>
<img src="https://img.shields.io/badge/C%23-.NET%208-28242e?style=flat-square&labelColor=16141a&logo=dotnet&logoColor=f2eff5" alt=".NET 8">
<img src="https://img.shields.io/badge/WinUI-3-28242e?style=flat-square&labelColor=16141a&logo=windows&logoColor=f2eff5" alt="WinUI 3">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-28242e?style=flat-square&labelColor=16141a" alt="PresentMon 帧时间">
</p>

界面设计源文件位于 [`design/`](design/DESIGN.md)。本 README 中的每张截图和 GIF 都由它渲染生成。

<a id="contributing"></a>
## 参与贡献



<a href="https://github.com/AtomWorker30/marvel-rivals-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=AtomWorker30/marvel-rivals-fps-booster" alt="FPS Booster for Marvel Rivals 的贡献者"></a>

<a href="https://star-history.com/#AtomWorker30/marvel-rivals-fps-booster&Date"><img src="https://api.star-history.com/svg?repos=AtomWorker30/marvel-rivals-fps-booster&type=Date&theme=dark" alt="marvel-rivals-fps-booster 的星标历史" width="600"></a>

<a id="license-and-disclaimer"></a>
## 许可证与免责声明

基于 [MIT License](LICENSE) 发布。按“原样”提供，不附带任何担保。使用风险由你自行承担；请在应用之前查看改动列表。

---

<div align="center">

如果这个应用帮你提高了帧数，点个星标可以让更多玩家找到它。

<sub>本项目与 Marvel 或 NetEase Games（网易游戏）无关联，也未获得其认可或背书。漫威争锋（Marvel Rivals）是其各自所有者的商标。</sub>

<sub>关键词：漫威争锋 提高帧数 · 漫威争锋 FPS 优化 · 漫威争锋 卡顿 · 漫威争锋 掉帧 · 漫威争锋 帧数低 · 漫威争锋 最佳设置 · 漫威争锋 低配电脑 · 漫威争锋 DLSS FSR · 漫威争锋 CPU 占用高 · marvel rivals fps boost · marvel rivals stutter fix · marvel rivals best settings</sub>

</div>
