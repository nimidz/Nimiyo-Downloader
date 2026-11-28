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
    <strong>Pengunduh Media Android Native Universal, Pemutar Musik &amp; Lirik Dual-Engine.</strong>
    <br />
    <em>Dibangun ulang sepenuhnya dengan 100% Native Kotlin &amp; Jetpack Compose — tanpa iklan, tanpa pelacak, tersedia dalam dua edisi.</em>
  </p>

  <p align="center">
    <a href="#-dua-edisi-nimiyo-vs-nimiyolite"><b>Edisi</b></a> •
    <a href="#-fitur-unggulan"><b>Fitur</b></a> •
    <a href="#-tangkapan-layar"><b>Screenshot</b></a> •
    <a href="#-platform-yang-didukung"><b>Platform</b></a> •
    <a href="#-lirik--pemutar-musik"><b>Lirik &amp; DSP</b></a> •
    <a href="#-cara-build-dari-source"><b>Build</b></a> •
    <a href="#-open-source--penghargaan"><b>Credits</b></a> •
    <a href="#-disclaimer-hukum--peraturan-aplikasi"><b>Legal</b></a>
  </p>

  <div align="center">
    <img src="https://img.shields.io/badge/Versi-v3.0.0-6366f1?style=for-the-badge&logo=android&logoColor=white&labelColor=1e1e2e" alt="Versi v3.0.0" />
    <img src="https://img.shields.io/github/downloads/nimidz/Nimiyo-Downloader/total?style=for-the-badge&color=00C48C&labelColor=1e1e2e&logo=github&label=Unduhan" alt="Unduhan" />
    <img src="https://img.shields.io/github/stars/nimidz/Nimiyo-Downloader?style=for-the-badge&color=f59e0b&labelColor=1e1e2e&logo=apachespark&label=Stars" alt="Stars" />
    <img src="https://img.shields.io/badge/Lisensi-GPL--3.0-ef4444?style=for-the-badge&labelColor=1e1e2e" alt="Lisensi GPL-3.0" />
    <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white&labelColor=1e1e2e" alt="Android 8.0+" />
    <img src="https://img.shields.io/badge/Bahasa-12_Negara-0ea5e9?style=for-the-badge&logo=googletranslate&logoColor=white&labelColor=1e1e2e" alt="12 Bahasa" />
    <a href="https://trakteer.id/nimidz"><img src="https://img.shields.io/badge/Dukung-Trakteer_☕-be1e2d?style=for-the-badge&logo=ko-fi&logoColor=white&labelColor=1e1e2e" alt="Dukung di Trakteer" /></a>
  </div>

  <p align="center">
    <img src="https://img.shields.io/badge/🇺🇸_EN_|_🇮🇩_ID_|_🇨🇳_ZH_|_🇯🇵_JA_|_🇸🇦_AR_|_🇻🇳_VI_|_🇹🇭_TH_|_🇰🇷_KO_|_🇪🇸_ES_|_🇧🇷_PT_|_🇲🇾_MS_|_🇮🇳_HI-1e1e2e?style=flat-square" alt="Bahasa Aplikasi yang Didukung" />
  </p>

  <br />

  <p align="center">
    <a href="https://github.com/nimidz/Nimiyo-Downloader/releases/latest">
      <img src="https://img.shields.io/badge/Unduh_NIMIYO_(yt--dlp_Native)-⬇️_~63_MB-4f46e5?style=for-the-badge&logo=android&logoColor=white" alt="Unduh Nimiyo Native" />
    </a>
    <a href="https://github.com/nimidz/Nimiyo-Downloader/releases/latest">
      <img src="https://img.shields.io/badge/Unduh_NimiyoLite_(Scraper)-⚡_~3.5_MB-059669?style=for-the-badge&logo=android&logoColor=white" alt="Unduh NimiyoLite" />
    </a>
  </p>

</div>

---

> [!CAUTION]
> **Tidak Ada di Google Play:** APK resmi hanya dibagikan melalui [**GitHub Releases**](https://github.com/nimidz/Nimiyo-Downloader/releases/latest).

> [!NOTE]
> **Kenapa Source Code NIMIYO YTDLP Tidak Dipublikasikan & Jaminan Keamanan:** Source code versi **NIMIYO YTDLP** sengaja disimpan privat agar filter keamanan konten bawaan (`NimiyoContentGuard`) tidak dihapus atau disalahgunakan oleh pihak ketiga. Source code **NimiyoLite** tetap terbuka, dan kedua APK resmi di GitHub Releases **100% aman** — bebas iklan, bebas pelacak/telemetri, serta seluruh unduhan, riwayat, dan cookie tersimpan sepenuhnya secara lokal di perangkat Anda.

---

## ⚖️ Perbedaan Edisi: NIMIYO vs NimiyoLite

<div id="-dua-edisi-nimiyo-vs-nimiyolite">

*Kedua edisi memiliki Pemutar Musik DSP, MixTools FX, Lirik TTML/LRC, Video Player, Image Viewer, dan 12 bahasa yang sama. Berikut perbedaannya:*

| Perbedaan | 🚀 **NIMIYO** (`com.nimiyo.dl`) | ⚡ **NimiyoLite** (`com.nimiyo.dllite`) |
| :--- | :--- | :--- |
| **Mesin Utama** | **`yt-dlp`** + **`FFmpeg`** + **`aria2c`** bawaan | **Scraper Kotlin** murni (`scrapr` oleh `@coflyn`) |
| **Ukuran APK** | ~60 MB (`arm64-v8a`) | **~3.7 MB** (Universal) |
| **Dukungan Situs** | **1.000+ situs** + scraper foto lokal | **16 platform utama** dengan multi-server otomatis |
| **QuickSave** | Switch **Direct / Analisis** langsung & preset format | Overlay **Analisis** + **Pengganti Server** & tutup otomatis |
| **Fitur Lanjutan** | Subtitle, SponsorBlock, Split Chapters, MKV/MP4, Custom CLI | Pemilih server default & muxer MP4 lokal (`Mp4Muxer`) |
| **Konten Privat** | **WebView Cookie Vault** (`cookies.txt`) | Scraping publik tanpa cookie |
| **Cocok Untuk** | Power user, 4K/60fps, subtitle, 1000+ situs, link privat | HP memori hemat, download sosmed cepat & ringan |

</div>

---

## 📸 Tangkapan Layar

<div align="center" id="-tangkapan-layar">

### 🚀 NIMIYO (`yt-dlp` Native Edition)

<img src="assets/screenshots/nimiyo-ytdlp/nimiyodl_navhome.jpg" alt="Beranda Nimiyo" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyodlversion_screenshot%20(4).jpg" alt="Mode Direct Nimiyo" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyo%20quicksave_versiondl%20(1).jpg" alt="QuickSave Mode Analisis" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyo%20quicksave_versiondl%20(2).jpg" alt="QuickSave Mode Direct" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyodl_navsetting.jpg" alt="Pengaturan Nimiyo" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyodlversion_screenshot%20(3).jpg" alt="Engine Download" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyodlversion_screenshot%20(2).jpg" alt="Subtitle SponsorBlock Custom Args" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyodlversion_screenshot%20(1).jpg" alt="Pengaturan Cookie Vault" width="30%" />

---

### ⚡ NimiyoLite (Scraper Edition)

<img src="assets/screenshots/nimiyo-lite/nimiyolite_navhome.jpg" alt="Beranda NimiyoLite" width="30%" />
<img src="assets/screenshots/nimiyo-lite/nimiyoquicksave_versionlite.jpg" alt="QuickSave NimiyoLite" width="30%" />
<img src="assets/screenshots/nimiyo-lite/nimiyolite_navsetting.jpg" alt="Pengaturan NimiyoLite" width="30%" />
<img src="assets/screenshots/nimiyo-lite/serverdefault_versilite.jpg" alt="Server Default per Platform" width="30%" />

---

### 🎵 Pemutar Musik, Lirik Dual-Engine & Riwayat (Kedua Edisi)

<img src="assets/screenshots/shared/navmusic_lite&dl.jpg" alt="Pustaka Musik" width="30%" />
<img src="assets/screenshots/shared/music_allscreenshot_versionlite&dl%20(6).jpg" alt="Layar Putar Musik" width="30%" />
<img src="assets/screenshots/shared/music_allscreenshot_versionlite&dl%20(3).jpg" alt="Lirik Dinamis TTML" width="30%" />
<img src="assets/screenshots/shared/music_allscreenshot_versionlite&dl%20(4).jpg" alt="Lirik Sinkron LRC" width="30%" />
<img src="assets/screenshots/shared/music_allscreenshot_versionlite&dl%20(2).jpg" alt="Pemilih Sumber Lirik" width="30%" />
<img src="assets/screenshots/shared/music_allscreenshot_versionlite&dl%20(5).jpg" alt="MixTools FX" width="30%" />
<img src="assets/screenshots/shared/music_allscreenshot_versionlite&dl%20(1).jpg" alt="Playlist Kustom" width="30%" />
<img src="assets/screenshots/shared/menggantikan_no7_dan_8%20(1).jpg" alt="Pengaturan Musik &amp; Audio" width="30%" />
<img src="assets/screenshots/shared/menggantikan_no7_dan_8%20(2).jpg" alt="Pengaturan Tombol Playlist di Pill Tabs" width="30%" />
<img src="assets/screenshots/shared/menggantikan_no7_dan_8%20(3).jpg" alt="Player Styling &amp; Latar Media Lirik" width="30%" />
<img src="assets/screenshots/shared/menggantikan_no7_dan_8%20(4).jpg" alt="Pengaturan Lirik &amp; Font Lirik" width="30%" />
<img src="assets/screenshots/shared/Screenshot_2026-11-26-01-08-59-386_com.nimiyo.dllite.jpg" alt="Pratinjau Latar Media Lirik Custom" width="30%" />
<img src="assets/screenshots/shared/navhistory_lite&dl.jpg" alt="Riwayat Unduhan" width="30%" />

</div>

---

## ✨ Fitur Unggulan

<div align="center" id="-fitur-unggulan">

<table>
  <tr>
    <td width="50%" valign="top">
      <div align="left">
        <h3>📥 Pengunduhan &amp; QuickSave</h3>
        <ul>
          <li><b>Mode Analisis &amp; Direct:</b> Pilih kualitas manual atau unduh satu ketuk sesuai preset.</li>
          <li><b>Nimiyo QuickSave:</b> Bagikan tautan dari aplikasi mana pun lewat panel melayang instan.</li>
          <li><b>Galeri Foto Penuh:</b> Unduh semua slide foto resolusi penuh dari TikTok, IG, Pixiv, Threads, RedNote, dan Pinterest.</li>
          <li><b>Spotify &amp; Apple Music:</b> Pencocokan audio resmi lengkap dengan tag ID3 &amp; cover art.</li>
        </ul>
      </div>
    </td>
    <td width="50%" valign="top">
      <div align="left">
        <h3>🎵 Pemutar Musik &amp; DSP</h3>
        <ul>
          <li><b>Pustaka Offline:</b> Tab khusus NIMIYO, Lagu, Artis, Album, dan Playlist Kustom.</li>
          <li><b>Player Styling:</b> Latar lirik Media Custom (Gambar/GIF/WebP/Video bisu dengan Zoom, Blur &amp; Fade) serta font <code>.ttf</code>/<code>.otf</code> custom.</li>
          <li><b>MixTools FX:</b> Speed/Pitch (60%–140%), 2D Reverb XY Pad + Echo, Gain Boost (+9 dB), Audio Mono.</li>
          <li><b>Pengaman Pemutaran:</b> Kontrol headset/Bluetooth/telepon, Hentikan Saat Baterai Lemah, Sleep Timer fade-out.</li>
        </ul>
      </div>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <div align="left" id="-lirik--pemutar-musik">
        <h3>🎤 Lirik Dual-Engine (TTML &amp; LRC)</h3>
        <ul>
          <li><b>TTML &amp; LRC:</b> Sapuan per huruf/kata, rata duet, vokal latar, dan terjemahan.</li>
          <li><b>Multi-Provider:</b> KuGou Studio, LRCLIB, Boidu TTML, BetterLyrics TTML, Paxsenix Apple TTML.</li>
          <li><b>Alat Bawaan:</b> Pengatur ukuran teks, Ketuk untuk Lompat, serta Editor, Impor &amp; Ekspor <code>.lrc</code>/<code>.ttml</code>.</li>
        </ul>
      </div>
    </td>
    <td width="50%" valign="top">
      <div align="left">
        <h3>🎨 UI, Penyimpanan &amp; Pemutar</h3>
        <ul>
          <li><b>3 Gaya UI:</b> Material 3, Glassmorphism, Cupertino (iOS) + Dynamic Color &amp; 12 palet warna.</li>
          <li><b>12 Bahasa &amp; SAF:</b> Folder tujuan terpisah per media (Video, Audio, Gambar, Kartu SD).</li>
          <li><b>Pemutar Bawaan:</b> Video player ExoPlayer, penampil gambar pinch-to-zoom, dan filter konten.</li>
        </ul>
      </div>
    </td>
  </tr>
</table>

</div>

---

## 🌐 Platform yang Didukung

<div id="-platform-yang-didukung">

- **16 Platform Utama:** YouTube & Shorts, TikTok, Instagram, Spotify, Apple Music, SoundCloud, X/Twitter, Facebook, Pinterest, Threads, Pixiv, RedNote, Douyin, Bilibili, Bandcamp, Shopee Video.
- **1.000+ Situs Tambahan (NIMIYO YTDLP):** Twitch, Vimeo, Reddit, Dailymotion, Niconico, VK, Kick, Rumble, dll via `yt-dlp`.

</div>

---

## 🌐 Terhubung dengan Developer

📸 [Instagram](https://instagram.com/nimidzy) • 🎵 [TikTok](https://tiktok.com/@nimidz) • 🎬 [YouTube](https://youtube.com/@nimidz) • 🐙 [GitHub](https://github.com/nimidz) • ☕ [Trakteer](https://trakteer.id/nimidz)

---

## 📜 Disclaimer & Penghargaan

<div id="-legal-disclaimer--app-rules">

> [!WARNING]
> Ditujukan khusus untuk **pengarsipan pribadi, pemakaian offline, dan edukasi**. Pengguna bertanggung jawab penuh atas izin konten & hukum hak cipta yang berlaku. `NimiyoContentGuard` bawaan memblokir konten dewasa (18+), kekerasan ekstrem, ujaran kebencian, dan konten ilegal.

</div>

<div id="-open-source--penghargaan">

- **Developer:** [**nimidz**](https://github.com/nimidz) • **Mesin Scraper:** `scrapr` oleh [**@coflyn**](https://github.com/coflyn)
- **Mesin & Stack:** `yt-dlp`, `youtubedl-android`, `FFmpeg`, `aria2c`, Kotlin, Jetpack Compose, AndroidX Media3, Coil, OkHttp, Jsoup
- **Lisensi:** GPL-3.0 • © 2026 **NIMIYO** (`nimidz`)

</div>
