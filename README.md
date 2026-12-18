# SHIELD PayTrack — Official Releases

Official Android application releases for SHIELD PayTrack, published by
SHIELD Intelligence. The application is proprietary software: see
[`LICENSE`](LICENSE) in this repository. This repository contains compiled
distributions only — not open-source source code.

## Current status

Latest release: **v1.0.0** (versionName 1.0.0, versionCode 3) — see
[`RELEASE-v1.0.0.md`](RELEASE-v1.0.0.md) for details, and the
[GitHub Releases](https://github.com/reyanshrajmishra/SHIELD-PayTrack-Releases/releases)
page for the signed APK asset and its SHA-256 checksum. The same APK is also
available from the official website download page:
https://paytrack.shieldintelligence.in/download

## Download

Visit the [GitHub Releases](https://github.com/reyanshrajmishra/SHIELD-PayTrack-Releases/releases)
page to download the latest stable version.

## Identifying an official build

- Application package ID: `in.shieldintelligence.paytrack`
- Each release states its version name and version code in the release notes.
- Official production builds are signed with the publisher's release
  certificate (`CN=SHIELD PayTrack, OU=Release Engineering,
  O=SHIELD Intelligence, C=IN`). Debug-signed builds are **not** production
  releases and are never distributed here.
- Supported Android versions: Android 5.1 (API 22) and newer.

## Installation

1. Download the APK from an official release.
2. Verify its SHA-256 checksum against the release notes, for example:
   - Linux/macOS: `sha256sum <file>.apk`
   - Windows (PowerShell): `Get-FileHash <file>.apk -Algorithm SHA256`
3. Allow installation from your browser or file manager if Android asks.
4. Install and open SHIELD PayTrack.

Installing an official release over a debug-signed build of the same
package will fail due to the different signing certificate; uninstall the
debug build first (uninstalling deletes the app's local data — create an
encrypted backup before doing so if you need it).

## Authenticity

- This repository distributes official application builds only.
- Android application source code is maintained separately in a private
  repository.
- Every production release includes version information and a SHA-256
  checksum.
- Debug builds are not production releases.

## Support

Email: querieshield@gmail.com

## Publisher

SHIELD Intelligence
Etawah, Uttar Pradesh, India
