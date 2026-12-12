# Geseki Bridge Plugin for OBS Studio

The local OBS Studio bridge for TikTok LIVE streams and interactive overlays. Real-time TikTok LIVE events, native Now Playing (Windows SMTC and Linux MPRIS), Indonesian donation webhooks, a stealth background Chatbot, a viewer System Point loyalty engine, automatic OBS backups, built-in widget and product docks, Geseki OBS Theme live sync and installer, the Install Product manager with Polaroid Snapshot, Printer Job Done, and GTA VI Scene Collection, in-app Send Feedback, a 1-day Pro trial option, isolated multi-OBS support, and a full OBS WebSocket v5 Vendor API. All in one lightweight plugin.

Built for [Sekisungkarak](https://sekisungkarak.web.id) overlay widgets, and runs completely locally inside OBS Studio with no external bridge server to configure.

---

## Table of Contents

1. [The Geseki Bridge Menu](#the-geseki-bridge-menu)
2. [TikTok Connection and Multi-OBS Bridge](#tiktok-connection-and-multi-obs-bridge)
3. [Geseki Bridge Settings](#geseki-bridge-settings)
4. [Geseki OBS Theme](#geseki-obs-theme)
5. [Install Product (Pro)](#install-product-pro)
6. [Geseki Widget Docks](#geseki-widget-docks)
7. [Now Playing (SMTC and MPRIS)](#now-playing-smtc-and-mpris)
8. [Backup and Restore](#backup-and-restore)
9. [WebSocket API](#websocket-api)
10. [Help, Updates, and Pro License](#help-updates-and-pro-license)
11. [Download and Installation](#download-and-installation)
12. [Support](#support)

---

## The Geseki Bridge Menu

Geseki Bridge adds its own top-level menu in the OBS Studio menu bar. Every window opens modeless so you can keep working in OBS while adjusting settings.

- **TikTok Connection.** Connect OBS directly to a TikTok LIVE room and configure the local bridge port.
- **Settings.** Opens the unified settings window with a left sidebar covering Backup, Chatbot, Donation Integration, and System Point.
- **Geseki OBS Theme.** Opens the Geseki OBS Theme showcase and built-in ZIP installer dialog.
- **Install Product.** Opens the product manager with a built-in `.zip` pack installer and native OBS products including Polaroid Snapshot, Printer Job Done, and GTA VI Scene Collection (Pro). Also available as a compact dock under **Docks > Geseki Products**.
- **Help submenu:**
  - **Features:** Overview of every Free and Pro feature included in the plugin, your active local bridge endpoint, and quick-launch buttons.
  - **WebSocket API:** Interactive reference for all 36 vendor commands with copy-ready snippets for OBS Raw JSON (`CallVendorRequest`), Streamer.bot C#, and SAMMI.
  - **Check for Updates:** Checks GitHub Releases for newer plugin builds and shows release notes with a direct download link. Also runs automatically at OBS startup.
  - **Send Feedback:** Report bugs, request features, or send suggestions directly from OBS with optional system info attached.
  - **About Me:** Creator profile, installed version, GitHub Releases link, official links, and project support links.

---

## TikTok Connection and Multi-OBS Bridge

Connect your TikTok LIVE room in one click with nothing extra to install.

- **Direct WebSocket connection.** Enabled by default. Connects straight to TikTok LIVE without requiring an external signing service or daily quota.
- **Euler Stream fallback.** Used automatically if the direct path cannot connect, with an optional API key field to raise rate limits.
- **Real-time events.** Streams Chat, Gifts, Likes, Follows, Shares, Super Fan / Sub events, real-time follower counts, and Fan Club level upgrades (`fanClubUpgrade`) to connected overlays.
- **Instant Connect / Disconnect.** Connect or switch rooms live without saving or closing the dialog, plus an optional **Connect automatically when OBS starts** toggle.
- **Local Bridge Server.** Single loopback endpoint (`ws://127.0.0.1:47800/ws`, configurable port) serving WebSocket events, HTTP health/status routes, artwork caching, and local file exports.
- **Multi-OBS Isolation.** Run 2 or more OBS Studio instances simultaneously with automatic port fallback, isolated per-instance TikTok sidecars, and per-instance dock port injection so separate streams never conflict.

---

## Geseki Bridge Settings

One unified modeless dialog with four sidebar sections arranged alphabetically.

### Backup
Configure daily automatic OBS backups on startup, snapshot retention count, custom backup/sync folder, one-click manual backups, and restore selection.

### Chatbot (Pro)
Stealth background TikTok LIVE chatbot that sends chat replies without popping visible browser windows over your stream.

- **Pinned Control Strip.** Enable or disable the chatbot globally, check signed-in bot account status (`Sign in` / `Sign out`), and monitor the connected live room.
- **Live Console.** Send manual messages immediately with selectable priority (`Normal` or `Reply / Priority`), configurable anti-spam rate limiting (`1` to `5` messages per 15 seconds), and a live delivery log.
- **Commands.** Manage custom `!command` replies with search filtering, `{user}` mention placeholders, permission roles (`Everyone`, `Followers Only`, `Fan Club Members`, `Subscribers / Super Fan`, `Moderators Only`), and per-user or global cooldowns.

### Donation Integration (Pro)
Live donation webhook relay with individual platform tabs for seven Indonesian creator platforms:

- **BagiBagi**
- **Saweria** (auto-generated unique webhook URL with Copy, Show, and Regenerate controls)
- **Sibagi**
- **SociaBuzz**
- **Tako**
- **TipTap**
- **Trakteer**

Each platform has an independent enable toggle, ready-to-copy webhook URL, and masked token/key input.

### System Point (Pro)
Built-in viewer loyalty and leveling engine running locally inside OBS.

- **Points and Levels.** Configure your custom currency name, point rewards for Coins/Gifts, Chat messages, Shares, Likes (with threshold), and Subscriptions, plus level-up requirements and multipliers.
- **Leaderboard and Users.** Searchable per-streamer viewer table with rank, points, level, manual **Modify Points**, selective **Delete**, and **Reset All Points** controls.
- **Chat Commands.** Toggle and customize the `!score` (check points/level) and `!send` (transfer points to another viewer) command names and reply templates with live preview and placeholders (`{user}`, `{points}`, `{currency}`, `{level}`).

---

## Geseki OBS Theme

Geseki Bridge includes a dedicated **Geseki OBS Theme** showcase, built-in ZIP installer, and real-time theme synchronization across OBS and your overlays.

### Showcase and Built-in ZIP Installer
Open **Geseki Bridge > Geseki OBS Theme** from the OBS menu bar to preview and install the theme without any external extraction tool:

- **Three curated variants.** Preview **Obsidian** (Warm Obsidian and Brushed Gold), **Midnight** (Deep Indigo and Rose Pink), and **Slate** (Dark Charcoal and Electric Blue) side by side.
- **Drag-and-drop ZIP install.** Select your downloaded theme `.zip` via the file picker or drop it directly onto the dialog window.
- **Automatic OBS themes detection.** Automatically finds your OBS `themes/` directory on Windows (Standard and Portable) and Linux (Native and OBS Flatpak), auto-selects the theme on restart, and includes one-click uninstall.
- **Official links.** Direct shortcuts to get **Geseki OBS Theme** on [**Lynk.id**](https://lynk.id/rizkiasnawi/mmjzlreexgk2) or [**Patreon**](https://www.patreon.com/c/sekisungkarak).

### Live Theme Synchronization
When a **Geseki OBS Theme** variant is active in OBS Studio, Geseki Bridge automatically syncs its palette and accent colors in real time across:

- Every Geseki Bridge dialog and native window titlebar on Windows (DWM).
- Embedded CEF widget dock borders, `obs-multi-rtmp` dock borders, and tabified dock corners.
- The local `/sessions` page, the `GET /theme` HTTP endpoint, and WebSocket `theme` events so connected Sekisungkarak widgets match your OBS theme automatically.

---

## Install Product (Pro)

Open **Geseki Bridge > Install Product** from the OBS menu bar, or dock it anytime via **Docks > Geseki Products** (with a compact product dropdown switcher), to install and manage native OBS products with zero manual scene wiring.

### Install from ZIP
Drag and drop any compatible Sekisungkarak product `.zip` pack (or browse to select one) to inspect package metadata, choose a camera source if needed, and install directly into your current OBS scene collection.

### Polaroid Snapshot (Pro)
A one-click native OBS camera snapshot overlay supporting **Classic Polaroid**, **Missing Poster**, and **GTA VI - Vice City Neon** (unlocked with GTA VI Scene Collection) styles, complete with 3-2-1 countdown, flash, shutter SFX, built-in native GPU drop shadow, and animated drop-in.

- **Setup tab.** Checks required OBS plugins (`Move`, `Source Clone`, and `Freeze Filter`), picks your camera source, opens the interactive **Canvas Editor** with color-accurate GPU preview (including 10-bit/HDR monitors) for live framing and crop, chooses **Auto / Vertical / Landscape** canvas layout, configures resting corner and hold duration, and filters **Target Scenes** with include/exclude scene picking.
- **Style tab.** Switch between **Classic Polaroid**, **Missing Poster**, and **GTA VI - Vice City Neon** styles (with separate caption/bottom text templates using `{user}`, `{username}`, `{gift}`, `{amount}`), customize typography, Countdown (3-2-1), Camera Flash, Sound Effects, **SFX Audio Monitoring** (hear beep/shutter locally in OBS), and optional custom frame or audio assets.
- **Triggers tab.** Configures automatic viewer triggers for TikTok Gifts, Donations, Likes, Followers, Fan Club, Subscribers, Super Fan, and System Points with AND/OR condition matching and a clean trigger queue.
- **Discord tab.** Optionally uploads every captured snapshot as a clean PNG directly to a Discord channel via webhook with customizable message templates.

### Printer Job Done (Pro)
Automatic thermal receipt printer and Discord PNG generator for TikTok LIVE events and Indonesian donations, with no extra OBS plugins required.

- **Setup tab.** Auto-detects **58mm / 80mm ESC/POS** thermal printers (USB or Wi-Fi/LAN), regular **Windows printers**, or runs in **Discord-Only Mode** (no physical printer needed), complete with a live queue and test print controls.
- **Receipt tab.** Live receipt preview supporting **Compact Mini** and **Society** styles, custom store header/footer, visible receipt sections, and customizable **Job Done** rubber stamps.
- **Triggers tab.** Trigger prints automatically on TikTok LIVE events (Gifts, Follows, Likes, Shares, Subs, Super Fans) and supported donation platforms with minimum coin/amount thresholds.
- **Discord tab.** Send stylized receipt PNGs straight to a Discord channel via webhook alongside or instead of physical printing.

### GTA VI Scene Collection (Pro)
A one-click native 5-scene OBS collection (`GTA VI - Starting Soon`, `GTA VI - BRB`, `GTA VI - Ending`, `GTA VI - Just Chatting`, and `GTA VI - Gameplay`) supporting automatic **16:9 Landscape** and **9:16 Vertical** layouts, custom GPU **Hex Dissolve** scene transitions, **Frosted Glass Bars**, and live widget palette synchronization via `GET /gtavi/palette`.

- **Setup tab.** Picks your camera source, canvas orientation (**Auto**, **16:9**, or **9:16**), gameplay capture mode, and gameplay webcam corner, with non-destructive install, update, and uninstall controls that preserve user-added OBS sources and layouts.
- **Style tab.** Switch between four built-in palettes (**Vice Nights**, **Cyber Acid**, **Leonida Sunset**, and **Ocean Drive Teal**) or **Custom Dual-Neon** swatches, configure **Frosted Glass Bars** (enable toggle, opacity, blur, accent strip, gameplay peek), and tune GPU **Hex Dissolve** duration, speed, and sweep direction.
- **Intermission tab.** Choose between **Miami Horizon (Sun & Palms)** and **Hex Mosaic (Camera)** backdrops, customize unified **Text & Typography** (`All Text`, `Title`, `Brand`, `Countdown`) with bundled Pricedown and display fonts, and set Starting Soon / Ending countdown timers with automatic scene switching.
- **Overlays tab.** Toggle pre-wired Sekisungkarak widgets (**Dynamic Island Alert**, **Multi Goals Card**, **Live Q&A**, **Tower Chat**, **Advanced Follower Goals**, and **GTA VI Polaroid Snapshot** integration) and mount **Custom Scene Overlays** (glass bars, title text, brand, backdrop, webcam, and widgets) onto any non-GTA VI OBS scene.

---

## Geseki Widget Docks

A single built-in OBS dock (**Geseki Widget Docks**) to open, switch, and configure Sekisungkarak overlay widgets directly inside OBS Studio.

- **Live widget switcher.** Switch between Dynamic Island Alert, Live Q&A, Tower Chat, Multi Goals Card, Advanced Follower Goals, and other widgets without cluttering OBS with multiple custom browser docks.
- **Automatic bridge injection.** Passes the active instance's local bridge port and OBS WebSocket parameters automatically so widgets connect out of the box even across multiple OBS instances.
- **Automatic Pro unlock.** Activating a Geseki Bridge Pro License automatically unlocks Pro widgets across the dock.

---

## Now Playing (SMTC and MPRIS)

Reads your currently playing track title, artist, playback status, and album artwork straight from the operating system with zero external tray apps.

- **Windows.** Native Windows System Media Transport Controls (SMTC) via WinRT.
- **Linux.** Native D-Bus MPRIS (`org.mpris.MediaPlayer2.*`) integration.
- **Active Audio Sources.** Visit `http://127.0.0.1:47800/sessions` to view active media players and copy their app IDs for widget filtering.

---

## Backup and Restore

Keep your OBS configuration and widget settings safe without bloating backup archives with browser caches, logs, or `chatbot-profile` data.

- **Automatic daily backups.** Runs automatically when OBS starts (at most once per day) and keeps the latest N snapshots.
- **Manual snapshots.** Click **Back Up Now** anytime from Settings > Backup or trigger `BackupNow` over OBS WebSocket.
- **Custom sync folder.** Store snapshots in the default folder or point them to a synced directory (OneDrive, Google Drive, Syncthing, or NAS).
- **One-click Restore.** Browse available snapshots from **Restore From Backup** with confirmation before overwriting current files.

---

## WebSocket API

36 vendor commands registered under the `geseki-bridge` obs-websocket v5 vendor namespace. Call them from StreamUP toolbar buttons, SAMMI, Streamer.bot, Touch Portal, Stream Deck, or any obs-websocket v5 client using `CallVendorRequest` (`vendorName: "geseki-bridge"`).

An interactive command reference with copy-ready snippets for **OBS Raw JSON** (`CallVendorRequest`), **Streamer.bot C#** (`CPH.ObsSendRaw`), and **SAMMI** is available inside OBS under **Geseki Bridge > Help > WebSocket API**.

### Dialogs
- `OpenTikTokConnection`. Opens or raises the TikTok Connection window.
- `OpenSettings`. Opens or raises the unified Settings window. Optional fields: `page` (`"backup"`, `"chatbot"`, `"donation"`, `"points"`) and `tab` (integer sub-tab index, e.g. `0` for Chatbot Live Console or `1` for Commands).
- `OpenBackup`. Opens Settings directly on the Backup page.
- `OpenChatbot`. Opens Settings directly on Chatbot > Live Console.
- `OpenChatbotCommands`. Opens Settings directly on Chatbot > Commands.
- `OpenDonation`. Opens Settings directly on Donation Integration.
- `OpenPoints`. Opens Settings directly on System Point.
- `OpenProLicense`. Opens or raises the Geseki Bridge Pro License dialog.
- `CheckForUpdates`. Opens the Check for Updates window and runs an immediate check.
- `OpenFeatures`. Opens the Features overview window.
- `OpenWebSocketApi`. Opens or raises the interactive WebSocket API reference window.
- `OpenFeedback`. Opens or raises the Send Feedback window.
- `OpenAbout`. Opens the About Me window.
- `OpenObsTheme`. Opens or raises the Geseki OBS Theme showcase and ZIP installer window.
- `OpenInstallProduct`. Opens or raises the Install Product dialog (Polaroid Snapshot, Printer Job Done, GTA VI Scene Collection, and product ZIP packs).

### Controls
- `ConnectTikTok`. Connects to TikTok LIVE using saved settings, or overrides them with optional `username`, `apiKey`, and `direct` (boolean) fields.
- `DisconnectTikTok`. Disconnects the active TikTok LIVE room session.
- `SetChatbotEnabled`. Enables or disables the Chatbot globally. Requires boolean `enabled`.
- `ToggleChatbot`. Toggles the current Chatbot enabled state and returns the new `enabled` boolean.

### Products (Polaroid Snapshot and ZIP Packs Pro)
- `TriggerPolaroid`. Triggers the Polaroid Snapshot overlay immediately with optional viewer caption placeholders (`user`, `username`, `gift`, `amount`).
- `GetPolaroidStatus`. Returns Polaroid Snapshot installation state, auto-trigger flag, target scene, and pending queue count.
- `SetPolaroidAutoTrigger`. Enables or disables Polaroid Snapshot live auto-trigger conditions. Requires boolean `enabled`.
- `TogglePolaroidAutoTrigger`. Toggles Polaroid Snapshot live auto-trigger and returns the new `enabled` boolean.
- `ResetPolaroid`. Resets the Polaroid animation queue and overlay state. Pass `resetConfig: true` to also reset settings to defaults.
- `InstallProductZip`. Installs a compatible Sekisungkarak product `.zip` pack into the current OBS scene collection. Requires `zipPath` and accepts an optional `cameraSource`.

### Products (GTA VI Scene Collection Pro)
- `GetGtaViStatus`. Returns GTA VI Scene Collection installation state, orientation, active palette, backdrop, glass bars, titles, countdowns, transition, widget toggles, and custom scene overlays count.
- `InstallGtaVi`. Installs or updates the 5-scene GTA VI Scene Collection with optional setup, orientation (`auto`, `16x9`, `9x16`), palette, backdrop, glass bars, title, countdown, and Polaroid overrides.
- `SwitchGtaViScene`. Switches OBS Program to one of the 5 GTA VI scenes (`starting`, `chatting`, `gameplay`, `brb`, `ending`) using the configured GPU Hex Dissolve transition.
- `SkipGtaViCountdown`. Skips the active Starting Soon or Ending countdown and transitions immediately to the configured target scene (optional `scene` and `targetScene` overrides).
- `SetGtaViTheme`. Updates the GTA VI color palette, custom dual-neon colors, Frosted Glass Bars, or Intermission backdrop live across all scenes and mounted widgets.
- `SetGtaViTransition`. Updates GPU Hex Dissolve transition settings (`configureDissolveTransition`, `durationMs`, `dissolveSpeedPct`, `dissolveSweepMode`) live.
- `SetGtaViTitles`. Updates brand name, scene titles, and Starting Soon / Ending countdown timers or auto-switch targets live.
- `SetGtaViWidget`. Toggles mounted GTA VI widgets (`dynamicIsland`, `multiGoals`, `goalsOnStarting`, `goalsOnBrb`, `goalsOnEnding`, `liveQa`, `towerChat`, `followerGoalBar`, `includePolaroid`) live.
- `ResetGtaVi`. Re-syncs GTA VI widget presets to the active theme (`mode: "widget_presets"`, default) or resets all GTA VI settings to defaults (`mode: "config"`).

### Status and Backup
- `GetStatus`. Returns `version`, `port`, `configuredPort`, `tiktokState`, `tiktokUsername`, `sidecarRunning`, `chatbotEnabled`, `proLicensed`, `polaroidInstalled`, `polaroidTriggerEnabled`, and `gtaviInstalled`.
- `BackupNow`. Creates a manual backup snapshot immediately and returns `name` and `dir`.

---

## Help, Updates, and Pro License

- **Features.** Quick reference of Free and Pro capabilities, live local WebSocket endpoint, and shortcuts to TikTok Connection, Install Product, and Settings.
- **WebSocket API.** Interactive command reference with copyable snippets for OBS Raw JSON (`CallVendorRequest`), Streamer.bot C#, and SAMMI.
- **Check for Updates.** Runs silently on startup when a new release is available, or manually from `Geseki Bridge > Help > Check for Updates`.
- **Send Feedback.** Report a bug, request a feature, or send suggestions straight from `Geseki Bridge > Help > Send Feedback`.
- **About Me.** Version details, license info, and direct links to Sekisungkarak socials and support platforms.
- **Geseki Bridge Pro License.** Includes a **1-Day Free Trial** (1 click inside the Pro License dialog, once per PC, with seamless upgrade to Lifetime anytime; if a trial expires without upgrading, Pro product overlays are safely cleaned up automatically while preserving user configs). Lifetime per-PC licenses unlock Chatbot, Donation Integration, System Point, Install Product (Polaroid Snapshot, Printer Job Done, GTA VI Scene Collection, and ZIP packs), and Pro overlay widgets across all OBS installations on the same machine. Available via **Lynk.id** (Indonesia: QRIS, E-Wallet, Bank Transfer) or **Patreon** (International: Card, PayPal).

---

## Download and Installation

Download the latest release from the official **[GitHub Releases](https://github.com/sekisungkarak/geseki-bridge-plugin/releases)** page.

### Windows (64-bit)
- **Universal Windows Installer (Recommended, OBS 31 to 33+):** `geseki-bridge-<version>-windows-x64-Installer.exe`
- **Manual ZIP (OBS 33+):** `geseki-bridge-<version>-windows-x64-obs33.zip`
- **Manual ZIP (OBS 31 to 32):** `geseki-bridge-<version>-windows-x64-obs31-32.zip`

**Using the Universal Installer:**
1. Close **OBS Studio**.
2. Run `geseki-bridge-<version>-windows-x64-Installer.exe` and follow the prompts. It automatically detects both **Installed OBS** and **Portable OBS** (OBS 31 to 33+).
3. Reopen **OBS Studio**. A **Geseki Bridge** menu will appear in the top menu bar.

**Manual install (Portable or Custom OBS):**
1. Close **OBS Studio**.
2. Extract the ZIP matching your OBS version:
   - **OBS 33+ (`obs33.zip`):** Extract directly into your portable OBS folder (or `C:\ProgramData\obs-studio\` for installed OBS) so `plugins\geseki-bridge\` is in place.
   - **OBS 31 to 32 (`obs31-32.zip`):** Extract directly into your OBS installation folder so `obs-plugins\64bit\` and `data\obs-plugins\geseki-bridge\` merge cleanly.
3. Reopen **OBS Studio**.

### Linux (`x86_64` and OBS Flatpak)
- **Universal `.deb` (Ubuntu / Debian):** `geseki-bridge-<version>-x86_64-linux-gnu.deb`
- **Portable / Flatpak (`.tar.gz`):** `geseki-bridge-<version>-x86_64-linux-gnu.tar.gz`

**Ubuntu / Debian:**
```bash
sudo dpkg -i geseki-bridge-<version>-x86_64-linux-gnu.deb
```

**OBS Flatpak (`com.obsproject.Studio`):**
1. Extract `geseki-bridge-<version>-x86_64-linux-gnu.tar.gz` and copy the `geseki-bridge` folder into `~/.var/app/com.obsproject.Studio/config/obs-studio/plugins/`.
2. Grant MPRIS, album artwork, and background chatbot browser access once:
   ```bash
   flatpak override --user --talk-name=org.freedesktop.Flatpak --talk-name=org.mpris.MediaPlayer2.* --filesystem=/tmp com.obsproject.Studio
   ```

### Compatibility
- Supports **Windows 10 / 11 (64-bit)** and **Linux x86_64** (Ubuntu, Debian, and OBS Flatpak).
- Compatible with **OBS Studio 31, 32, and 33+**.
- The Chatbot feature requires Google Chrome or Microsoft Edge installed locally (on Linux, `xvfb` is also required for background mode).

---

## Support

Built and maintained by **Sekisungkarak**. If Geseki Bridge helps your stream, you can connect or support ongoing development below.

- [**Website**](https://sekisungkarak.web.id). Widgets, guides, and live dashboard.
- [**Doras.to**](https://doras.to/seki). All official creator links.
- [**Discord**](https://discord.gg/c5vDMWYhSt). Community support, updates, and chat.
- [**TikTok**](https://tiktok.com/@sekisungkarak). Stream demos and widget showcases.
- [**GitHub**](https://github.com/sekisungkarak). Releases and public projects.
- [**Patreon**](https://www.patreon.com/c/sekisungkarak). International memberships and Pro access.
- [**Saweria**](https://saweria.co/Sekisungkarak), [**Tako**](https://tako.id/Sekisungkarak/gift), [**SociaBuzz**](https://sociabuzz.com/sekisungkarak/support), [**Ko-fi**](https://ko-fi.com/sekisungkarak), [**PayPal**](https://paypal.me/sekisungkarak). Direct project support.

### Disclaimer

Geseki Bridge is an independent plugin developed by Sekisungkarak. It is not an official product of and is not affiliated with TikTok or the OBS Project. Use it in accordance with your streaming platform's community guidelines and terms of service.
