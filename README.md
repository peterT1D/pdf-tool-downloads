# PDF Tools

Desktop tools for compressing, merging and splitting PDFs, and converting images to PDF. Documents are processed locally on your computer.

## Downloads

The current stable release is [PDF Tools 1.1.0](https://github.com/peterT1D/pdf-tool-downloads/releases/tag/v1.1.0).

- [Download Windows installer](https://github.com/peterT1D/pdf-tool-downloads/releases/download/v1.1.0/PDF-Tools-Setup-1.1.0.exe)
- [Download Linux AppImage](https://github.com/peterT1D/pdf-tool-downloads/releases/download/v1.1.0/PDF-Tools-1.1.0-Linux-x86_64.AppImage)

Version 1.1.0 makes every PDF feature free and replaces licence activation with optional support and signed updates. No account, licence key, activation or device limit is required.

Checksums, signed updater metadata, dependency notices and platform requirements are included on the release page. Older 1.x copies with the updater can discover this stable release and verify its packages before installation. Windows installers are not Authenticode-signed; Windows may display an unknown-publisher or SmartScreen warning. The updater signature does not establish a Windows publisher identity.

| Platform | Package |
| --- | --- |
| Windows 10/11 x64 | Installer for all users; administrator approval required |
| Linux x86_64 | Experimental AppImage; current build targets glibc 2.39 or newer, such as Ubuntu 24.04 |

macOS and ARM packages are not available.

## Free to use, with optional support

All PDF features are free: batch compression, merging multiple PDFs with page exclusions, splitting, selected-page exports and converting multiple images. PDF processing works offline and does not require a credential store.

The **Support development** button opens a separate voluntary Creem contribution checkout. Supporting development does not unlock additional features and is not required to use the app. It does not create a subscription. Website and support: [pdftool.eu](https://pdftool.eu).

Previously purchased licence keys are not required in 1.1.0. Existing licence records remain untouched; older releases retain their original behavior until upgraded.

Supported image inputs: JPG/JPEG, PNG, BMP, TIFF and WebP. Convert HEIC/HEIF first. Ghostscript is not required.

## Languages

English (default), German, Spanish, French, Croatian, Italian, Dutch, Polish, Portuguese and Slovenian. English is first in the picker; the remaining languages are alphabetical by displayed name. Instructions are included in every supported language.

## Updates

The application checks this repository for compatible stable updates in the same major version. Prereleases are excluded from automatic update offers. It verifies signed update packages before offering installation. Installation and restart require your confirmation; Windows also requests administrator approval.

Existing copies without the updater need one manual upgrade first. Existing licence records and language settings are retained during upgrades.

## About this repository

This repository contains public download information and release packages. Application source code is maintained separately. Dependency notices are included in the packages and attached separately to the release.

See the [changelog](CHANGELOG.md) for release information.
