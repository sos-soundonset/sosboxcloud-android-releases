<p align="center">
  <img src="./icon_512.png" alt="SoS Box Cloud Logo" width="140" />
</p>

<h1 align="center">SoS Box Cloud (Android)</h1>

<p align="center">
  <strong>Read-only SD/USB field backup, SHA-256 verification & multitrack WAV inspection for location sound recordists.</strong><br/>
  Built for Sound Devices MixPre / 8-Series, Zoom F8n / F6, Tascam, Zaxcom, Aaton, Sonosax & Nagra.
</p>

<p align="center">
  <a href="https://github.com/sos-soundonset/sosboxcloud-android-releases/releases/latest"><strong>⬇ Download Latest APK (v2.1.3)</strong></a>
   · 
  <a href="https://soundscape53.gumroad.com/l/sosboxcloud-pro"><strong>★ Upgrade to PRO ($12 Early Bird)</strong></a>
   · 
  <a href="https://github.com/sos-soundonset/sosboxcloud-android-releases/blob/main/PRIVACY_POLICY.md">Privacy Policy</a>
</p>

## Key Features
- **Safe Read-Only Backup:** Copy recordings from SD card / USB-C readers directly to your own **Google Drive (`drive.file`)** — zero delete buttons anywhere, so originals stay untouched.
- **SHA-256 Verification:** Every uploaded file is verified against its local SHA-256 checksum; identical files already in the target Drive folder are skipped safely.
- **Background Foreground Service:** Keeps uploading with WakeLock when your screen turns off, plus persistent file/byte counters and Safe Eject reminder.
- **Poly-WAV Playback & Solo:** Play multitrack `.WAV` files directly on Android, solo individual tracks, and read **BWF (`bext`) / `iXML` metadata** (Timecode Start, TC Rate, Scene/Take, Project, Recorder).
- **Pre/Post RTA & Offline Monitor DSP (PRO):** 48-band bar RTA with raw ghost overlay, 4th-order Butterworth HPF (`80 / 120 / 160 Hz`), De-Hum (`50 + 100 Hz`), Voice Clear, Monitor Gain (`0 / +6 / +12 dB`), Mono Sum, Phase `Ø`, and instant `A/B BYPASS`.
- **100% Offline Licensing:** One-time lifetime PRO key bound to your Device ID — no subscription, works offline on set.
- **NAS (WebDAV):** Local save & connection test supported *(SMB/SFTP browsing and upload are not yet implemented)*.

## Download & Install (Android)
1. Open the **[Latest Release](https://github.com/sos-soundonset/sosboxcloud-android-releases/releases/latest)** page on your Android phone.
2. Under **Assets**, download **`app-debug.apk`** (skip `output-metadata.json`).
3. Tap the downloaded APK to install. If Android asks, allow **Install unknown apps** for your browser or File Manager.
4. Open **SoS Box Cloud**.

## Quick Start Guide
1. **Sign in to Google Drive:** Open the **Settings** tab → tap **Sign in with Google** → choose your Google account (uses non-sensitive `drive.file` scope — the app only sees files it creates).
2. **Allow Background Uploads:** In **Settings**, tap **Allow Background (Disable Battery Opt)** so Android does not pause large backups when the screen locks.
3. **Select SD Card / USB Reader:** Plug in your card reader via USB-C → open **Card / USB** → tap **Pick Card / USB** and select your recorder folder. The app scans subfolders recursively and logs exact counts of filtered non-WAV/CSV files and skipped system junk.
4. **Pick Drive Folder & Back Up:** Open **Google Drive** → navigate to or create your project folder → tap **Use This** → go back to **Card / USB** and start uploading. Wait for **`100% — SAFE TO EJECT`** before unplugging the card.
5. **Inspect WAVs & Metadata:** Tap any `.WAV` file (on Card/USB or uploaded to Google Drive) to open the full-screen player with **Solo**, **BWF/iXML metadata**, **Pre/Post RTA**, and **Monitor DSP**.
6. **Activate PRO (Optional):** Tap the **`FREE`** badge in the header → copy your **Device ID** (`SOS-XXXX-XXXX-XXXX`) → enter it at checkout on **[Gumroad](https://soundscape53.gumroad.com/l/sosboxcloud-pro)** → paste the emailed **`PRO-XXXX-XXXX-XXXX-XXXX`** key into the app.
7. **Updates, Theme & Language:** Switch **EN / VI** and **Dark / Light** from the header; check for new builds inside **Settings**.

## Hướng dẫn nhanh (Tiếng Việt)
1. **Tải & cài đặt:** Mở trang **[Latest Release](https://github.com/sos-soundonset/sosboxcloud-android-releases/releases/latest)** → tải file **`app-debug.apk`** và cài lên máy Android (bật *Cài đặt ứng dụng không rõ nguồn gốc* nếu máy hỏi).
2. **Kết nối Google Drive & chạy nền:** Vào **Settings** → bấm **Sign in with Google** → chọn tài khoản Gmail (có thể đổi email bất cứ lúc nào) → bấm **Allow Background** để tắt tối ưu pin khi up file lớn.
3. **Quét thẻ & sao lưu an toàn:** Cắm đầu đọc thẻ SD/USB-C → chọn thư mục thẻ (app quét cả thư mục con và báo rõ số file bị lọc nếu bật `Only .WAV / .CSV files`) → chọn thư mục đích trên **Google Drive** → bắt đầu upload. Chỉ rút thẻ khi hiện **`HOÀN TẤT 100% — AN TOÀN THÁO THẺ`**.
4. **Nghe thử & kiểm tra metadata:** Chạm vào file `.WAV` để mở **Poly-WAV Solo**, đọc **BWF / iXML** (Timecode, fps, Scene/Take), xem **Pre/Post RTA** và bật **Monitor DSP** (HPF, De-Hum 50+100Hz, Voice Clear, Mono, Phase `Ø`, A/B Bypass).
5. **Kích hoạt PRO trọn đời (tùy chọn):** Bấm nút **`FREE`** ở góc trên → copy **Device ID** → nhập tại trang thanh toán **[Gumroad](https://soundscape53.gumroad.com/l/sosboxcloud-pro)** để nhận key offline tự động qua email.

## Latest Release — v2.1.3 (Build 33)
- **Auto-refresh Google Drive OAuth token (fixes HTTP 401):** Silently refreshes expired tokens on launch and recovers from `401 / UNAUTHENTICATED` without raw JSON dumps.
- **Transparent SD/USB scan counts:** Clearly logs filtered non-WAV/CSV files, skipped system junk (`._*`, `.DS_Store`, `System Volume Information`), and any unreadable folders.
- **Cleaner `UploadService` error messages:** Human-readable session-expired prompt during background uploads.

## Support
Email: `sos.locationsound+support@gmail.com` · [Privacy Policy](https://github.com/sos-soundonset/sosboxcloud-android-releases/blob/main/PRIVACY_POLICY.md)
## Support
Email: `sos.locationsound@gmail.com` · [Privacy Policy](https://github.com/sos-soundonset/sosboxcloud-android-releases/blob/main/PRIVACY_POLICY.md)
