<div align="center">

  <img src="assets/icon/iconaboutapp.png" width="185" height="185" alt="NimiyoDL Logo" />

  <h1>
    <img src="assets/icon/music_icon.png" width="34" height="34" alt="Music" align="absmiddle" />
    &nbsp;NimiyoDL&nbsp;
    <img src="assets/icon/duck_chibi.png" width="36" height="36" alt="Duck" align="absmiddle" />
  </h1>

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
    <a href="#-edition-differences-nimiyo-vs-nimiyolite"><b>Editions</b></a> •
    <a href="#-features"><b>Features</b></a> •
    <a href="#-screenshots"><b>Screenshots</b></a> •
    <a href="#-supported-platforms"><b>Platforms</b></a> •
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
> **Not on Google Play:** Official APKs are only distributed via [**GitHub Releases**](https://github.com/nimidz/Nimiyo-Downloader/releases/latest). Any listing elsewhere is unofficial.

> [!NOTE]
> **Why NIMIYO YTDLP Source Is Private & User Safety:** The **NIMIYO YTDLP** source code is kept private so third parties cannot strip its built-in content safety filters (**NimiyoContentGuard**) and misuse the **yt-dlp** engine. **NimiyoLite** remains open-source, and both official signed APKs are **100% safe** — zero ads, zero tracking, and all downloads, history, and cookies stay strictly inside your device.

---

## ⚖️ Edition Differences: NIMIYO vs NimiyoLite

*Both editions share the exact same DSP Music Player, MixTools FX, TTML/LRC Lyrics, Video Player, Image Viewer, and 12-language UI. Only the differences are listed below:*

### 🚀 NIMIYO (**com.nimiyo.dl**)
- **Core Engine:** Built-in [**yt-dlp**](https://github.com/yt-dlp/yt-dlp), [**FFmpeg**](https://ffmpeg.org/), and [**aria2c**](https://aria2.github.io/)
- **APK Size:** ~60 MB (arm64-v8a) / ~54 MB (armeabi-v7a)
- **Platforms:** **1,000+ websites** plus local photo & carousel scrapers
- **QuickSave:** Instant **Direct / Analyze** switch and custom format presets
- **Advanced Tools:** Subtitles, SponsorBlock, Split Chapters, MKV/MP4, Custom CLI Args, and Stable/Nightly channel updater
- **Private Content:** Built-in **WebView Cookie Vault** (cookies.txt) for IG Stories, RedNote, and login-gated links
- **Best For:** Power users, 4K/60fps, subtitles, and 1,000+ sites

### ⚡ NimiyoLite (**com.nimiyo.dllite**)
- **Core Engine:** Pure Kotlin **Scraper Engine** (powered by **scrapr** by [**@coflyn**](https://github.com/coflyn))
- **APK Size:** **~3.7 MB** (Universal APK)
- **Platforms:** **16 curated social, video, music & art platforms** with multi-server fallback
- **QuickSave:** Fast **Analyze** overlay with live **Server Switcher**, **Settings shortcut**, and **auto-close toggle**
- **Media Tools:** Default server selector per platform and lightweight local **Mp4Muxer**
- **Private Content:** Cookie-free public scraping
- **Best For:** Low-storage devices and fast, lightweight social media downloads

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

## ✨ Features

### 📥 Downloading & Extraction
- **Dual-Mode Downloader:** Switch seamlessly between **Analyze Link** (choose resolution/format) and **Direct** (one-tap preset download).
- **Nimiyo QuickSave:** Share any link from TikTok, YouTube, Instagram, or X to download from a floating overlay without leaving your app.
- **Local-First Photo Carousels:** Downloads full-resolution multi-photo galleries directly from TikTok, Instagram, Pixiv, Threads, RedNote, and Pinterest.
- **Spotify & Apple Music:** Resolves official audio releases with per-track cover art and automatic ID3 tagging (Title, Artist, Album, Artwork).
- **Batch & Playlist Support:** Queue entire albums, playlists, or multi-photo posts in one tap.

### 🎵 Music Player & DSP Suite
- **Built-in Offline Library:** Dedicated tabs for **NIMIYO**, **Songs**, **Artists**, **Albums**, and **Custom Playlists** — with an option to swap any pill tab with **Playlist**.
- **Player Styling:** Customize the lyrics screen with **Custom Media** (Image, GIF, WebP, or muted looping Video with Zoom, Blur 0–25%, Opacity & edge fade), **Solid Black**, or **Album Blur**, plus custom **.ttf / .otf** fonts, weight, and text shadow.
- **MixTools FX:** Real-time **Speed FX** (60%–140% Slowed / SpeedUp) and **2D Acoustic Reverb XY Pad** with **Echo** control.
- **Audio Enhancement:** Volume Normalization, Gain Boost (up to +9 dB), and Mono Audio toggle.
- **Smart Playback Guards:** Pause on headset disconnect, auto-play on Bluetooth/headset, resume after phone call, **Low Battery Auto-Stop** (5%–50%), and **2.5s Gradual Sleep Timer**.

### 🎤 Dual-Engine Lyrics (TTML & LRC)
- **Independent Pipelines:** **TTML** (Apple Music style) and classic **LRC** never overwrite each other — if TTML is unavailable, LRC displays automatically.
- **TTML Reading Modes:** Choose **Per Character** wave sweep or **Per Word** highlighting.
- **Duet & Backing Vocals:** Supports duet alignment (**Align Left**, **Align Right**, **Split Duet**), accordion backing vocals, instrumental interlude dots, and translation/romanization sub-lines.
- **Multi-Provider Search:** **KuGou Studio**, **LRCLIB**, **Boidu TTML**, **BetterLyrics TTML**, and **Paxsenix Apple TTML**, plus built-in **.lrc / .ttml** Editor, Importer & Exporter.

### 🎨 UI/UX, Storage & Viewers
- **UI Themes & Colors:** **Material 3**, **Soft UI**, and **Neobrutalism** styles, Dark/Light/System theme, Dynamic Color, and custom accent palettes.
- **12 Built-in Languages:** English, Indonesian, Chinese, Japanese, Arabic, Vietnamese, Thai, Korean, Spanish, Portuguese, Malay, and Hindi.
- **Per-Media Custom Folders:** Separate SAF destination folders for **Video**, **Audio**, **Images**, and **SD Card**, plus platform subfolders and filename templates.
- **Built-in Viewers:** Hardware-accelerated ExoPlayer video viewer with 2-second auto-fade controls, pinch-to-zoom image viewer, and media type filters in Download History.

---

## 🌐 Supported Platforms

- **16 Core Platforms:** **YouTube & Shorts**, **TikTok**, **Instagram**, **Spotify**, **Apple Music**, **SoundCloud**, **X / Twitter**, **Facebook**, **Pinterest**, **Threads**, **Pixiv**, **RedNote / Xiaohongshu**, **Douyin**, **Bilibili**, **Bandcamp**, and **Shopee Video**.
- **1,000+ Additional Sites (NIMIYO YTDLP):** Twitch, Vimeo, Reddit, Dailymotion, Niconico, VK, Kick, Rumble, and more via **yt-dlp**.

---

## 🌐 Connect with Developer

<p align="left">
  <a href="https://instagram.com/nimidzy"><img src="https://img.shields.io/badge/Instagram-@nimidzy-E4405F?style=flat-square&logo=instagram&logoColor=white" alt="Instagram" /></a>
  <a href="https://tiktok.com/@nimidz"><img src="https://img.shields.io/badge/TikTok-@nimidz-000000?style=flat-square&logo=tiktok&logoColor=white" alt="TikTok" /></a>
  <a href="https://youtube.com/@nimidz"><img src="https://img.shields.io/badge/YouTube-@nimidz-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="YouTube" /></a>
  <a href="https://github.com/nimidz"><img src="https://img.shields.io/badge/GitHub-@nimidz-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://trakteer.id/nimidz"><img src="https://img.shields.io/badge/Support-Trakteer_☕-be1e2d?style=flat-square&logo=ko-fi&logoColor=white" alt="Trakteer" /></a>
</p>

---

## 📜 Legal Disclaimer & App Rules

> [!WARNING]
> **User Responsibility & Copyright**
>
> NIMIYO Downloader is intended strictly for **personal, offline archiving, and educational use**. Users are solely responsible for ensuring they have the right or permission to download any content and for complying with the Terms of Service of source platforms and applicable copyright laws in their jurisdiction.

### Built-in App Rules (NimiyoContentGuard)
To keep the application safe and responsible, NIMIYO enforces built-in URL and metadata filtering that blocks:
- **Adult / NSFW (18+) content**
- **Extreme violence & gore**
- **Hate speech & harassment**
- **Illegal or harmful content**

---

## 🤝 Open Source & Acknowledgements

- **Creator & Maintainer:** Built with ❤️ by [**nimidz**](https://github.com/nimidz)
- **Scraper Architecture:** Powered by **scrapr** engine concepts by [**@coflyn**](https://github.com/coflyn)
- **Download & Media Engines:**
  - [**yt-dlp**](https://github.com/yt-dlp/yt-dlp) & [**youtubedl-android**](https://github.com/yausername/youtubedl-android) (**yausername**)
  - [**FFmpeg**](https://ffmpeg.org/) & [**aria2c**](https://aria2.github.io/)
- **Lyrics Providers:**
  - **KuGou Studio**, **LRCLIB**, **Boidu TTML**, **BetterLyrics TTML**, & **Paxsenix Apple TTML**
- **Android Stack:**
  - [**Kotlin**](https://kotlinlang.org/), [**Jetpack Compose (Material 3)**](https://developer.android.com/compose), [**AndroidX Media3 / ExoPlayer**](https://developer.android.com/media/media3), [**Coil**](https://coil-kt.github.io/coil/), [**OkHttp**](https://square.github.io/okhttp/), & [**Jsoup**](https://jsoup.org/)

---

## ⚖️ License, Copyright & Trademark

- **License:** Distributed under the **GNU General Public License v3.0 (GPL-3.0)**.
- **Copyright:** © 2026 **NIMIYO** ([**nimidz**](https://github.com/nimidz)).
- **Trademark Notice:** All third-party platform names, logos, and trademarks (YouTube, TikTok, Instagram, Spotify, Apple Music, X/Twitter, Facebook, Pixiv, Threads, SoundCloud, etc.) belong to their respective owners. NIMIYO is an independent project and is not affiliated with, endorsed by, or sponsored by any of these platforms.
