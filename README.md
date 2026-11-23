# Geseki Bridge

Geseki Bridge adalah plugin native OBS Studio untuk menghubungkan widget interaktif live stream TikTok (seperti **Dynamic Island Alert** dan **Live Q&A**) serta menyediakan fitur **Chatbot Otomatis** dan **System Point** loyalitas penonton.

Plugin ini berjalan secara lokal dan ringan di dalam OBS Studio tanpa memerlukan konfigurasi server eksternal.

---

## Fitur Utama

- **Koneksi TikTok LIVE Instan**: Menangkap event live secara real-time (Gift, Like, Follow, Share, Chat, Super Fan / Sub) beserta pelacakan **jumlah follower akun** real-time.
- **Pelacakan Level Fan Club TikTok**: Deteksi kenaikan level fan club real-time dengan alert khusus (`fanClubUpgrade`), filter anggota dorman/non-aktif, dan pelacakan level in-memory.
- **Integrasi Donasi Indonesia**: Integrasi live alert donasi langsung dari 7 platform kreator lokal (Saweria, Trakteer, SociaBuzz, BagiBagi, Sibagi, Tako, TipTap).
- **OBS Live Stream Status & Discovery**: Pemantauan status live streaming OBS real-time (termasuk output `obs-multi-rtmp`) serta auto-injection parameter websocket/bridge ke panel dock browser.
- **Stealth Background Chatbot**:
  - Mengirim balasan chat room otomatis via bot TikTok tanpa pop-up jendela yang mengganggu.
  - Perlindungan anti-spam rate limiting (1 - 5 pesan per 15 detik).
  - Custom chat command dengan filter hak akses penonton (Everyone, Follower, Fan Club, Subscriber, Moderator).
  - Scope cooldown fleksibel (per-user atau global).
- **System Point (Loyalty Engine)**:
  - Akumulasi poin otomatis untuk penonton dari Gift, Like, Share, dan keaktifan chat.
  - Leaderboard loyalitas penonton di OBS yang cepat dan ringan.
  - Perintah chat `!score` dan transfer poin `!send <jumlah> @nickname`.
- **Integrasi Widget Overlay & Update Checker**:
  - Dukungan penuh untuk Dynamic Island Alert, Live Q&A, dan widget Geseki lainnya.
  - Notifikasi pemeriksaan update otomatis saat startup OBS dan footer versi di dialog pengaturan.
- **Now Playing (Windows SMTC & Linux MPRIS)**: Sinkronisasi pemutar musik (Spotify, browser, dsb) ke widget overlay OBS di Windows maupun Linux.

---

## Download

Unduh versi terbaru (**v2.1.0**) melalui halaman resmi:

**[GitHub Releases](https://github.com/sekisungkarak/geseki-bridge-plugin/releases)**

### Windows (64-bit)
* **OBS 33+ (Installer)**: `geseki-bridge-2.1.0-windows-installer.zip`
* **OBS 30 - 32 (Legacy Installer)**: `geseki-bridge-2.1.0-windows-installer-legacy.zip`
* **Versi Portable (Manual)**: `geseki-bridge-2.1.0-windows-x64.zip`

### Linux (`x86_64`)
* **OBS 33+ (`.deb`)**: `geseki-bridge-2.1.0-x86_64-linux-gnu.deb`
* **OBS 30 - 32 (Legacy `.deb`)**: `geseki-bridge-2.1.0-x86_64-linux-gnu-legacy.deb`
* **Portable / OBS Flatpak (`.tar.gz`)**: `geseki-bridge-2.1.0-x86_64-linux-gnu.tar.gz`

---

## Cara Instalasi

### Windows — Menggunakan Installer (Rekomendasi)
1. Tutup aplikasi **OBS Studio**.
2. Unduh dan ekstrak file installer yang sesuai dengan versi OBS kamu.
3. Jalankan file `.exe` installer dan ikuti petunjuk pemasangan hingga selesai.
4. Buka kembali **OBS Studio**. Menu **Geseki** akan muncul di menu bar **Tools** (`Tools > Geseki`).

### Windows — Pemasangan Manual (OBS Portable)
1. Tutup **OBS Studio**.
2. Ekstrak file `geseki-bridge-2.1.0-windows-x64.zip`.
3. Salin folder sesuai versi OBS kamu ke folder direktori OBS Studio:
   - **OBS 30 - 32**: Salin isi folder `OBS 30-32` langsung ke folder instalasi OBS.
   - **OBS 33+**: Salin folder `geseki-bridge` ke `<OBS_DIR>/plugins/`.
4. Buka kembali OBS Studio.

### Linux (`x86_64` / OBS Flatpak)
- **Ubuntu / Debian (`.deb`)**: Install paket `.deb` yang sesuai versi OBS (`sudo dpkg -i geseki-bridge-2.1.0-x86_64-linux-gnu.deb`).
- **OBS Flatpak (`com.obsproject.Studio`)**: Ekstrak `geseki-bridge-2.1.0-x86_64-linux-gnu.tar.gz` dan salin folder `geseki-bridge` ke `~/.var/app/com.obsproject.Studio/config/obs-studio/plugins/`.
  - Untuk dukungan **Now Playing (MPRIS)**, **Album Art**, dan **Chatbot Browser** di Flatpak, jalankan sekali:
    ```bash
    flatpak override --user --talk-name=org.freedesktop.Flatpak --talk-name=org.mpris.MediaPlayer2.* --filesystem=/tmp com.obsproject.Studio
    ```

---

## Catatan Kompatibilitas

- Mendukung **Windows 10 / 11 (64-bit)** dan **Linux x86_64** (Ubuntu / Debian / OBS Flatpak).
- Kompatibel dengan **OBS Studio 30, 31, 32, dan 33+**.
- Untuk fitur Chatbot, pastikan Google Chrome atau Microsoft Edge terpasang di komputer (di Linux juga memerlukan `xvfb` untuk mode background).

---

## Disclaimer

Geseki Bridge adalah software independen yang dikembangkan oleh Sekisungkarak.
Software ini bukan produk resmi dan tidak berafiliasi dengan TikTok maupun OBS Project.
Gunakan sesuai dengan panduan komunitas dan ketentuan layanan platform streaming kamu.
