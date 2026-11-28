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
    <strong>Pengunduh Media Android Native Universal, Pemutar Musik &amp; Lirik Dual-Engine.</strong>
    <br />
    <em>Dibangun ulang sepenuhnya dengan 100% Native Kotlin &amp; Jetpack Compose — tanpa iklan, tanpa pelacak, tersedia dalam dua edisi.</em>
  </p>

  <p align="center">
    <a href="#-perbedaan-edisi-nimiyo-vs-nimiyolite"><b>Edisi</b></a> •
    <a href="#-fitur-unggulan"><b>Fitur</b></a> •
    <a href="#-screenshot"><b>Screenshot</b></a> •
    <a href="#-platform-yang-didukung"><b>Platform</b></a> •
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
> **Tidak Ada di Google Play:** APK resmi hanya dibagikan melalui [**GitHub Releases**](https://github.com/nimidz/Nimiyo-Downloader/releases/latest). Aplikasi serupa di luar sumber ini tidak resmi.

> [!NOTE]
> **Kenapa Source Code NIMIYO YTDLP Tidak Dipublikasikan & Jaminan Keamanan:** Source code **NIMIYO YTDLP** sengaja disimpan privat agar filter keamanan konten bawaan (**NimiyoContentGuard**) tidak dihapus atau disalahgunakan pihak ketiga. Source code **NimiyoLite** tetap terbuka, dan kedua APK resmi di GitHub Releases **100% aman** — bebas iklan, bebas pelacak, serta seluruh unduhan, riwayat, dan cookie tersimpan lokal di perangkat Anda.

---

## ⚖️ Perbedaan Edisi: NIMIYO vs NimiyoLite

*Kedua edisi memiliki Pemutar Musik DSP, MixTools FX, Lirik TTML/LRC, Video Player, Image Viewer, dan 12 bahasa yang sama persis. Berikut perbedaannya:*

### 🚀 NIMIYO (**com.nimiyo.dl**)
- **Mesin Utama:** [**yt-dlp**](https://github.com/yt-dlp/yt-dlp), [**FFmpeg**](https://ffmpeg.org/), dan [**aria2c**](https://aria2.github.io/) bawaan
- **Ukuran APK:** ~60 MB (arm64-v8a) / ~54 MB (armeabi-v7a)
- **Dukungan Situs:** **1.000+ situs** plus scraper foto & carousel lokal
- **QuickSave:** Tombol switch **Direct / Analisis** langsung dan preset format kustom
- **Fitur Lanjutan:** Subtitle, SponsorBlock, Split Chapters, MKV/MP4, Custom CLI Args, dan pembaruan channel Stable/Nightly
- **Konten Privat:** **WebView Cookie Vault** (cookies.txt) untuk IG Stories, RedNote, dan tautan butuh login
- **Cocok Untuk:** Power user, 4K/60fps, subtitle, dan 1.000+ situs

### ⚡ NimiyoLite (**com.nimiyo.dllite**)
- **Mesin Utama:** **Scraper Kotlin** murni (berbasis **scrapr** oleh [**@coflyn**](https://github.com/coflyn))
- **Ukuran APK:** **~3.7 MB** (APK Universal)
- **Dukungan Situs:** **16 platform utama** dengan fallback multi-server otomatis
- **QuickSave:** Overlay **Analisis** cepat dengan **Pengganti Server** langsung, **tombol Settings**, dan **saklar tutup otomatis**
- **Alat Media:** Pemilih server default per platform dan **Mp4Muxer** lokal ringan
- **Konten Privat:** Scraping publik tanpa cookie
- **Cocok Untuk:** HP memori hemat dan unduhan media sosial yang cepat & ringan

---

## 📸 Screenshot

<div align="center" id="-screenshot">

### 🚀 NIMIYO (`yt-dlp` Edisi Native)

<img src="assets/screenshots/nimiyo-ytdlp/nimiyodl_navhome.jpg" alt="Beranda Nimiyo" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyodlversion_screenshot%20(4).jpg" alt="Mode Direct Nimiyo" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyo%20quicksave_versiondl%20(1).jpg" alt="QuickSave Mode Analisis" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyo%20quicksave_versiondl%20(2).jpg" alt="QuickSave Mode Direct" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyodl_navsetting.jpg" alt="Pengaturan Nimiyo" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyodlversion_screenshot%20(3).jpg" alt="Engine Download" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyodlversion_screenshot%20(2).jpg" alt="Subtitle SponsorBlock Custom Args" width="30%" />
<img src="assets/screenshots/nimiyo-ytdlp/nimiyodlversion_screenshot%20(1).jpg" alt="Pengaturan Cookie Vault" width="30%" />

---

### ⚡ NimiyoLite (Edisi Scraper)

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

### 📥 Pengunduhan & Ekstraksi
- **Downloader Dual-Mode:** Beralih cepat antara **Analisis Link** (pilih resolusi/format) dan **Direct** (satu ketuk langsung unduh sesuai preset).
- **Nimiyo QuickSave:** Bagikan tautan dari TikTok, YouTube, Instagram, atau X lewat panel melayang tanpa keluar dari aplikasi.
- **Ekstraksi Foto Banyak Lokal:** Mengunduh semua slide foto resolusi penuh langsung dari TikTok, Instagram, Pixiv, Threads, RedNote, dan Pinterest.
- **Spotify & Apple Music:** Pencocokan rilis audio resmi lengkap dengan cover art per lagu serta tag ID3 otomatis (Judul, Artis, Album, Sampul).
- **Batch & Playlist:** Unduh seluruh album, playlist, atau postingan multi-foto sekaligus dalam satu antrean.

### 🎵 Pemutar Musik & DSP
- **Pustaka Offline Lengkap:** Tab khusus **NIMIYO**, **Lagu**, **Artis**, **Album**, dan **Playlist Kustom** — dilengkapi opsi menukar salah satu pill tab menjadi tombol **Playlist**.
- **Player Styling:** Kustomisasi layar lirik dengan **Media Custom** (Gambar, GIF, WebP, atau Video loop bisu dengan Zoom, Blur 0–25%, Opasitas & pudar kanan-kiri), **Hitam Pekat**, atau **Album Blur**, serta font **.ttf / .otf** custom, ketebalan, dan bayangan teks.
- **MixTools FX:** **Speed FX** real-time (60%–140% Slowed / SpeedUp) dan **2D Reverb XY Pad** dilengkapi efek **Echo**.
- **Peningkat Audio:** Normalisasi Volume, Penguat Gain (hingga +9 dB), dan saklar Audio Mono.
- **Pengaman Pemutaran Cerdas:** Jeda saat headset dilepas, auto-play Bluetooth/headset, lanjut setelah telepon, **Hentikan Saat Baterai Lemah** (5%–50%), dan **Sleep Timer Fade-out 2,5 detik**.

### 🎤 Lirik Dual-Engine (TTML & LRC)
- **Jalur Terpisah:** **TTML** (gaya Apple Music) dan **LRC** klasik tidak saling menimpa — jika TTML tidak tersedia, LRC otomatis ditampilkan.
- **Mode Baca TTML:** Pilih animasi **Per Huruf** (sapuan halus) atau **Per Kata**.
- **Duet & Vokal Latar:** Mendukung perataan duet (**Rata Kiri**, **Rata Kanan**, **Pisah Duet**), vokal belakang akordeon, titik jeda instrumental, dan baris terjemahan/romanisasi.
- **Pencarian Multi-Provider:** **KuGou Studio**, **LRCLIB**, **Boidu TTML**, **BetterLyrics TTML**, dan **Paxsenix Apple TTML**, plus Editor, Impor & Ekspor **.lrc / .ttml**.

### 🎨 UI/UX, Penyimpanan & Pemutar Bawaan
- **Gaya & Warna UI:** **Material 3**, **Glassmorphism**, dan **Cupertino (iOS)**, tema Gelap/Terang/Sistem, **Dynamic Color**, dan 12 palet warna tonal.
- **12 Bahasa Bawaan:** Indonesia, Inggris, Mandarin, Jepang, Arab, Vietnam, Thailand, Korea, Spanyol, Portugis, Melayu, dan Hindi.
- **Folder Kustom per Media:** Folder tujuan SAF terpisah untuk **Video**, **Audio**, **Gambar**, dan **Kartu SD**, plus subfolder platform & template nama file.
- **Pemutar Bawaan:** Pemutar video ExoPlayer dengan auto-fadeout kontrol 2 detik, penampil gambar pinch-to-zoom, dan filter jenis media di Riwayat Unduhan.

---

## 🌐 Platform yang Didukung

- **16 Platform Utama:** **YouTube & Shorts**, **TikTok**, **Instagram**, **Spotify**, **Apple Music**, **SoundCloud**, **X / Twitter**, **Facebook**, **Pinterest**, **Threads**, **Pixiv**, **RedNote / Xiaohongshu**, **Douyin**, **Bilibili**, **Bandcamp**, dan **Shopee Video**.
- **1.000+ Situs Tambahan (NIMIYO YTDLP):** Twitch, Vimeo, Reddit, Dailymotion, Niconico, VK, Kick, Rumble, dan lainnya melalui **yt-dlp**.

---

## 🌐 Terhubung dengan Developer

<p align="left">
  <a href="https://instagram.com/nimidzy"><img src="https://img.shields.io/badge/Instagram-@nimidzy-E4405F?style=flat-square&logo=instagram&logoColor=white" alt="Instagram" /></a>
  <a href="https://tiktok.com/@nimidz"><img src="https://img.shields.io/badge/TikTok-@nimidz-000000?style=flat-square&logo=tiktok&logoColor=white" alt="TikTok" /></a>
  <a href="https://youtube.com/@nimidz"><img src="https://img.shields.io/badge/YouTube-@nimidz-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="YouTube" /></a>
  <a href="https://github.com/nimidz"><img src="https://img.shields.io/badge/GitHub-@nimidz-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://trakteer.id/nimidz"><img src="https://img.shields.io/badge/Dukungan-Trakteer_☕-be1e2d?style=flat-square&logo=ko-fi&logoColor=white" alt="Trakteer" /></a>
</p>

---

## 📜 Disclaimer Hukum & Peraturan Aplikasi

> [!WARNING]
> **Tanggung Jawab Pengguna & Hak Cipta**
>
> NIMIYO Downloader ditujukan khusus untuk **pengarsipan pribadi, pemakaian offline, dan edukasi**. Pengguna bertanggung jawab penuh untuk memastikan izin atas konten yang diunduh serta mematuhi Ketentuan Layanan platform sumber dan hukum hak cipta yang berlaku.

### Peraturan Aplikasi Bawaan (NimiyoContentGuard)
Untuk menjaga penggunaan yang aman dan bertanggung jawab, NIMIYO menerapkan filter URL & metadata bawaan yang memblokir:
- **Konten dewasa / NSFW (18+)**
- **Kekerasan ekstrem & gore**
- **Ujaran kebencian & pelecehan**
- **Konten ilegal atau berbahaya**

---

## 🤝 Open Source & Penghargaan

- **Pembuat & Pengelola:** Dibuat dengan ❤️ oleh [**nimidz**](https://github.com/nimidz)
- **Arsitektur Scraper:** Menggunakan konsep mesin **scrapr** oleh [**@coflyn**](https://github.com/coflyn)
- **Mesin Unduhan & Media:**
  - [**yt-dlp**](https://github.com/yt-dlp/yt-dlp) & [**youtubedl-android**](https://github.com/yausername/youtubedl-android) (**yausername**)
  - [**FFmpeg**](https://ffmpeg.org/) & [**aria2c**](https://aria2.github.io/)
- **Penyedia Lirik:**
  - **KuGou Studio**, **LRCLIB**, **Boidu TTML**, **BetterLyrics TTML**, & **Paxsenix Apple TTML**
- **Stack Android:**
  - [**Kotlin**](https://kotlinlang.org/), [**Jetpack Compose (Material 3)**](https://developer.android.com/compose), [**AndroidX Media3 / ExoPlayer**](https://developer.android.com/media/media3), [**Coil**](https://coil-kt.github.io/coil/), [**OkHttp**](https://square.github.io/okhttp/), & [**Jsoup**](https://jsoup.org/)

---

## ⚖️ Lisensi, Hak Cipta & Merek Dagang

- **Lisensi:** Dirilis di bawah lisensi **GNU General Public License v3.0 (GPL-3.0)**.
- **Hak Cipta:** © 2026 **NIMIYO** ([**nimidz**](https://github.com/nimidz)).
- **Merek Dagang:** Seluruh nama, logo, dan merek dagang platform pihak ketiga (YouTube, TikTok, Instagram, Spotify, Apple Music, X/Twitter, Facebook, Pixiv, Threads, SoundCloud, dll) adalah milik masing-masing pemegang merek dagang. NIMIYO adalah proyek independen dan tidak berafiliasi dengan platform mana pun.
