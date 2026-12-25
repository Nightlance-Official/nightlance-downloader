<p align="center">
  <b>English</b> | <a href="README_TH.md">ภาษาไทย</a>
</p>

# Nightlance Downloader Pro

**A fast, low-memory Windows video & HLS stream downloader — up to 4K/8K queue downloading, read-only Smart Web Scanner, IDM-style history, 5-command AI Chat bridge, and a Soft-Landing license (30-day Pro trial + 720p Lite mode free forever, or One-Time Offline Pro License).**

- **Latest Release (Windows 64-bit):** [Download `NightlanceDownloader`](https://github.com/Nightlance-Official/nightlance-downloader/releases/latest)
- **Official Website:** [nightlance.pages.dev](https://nightlance.pages.dev) · [Plugin Hub (`#plugins`)](https://nightlance.pages.dev/#plugins)
- **Purchase Pro License Key / Official Page:** [Nightlance Official (Facebook)](https://www.facebook.com/NightlanceOfficial)
- **Companion Desktop Apps:** [Noah Ark AI Chat (Free Hub)](https://github.com/Nightlance-Official/noah-ark-ai-chat) · [Noah Ark Code Studio](https://github.com/Nightlance-Official/noah-ark-code-studio) · [Ark Image Gen](https://github.com/Nightlance-Official/ark-image-gen)

---

## Screenshots

<img width="1916" height="1334" alt="image" src="https://github.com/user-attachments/assets/82bc3350-41ba-4948-9c9b-39ffe9cc2dab" />

<img width="1922" height="1330" alt="image" src="https://github.com/user-attachments/assets/f35f6a05-7094-47b6-b9be-cb7ed9137327" />

---

## Why Nightlance Downloader Pro?

- **Ultra-Lightweight Native Desktop App:** Built natively for Windows with a minimal ~60–80 MB RAM footprint—no heavy Electron wrapper, no adware, no background browser extensions, and no telemetry.
- **Soft-Landing Licensing (Free-Forever `720p Lite` + 30-Day Pro Trial):** Test all Pro capabilities free for 30 days. If you choose not to upgrade after 30 days, the app never locks your history—it transitions smoothly into **Lite Mode (up to 720p downloads, free forever)**. Unlock full Pro permanently anytime with a one-time Ed25519 offline license key (no monthly subscription; reinstalling Windows on the same motherboard/CPU continues to accept your key).
- **Always Up to Date:** Includes a built-in one-click **`yt-dlp` engine updater** so site extractors stay current without waiting for a full application reinstall.

---

## Key Features

### 1. High-Speed Queue & HLS Stream Downloading (Up to 4K / 8K)
- **Direct URL & Batch Queue:** Paste single links or queue multiple videos/playlists with selectable target quality (**up to 4K / 8K** in Pro mode; up to **720p** in free-forever Lite mode) and audio-only extraction (`MP3` / `M4A`).
- **HLS (`.m3u8`) & Segmented Stream Support:** Downloads and merges adaptive video/audio streams cleanly into standard playable media files.
- **IDM-Style Download History:** Dedicated **History** tab to search, filter by status, open destination folders in Explorer, or re-queue past items cleanly.

### 2. Smart Web Scanner (Extension-Free Stream Detection)
- Inspect web pages using **Google Chrome, Microsoft Edge, or Brave** in an isolated, read-only workflow to detect direct media files and `.m3u8` HLS streams—without installing third-party browser extensions that monitor your daily browsing traffic.
- Preview detected stream resolutions/formats and send selected items straight to your download queue in one click.
- *Scope Notice:* Designed strictly for publicly accessible or user-authorized media streams and personal offline archiving. Does not bypass encrypted DRM protection (such as Widevine/PlayReady subscription streaming services).

### 3. Clean Native Windows UX
- **Live Bilingual UI (`English | ไทย`):** Switch interface language instantly in Settings without restarting.
- **Pure Black OLED & Light Themes:** Crisp `OLED #000000` and clean Light (`#f5f7fa`) themes with adjustable `11–18 pt` font scaling to match the entire Nightlance desktop suite.
- **Self-Contained & Portable-Friendly Settings:** Stores download history and configuration cleanly in `%LOCALAPPDATA%` so installing newer versions preserves your settings and license automatically.

### 4. Five-Command Plugin Bridge for Noah Ark AI Chat
Nightlance Downloader Pro works standalone and also includes a **5-command plugin bridge** (bundled inside `{app}\plugin\` with 1-click `--install-plugin` registration, and attached on Releases) for [Noah Ark AI Chat](https://github.com/Nightlance-Official/noah-ark-ai-chat):
- Search videos, inspect available resolutions/formats, check downloader queue status, download individual media/audio files, or **batch-queue up to 15 URLs in a single chat command** directly through your AI assistant.

---

## Installation, Soft-Landing Trial & Offline Pro Activation

1. Download the latest **`NightlanceDownloader_Setup`** installer from the [Releases page](https://github.com/Nightlance-Official/nightlance-downloader/releases/latest) and run the setup wizard (no separate Python installation required).
   > **Note on Windows SmartScreen:** Because this is an independent desktop release without a paid EV code-signing certificate, Windows may display a blue *"Windows protected your PC"* prompt on first run. Click **More info** -> **Run anyway** to proceed.
2. **30-Day Pro Trial & Free-Forever Lite Mode:** Launch the app to enjoy full Pro features (including 4K/8K & batch features) free for 30 days. After the trial period, the app continues working indefinitely in **720p Lite Mode** at zero cost.
3. **Connecting to Noah Ark AI Chat (Optional):** Click the 1-click plugin registration button in Settings (or install the `.zip` from the `{app}\plugin\` directory inside Noah Ark AI Chat's Plugin settings).
4. **Activating a Permanent Offline Pro License:**
   - Open **License Activation** in the app, copy your **Machine ID**, and message [Nightlance Official (Facebook)](https://www.facebook.com/NightlanceOfficial) to purchase a one-time Pro key.
   - Paste your received key to unlock full Pro permanently **100% offline** (reinstalling Windows on the same hardware continues to work with your existing key).
5. **Keeping Extractors & App Updated:** Use the built-in **Update `yt-dlp`** button whenever video platforms change their layout, or install newer `Setup` releases directly over your existing installation.

### System Requirements
- **OS:** Windows 10 / Windows 11 (64-bit)
- **RAM:** 4 GB minimum (uses ~60–80 MB RAM during normal operation)
- **Optional (for Smart Web Scanner):** Google Chrome, Microsoft Edge, or Brave installed on Windows.

---

## License & Open Source Notices

Nightlance Downloader Pro is proprietary software offering a free-forever Lite tier (720p), a 30-day Pro evaluation period, and permanent per-machine offline Pro licensing.

This application dynamically links to **Qt for Python (PySide6)** and **Qt6** libraries licensed under the **GNU Lesser General Public License v3.0 (LGPLv3)**. All Qt/PySide6 shared libraries (`.dll` / `.pyd`) remain separate, replaceable files inside the installation directory in compliance with LGPLv3 Section 4(d)(1). Third-party open-source notices (including `yt-dlp` and media processing components) are included in `THIRD-PARTY-LICENSES.txt` and viewable inside the application's **About / Open Source Licenses** menu.

---

## Contact & Support

- **Official Website:** https://nightlance.pages.dev
- **License Purchase & Official Page:** https://www.facebook.com/NightlanceOfficial
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/Nightlance-Official/nightlance-downloader/issues)
