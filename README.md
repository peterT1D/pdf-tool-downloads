# PDF Tools Pro

Desktop tools for compressing, merging and splitting PDFs, and converting images to PDF. Documents are processed locally on your computer.

## Downloads

The current stable release is [PDF Tools Pro 1.0.3](https://github.com/peterT1D/pdf-tool-downloads/releases/tag/v1.0.3).

- [Download Windows installer](https://github.com/peterT1D/pdf-tool-downloads/releases/download/v1.0.3/PDF-Tools-Setup-1.0.3.exe)
- [Download Linux AppImage](https://github.com/peterT1D/pdf-tool-downloads/releases/download/v1.0.3/PDF-Tools-1.0.3-Linux-x86_64.AppImage)

Version 1.0.3 adds a visible notice after an update has been downloaded and verified, and retries automatic checks after internet connectivity failures. Installation still requires your confirmation. The refreshed interface, ten languages and saved preferences are retained.

Checksums, signed updater metadata, dependency notices and platform requirements are included on the release page. Older 1.x copies with the updater can discover this stable release and verify its packages before installation. Windows installers are not Authenticode-signed; Windows may display an unknown-publisher or SmartScreen warning. The updater signature does not establish a Windows publisher identity.

| Platform | Package |
| --- | --- |
| Windows 10/11 x64 | Installer for all users; administrator approval required |
| Linux x86_64 | Experimental AppImage; current build targets glibc 2.39 or newer, such as Ubuntu 24.04 |

macOS and ARM packages are not available.

## Free and Pro

Free includes single-PDF compression, merging two PDFs without page exclusions, basic splitting into two parts, and converting one image to PDF.

Pro adds batch compression, merging more PDFs with page exclusions, exporting selected pages, and converting multiple images. Pro is activated with a license key purchased through Creem. See [pdftool.eu](https://pdftool.eu) for the product and support. This build uses production Creem: purchases are real, not simulated. The proposed price is EUR 7 one-time plus applicable tax; the actual checkout offer governs.

The 1.x offer allows one active device per key. Deactivating the old device makes the key available for transfer. On Windows, activation applies to all users of that computer.

Supported image inputs: JPG/JPEG, PNG, BMP, TIFF and WebP. Convert HEIC/HEIF first. Ghostscript is not required.

## Languages

English (default), German, Spanish, French, Croatian, Italian, Dutch, Polish, Portuguese and Slovenian. English is first in the picker; the remaining languages are alphabetical by displayed name. Instructions are included in every supported language.

## Updates

The application checks this repository for compatible stable updates in the same major version. Prereleases are excluded from automatic update offers. It verifies signed update packages before offering installation. Installation and restart require your confirmation; Windows also requests administrator approval.

Existing copies without the updater need one manual upgrade first. Your license and language settings are retained during upgrades.

## About this repository

This repository contains public download information and release packages. Application source code is maintained separately. Dependency notices are included in the packages and attached separately to the release.

See the [changelog](CHANGELOG.md) for release information.
