<div align="center">

  <img src="assets/icon/iconaboutapp.png" width="140" height="140" alt="NIMIYO Downloader Logo" />

  <h1>🐥 NIMIYO Downloader</h1>

  <p align="center">
    <a href="README.md">
      <img src="https://img.shields.io/badge/🇺🇸%20English-6366f1?style=for-the-badge&labelColor=1e1e2e" alt="English" />
    </a>
    <a href="README_ID.md">
      <img src="https://img.shields.io/badge/🇮🇩%20Indonesia-00C48C?style=for-the-badge&labelColor=1e1e2e" alt="Indonesia" />
    </a>
  </p>

  <p align="center">
    <strong>Universal Native Android Media Downloader, Music Player &amp; Dual-Engine Lyrics Suite.</strong>
    <br />
    <em>Rebuilt from the ground up in 100% Native Kotlin &amp; Jetpack Compose.</em>
  </p>

  <p align="center">
    <a href="#-two-editions-nimiyo-vs-nimiyolite"><b>Editions</b></a> •
    <a href="#-features"><b>Features</b></a> •
    <a href="#-screenshots"><b>Screenshots</b></a> •
    <a href="#-supported-platforms"><b>Platforms</b></a> •
    <a href="#-lyrics--music-player"><b>Lyrics &amp; DSP</b></a> •
    <a href="#-building-from-source"><b>Build</b></a> •
    <a href="#-open-source--acknowledgements"><b>Credits</b></a> •
    <a href="#-legal-disclaimer--app-rules"><b>Legal</b></a>
  </p>

  <div align="center">
    <img src="https://img.shields.io/badge/Version-v3.0.0-6366f1?style=for-the-badge&logo=android&logoColor=white&labelColor=1e1e2e" alt="Version v3.0.0" />
    <img src="https://img.shields.io/github/downloads/nimidz/Nimiyo-Downloader/total?style=for-the-badge&color=00C48C&labelColor=1e1e2e&logo=github&label=Downloads" alt="Downloads" />
    <img src="https://img.shields.io/github/stars/nimidz/Nimiyo-Downloader?style=for-the-badge&color=f59e0b&labelColor=1e1e2e&logo=apachespark&label=Stars" alt="Stars" />
    <img src="https://img.shields.io/badge/License-GPL--3.0-ef4444?style=for-the-badge&labelColor=1e1e2e" alt="License GPL-3.0" />
    <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white&labelColor=1e1e2e" alt="Android 8.0+" />
    <img src="https://img.shields.io/badge/Languages-12_Countries-0ea5e9?style=for-the-badge&logo=googletranslate&logoColor=white&labelColor=1e1e2e" alt="12 Languages" />
    <a href="https://trakteer.id/nimidz"><img src="https://img.shields.io/badge/Support-Trakteer_☕-be1e2d?style=for-the-badge&logo=ko-fi&logoColor=white&labelColor=1e1e2e" alt="Support on Trakteer" /></a>
  </div>

  <p align="center">
    <img src="https://img.shields.io/badge/🇺🇸_EN_|_🇮🇩_ID_|_🇨🇳_ZH_|_🇯🇵_JA_|_🇸🇦_AR_|_🇻🇳_VI_|_🇹🇭_TH_|_🇰🇷_KO_|_🇪🇸_ES_|_🇧🇷_PT_|_🇲🇾_MS_|_🇮🇳_HI-1e1e2e?style=flat-square" alt="Supported App Languages" />
  </p>

  <br />

  <p align="center">
    <a href="https://github.com/nimidz/Nimiyo-Downloader/releases/latest">
      <img src="https://img.shields.io/badge/Download_NIMIYO_(yt--dlp_Native)-⬇️_~63_MB-4f46e5?style=for-the-badge&logo=android&logoColor=white" alt="Download Nimiyo Native" />
    </a>
    <a href="https://github.com/nimidz/Nimiyo-Downloader/releases/latest">
      <img src="https://img.shields.io/badge/Download_NimiyoLite_(Scraper)-⚡_~3.5_MB-059669?style=for-the-badge&logo=android&logoColor=white" alt="Download NimiyoLite" />
    </a>
  </p>

</div>

---

> [!CAUTION]
> **Not on Google Play:** Official APKs are only distributed via [**GitHub Releases**](https://github.com/nimidz/Nimiyo-Downloader/releases/latest).

> [!NOTE]
> **Why NIMIYO YTDLP Source Is Private & User Safety:** The **NIMIYO YTDLP** source code is kept private to prevent third parties from removing built-in content safety filters (`NimiyoContentGuard`) and misusing the `yt-dlp` engine. **NimiyoLite** remains open-source, and both official signed APKs are **100% safe** — zero ads, zero tracking/telemetry, and all downloads, history, and cookies stay strictly inside your device.

---

## ⚖️ Edition Differences: NIMIYO vs NimiyoLite

<div id="-two-editions-nimiyo-vs-nimiyolite">

*Both editions share the same DSP Music Player, MixTools FX, TTML/LRC Lyrics, Video Player, Image Viewer, and 12-language UI. Only the differences are listed below:*

| Difference | 🚀 **NIMIYO** (`com.nimiyo.dl`) | ⚡ **NimiyoLite** (`com.nimiyo.dllite`) |
| :--- | :--- | :--- |
| **Core Engine** | Built-in **`yt-dlp`** + **`FFmpeg`** + **`aria2c`** | Pure Kotlin **Scraper Engine** (`scrapr` by `@coflyn`) |
| **APK Size** | ~60 MB (`arm64-v8a`) | **~3.7 MB** (Universal) |
| **Supported Platforms** | **1,000+ websites** + local photo scrapers | **16 curated platforms** with multi-server fallback |
| **QuickSave** | **Direct / Analyze** toggle, custom format preset | **Analyze** overlay with live **Server Switcher** & auto-close toggle |
| **Advanced Tools** | Subtitles, SponsorBlock, Split Chapters, MKV/MP4, Custom CLI Args | Default server selector & lightweight local `Mp4Muxer` |
| **Private Content** | Built-in **WebView Cookie Vault** (`cookies.txt`) | Cookie-free public scraping |
| **Best For** | Power users, 4K/60fps, subtitles, 1000+ sites, private links | Low-storage devices, fast lightweight social downloads |

</div>

---

## 📸 Screenshots

<div align="center" id="-screenshots">

### 🚀 NIMIYO (`yt-dlp` Native Edition)

<img src="assets/screenshots/nimiyo-ytdlp/nimiyodl_navhome.jpg" alt="Nimiyo Home" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyodlversion_screenshot%20(4).jpg" alt="Nimiyo Direct Mode" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyo%20quicksave_versiondl%20(1).jpg" alt="QuickSave Analyze Mode" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyo%20quicksave_versiondl%20(2).jpg" alt="QuickSave Direct Mode" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyodl_navsetting.jpg" alt="Nimiyo Settings" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyodlversion_screenshot%20(3).jpg" alt="Engine Download Settings" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyodlversion_screenshot%20(2).jpg" alt="Subtitles SponsorBlock Custom Args" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyodlversion_screenshot%20(1).jpg" alt="Cookie Vault Settings" width="30%" />

---

### ⚡ NimiyoLite (Scraper Edition)

<img src="assets/screenshots/nimiyo-lite/nimiyolite_navhome.jpg" alt="NimiyoLite Home" width="30%" />
<img src="assets/screenshots/nimiyo-lite/nimiyoquicksave_versionlite.jpg" alt="NimiyoLite QuickSave" width="30%" />
<img src="assets/screenshots/nimiyo-lite/nimiyolite_navsetting.jpg" alt="NimiyoLite Settings" width="30%" />
<img src="assets/screenshots/nimiyo-lite/serverdefault_versilite.jpg" alt="Default Server per Platform" width="30%" />

---

### 🎵 Music Player, Dual-Engine Lyrics & History (Both Editions)

<img src="assets/screenshots/shared/navmusic_lite&dl.jpg" alt="Music Library" width="30%" />
<img src="assets/screenshots/shared/music_allscreenshot_versionlite&dl%20(6).jpg" alt="Now Playing Cover" width="30%" />
<img src="assets/screenshots/shared/music_allscreenshot_versionlite&dl%20(3).jpg" alt="TTML Dynamic Lyrics" width="30%" />
<img src="assets/screenshots/shared/music_allscreenshot_versionlite&dl%20(4).jpg" alt="Classic Synced LRC Lyrics" width="30%" />
<img src="assets/screenshots/shared/music_allscreenshot_versionlite&dl%20(2).jpg" alt="Lyrics Source Picker" width="30%" />
<img src="assets/screenshots/shared/music_allscreenshot_versionlite&dl%20(5).jpg" alt="MixTools FX" width="30%" />
<img src="assets/screenshots/shared/music_allscreenshot_versionlite&dl%20(1).jpg" alt="Custom Playlists" width="30%" />
<img src="assets/screenshots/shared/menggantikan_no7_dan_8%20(1).jpg" alt="Music Settings Playback &amp; Audio" width="30%" />
<img src="assets/screenshots/shared/menggantikan_no7_dan_8%20(2).jpg" alt="Playlist Button in Pill Tabs Setting" width="30%" />
<img src="assets/screenshots/shared/menggantikan_no7_dan_8%20(3).jpg" alt="Player Styling &amp; Custom Lyrics Backdrop" width="30%" />
<img src="assets/screenshots/shared/menggantikan_no7_dan_8%20(4).jpg" alt="Player Styling Lyrics &amp; Font Options" width="30%" />
<img src="assets/screenshots/shared/Screenshot_2026-11-26-01-08-59-386_com.nimiyo.dllite.jpg" alt="Custom Media Lyrics Backdrop Live" width="30%" />
<img src="assets/screenshots/shared/navhistory_lite&dl.jpg" alt="Download History" width="30%" />

</div>

---

## ✨ Highlights

<div align="center" id="-features">

<table>
  <tr>
    <td width="50%" valign="top">
      <div align="left">
        <h3>📥 Downloading &amp; QuickSave</h3>
        <ul>
          <li><b>Analyze &amp; Direct Modes:</b> Pick exact streams or one-tap preset downloads.</li>
          <li><b>Nimiyo QuickSave:</b> Floating share sheet for instant downloads from any app.</li>
          <li><b>Photo Carousels:</b> Full-res galleries from TikTok, IG, Pixiv, Threads, RedNote, and Pinterest.</li>
          <li><b>Spotify &amp; Apple Music:</b> Official audio matching with ID3 &amp; cover-art tagging.</li>
        </ul>
      </div>
    </td>
    <td width="50%" valign="top">
      <div align="left">
        <h3>🎵 Music Player &amp; DSP</h3>
        <ul>
          <li><b>Offline Library:</b> Tabs for NIMIYO, Songs, Artists, Albums, and Custom Playlists.</li>
          <li><b>Player Styling:</b> Custom Media backdrop (Image/GIF/WebP/Video with Zoom, Blur &amp; Fade) and custom <code>.ttf</code>/<code>.otf</code> fonts.</li>
          <li><b>MixTools FX:</b> Speed/Pitch (60%–140%), 2D Reverb XY Pad + Echo, Gain Boost (+9 dB), Mono Audio.</li>
          <li><b>Smart Guards:</b> Headset/Bluetooth/Call controls, Low Battery Auto-Stop, Gradual Sleep Timer.</li>
        </ul>
      </div>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <div align="left" id="-lyrics--music-player">
        <h3>🎤 Dual-Engine Lyrics (TTML &amp; LRC)</h3>
        <ul>
          <li><b>TTML &amp; LRC:</b> Per-character/word sweep, duet alignment, backing vocals, and translations.</li>
          <li><b>Multi-Provider:</b> KuGou Studio, LRCLIB, Boidu TTML, BetterLyrics TTML, Paxsenix Apple TTML.</li>
          <li><b>Built-in Tools:</b> Adjustable size, Tap-to-Seek, and <code>.lrc</code>/<code>.ttml</code> Editor, Importer &amp; Exporter.</li>
        </ul>
      </div>
    </td>
    <td width="50%" valign="top">
      <div align="left">
        <h3>🎨 UI, Storage &amp; Viewers</h3>
        <ul>
          <li><b>3 UI Styles:</b> Material 3, Soft UI, and Neobrutalism + Dark/Light/Dynamic colors.</li>
          <li><b>12 Languages &amp; SAF:</b> Custom folders per media type (Video, Audio, Images, SD Card).</li>
          <li><b>Built-in Viewers:</b> ExoPlayer video player, pinch-to-zoom image viewer, and content guard.</li>
        </ul>
      </div>
    </td>
  </tr>
</table>

</div>

---

## 🌐 Supported Platforms

<div id="-supported-platforms">

- **16 Core Platforms:** YouTube & Shorts, TikTok, Instagram, Spotify, Apple Music, SoundCloud, X/Twitter, Facebook, Pinterest, Threads, Pixiv, RedNote, Douyin, Bilibili, Bandcamp, Shopee Video.
- **1,000+ Additional Sites (NIMIYO YTDLP):** Twitch, Vimeo, Reddit, Dailymotion, Niconico, VK, Kick, Rumble, etc. via `yt-dlp`.

</div>

---

## 🌐 Connect with Developer

📸 [Instagram](https://instagram.com/nimidzy) • 🎵 [TikTok](https://tiktok.com/@nimidz) • 🎬 [YouTube](https://youtube.com/@nimidz) • 🐙 [GitHub](https://github.com/nimidz) • ☕ [Trakteer](https://trakteer.id/nimidz)

---

## 📜 Disclaimer & Acknowledgements

<div id="-legal-disclaimer--app-rules">

> [!WARNING]
> Intended strictly for **personal, offline archiving, and educational use**. Users are responsible for respecting platform Terms of Service and copyright laws. Built-in `NimiyoContentGuard` blocks adult (18+), gore, hate speech, and illegal content.

</div>

<div id="-open-source--acknowledgements">

- **Developer:** [**nimidz**](https://github.com/nimidz) • **Scraper Engine:** `scrapr` by [**@coflyn**](https://github.com/coflyn)
- **Engines & Stack:** `yt-dlp`, `youtubedl-android`, `FFmpeg`, `aria2c`, Kotlin, Jetpack Compose, AndroidX Media3, Coil, OkHttp, Jsoup
- **License:** GPL-3.0 • © 2026 **NIMIYO** (`nimidz`)

</div>

---

<div align="center">
  <sub>Licensed under GPL-3.0 • Made with passion for media freedom. © 2026 NIMIYO.</sub>
</div>

