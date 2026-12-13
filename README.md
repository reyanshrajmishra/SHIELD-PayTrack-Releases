# SHIELD PayTrack — Official Releases

Official Android application releases for SHIELD PayTrack, published by
SHIELD Intelligence. The application is proprietary software: see
[`LICENSE`](LICENSE) in this repository. This repository contains compiled
distributions only — not open-source source code.

## Current status

No production release has been published yet. When the first production
release is published it will appear below and on the
[GitHub Releases](https://github.com/reyanshrajmishra/SHIELD-PayTrack-Releases/releases)
page with its version, release notes and SHA-256 checksum.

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
