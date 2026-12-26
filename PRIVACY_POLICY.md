# Privacy Policy — SoS Box Cloud (Android)

**Last updated:** December 26, 2026
**Developer / Contact:** SoS Box Cloud Support (`sos.locationsound@gmail.com`)
**Package Name:** `com.sos.sosboxcloud`

SoS Box Cloud is a field-audio backup and inspection app for Android. We respect your privacy and designed the app to operate with **no central backend server**, **no advertising**, and **no third-party analytics tracking**.

## 1. Information We Access
- **Google Account & Google Drive (`drive.file` scope):** When you tap **Sign in with Google**, the app requests Google's narrow, non-sensitive `https://www.googleapis.com/auth/drive.file` permission. This allows SoS Box Cloud to access **only** the folders and audio files created or opened through the app — never your unrelated personal files. SoS Box Cloud operates **read-only** on existing Drive content and includes no delete buttons or delete APIs.
- **Device ID (for offline PRO licensing):** To generate a unique offline license identifier (`SOS-XXXX-XXXX-XXXX`), the app computes a one-way `SHA-256` hash of your device's `ANDROID_ID` (or a locally generated fallback UUID). This identifier stays on your device unless you choose to send it to us during a PRO license purchase or device transfer request.
- **Local Storage / SD Card & USB OTG:** Accessed strictly via Android's Storage Access Framework (SAF) only for the folder you explicitly select, to read `.WAV` metadata, run offline SHA-256 checks, preview audio, and upload backups to your own chosen destination.
- **Optional Dropbox & NAS Profiles:** Any Dropbox OAuth tokens or NAS connection details (host, port, username, password) you enter are stored locally on your device inside private app storage. They are never transmitted to the developer.

## 2. How Your Data Is Used & Stored
- All audio files, checksums, tokens, and preferences remain **directly between your device and your own storage provider** (Google Drive, Dropbox, or personal NAS).
- We do **not** operate a server that collects, stores, sells, rents, or shares your audio recordings, metadata, Google Drive tokens, or personal information with any third party.
- Monitor DSP processing (`HPF`, `De-Hum`, `Voice Clear`, `Gain`, `Mono Sum`, `Phase Ø`) runs 100% locally in memory for headphone preview only — your original `.WAV` files are never altered.

## 3. Data Sharing & Google API Limited Use Disclosure
SoS Box Cloud's use and transfer to any other app of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## 4. Disconnecting & Deleting Local Data
- You can disconnect Google Drive, Dropbox, or your saved NAS profile anytime from the app's **Settings** tab.
- You can revoke SoS Box Cloud's Google Drive access at any time from your Google Account permissions page: `https://myaccount.google.com/permissions`.
- Clearing app storage or uninstalling SoS Box Cloud immediately removes all locally stored tokens, saved NAS credentials, and preferences.

## 5. Changes to This Policy
We may update this Privacy Policy as features evolve. Updates will be posted on this page with a revised "Last updated" date.

## 6. Contact
If you have questions about this Privacy Policy, licensing, or data handling, email **`sos.locationsound@gmail.com`**.
