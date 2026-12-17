<p align="center">
  <img src="assets/leedock.png" width="128" alt="Lee Dock">
</p>

<h1 align="center">Lee Dock</h1>

<p align="center">
  <b>Inspired by macOS, with a design of its own: a complete desktop shell and app suite for Windows 11</b><br>
  Written in Rust · Instant to open · Light on CPU, GPU and battery
</p>

<p align="center">
  <a href="https://leedock.net"><img alt="Download" src="https://img.shields.io/badge/Download-leedock.net-2b5be0"></a>
  <img alt="Version" src="https://img.shields.io/badge/version-0.1.12-555">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%202004%2B%20%7C%2011-0078D4">
  <img alt="x64" src="https://img.shields.io/badge/arch-x64-555">
  <img alt="Free" src="https://img.shields.io/badge/price-free-2ea043">
</p>

<p align="center"><img src="screenshots/01-desktop.jpg" alt="Lee Dock desktop" width="100%"></p>

<p align="center"><b><a href="https://leedock.net">⬇ Download Lee Dock at leedock.net</a></b></p>

---

## What is Lee Dock?

Lee Dock turns the Windows desktop into one unified environment: a top bar with app menus, a frosted glass Dock, Launchpad, Control Center, desktop widgets, and a family of Lee apps that all share the same design: Lee Finder, Lee Browser, Lee Photo, the Studio apps, Docs / Sheets / Slides, Lee Connect, App Store and Lee App Toolkit.

Lee Dock is **inspired by macOS, but it has its own design language**. It is not a "macOS skin for Windows": the layout ideas come from macOS, while the look, the icons and the behaviour are designed for Windows.

Everything is written in **Rust + the Windows API**, with no Electron. Every app shows its interface the moment you click it and loads the rest in the background (a three-layer startup), so the whole system feels fast and smooth. The interface is available in 9 languages: English, Chinese, Hindi, Russian, Portuguese, Japanese, German, Indonesian and Vietnamese.

## What's new

### Lee Dock 0.1.12 · Lee Connect 1.0.7 · Lee Connect for Android 0.3.4 (December 17, 2026)

- **New: Phone apps on your PC.** Lee Connect opens the apps of your Android phone as separate windows on your PC over Wi-Fi. They are proper Lee windows (rounded corners, buttons on the left, the same double-click behaviour as every app); resize a window and the app re-lays itself out. Sound comes through the PC, and the app list shows each app's real icon.
- **Your phone stays a normal phone.** The apps run on their own virtual display on the phone, which stays awake only while you use it. The phone itself can sleep, the power button turns the screen on instantly, and incoming calls ring and light up the screen as usual.
- **Close the window, close the app.** Closing a phone-app window on the PC also closes that app on the phone, so nothing keeps running in the background.
- **Mouse and keyboard:** left click = tap and drag, scroll wheel = scroll, right click = Back, middle click = Home. Typing (including Vietnamese via UniKey) goes straight into the app.
- **Lee Connect for Android 0.3.4:** the *Phone apps on computer* card turns Wireless debugging on only when it is needed and puts everything back exactly as it was when you disconnect. Pair once in Lee Connect on the PC and you never have to open Developer options again.

### Lee Dock 0.1.11 (December 15, 2026)

- **Lee Finder 1.3.0 runs in its own process.** If Finder gets stuck on a sleeping or network drive, the Dock and the top bar keep working, and reopening Finder right after closing it is almost instant.
- Fixed Lee Finder sometimes not opening from the Dock after the "show desktop" hot corner or Win+D / Win+M.
- Lee Dock no longer stutters while Lee Connect is syncing the shared folder or reading display information.
- **Lee YouTube 0.2.1 (PC):** receives videos sent from another device on the same Lee account and Wi-Fi, and opens them at the right second in full screen.
- **Lee Connect for Android 0.3.3:** control a TV running Lee TV (touchpad with a scroll strip, text box), keep the TV connection alive, and install the latest Lee TV over Wi-Fi.

### Lee Dock 0.1.10 (December 13, 2026)

- Lee Docs, Lee Sheets and Lee Slides appear in *Open with* and in Windows default apps: choose them once and Word, Excel, PowerPoint, OpenDocument, CSV and Markdown files open in the Lee apps.
- Settings ▸ Default apps now includes Lee Docs, Lee Sheets and Lee Slides.

### Lee Dock 0.1.8 – 0.1.9 (December 13, 2026)

- **Lee Finder 1.2:** drag a file over a drive or a sidebar item and that folder opens by itself; drop to copy (Shift to move) with a progress ring right on the new item instead of a copy dialog. Icons grow when a folder has only a few items and shrink when it has many.
- **Lee Connect:** fixed Lee Finder stuttering while the shared folder was syncing (Lee Connect now steps aside when the PC is busy and skips build folders), and fixed the phone not finding some PCs on the same Wi-Fi.
- **App Store:** finds Lee Media in the right folder so it updates correctly, and buttons switch to *Open* right after an update.

### App updates

- **Lee Browser 2.1:** its own Settings page; ask where to save each download or use a default folder; downloads split into 8 parts that keep running in the background, survive tab switches and resume after a network drop. 2.1.3 hides the mouse cursor properly in web 3D games.
- **Lee Media 0.3.3:** fixed black video, square corners on the top edge, and the window seeming to freeze after opening an image.
- **Lee YouTube 0.2:** a Download button on the top bar (the AI channel manager moved to the top-bar menu) and a compact frosted search box.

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

## Tour

Each app has two screenshots: the app on its own, and the full desktop with the app's menus in the top bar.

### The desktop

#### Desktop overview

Lee Dock replaces the Windows 11 shell: a top bar with the current app's menus, a Dock at the bottom, and desktop widgets (flip clock + weather, calendar, CPU/RAM, desktop stacks). The frosted glass is native Windows DWM blur, so it stays light even on machines with integrated graphics only.

<p align="center"><img src="screenshots/01-desktop.jpg" alt="Desktop overview on the desktop" width="100%"></p>

#### Top bar

Your Lee account avatar on the left, the active app's menus, network speed, CPU / iGPU / GPU load with temperatures, weather, sound, Bluetooth, battery, Wi-Fi, Control Center and the clock. When a window touches the bar, the bar takes on that window's title-bar colour.

<p align="center"><img src="screenshots/03-top-bar.png" alt="Top bar" width="100%"></p>

#### Dock

Pinned apps, running-app indicators, quick right-click menus and a trash can with full/empty states. Several Dock styles and icon packs are available (Windows, Lee Tahoe, G27, Aurora).

<p align="center"><img src="screenshots/02-dock.png" alt="Dock" width="100%"></p>

#### Dock with music playing

When music or video is playing (YouTube, for example), the Dock shows a live audio visualiser.

<p align="center"><img src="screenshots/04-dock-music.png" alt="Dock with music playing" width="100%"></p>

#### Avatar menu

Click the avatar for your leedock.net account, bug reports & feedback, Lee Dock Settings and Task Manager, Sleep / Restart / Shut Down / Lock Screen, and About This PC.

<p align="center"><img src="screenshots/09-avatar-menu.png" alt="Avatar menu" width="45%"></p>

<p align="center"><img src="screenshots/09-avatar-menu-desktop.jpg" alt="Avatar menu on the desktop" width="100%"></p>

#### Control Center

Wi-Fi, Bluetooth (with a device list), Silent, GAME MODE, Screen recording, Night light, plus brightness and volume sliders. Click anywhere outside to close it.

<p align="center"><img src="screenshots/10-control-center.png" alt="Control Center" width="45%"></p>

<p align="center"><img src="screenshots/10-control-center-desktop.jpg" alt="Control Center on the desktop" width="100%"></p>

#### Launchpad

Opened with the Windows key: your most-used apps sit on top and everything else is grouped automatically (Social, Creativity, Productivity…). Icons are preloaded, so it appears instantly.

<p align="center"><img src="screenshots/11-launchpad.png" alt="Launchpad" width="90%"></p>

<p align="center"><img src="screenshots/11-launchpad-desktop.jpg" alt="Launchpad on the desktop" width="100%"></p>

### Lee Finder

#### Lee Finder

A Rust file manager inspired by Finder: frosted sidebar, pill-shaped toolbar buttons, grid and list views, and Google Drive right in the sidebar.

<p align="center"><img src="screenshots/06-finder.png" alt="Lee Finder" width="90%"></p>

<p align="center"><img src="screenshots/06-finder-desktop.jpg" alt="Lee Finder on the desktop" width="100%"></p>

#### Applications

Every installed app, grouped by category, with quick filters along the top.

<p align="center"><img src="screenshots/07-finder-applications.png" alt="Applications" width="90%"></p>

#### This PC

Total, free and reclaimable space; a colour bar per drive by file type; quick access, recently opened files, and storage analysis of the largest files and folders.

<p align="center"><img src="screenshots/08-finder-this-pc.png" alt="This PC" width="90%"></p>

### Settings

#### Settings – Appearance

Lee Dock's own Settings, styled after System Settings and able to replace most of Windows Settings. Appearance brings together light/dark mode, accent colour, wallpaper, widgets, Dock, icon packs, menu bar and windows.

<p align="center"><img src="screenshots/30-settings-appearance.png" alt="Settings – Appearance" width="90%"></p>

<p align="center"><img src="screenshots/30-settings-desktop.jpg" alt="Settings – Appearance on the desktop" width="100%"></p>

#### Light / Dark / Auto

Pick light, dark or automatic switching.

<p align="center"><img src="screenshots/30a-settings-light-dark.png" alt="Light / Dark / Auto" width="100%"></p>

#### Accent colour

Choose the system-wide accent colour and text highlight colour.

<p align="center"><img src="screenshots/30b-settings-accent-colors.png" alt="Accent colour" width="100%"></p>

#### Widgets

Turn each desktop widget on or off.

<p align="center"><img src="screenshots/31-settings-widgets.png" alt="Widgets" width="90%"></p>

#### Weather

Open-Meteo data, °C/°F, update interval and location (search by name or enter coordinates). When the weather changes, a matching weather effect plays on the desktop.

<p align="center"><img src="screenshots/32-settings-weather.png" alt="Weather" width="90%"></p>

#### Dock

Size, magnification, position, auto-hide and Dock style, all with sliders and switches.

<p align="center"><img src="screenshots/33-settings-dock.png" alt="Dock" width="90%"></p>

#### Icon packs

Windows, Lee Tahoe, G27 and Aurora. Icons are pre-rendered and cached, so switching is instant, and newly installed apps get a matching icon automatically.

<p align="center"><img src="screenshots/34-settings-icon-packs.png" alt="Icon packs" width="90%"></p>

#### Wallpaper

A built-in set of high-resolution Lee wallpapers, with the Windows wallpapers on a separate tab.

<p align="center"><img src="screenshots/35-settings-wallpaper.png" alt="Wallpaper" width="90%"></p>

### Task Manager

#### Task Manager – CPU

Processes by CPU usage, temperature and clock speed; end a frozen app in one click.

<p align="center"><img src="screenshots/40-task-manager-cpu.png" alt="Task Manager – CPU" width="90%"></p>

<p align="center"><img src="screenshots/40-task-manager-desktop.jpg" alt="Task Manager – CPU on the desktop" width="100%"></p>

#### Memory

RAM use per app, plus cached and compressed memory.

<p align="center"><img src="screenshots/41-task-manager-memory.png" alt="Memory" width="90%"></p>

#### Performance

Live graphs for CPU, integrated GPU, discrete GPU, disks and network.

<p align="center"><img src="screenshots/42-task-manager-performance.png" alt="Performance" width="90%"></p>

#### Clock Tuning

Undervolt-style throttling for the CPU and discrete GPU on laptops that run hot, similar to ThrottleStop but working on any machine. Auto mode steps down at 75/80/90/100 °C, and the machine always runs at 100% for the first 3 minutes after boot.

<p align="center"><img src="screenshots/43-task-manager-clock-tuning.png" alt="Clock Tuning" width="90%"></p>

### Lee Connect

#### Lee Connect – Second screen

Turn an Android phone or tablet into a real second monitor over Wi-Fi (virtual display driver included); quality scales up automatically on a good network.

<p align="center"><img src="screenshots/50-connect-second-screen.png" alt="Lee Connect – Second screen" width="90%"></p>

<p align="center"><img src="screenshots/50-connect-desktop.jpg" alt="Lee Connect – Second screen on the desktop" width="100%"></p>

#### Lee Glide

Share one mouse and keyboard across several PCs on the same Wi-Fi. Hold Ctrl + middle mouse button to open the machine wheel, and copy files between machines.

<p align="center"><img src="screenshots/51-connect-lee-glide.png" alt="Lee Glide" width="90%"></p>

#### Shared folder

A folder kept in sync between your PCs and phone; sync speed adapts to how busy the CPU is.

<p align="center"><img src="screenshots/52-connect-shared-folder.png" alt="Shared folder" width="90%"></p>

#### Remote desktop

Control your other Lee Dock machines over the Internet, with a Cloudflare relay when a direct connection isn't possible.

<p align="center"><img src="screenshots/53-connect-remote-desktop.jpg" alt="Remote desktop on the desktop" width="100%"></p>

#### Phone apps

Open any app from your Android phone in its own window on the PC, over Wi-Fi. Each app runs on a private virtual display on the phone, so the phone itself keeps working normally: it can sleep, take calls and be used as usual. Windows follow the Lee Dock design, resize freely, play the phone's sound on the PC and close the app on the phone when you close them. Requires Lee Connect for Android 0.3.4 or later (download at [leedock.net](https://leedock.net)); pair once, then switch it on from the phone with one tap.

### About This PC

#### About This PC

Computer name, processor, graphics, memory, storage, Windows build and Lee Dock version in one tidy window.

<p align="center"><img src="screenshots/60-about-this-pc.png" alt="About This PC" width="90%"></p>

<p align="center"><img src="screenshots/60-about-this-pc-desktop.jpg" alt="About This PC on the desktop" width="100%"></p>

### Apps

#### App Store

Install and update every Lee app and community apps. Updates always ask first and download only what changed; apps are registered with Windows like any other app.

<p align="center"><img src="screenshots/14-app-store.png" alt="App Store" width="90%"></p>

<p align="center"><img src="screenshots/14-app-store-desktop.jpg" alt="App Store on the desktop" width="100%"></p>

#### Lee Browser 2.0

A lightweight browser rebuilt in Rust on WebView2: tabs share one row with the address bar, built-in YouTube ad blocking, no background services.

<p align="center"><img src="screenshots/12-lee-browser.png" alt="Lee Browser 2.0" width="90%"></p>

<p align="center"><img src="screenshots/12-lee-browser-desktop.jpg" alt="Lee Browser 2.0 on the desktop" width="100%"></p>

#### Lee Browser toolbar

Everything in one row: window buttons, menu, Back | Forward, tabs, address bar and tools.

<p align="center"><img src="screenshots/12b-lee-browser-toolbar.png" alt="Lee Browser toolbar" width="100%"></p>

#### Lee Photo

Your photos and videos by date, album, people and places; fast to open and smooth to scroll.

<p align="center"><img src="screenshots/20-lee-photo.png" alt="Lee Photo" width="90%"></p>

<p align="center"><img src="screenshots/20-lee-photo-desktop.jpg" alt="Lee Photo on the desktop" width="100%"></p>

#### Lee Image Studio

Layer-based photo editing and design, with quick access to recent projects.

<p align="center"><img src="screenshots/21-lee-image-studio.png" alt="Lee Image Studio" width="90%"></p>

<p align="center"><img src="screenshots/21-lee-image-studio-desktop.jpg" alt="Lee Image Studio on the desktop" width="100%"></p>

#### Lee Music Studio

A music workstation (DAW) with multiple tracks, instruments and effects.

<p align="center"><img src="screenshots/22-lee-music-studio.png" alt="Lee Music Studio" width="90%"></p>

<p align="center"><img src="screenshots/22-lee-music-studio-desktop.jpg" alt="Lee Music Studio on the desktop" width="100%"></p>

#### Lee Video Studio

Video editing with a multi-track timeline, effects, titles and export.

<p align="center"><img src="screenshots/23-lee-video-studio.png" alt="Lee Video Studio" width="90%"></p>

<p align="center"><img src="screenshots/23-lee-video-studio-desktop.jpg" alt="Lee Video Studio on the desktop" width="100%"></p>

#### Lee Docs

A word processor that opens and saves Word files, with ready-made templates.

<p align="center"><img src="screenshots/24-lee-docs.png" alt="Lee Docs" width="90%"></p>

<p align="center"><img src="screenshots/24-lee-docs-desktop.jpg" alt="Lee Docs on the desktop" width="100%"></p>

#### Lee Sheets

Spreadsheets with formulas and formatting; opens and saves Excel files.

<p align="center"><img src="screenshots/25-lee-sheets.png" alt="Lee Sheets" width="90%"></p>

<p align="center"><img src="screenshots/25-lee-sheets-desktop.jpg" alt="Lee Sheets on the desktop" width="100%"></p>

#### Lee Slides

Presentations from templates; opens and saves PowerPoint files.

<p align="center"><img src="screenshots/26-lee-slides.png" alt="Lee Slides" width="90%"></p>

<p align="center"><img src="screenshots/26-lee-slides-desktop.jpg" alt="Lee Slides on the desktop" width="100%"></p>

#### Lee Facebook

Facebook in its own window with multiple accounts and Pages, plus an AI panel for planning posts.

<p align="center"><img src="screenshots/27-lee-facebook.png" alt="Lee Facebook" width="90%"></p>

<p align="center"><img src="screenshots/27-lee-facebook-desktop.jpg" alt="Lee Facebook on the desktop" width="100%"></p>

#### Lee TikTok

TikTok in an iPad-style frame: videos fill the whole window with rounded corners, and you can stay signed in to several accounts. It shares one web engine with the other Lee apps, so it stays light and pauses itself when minimised.

<p align="center"><img src="screenshots/28-lee-tiktok.png" alt="Lee TikTok" width="90%"></p>

<p align="center"><img src="screenshots/28-lee-tiktok-desktop.jpg" alt="Lee TikTok on the desktop" width="100%"></p>

#### Phone layout

Drag the window narrow and the app switches to a vertical, iPhone-style layout you can keep beside your work.

<p align="center"><img src="screenshots/28i-tiktok-phone.png" alt="Phone layout" width="32%"></p>

<p align="center"><img src="screenshots/28i-tiktok-phone-desktop.jpg" alt="Phone layout on the desktop" width="100%"></p>

#### Top bar (on hover)

Move the pointer to the top edge for the window buttons, Back | Forward, LIVE, the Explore / Following / For You tabs, search and your avatar. It hides again 2 seconds after the pointer leaves.

<p align="center"><img src="screenshots/28b-tiktok-top-bar.png" alt="Top bar (on hover)" width="100%"></p>

#### Bottom bar (on hover)

Move the pointer to the bottom edge for Home, Friends, Create, Inbox and Profile, just like the TikTok phone app.

<p align="center"><img src="screenshots/28c-tiktok-bottom-bar.png" alt="Bottom bar (on hover)" width="100%"></p>

#### Comments

Comments open right beside the video, so you can read and reply while it keeps playing.

<p align="center"><img src="screenshots/28d-tiktok-comments.png" alt="Comments" width="90%"></p>

#### Download videos

Right-click a video for playback speed, auto-scroll, floating player, captions and Download video. Download progress shows on the Dock's Downloads button.

<p align="center"><img src="screenshots/28h-tiktok-download-menu.png" alt="Download videos" width="45%"></p>

#### Menus in the top bar

Account: switch between and manage several TikTok accounts. View: For You, Following, Explore, LIVE and search. Go: Back / Forward, Home, Friends, Inbox, Profile and Create.

<p align="center"><img src="screenshots/28e-tiktok-menu-account.png" alt="Menus in the top bar" width="45%"></p>

<p align="center"><img src="screenshots/28f-tiktok-menu-view.png" alt="Menus in the top bar" width="45%"></p>

<p align="center"><img src="screenshots/28g-tiktok-menu-go.png" alt="Menus in the top bar" width="45%"></p>

#### Lee YouTube

YouTube in its own frame: the app's title bar merges with YouTube's own bar on frosted glass, and the video grid scrolls underneath it. Built-in ad blocking, multiple accounts and channels, and light/dark mode that follows Lee Dock.

<p align="center"><img src="screenshots/29-lee-youtube.png" alt="Lee YouTube" width="90%"></p>

<p align="center"><img src="screenshots/29-lee-youtube-desktop.jpg" alt="Lee YouTube on the desktop" width="100%"></p>

#### Lee YouTube top bar

Window buttons, menu, logo, Back | Forward, a compact frosted search box (a magnifier when the window is narrow), Download, Create, notifications and your YouTube avatar. As the window narrows, buttons fold away but search always stays; any empty spot on the bar drags the window.

<p align="center"><img src="screenshots/29b-youtube-top-bar.png" alt="Lee YouTube top bar" width="100%"></p>

#### Ad blocking

Turn ad blocking on or off per account from the Settings menu. It uses the same ad-blocking module as Lee Browser (requires Lee Dock).

<p align="center"><img src="screenshots/29g-youtube-menu-settings.png" alt="Ad blocking" width="45%"></p>

#### Download video or MP3

Press Download while watching: pick MP4 video at any resolution up to the best available, or audio-only MP3 with a quality setting. Files go to Downloads and progress shows on the Dock's Downloads button. DRM-protected videos can't be downloaded.

<p align="center"><img src="screenshots/29c-youtube-download.png" alt="Download video or MP3" width="90%"></p>

#### AI channel manager

Opened from the top-bar menu: an AI panel on the right (Claude by default, with your own key set in Lee Dock): read Analytics, plan strategy and scripts, optimise SEO titles / descriptions / tags, schedule publishing and reply to comments. Changes wait in an Approval queue, or can be applied automatically through the official YouTube Data API; a Notebook keeps your rules and plans.

<p align="center"><img src="screenshots/29d-youtube-ai.png" alt="AI channel manager" width="90%"></p>

#### Menus in the top bar

View: Home, Shorts, Subscriptions, You, History, YouTube Studio and Download this video. Account: About Lee YouTube, plus switching and managing several YouTube accounts.

<p align="center"><img src="screenshots/29e-youtube-menu-view.png" alt="Menus in the top bar" width="45%"></p>

<p align="center"><img src="screenshots/29f-youtube-menu-account.png" alt="Menus in the top bar" width="45%"></p>

#### Lee App Toolkit (Beta)

Chat with AI (Claude / ChatGPT / Gemini with your own API key) to create Lee Dock-standard apps and build exe/apk/deb right inside the app.

<p align="center"><img src="screenshots/70-toolkit.png" alt="Lee App Toolkit (Beta)" width="90%"></p>

<p align="center"><img src="screenshots/70-toolkit-desktop.jpg" alt="Lee App Toolkit (Beta) on the desktop" width="100%"></p>

#### Toolkit – New project

Pick the app type: Tauri 2, Rust + egui or .NET (WPF), with the pros and cons of each explained.

<p align="center"><img src="screenshots/71-toolkit-new-project.png" alt="Toolkit – New project" width="90%"></p>

#### Toolkit – GitHub & Publish

Push your source to GitHub, publish a zip release and submit the app to the leedock.net App Store.

<p align="center"><img src="screenshots/72-toolkit-github.png" alt="Toolkit – GitHub & Publish" width="90%"></p>

## Editions

| Edition | What's included |
|---|---|
| **Lee Dock Full** | Lee Dock + every Lee app |
| **Lee Dock Lite** | Lee Dock + the core apps: Lee Finder, Lee Browser, Lee Photo, App Store |

Both editions are free. Other apps can be installed and updated at any time from the App Store.

## Download and install

1. Go to **[leedock.net](https://leedock.net)** and choose **Full** or **Lite**.
2. Extract the `.zip` and run the installer inside.
3. Apps are installed and updated through the built-in **App Store**. Updates always ask first and download only what changed.

**Requirements:** Windows 10 version 2004 or later; Windows 11 x64 recommended. Runs smoothly on integrated graphics.

> Windows SmartScreen may show a warning because the software is new. Only download Lee Dock from [leedock.net](https://leedock.net).

## Bug reports and feedback

- In any Lee app: click your avatar, then **Bug reports & feedback**.
- On GitHub: [open a new issue](https://github.com/Lee-Dock/Lee-Dock/issues/new/choose) using the **Bug report** or **Feature request** template.
- Security vulnerabilities: please do **not** post them publicly, see [SECURITY.md](SECURITY.md).

## Privacy

Lee Dock runs on your PC. It shows no ads and sells no data. Lee App Toolkit only sends your chat messages to the AI provider you choose, using your own API key.

## License

Lee Dock is **free, closed-source software**; see [LICENSE.md](LICENSE.md). Some apps in the suite are based on open-source projects; full licenses and credits are available in each app's **Licenses & credits** section and in the `THIRD-PARTY-NOTICES` file shipped with the installer.

## Official channels

- Website: [leedock.net](https://leedock.net)
- YouTube: [LEE SHARE](https://www.youtube.com/@leesharevn)
- Facebook: [LEE SHARE](https://www.facebook.com/leesharevn)
- Email: huelightmedia@gmail.com

<p align="center"><sub>© 2026 Lee · Huelight Media</sub></p>
