<div align="center">

# Hi, I'm Umer Farooq Baig

*Karachi, Pakistan · Markets & Derivatives by day · Hands-on Systems Problem-Solver after hours*

[![Website](https://img.shields.io/badge/Website-small2cats.github.io-10B981?style=for-the-badge&logo=googlechrome&logoColor=white)](https://small2cats.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Umer%20Farooq%20Baig-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ufb)
[![License: GNU GPLv3](https://img.shields.io/badge/Open%20Source-GNU%20GPLv3%20%2F%20AGPLv3-blue?style=for-the-badge&logo=gnu&logoColor=white)](#flagship-projects)

</div>

---

### About Me

My day job revolves around **equities, derivatives, and treasury trading platforms** — I'm not a full-time software engineer.

Outside work, I love digging into software and hardware limits that annoy me in real life — from options chains still showing canned PNG icons instead of real P&L curves, to AI coding agents silently bypassing markdown rules, wearables trapped behind closed apps, choppy Linux wireless mics, multi-seat gaming collisions, and Android car headunits that bootloop on ignition — and building complete, clean fixes using AI-augmented engineering. Every tool below started with a real itch I wanted scratched properly.

- **Domain Focus:** Equities & Derivatives Trading Ecosystems · Treasury & FX Platforms (*HBL Infinity*, *HBL Symphony*) · Multi-Agent AI Product Delivery
- **Builder Playground:** Rust / WebAssembly · Node.js ESM / MCP · Kotlin / Jetpack Compose · Python · C / LADSPA / `LD_PRELOAD` · ARM Linux Kernel Modules · KDE Plasma QML / GLSL · Reverse Engineering
- **All Work Open & Free:** Released under **GNU licenses** (`GPLv3`, `GPLv2`, `AGPLv3`) so anyone can use, study, inspect, and improve every tool while keeping derivatives open.

---

## Flagship Projects

| Project | Problem Solved | Stack | License | Download |
| :--- | :--- | :--- | :---: | :--- |
| **[options-greeks-engine](https://github.com/small2cats/options-greeks-engine)** | Zero-allocation edge options Greeks (1st–3rd order), BSM/Leisen-Reimer/CRR/BS2002, discrete ex-div early exercise, SVI surface, unthrottled tick-streaming `ChainBook` (`1.34M ticks/s`) & WASM terminal | Rust, WebAssembly, C/C++/C#/Python FFI, React | `GPLv3` | [Latest Binaries & Web Bundle](https://github.com/small2cats/options-greeks-engine/releases/latest) |
| **[options-payoff-studio](https://github.com/small2cats/options-payoff-studio)** | Zero-allocation `O(K log K)` N-leg payoff (up to 100-leg floor / 16-leg COB), pre-expiry `T+n` surface, Reg-T & TIMS margin, Cboe/BOX/CME venue routing & chromeless OMS chain-header widget | Rust, WebAssembly, C/C++/C#/Python FFI, React | `GPLv3` | [Latest Binaries & Web Bundle](https://github.com/small2cats/options-payoff-studio/releases/latest) |
| **[claude-harness-os](https://github.com/small2cats/claude-harness-os)** | Mechanically enforced control-plane harness for Claude Code — 16 cross-platform Node.js governance hooks, external zero-capacity-vocabulary context supervisor, bidirectional saturation guard, mutation-tested efficacy CLI & [45+ production agent failure-mode field guide](https://github.com/small2cats/claude-harness-os/blob/main/docs/FAILURE-MODES.md) | Node.js >=20 (Zero-Dep ESM) | `GPLv3` | [v1.0.0 Release & Starter Kit](https://github.com/small2cats/claude-harness-os/releases/latest) |
| **[watch-companion](https://github.com/small2cats/watch-companion)** | Rootless Xiaomi wearable health dashboard, encrypted local SQLite vault, custom watchface gallery & streaming AI health coach without cloud lock-in | Kotlin, Jetpack Compose, Health Connect | `GPLv3` | [Latest APK](https://github.com/small2cats/watch-companion/releases/latest) |
| **[xiaomi-watchface-toolkit](https://github.com/small2cats/xiaomi-watchface-toolkit)** | Reverse-engineered Redmi Watch 5 Lite strip-deflate `.bin` codec, EasyFace post-processor (`AOD` crash fix + burn-in shift), & procedural OLED watchface generator | Python, Pillow, RFC 1951 | `GPLv3` | [Latest Faces & Source](https://github.com/small2cats/xiaomi-watchface-toolkit/releases/latest) |
| **[zong-pill](https://github.com/small2cats/zong-pill)** | Live Android Quick Settings tile showing remaining Zong 4G data, expiry & balance at a glance — eliminates repetitive paid USSD balance checks | Kotlin, Material 3, Android 14+ | `GPLv3` | [Latest APK](https://github.com/small2cats/zong-pill/releases/latest) |
| **[voiceprint-gate](https://github.com/small2cats/voiceprint-gate)** | Real-time PipeWire microphone firewall (`1.4 s` lookahead C LADSPA plugin + Silero VAD + CAM++ ONNX speaker verification) that mutes background household chatter on calls | C, Python, PipeWire, ONNX Runtime | `GPLv3` | [Latest Plugin & Source](https://github.com/small2cats/voiceprint-gate/releases/latest) |
| **[mt8163-headunit-toolkit](https://github.com/small2cats/mt8163-headunit-toolkit)** | Stops MT8163/AC8227L car headunit ACC sleep/wake bootloops at the kernel level + zero-libc ARM `CD3313` DSP utility, Thumb-2 AVB patch & hidden Settings unlocker | C (Kernel & Bare-Metal), Kotlin, Python | `GPLv2` / `GPLv3` | [Latest Binaries & APK](https://github.com/small2cats/mt8163-headunit-toolkit/releases/latest) |
| **[sunshine-multiseat-guard](https://github.com/small2cats/sunshine-multiseat-guard)** | Lets another user game remotely via Sunshine/Moonlight without stealing the desktop seat's mouse/keyboard (`LD_PRELOAD` `uinput`/`uhid` isolator, Ryzen CCX core pinner & 4K144Hz auto-lock) | C (`LD_PRELOAD`), Python, GTK3, Sway | `GPLv3` | [Latest Guard `.so` & Source](https://github.com/small2cats/sunshine-multiseat-guard/releases/latest) |

---

## More Utilities & Tools

| Project | Problem Solved | Stack | License | Download |
| :--- | :--- | :--- | :---: | :--- |
| **[atlassian-mcp-bridge](https://github.com/small2cats/atlassian-mcp-bridge)** | Lightweight local STDIO MCP server for Jira & Confluence (13 tools + attachment CLI) with bidirectional ADF/Markdown conversion, truncation-safe epic sync, cheap version-only staleness probes, read-back verification & hard read-only mode | Node.js, MCP SDK, REST v2/v3 | `GPLv3` | [v1.0.0 Tarball & Source](https://github.com/small2cats/atlassian-mcp-bridge/releases/latest) |
| **[solarshift-live](https://github.com/small2cats/solarshift-live)** | Living **4-season × 8-slot** KDE Plasma 6 wallpaper plugin with custom GLSL water/ambient shaders, live cloud effects, and automatic light/dark Breeze theme transitions | QML, GLSL, Python | `GPLv3` | [Wallpaper Pack & Plugin](https://github.com/small2cats/solarshift-live/releases/latest) |
| **[tv-p2p-quiet](https://github.com/small2cats/tv-p2p-quiet)** | Tiny (`~12 KB`) rootless Android TV utility that suppresses unsolicited Wi-Fi Direct peer-discovery invitation popups on Android/Google TVs | Java, Android SDK | `GPLv3` | [Latest APK](https://github.com/small2cats/tv-p2p-quiet/releases/latest) |
| **[agy-sync-distill](https://github.com/small2cats/agy-sync-distill)** | WAL-safe SQLite bi-directional workspace memory sync across Linux workstations (`LAN` + `Tailscale`) paired with a nightly LLM transcript-distillation pipeline | Python, SQLite, Systemd | `GPLv3` | [Latest Archive](https://github.com/small2cats/agy-sync-distill/releases/latest) |

---

## Upstream Open-Source Forks

| Fork | Upstream | Key Additions | License | Download |
| :--- | :--- | :--- | :---: | :--- |
| **[StradaOS](https://github.com/small2cats/StradaOS)** (`custom-hu`, v2.50.0 custom) | `lordnordic-debug/StradaOS` | Cached day/night vehicle artwork, multi-slot backup, smooth fix-paced 1 Hz speedometer, quick Home/Work nav chips (upright offline map labels from PR #107 now ship upstream in 2.50.0) | `GPLv3` | [Custom APK](https://github.com/small2cats/StradaOS/releases/latest) |
| **[Gadgetbridge](https://github.com/small2cats/Gadgetbridge)** (`redmi-watch5-lite-suite`) | `Freeyourgadget/Gadgetbridge` | Xiaomi SPP V2 `awaitRoom` send-window pacing (`MAX_DATA_PACKETS_IN_FLIGHT = 1`), duplicate upload/finish guards, and `WatchfaceInstallBridgeReceiver` for `watch-companion` | `AGPLv3` | [Patched APK](https://github.com/small2cats/Gadgetbridge/releases/latest) |

---

<div align="center">

If you find any of these tools helpful, try the live WASM trading lab at **[small2cats.github.io](https://small2cats.github.io)**, grab a verified build from **Releases** (every artifact ships with `SHA256SUMS.txt`), open an Issue, or say hello on **[LinkedIn](https://www.linkedin.com/in/ufb)**!

</div>
