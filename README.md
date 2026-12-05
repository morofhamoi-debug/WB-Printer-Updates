# WB-PRINTER — public updates

This repository is the **public distribution channel** for WB-PRINTER Windows installers.

The application source code is maintained separately in a private repository and is not published here.

## What is published here

Each stable GitHub Release contains two downloadable assets:

- `WB-PRINTER-Setup.exe` — the Windows installer.
- `latest.json` — version information and the SHA-256 checksum of that exact installer.

The application checks the `latest.json` asset from the latest release. When a newer version is available, WB-PRINTER offers to download the installer to the user's Downloads folder. The user closes the application and starts the installer manually.

## Download

Open **Releases** and download `WB-PRINTER-Setup.exe` from the latest stable release.

## Integrity

The manifest contains the release version, the installer URL, a SHA-256 checksum, and publication timestamp. WB-PRINTER verifies the checksum after downloading and refuses to use an installer that does not match it.

A checksum detects accidental corruption or a mismatch between the published manifest and installer. It is not a substitute for a digitally signed Windows executable.

## Release publishing

Releases are built and published by GitHub Actions in the private WB-PRINTER source repository. The publishing workflow uses a fine-grained GitHub token stored there as the `WB_PRINTER_UPDATES_TOKEN` Actions secret. The token should be limited to this repository and granted **Contents: Read and write** permission.

Do not upload source code, credentials, or private configuration to this repository.
