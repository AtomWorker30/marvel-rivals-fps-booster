<div align="center">

<a href="https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Marvel Rivals FPS booster: settings optimize करने के बाद team fights में average FPS 118 से 162 हो जाता है">
</a>

<h1>Marvel Rivals FPS Booster — Marvel Rivals के लिए मुफ़्त FPS boost &amp; settings optimizer</h1>

<p>
<b>FPS Booster for Marvel Rivals</b> Windows 10 और 11 के लिए एक मुफ़्त, open-source <b>Marvel Rivals FPS booster</b> और settings optimizer है, जो आपके PC के लिए <b>Marvel Rivals की best settings</b> ढूंढता है, <b>patch के बाद आने वाला stutter</b> ठीक करता है और <b>team fights में FPS drops</b> कम करता है।<br>
यह सिर्फ़ game की अपनी settings file और Windows options बदलता है, पहले सब कुछ का backup लेता है और एक click में सब restore कर देता है।
</p>

<p>
<a href="https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases"><img src="https://img.shields.io/github/downloads/AtomWorker30/marvel-rivals-fps-booster/total?style=flat-square&labelColor=16141a&color=28242e&label=downloads" alt="कुल downloads"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-28242e?style=flat-square&labelColor=16141a" alt="MIT license"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-28242e?style=flat-square&labelColor=16141a" alt="Windows 10 और Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <b>हिन्दी</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;·&nbsp;
<a href="https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases/latest">Releases</a> ·
<a href="#features">Features</a> ·
<a href="#download-and-install">Install</a> ·
<a href="#how-it-compares-to-guides-razer-cortex-and-hone">तुलना</a> ·
<a href="#anti-cheat-and-safety">Anti-cheat</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/marvel-rivals-fps-boost-demo.gif" width="92%" alt="Marvel Rivals FPS boost demo: Optimize पर click करते ही 18 settings लागू होती हैं और team fights में average FPS 118 से 162 हो जाता है">

</div>

---

<a id="at-a-glance"></a>
## एक नज़र में

| | |
|---|---|
| **यह क्या है** | सिर्फ़ Marvel Rivals के लिए बना FPS booster और settings optimizer |
| **कीमत** | मुफ़्त। कोई paid plan नहीं, कोई ads नहीं, कोई account नहीं |
| **License** | MIT, पूरी तरह open source |
| **प्लेटफ़ॉर्म** | Windows 10 22H2 और Windows 11, x64; NVIDIA (DLSS + Reflex), AMD (FSR) या Intel (XeSS) के GPU |
| **Data** | कोई telemetry नहीं, कोई account नहीं |
| **मुख्य features** | One-click Optimize (18 बदलाव), DLSS / FSR / XeSS / native को आपके PC पर measure करना, patch के बाद shader cache rebuild, background apps को pause करना, PresentMon benchmark, one-click restore |
| **क्या बदलता है / क्या कभी नहीं छूता** | `GameUserSettings.ini`, launch options और Windows / driver options (Game Mode, GPU scheduling, power plan, per-app priority, shader cache size) बदलता है। कभी कुछ inject नहीं करता, game memory नहीं पढ़ता और game की दूसरी files को नहीं छूता |
| **Anti-cheat** | Game process को कुछ भी नहीं छूता; हर बदलाव ऐसा है जो आप खुद हाथ से कर सकते हैं। कोई भी third-party tool publisher या उसके anti-cheat की तरफ़ से किसी बात का वादा नहीं कर सकता |
| **इनका विकल्प** | YouTube / Reddit की manual guides, Razer Cortex, Hone |

<a id="contents"></a>
## विषय-सूची

- [यह क्या करता है](#what-it-does)
- [Features](#features)
- [Download और install](#download-and-install)
- [Quick start](#quick-start)
- [Guides, Razer Cortex और Hone से तुलना](#how-it-compares-to-guides-razer-cortex-and-hone)
- [Use cases](#use-cases)
- [Anti-cheat और safety](#anti-cheat-and-safety)
- [Backup और restore](#backup-and-restore)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [किससे बना है](#built-with)
- [योगदान करें](#contributing)
- [License और disclaimer](#license-and-disclaimer)

<a id="what-it-does"></a>
## यह क्या करता है

Marvel Rivals team fights में बहुत भारी हो जाता है: छह heroes की abilities, बड़े ultimates और particle effects एक साथ screen पर। ज़्यादातर players का FPS यहीं गिरता है, और patch के बाद का stutter भी यहीं सबसे ज़्यादा चुभता है।

FPS Booster for Marvel Rivals चार काम करता है:

1. **वो settings चुनता है जो fights में सबसे ज़्यादा FPS खाती हैं और सबसे कम काम की हैं** — shadows, global illumination, reflections, fog, post-processing — और उन settings को छोड़ देता है जो आपको साफ़ देखने में मदद करती हैं।
2. **DLSS, FSR, XeSS और native को आपके PC पर measure करता है**, ताकि आप किसी और के hardware पर बने video के बजाय अपने खुद के numbers देखकर upscaler चुनें।
3. **Patch के बाद shader cache rebuild करता है**, जो update के बाद पहले matches में stutter की मुख्य वजह है।
4. **CPU time खाली करता है** — खेलते समय background apps को pause करके और Windows के ज़रिए game की priority set करके।

हर बदलाव की list दिखाई जाती है, पहले उसका backup लिया जाता है और एक click में undo किया जा सकता है।

Test PC पर नतीजे (RTX 4060 Ti, i5-13400F, 2560 × 1440, 165 Hz monitor):

| Scene | पहले | बाद में |
|---|---:|---:|
| Spawn room में | 141 FPS | **192 FPS** |
| Team fight (औसत) | 118 FPS | **162 FPS** (+44) |
| बड़े ultimates | 91 FPS | **137 FPS** |
| Fights में 1% low | 61 FPS | **103 FPS** |
| Patch के बाद पहली fight में stutter spikes | 47 | **17** (−64%) |

आपके numbers अलग होंगे। GPU-limited PC को सबसे ज़्यादा फ़ायदा upscaling और shadows से मिलता है; CPU-limited PC को CPU और shader-cache वाले steps से।

<a id="features"></a>
## Features

<table>
<tr>
<td width="50%" valign="top">

### One-click optimize, साफ़ before और after के साथ
**Optimize** screen team fights, spawn room और बड़े ultimates के दौरान average FPS और 1% low दिखाती है, पहले और बाद में। यह कुल 18 settings बदलता है — 11 `GameUserSettings.ini` में, 7 Windows और graphics driver में — और लागू करने से पहले हर एक को दिखाता है। Fights में shadows, global illumination और reflections सबसे ज़्यादा FPS खाते हैं; कम input lag के लिए NVIDIA Reflex को On + Boost पर set किया जाता है।

</td>
<td width="50%"><img src="assets/screenshots/marvel-rivals-fps-boost-optimize.png" alt="Marvel Rivals FPS booster की optimize screen: team fight FPS 118 से 162, 1% low 61 से 103, upscaling और shadows settings"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/marvel-rivals-dlss-fsr-xess-upscaling.png" alt="Marvel Rivals में DLSS vs FSR vs XeSS vs native की तुलना: 1440p पर average FPS, 1% low और input lag"></td>
<td width="50%" valign="top">

### DLSS vs FSR vs XeSS, आपके PC पर measure किया हुआ
**Upscaling** screen DLSS Quality, FSR Quality, XeSS Quality और native TAA की आमने-सामने तुलना करती है: render resolution, fights में average FPS, 1% low और input lag। Test PC पर 1440p में: DLSS Quality 162 FPS, FSR Quality 158, XeSS Quality 153, native 124।

**Frame generation** के बारे में अलग से ईमानदार note है: इसने 252 FPS दिखाया, लेकिन करीब 9 ms input lag बढ़ा दिया। 165 Hz monitor पर, जहाँ पहले से 162 FPS मिल रहा है, app इसे off ही रखता है।

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Patch के बाद Marvel Rivals stutter कैसे ठीक करें
Game update के बाद पुराने shaders match नहीं करते और नए shaders compile होते समय पहली team fights अटकती हैं। **Stutter** screen पुराने DirectX और driver shader caches साफ़ करती है, driver shader cache को 10 GB तक बढ़ाती है और main menu में 3 मिनट के warm-up में आपकी मदद करती है। यह cache folder पर नज़र रखती है (game को नहीं छूती) और काम पूरा होने पर बता देती है।

Test PC पर: पहली fight में 25 ms से ज़्यादा के frame-time spikes 47 से घटकर 17 रह गए।

</td>
<td width="50%"><img src="assets/screenshots/marvel-rivals-stutter-fix-shader-cache.png" alt="Marvel Rivals stutter fix: shader cache rebuild करने से पहले और बाद में frame time spikes, 47 से 17"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/marvel-rivals-high-cpu-usage-fix.png" alt="Marvel Rivals high CPU usage fix: background apps pause करें, game priority, performance cores को active रखें"></td>
<td width="50%" valign="top">

### High CPU usage और background apps
**CPU** screen दिखाती है कि खेलते समय आपके processor को और क्या इस्तेमाल कर रहा है — browser tabs, cloud sync, RGB software, दूसरे launchers, search indexing — और आप जिन्हें चुनें उन्हें game बंद होने तक pause कर देती है। यह Windows की per-app setting के ज़रिए game की priority को Above normal पर set करती है, Intel hybrid CPUs (P-cores और E-cores) पर performance cores को active रखती है, और Game Mode व hardware-accelerated GPU scheduling चालू करती है।

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Built-in benchmark
**Start capture** दबाएं (या game में F10), एक team fight खेलें, और app Windows event tracing (PresentMon) के ज़रिए frame times record करता है। आपको average FPS, 1% low, frame time और stutter spikes मिलते हैं, साथ ही पिछले run से तुलना का chart। Game से कुछ भी attach नहीं होता।

</td>
<td width="50%"><img src="assets/gifs/marvel-rivals-fps-benchmark.gif" alt="Marvel Rivals FPS benchmark: 90 सेकंड का team fight capture, average 162 FPS, 1% low 103"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/marvel-rivals-restore-settings.gif" alt="Marvel Rivals settings restore करें: एक click में बदली गई सभी 18 settings अपनी original values पर लौट आती हैं"></td>
<td width="50%" valign="top">

### Backup और one-click restore
पहले बदलाव से पहले app `GameUserSettings.ini` की copy बनाता है और जिस भी Windows option को छूता है उसकी original value record करता है। **Restore** screen सभी 18 बदलावों की list original और current value के साथ दिखाती है और एक click में सब कुछ वापस कर देती है। देखें [Backup और restore](#backup-and-restore)।

</td>
</tr>
</table>

<a id="download-and-install"></a>
## Download और install

| Package | Link |
|---|---|
| Installer (Windows 10 / 11, x64 के लिए) | [FPS-Booster-Marvel-Rivals-Setup-1.0.0-x64.exe](https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases/latest) |
| Portable `.zip` (install की ज़रूरत नहीं) | [FPS-Booster-Marvel-Rivals-1.0.0-portable-x64.zip](https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases/latest) |
| winget | `winget install AtomWorker30.MarvelRivalsFPSBooster` |
| Scoop | `scoop bucket add extras && scoop install marvel-rivals-fps-booster` |

**ज़रूरतें:** Windows 10 22H2 या Windows 11, x64। Game जो भी GPU support करता है: NVIDIA (DLSS + Reflex), AMD (FSR) या Intel (XeSS)। करीब 60 MB disk space। कोई account नहीं।

> सिर्फ़ [GitHub Releases](https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases) से ही download करें। हर release signed होता है और SHA-256 checksums के साथ आता है।

<a id="quick-start"></a>
## Quick start

1. **Game बंद करें** और FPS Booster for Marvel Rivals खोलें। यह `GameUserSettings.ini` खुद ढूंढ लेता है।
2. वैकल्पिक: पहले **benchmark चलाएं** (Benchmark → Start capture, फिर एक team fight खेलें) ताकि आपके पास अपना "before" हो।
3. **Optimize** पर click करें। App backup बनाता है, बदलाव लागू करता है और दिखाता है कि क्या बदला। Game शुरू करें, खेलें, तुलना करें।

अगर किसी game update ने आपकी settings reset कर दी हैं या नया stutter दिख रहा है, तो **Stutter** खोलें और **Rebuild shader cache** पर click करें।

<a id="how-it-compares-to-guides-razer-cortex-and-hone"></a>
## Guides, Razer Cortex और Hone से तुलना

| | **FPS Booster for Marvel Rivals** | हाथ से की जाने वाली guides (YouTube, Reddit) | पैसे वाले "FPS booster" apps | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| कीमत | **मुफ़्त (MIT)** | मुफ़्त | Paid या subscription | मुफ़्त | मुफ़्त, paid plan भी |
| Marvel Rivals की in-game settings | हाँ | हाथ से | कभी-कभार | नहीं | कुछ games में |
| DLSS / FSR / XeSS आपके PC पर measure | हाँ | नहीं | नहीं | नहीं | नहीं |
| Patch के बाद shader cache rebuild | हाँ | हाथ से | कभी-कभार | नहीं | नहीं |
| खेलते समय background apps pause | हाँ | हाथ से | आमतौर पर | हाँ | हाँ |
| Before / after benchmark | हाँ | नहीं | अलग-अलग | FPS counter | Verify नहीं किया |
| हर बदलाव की list, one-click restore | हाँ | नहीं | अलग-अलग | आंशिक | आंशिक |
| Open source | हाँ | — | नहीं | नहीं | नहीं |
| Account ज़रूरी | नहीं | नहीं | आमतौर पर | कुछ features के लिए | हाँ |

Guides यह समझने के लिए अच्छी हैं कि कोई setting क्यों मायने रखती है, लेकिन वो किसी और के PC पर बनी होती हैं और patches के बाद पुरानी पड़ जाती हैं। Razer Cortex और Hone बड़े system tools हैं जो कई games cover करते हैं; यह app एक ही game पर गहराई से काम करता है। आम paid boosters में बहुत फ़र्क होता है; कई Windows services या registry को ऐसे बदल देते हैं जिसे undo करना मुश्किल होता है।

<sub>यह तुलना v1.0.0 के समय की public जानकारी पर आधारित है। Products बदलते रहते हैं; सुधार का स्वागत है — कृपया [issue खोलें](https://github.com/AtomWorker30/marvel-rivals-fps-booster/issues)। Trademarks उनके मालिकों के हैं।</sub>

<a id="use-cases"></a>
## Use cases

### Team fights में Marvel Rivals का FPS क्यों गिरता है
Spawn room में FPS ठीक रहता है और जब सब एक साथ abilities चलाते हैं तो गिर जाता है — यह सबसे आम शिकायत है। Fights में shadows, global illumination और effects सबसे ज़्यादा FPS खाते हैं; app पहले इन्हीं को कम करता है और outlines व readability बनाए रखता है। Test PC: fights में 118 → 162 FPS, बड़े ultimates के दौरान 91 → 137।

### Update के बाद Marvel Rivals stutter कैसे ठीक करें
अगर हर patch के बाद पहले कुछ matches में game stutter करता है, तो shader cache पुराना हो चुका है। **Stutter → Rebuild shader cache** इस्तेमाल करें और game को करीब 3 मिनट main menu में रहने दें। अगली बार याद दिलाने के लिए "Remind me after each patch" (हर patch के बाद याद दिलाएं) चालू करें।

### Mid-range PC या laptop पर Marvel Rivals में कम FPS
GTX 16-series, RTX 3050/3060, RX 6600 या laptop GPUs पर upscaling के साथ कम shadows और global illumination से आमतौर पर सबसे ज़्यादा फ़ायदा मिलता है। Laptops पर charger लगाएं और game चलते समय app को High performance power plan set करने दें।

### 144 Hz, 165 Hz और 240 Hz के लिए Marvel Rivals best settings
App का लक्ष्य fights में आपके refresh rate से ऊपर steady FPS है, न कि spawn room में सबसे बड़ा number। यह आपके monitor का refresh rate पढ़ता है और बताता है कि frame generation कब चालू करना फ़ायदेमंद है (240 Hz पर, या जब आप करीब 100 FPS से नीचे हों) और कब यह सिर्फ़ input lag बढ़ाता है।

### Marvel Rivals में DLSS vs FSR vs XeSS: कौन सा चुनें
NVIDIA RTX वालों को आमतौर पर DLSS Quality से सबसे अच्छी image मिलती है। FSR और XeSS किसी भी GPU पर चलते हैं; FSR थोड़ा तेज़ है, non-Intel cards पर XeSS motion में थोड़ा soft दिखता है। Upscaling screen आपके अपने PC के numbers दिखाती है।

### Marvel Rivals में high CPU usage कैसे ठीक करें
अगर CPU usage 100% के आसपास रहता है और fights में FPS गिरता है जबकि आपका GPU पूरा इस्तेमाल नहीं हो रहा, तो आप CPU-limited हैं। यहाँ सबसे ज़्यादा मदद मिलती है background apps को pause करने से (test PC पर CPU का 12%), game को Above normal priority पर set करने से और performance cores को active रखने से।

<a id="anti-cheat-and-safety"></a>
## Anti-cheat और safety

App सिर्फ़ तीन तरह की चीज़ें बदलता है:

- game की अपनी settings file, `%LOCALAPPDATA%\Marvel\Saved\Config\Windows\GameUserSettings.ini` — वही values जो आप in-game menu में set कर सकते हैं;
- आपके game launcher में launch options;
- Windows और graphics driver के options (Game Mode, GPU scheduling, power plan, हर app की अलग priority, shader cache का size)।

यह game में कुछ भी inject **नहीं** करता, game memory को न पढ़ता है न लिखता है, game process से attach नहीं होता और न उसे modify करता है, और settings file के अलावा game की किसी file को नहीं छूता। Benchmark frame times को Windows event tracing से पढ़ता है, वही तरीका जो PresentMon और दूसरे frame-time tools इस्तेमाल करते हैं।

यह जो कुछ भी करता है, वो सब आप game menu, config file और Windows Settings में हाथ से कर सकते हैं। फिर भी, कोई भी third-party tool game के publisher या उसके anti-cheat की तरफ़ से किसी बात का वादा नहीं कर सकता। [FAQ](#faq) देखें।

<a id="backup-and-restore"></a>
## Backup और restore

- पहले बदलाव से पहले, app `GameUserSettings.ini` को timestamp के साथ `%LOCALAPPDATA%\FPSBoosterMR\backups\` में copy करता है और जिस भी Windows option को बदलता है उसकी original value record करता है।
- **Restore → Restore original settings** सभी 18 values वापस कर देता है। पुराने backups (जैसे "First launch") भी उपलब्ध रहते हैं।
- Pause किए गए background apps game बंद होते ही फिर से चालू हो जाते हैं। कुछ भी uninstall या delete नहीं होता।
- App को uninstall करते समय पहले सब कुछ restore करने का option मिलता है।
- अगर कोई game update settings file reset कर देता है, तो app अगली बार launch पर इसे पहचान लेता है और आपकी settings फिर से लागू करने का option देता है।

<a id="faq"></a>
## FAQ

<details>
<summary><b>क्या FPS Booster for Marvel Rivals मुफ़्त है?</b></summary>

हाँ। यह MIT license के तहत मुफ़्त और open source है। कोई paid plan नहीं, कोई ads नहीं, कोई account नहीं, कोई telemetry नहीं।
</details>

<details>
<summary><b>क्या Marvel Rivals FPS booster इस्तेमाल करने से ban हो सकता है?</b></summary>

कोई भी tool publisher या उसके anti-cheat की तरफ़ से इसका वादा नहीं कर सकता, लेकिन यह app सिर्फ़ वही करता है जो आप खुद हाथ से कर सकते हैं। यह game की अपनी settings file, launch options और Windows options edit करता है। Game process को कुछ भी नहीं छूता — न injection, न memory access, न file patching। यह उसी तरह का बदलाव है जैसे game menu में settings चुनना। अगर आप और भी सावधान रहना चाहते हैं, तो app को game बंद रखकर इस्तेमाल करें (वैसे भी app यही कहता है) और लागू करने से पहले बदलावों की list देख लें।
</details>

<details>
<summary><b>Marvel Rivals में FPS कितना बढ़ेगा?</b></summary>

यह आपके PC पर निर्भर करता है। Test PC (RTX 4060 Ti, i5-13400F, 1440p, 165 Hz) पर team fights में average FPS 118 से 162 और 1% low 61 से 103 हो गया। जो players पहले से low settings पर खेलते हैं उन्हें कम फ़र्क दिखेगा; default High settings और native resolution वालों को आमतौर पर सबसे ज़्यादा। अपने numbers देखने के लिए पहले और बाद में built-in benchmark चलाएं।
</details>

<details>
<summary><b>FPS के लिए Marvel Rivals की best settings क्या हैं?</b></summary>

ज़्यादातर PCs के लिए: shadows Low, global illumination Off, reflections Off, effects Medium, post-processing Low, fog Low, motion blur Off, upscaler Quality पर (NVIDIA RTX पर DLSS, वरना FSR या XeSS), NVIDIA Reflex On + Boost, V-Sync off और fullscreen mode। App हर PC के हिसाब से इन्हें चुनता है और measure किया हुआ असर दिखाता है।
</details>

<details>
<summary><b>Marvel Rivals में DLSS, FSR या XeSS — कौन सा बेहतर है?</b></summary>

RTX cards पर DLSS Quality आमतौर पर उसी speed पर native के सबसे करीब दिखता है। FSR Quality हर GPU पर चलता है और FPS में करीब है; fine detail पर थोड़ा shimmer कर सकता है। XeSS Quality Intel Arc पर अच्छा विकल्प है और दूसरे cards पर motion में थोड़ा soft दिखता है। Upscaling screen इन सबको आपके PC पर measure करती है।
</details>

<details>
<summary><b>क्या Marvel Rivals में frame generation चालू करना चाहिए?</b></summary>

सिर्फ़ तभी जब आपके monitor का refresh rate आपके असली FPS से काफ़ी ऊपर हो। Test PC पर frame generation ने दिखाया गया FPS 162 से 252 कर दिया, लेकिन करीब 9 ms input lag बढ़ा दिया। 240 Hz monitor पर या करीब 100 FPS से नीचे यह फ़ायदेमंद हो सकता है; 144–165 Hz monitor पर, जहाँ आप पहले से वह FPS पा रहे हैं, यह ज़्यादातर सिर्फ़ lag बढ़ाता है।
</details>

<details>
<summary><b>हर update के बाद Marvel Rivals stutter क्यों करता है?</b></summary>

Patches game के shaders बदल देते हैं। जब तक नए shaders compile और cache नहीं हो जाते, game उन्हें खेलते समय compile करता है, जो पहली team fights में अटकने (hitches) के रूप में दिखता है। Cache rebuild करके main menu में करीब 3 मिनट इंतज़ार करने से यह काम आपके matches से बाहर हो जाता है।
</details>

<details>
<summary><b>Marvel Rivals का CPU usage इतना ज़्यादा क्यों है?</b></summary>

Team fights में बहुत सारा game logic और draw calls बनते हैं, इसलिए game कई CPU threads इस्तेमाल करता है। Background apps, cores को park करने वाला power plan और default process priority — ये सब उसका समय छीनते हैं। CPU screen दिखाती है कि क्या चल रहा है और खेलते समय उसे pause करने देती है।
</details>

<details>
<summary><b>सारे बदलाव undo कैसे करें?</b></summary>

**Restore** खोलें और **Restore original settings** (original settings वापस लाएं) पर click करें। सभी 18 values वैसी हो जाती हैं जैसी पहली optimization से पहले थीं। आप backup की हुई `GameUserSettings.ini` को हाथ से वापस copy भी कर सकते हैं।
</details>

<details>
<summary><b>क्या यह AMD और Intel GPUs पर और laptops पर काम करता है?</b></summary>

हाँ। सिर्फ़ NVIDIA वाले options (DLSS, Reflex) दूसरे GPUs पर छिपा दिए जाते हैं; उनकी जगह FSR और XeSS दिए जाते हैं। Laptops supported हैं; एक जैसे नतीजों के लिए charger लगाकर रखें।
</details>

<a id="roadmap"></a>
## Roadmap

- [x] Optimize, Upscaling, Stutter, CPU, Benchmark और Restore वाली screens
- [x] One-click restore के साथ backups
- [x] Shader-cache reminder के साथ patch detection
- [ ] हर map के लिए benchmark presets
- [ ] अलग-अलग profiles: competitive, balanced, quality
- [ ] Benchmark से result card share करना
- [ ] और भाषाएं (देखें [CONTRIBUTING.md](CONTRIBUTING.md))

Ideas और votes: [Discussions](https://github.com/AtomWorker30/marvel-rivals-fps-booster/discussions)।

<a id="built-with"></a>
## किससे बना है

<p>
<img src="https://img.shields.io/badge/C%23-.NET%208-28242e?style=flat-square&labelColor=16141a&logo=dotnet&logoColor=f2eff5" alt=".NET 8">
<img src="https://img.shields.io/badge/WinUI-3-28242e?style=flat-square&labelColor=16141a&logo=windows&logoColor=f2eff5" alt="WinUI 3">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-28242e?style=flat-square&labelColor=16141a" alt="PresentMon">
</p>

UI design का source [`design/`](design/DESIGN.md) में है। इस README का हर screenshot और GIF उसी से render किया गया है।

<a id="contributing"></a>
## योगदान करें



<a href="https://github.com/AtomWorker30/marvel-rivals-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=AtomWorker30/marvel-rivals-fps-booster" alt="FPS Booster for Marvel Rivals के contributors"></a>

<a href="https://star-history.com/#AtomWorker30/marvel-rivals-fps-booster&Date"><img src="https://api.star-history.com/svg?repos=AtomWorker30/marvel-rivals-fps-booster&type=Date&theme=dark" alt="marvel-rivals-fps-booster की star history" width="600"></a>

<a id="license-and-disclaimer"></a>
## License और disclaimer

[MIT License](LICENSE) के तहत जारी। जैसा है वैसा (as is) दिया गया है, बिना किसी warranty के। इसे आप अपने जोखिम पर इस्तेमाल करते हैं; लागू करने से पहले बदलावों की list देख लें।

---

<div align="center">

अगर इस app से आपका FPS बढ़ा है, तो एक star देने से दूसरे players को इसे ढूंढने में मदद मिलती है।

<sub>Marvel या NetEase Games से संबद्ध नहीं है और न ही उनके द्वारा endorsed है। Marvel Rivals अपने संबंधित मालिकों का trademark है।</sub>

<sub>कीवर्ड: marvel rivals fps kaise badhaye · Marvel Rivals FPS कैसे बढ़ाएं · marvel rivals lag kaise thik kare · Marvel Rivals stutter कैसे ठीक करें · marvel rivals stutter fix · marvel rivals low fps · marvel rivals best settings · low end pc ke liye marvel rivals settings · marvel rivals dlss fsr · marvel rivals high cpu usage · marvel rivals fps drops</sub>

</div>
