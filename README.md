<p align="center">
  <img src="assets/leedock.png" width="128" alt="Lee Dock">
</p>

<h1 align="center">Lee Dock</h1>

<p align="center">
  <b>A macOS-inspired dock with its own design, plus the Lee app suite for Windows 11</b><br>
  Lightweight · Instant to open · No background bloat
</p>

<p align="center">
  <a href="https://github.com/Lee-Dock/Lee-Dock/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/Lee-Dock/Lee-Dock?label=Download&color=2b5be0"></a>
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%202004%2B%20%7C%2011-0078D4">
  <img alt="x64" src="https://img.shields.io/badge/arch-x64-555">
  <a href="https://leedock.net"><img alt="Website" src="https://img.shields.io/badge/web-leedock.net-6c5ce7"></a>
</p>

---

## What is Lee Dock?

Lee Dock turns the Windows desktop into one unified environment: a frosted glass dock, a top menu bar, Launchpad, Game Hub and a family of Lee apps that all share the same design.

Lee Dock is **inspired by macOS, but it has its own design language**. It is not a "macOS skin for Windows": the layout ideas come from macOS, while the look, the icons and the behaviour are designed for Windows and for the way Lee apps work.

Lee Dock is written in **Rust + the Windows API**, with no Electron. Every app in the suite shows its interface the moment you click it and loads the rest in the background, so everything feels fast and smooth.

## Key features

| | |
|---|---|
| **Glass Dock** | Frosted glass drawn by Windows itself (DWM), Default and AURORA dock styles, pinned and running apps, several icon packs (G27, AURORA and more) |
| **Top menu bar** | Replaces the Windows taskbar: menus of the active app, clock, virtual desktops with live previews, adapts its color to the app's title bar |
| **Launchpad** | Opens and closes instantly, apps sorted by usage, automatic Windows and Lee Dock folders, drag and drop to create folders |
| **Game Hub** | A full-screen gaming interface for controller or mouse, CPU/GPU/fan stats and fan modes |
| **Screen recorder** | GPU-accelerated encoding, keeps your PC free for other work |
| **Task Manager** | Processes, performance and startup apps |
| **Cache manager** | Choose which drive holds the cache for Lee Dock and every Lee app, with weekly auto-cleanup |

## Design notes

### Why frosted glass instead of Liquid Glass?

The first versions of Lee Dock had a refractive Liquid Glass effect, where the glass bends the light of the wallpaper behind it. We moved away from it on purpose:

- On Windows, the system blur (DWM) is the only glass effect that every app, screen recorder and streaming tool understands. A refractive effect has to be rendered separately by the app itself.
- That custom rendering conflicts with many screen recording and livestreaming apps: the Dock could disappear from recordings or show glitches.
- Above all, it puts a constant load on the graphics card. On PCs without a dedicated GPU it becomes heavy and unstable.

Lee Dock now uses the frosted glass built into Windows (DWM). It looks clean, it works with every recording and streaming app, and it stays light even on integrated graphics.

### Memory: fast first, not "as little RAM as possible"

Many projects try to keep RAM usage as low as possible at all times. Lee Dock takes a different approach:

- **When your PC has plenty of free RAM**, Lee Dock keeps the parts you use most often ready in memory, so apps open, close and respond faster.
- **When RAM gets tight**, it releases that memory again and hidden apps go into an efficiency mode, so other programs always come first.

Free RAM that sits unused does not make a PC faster. Lee Dock uses it to make the things you do every day feel instant.

## The Lee app suite

| App | What it does |
|---|---|
| **Lee Finder** | A Finder-style file manager (can replace File Explorer) |
| **Lee Browser** | An ultra-light WebView2 browser with a Safari-style UI, ad blocking and web apps |
| **Lee Media** | A borderless video, music and photo viewer that opens fast |
| **Lee Photo Studio** | Photo editing and library |
| **Lee Video Studio** | Video editing |
| **Lee Music Studio** | Music production |
| **Lee Docs · Lee Sheets · Lee Slides** | Documents, spreadsheets and presentations |
| **Lee App Toolkit** | Chat with AI to build Lee Dock-style apps (bring your own AI API key) |

## Download and install

1. Go to **[Releases](https://github.com/Lee-Dock/Lee-Dock/releases/latest)**.
2. Download one of the two builds:
   - **Full installer** (`Lee Dock Setup.exe`): checks for WebView2 and installs it automatically if missing. Recommended.
   - **Portable** (`.zip`): extract to a permanent folder and run `Lee Dock.exe`.
3. No .NET runtime required. User data lives in `%LOCALAPPDATA%\LEE\`, so updating never loses your settings.

**Requirements:** Windows 10 version 2004 or later; Windows 11 x64 recommended.

> Windows SmartScreen may show a warning because the software is new and has few downloads yet. Only download Lee Dock from this Releases page or from [leedock.net](https://leedock.net), and verify the SHA-256 checksums listed in each release.

## Bug reports and feedback

- Bugs: [open a new issue](https://github.com/Lee-Dock/Lee-Dock/issues/new/choose) using the **Bug report** template.
- Ideas: use the **Feature request** template.
- Security vulnerabilities: please do **not** post them publicly, see [SECURITY.md](SECURITY.md).

## Privacy

Lee Dock runs entirely on your PC. It collects no personal data and shows no ads. Lee App Toolkit only sends your chat messages to the AI provider you choose, using your own API key.

## License

Lee Dock is **free, closed-source software**; see [LICENSE.md](LICENSE.md). Some apps in the suite are based on open-source projects; full licenses and credits are available in each app's **Licenses & credits** section and in the `THIRD-PARTY-NOTICES` file shipped with the installer.

## Official channels

- Website: [leedock.net](https://leedock.net)
- YouTube: [LEE SHARE](https://www.youtube.com/@leesharevn)
- Facebook: [LEE SHARE](https://www.facebook.com/leesharevn)
- Email: huelightmedia@gmail.com

<p align="center"><sub>© 2026 Lee · Huelight Media</sub></p>
