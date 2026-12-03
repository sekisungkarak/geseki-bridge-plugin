# Geseki Bridge Plugin for OBS Studio

The local OBS Studio bridge for TikTok LIVE streams and interactive overlays. Real-time TikTok LIVE events, native Now Playing (Windows SMTC and Linux MPRIS), Indonesian donation webhooks, a stealth background Chatbot, a viewer System Point loyalty engine, automatic OBS backups, built-in widget docks, and a full OBS WebSocket v5 Vendor API. All in one lightweight plugin.

Built for [Sekisungkarak](https://sekisungkarak.web.id) overlay widgets, and runs completely locally inside OBS Studio with no external bridge server to configure.

---

## Table of Contents

1. [The Geseki Bridge Menu](#the-geseki-bridge-menu)
2. [TikTok Connection](#tiktok-connection)
3. [Geseki Bridge Settings](#geseki-bridge-settings)
4. [Geseki Widget Docks](#geseki-widget-docks)
5. [Now Playing (SMTC and MPRIS)](#now-playing-smtc-and-mpris)
6. [Backup and Restore](#backup-and-restore)
7. [WebSocket API](#websocket-api)
8. [Help, Updates, and Pro License](#help-updates-and-pro-license)
9. [Download and Installation](#download-and-installation)
10. [Support](#support)

---

## The Geseki Bridge Menu

Geseki Bridge adds its own top-level menu in the OBS Studio menu bar. Every window opens modeless so you can keep working in OBS while adjusting settings.

- **TikTok Connection.** Connect OBS directly to a TikTok LIVE room and configure the local bridge port.
- **Settings.** Opens the unified settings window with a left sidebar covering Backup, Chatbot, Donation Integration, and System Point.
- **Help submenu:**
  - **Features:** Overview of every Free and Pro feature included in the plugin, your active local bridge endpoint, and quick-launch buttons.
  - **Check for Updates:** Checks GitHub Releases for newer plugin builds and shows release notes with a direct download link. Also runs automatically at OBS startup.
  - **About Me:** Creator profile, installed version, GitHub Releases link, official links, and project support links.

---

## TikTok Connection

Connect your TikTok LIVE room in one click with nothing extra to install.

- **Direct WebSocket connection.** Enabled by default. Connects straight to TikTok LIVE without requiring an external signing service or daily quota.
- **Euler Stream fallback.** Used automatically if the direct path cannot connect, with an optional API key field to raise rate limits.
- **Real-time events.** Streams Chat, Gifts, Likes, Follows, Shares, Super Fan / Sub events, real-time follower counts, and Fan Club level upgrades (`fanClubUpgrade`) to connected overlays.
- **Instant Connect / Disconnect.** Connect or switch rooms live without saving or closing the dialog, plus an optional **Connect automatically when OBS starts** toggle.
- **Local Bridge Server.** Single loopback endpoint (`ws://127.0.0.1:47800/ws`, configurable port) serving WebSocket events, HTTP health/status routes, artwork caching, and local file exports.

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

## Geseki Widget Docks

A single built-in OBS dock (**Geseki Widget Docks**) to open, switch, and configure Sekisungkarak overlay widgets directly inside OBS Studio.

- **Live widget switcher.** Switch between Dynamic Island Alert, Live Q&A, Tower Chat, Multi Goals Card, Advanced Follower Goals, and other widgets without cluttering OBS with multiple custom browser docks.
- **Automatic bridge injection.** Passes local bridge and OBS WebSocket parameters automatically so widgets connect out of the box.
- **Automatic Pro unlock.** Activating a Geseki Bridge Pro License automatically unlocks Pro widgets across the dock.

---

## Now Playing (SMTC and MPRIS)

Reads your currently playing track title, artist, playback status, and album artwork straight from the operating system with zero external tray apps.

- **Windows.** Native Windows System Media Transport Controls (SMTC) via WinRT.
- **Linux.** Native D-Bus MPRIS (`org.mpris.MediaPlayer2.*`) integration.
- **Active Audio Sources.** Visit `http://127.0.0.1:47800/sessions` to view active media players and copy their app IDs for widget filtering.

---

## Backup and Restore

Keep your OBS configuration and widget settings safe without bloating backup archives with browser caches or logs.

- **Automatic daily backups.** Runs automatically when OBS starts (at most once per day) and keeps the latest N snapshots.
- **Manual snapshots.** Click **Back Up Now** anytime from Settings > Backup or trigger `BackupNow` over OBS WebSocket.
- **Custom sync folder.** Store snapshots in the default folder or point them to a synced directory (OneDrive, Google Drive, Syncthing, or NAS).
- **One-click Restore.** Browse available snapshots from **Restore From Backup** with confirmation before overwriting current files.

---

## WebSocket API

17 vendor commands registered under the `geseki-bridge` obs-websocket v5 vendor namespace. Call them from StreamUP toolbar buttons, SAMMI, Streamer.bot, Touch Portal, Stream Deck, or any obs-websocket v5 client using `CallVendorRequest` (`vendorName: "geseki-bridge"`).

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
- `OpenAbout`. Opens the About Me window.

### Controls
- `ConnectTikTok`. Connects to TikTok LIVE using saved settings, or overrides them with optional `username`, `apiKey`, and `direct` (boolean) fields.
- `DisconnectTikTok`. Disconnects the active TikTok LIVE room session.
- `SetChatbotEnabled`. Enables or disables the Chatbot globally. Requires boolean `enabled`.
- `ToggleChatbot`. Toggles the current Chatbot enabled state and returns the new `enabled` boolean.

### Status and Backup
- `GetStatus`. Returns `version`, `port`, `tiktokState`, `tiktokUsername`, `chatbotEnabled`, and `proLicensed`.
- `BackupNow`. Creates a manual backup snapshot immediately and returns `name` and `dir`.

---

## Help, Updates, and Pro License

- **Features.** Quick reference of Free and Pro capabilities, live local WebSocket endpoint, and shortcuts to TikTok Connection and Settings.
- **Check for Updates.** Runs silently on startup when a new release is available, or manually from `Geseki Bridge > Help > Check for Updates`.
- **About Me.** Version details, license info, and direct links to Sekisungkarak socials and support platforms.
- **Geseki Bridge Pro License.** Lifetime per-PC license that unlocks Chatbot, Donation Integration, System Point, and Pro overlay widgets across all OBS installations on the same machine. Available via **Lynk.id** (Indonesia: QRIS, E-Wallet, Bank Transfer) or **Patreon** (International: Card, PayPal).

---

## Download and Installation

Download the latest release from the official **[GitHub Releases](https://github.com/sekisungkarak/geseki-bridge-plugin/releases)** page.

### Windows (64-bit)
- **OBS 33+ Installer (Recommended):** `geseki-bridge-<version>-windows-installer.zip`
- **OBS 30 to 32 Legacy Installer:** `geseki-bridge-<version>-windows-installer-legacy.zip`
- **Portable / Manual Zip:** `geseki-bridge-<version>-windows-x64.zip`

**Using the installer:**
1. Close **OBS Studio**.
2. Download and extract the installer zip matching your OBS version.
3. Run the `.exe` installer and follow the prompts.
4. Reopen **OBS Studio**. A **Geseki Bridge** menu will appear in the top menu bar.

**Manual install (Portable OBS):**
1. Close **OBS Studio** and extract `geseki-bridge-<version>-windows-x64.zip`.
2. Copy the folder matching your OBS version:
   - **OBS 33+:** Copy `OBS 33/geseki-bridge` into `<OBS_DIR>/plugins/` (or `C:\ProgramData\obs-studio\plugins\` for installed OBS).
   - **OBS 30 to 32:** Copy the contents of `OBS 30-32/` directly into your OBS installation folder.
3. Reopen **OBS Studio**.

### Linux (`x86_64` and OBS Flatpak)
- **OBS 33+ (`.deb`):** `geseki-bridge-<version>-x86_64-linux-gnu.deb`
- **OBS 30 to 32 Legacy (`.deb`):** `geseki-bridge-<version>-x86_64-linux-gnu-legacy.deb`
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
- Compatible with **OBS Studio 30, 31, 32, and 33+**.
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
