# SHIELD PayTrack v1.0.0

The first public release of **SHIELD PayTrack**, distributed by **SHIELD Intelligence**.

SHIELD PayTrack is a local-first Android app for tracking customer fees, billing
cycles, part payments and due dates — built for coaching institutes, tuition
teachers, gyms and recurring-service businesses. Customer records live on your
device; backups are encrypted before they leave it.

## Release details

| | |
|---|---|
| Package ID | `in.shieldintelligence.paytrack` |
| Version name | `1.0.0` |
| Version code | `3` |
| Minimum Android version | Android 5.1 (API level 22) or later |
| File size | 5,750,855 bytes (5.5 MB) |
| SHA-256 | `d90fa6839891ed2b1f4927df5d4346fd1bb7931f9cd209487c81cd1d1395de35` |
| Released | December 19, 2026 |
| Signing certificate | `CN=SHIELD PayTrack, OU=Release Engineering, O=SHIELD Intelligence, C=IN` (SHA-256 `d1f9e214894438cc7d87055ccb6a846dd96a1a1e184e61890e112a5d41e4eb06`) |

The same signed APK is also available from the official website download page
(`https://paytrack.shieldintelligence.in/download`) — this GitHub release and
the website carry identical bytes (same SHA-256 above).

## Installation

1. Download `shield-paytrack-1.0.0.apk` below on your Android phone.
2. Verify the SHA-256 checksum (e.g. `sha256sum shield-paytrack-1.0.0.apk` on
   Linux/macOS, or `Get-FileHash shield-paytrack-1.0.0.apk -Algorithm SHA256`
   in PowerShell).
3. Open the downloaded file. Android may ask you to allow installation from
   your browser or file manager for this install — this permission is
   per-source and can be turned off afterwards.
4. Tap **Install**, then open SHIELD PayTrack and create your account or sign in.

## Upgrading

- Installing over an existing release-signed build of the same package works
  as a normal update, provided the new build's versionCode is higher.
- Installing over a **debug-signed** build will fail (different signing
  certificate). Uninstall the debug build first — note that uninstalling
  deletes the app's local data, so create an encrypted backup first if you
  need it.

## Subscriptions

SHIELD PayTrack access is ₹250 for 30 days, paid by UPI and activated after
manual verification. There is no automatic renewal or auto-debit.

## Support

Email: querieshield@gmail.com · Privacy, terms and support:
https://paytrack.shieldintelligence.in

## Publisher

SHIELD Intelligence — Etawah, Uttar Pradesh, India.

This is proprietary software published by SHIELD Intelligence. See the
`LICENSE` file in this repository. Application source code is maintained in a
separate private repository and is not distributed here.
