# Changelog

## 1.0.2 — 2026-12-20

- Modernized desktop UI with teal accents, rounded controls and document/preview/export cards.
- Application icon in the header and consistent licensing dialog styling.
- English by default for new users; other languages alphabetical, with saved choices preserved.
- Responsive file toolbars, scrolling workspaces and keyboard access to export controls.
- Fixed partially clipped export buttons during keyboard focus scrolling on Windows.
- Both platform packages verified by the signed update manifest; stable 1.x updates supported.
- Windows installers remain unsigned with Authenticode; Microsoft Store distribution is deferred.

## 1.0.1 — 2026-12-20

First official stable release.

- Production checkout uses pay.pdftool.eu.
- Exact-domain validation and a CI check of the shipped configuration.
- Signed Windows/Linux update packages for installed 1.0.0 copies.
- Windows installation and Linux glibc requirements remain unchanged.

## 1.0.0-beta.1 — 2026-12-20

Withdrawn on 2026-12-20. The beta release and its packages have been removed; use the latest stable release instead.

First public testing prerelease for Windows x64 and Linux x86_64.

- Local PDF compression, merging and splitting, and image-to-PDF conversion.
- Free features and license-activated Pro features.
- Ten European interface and instruction languages with saved selection.
- Windows x64 installer and experimental Linux x86_64 AppImage.
- Compatible 1.x update checks, verified downloads, and confirmed installation and restart.

- PDFium previews and pypdf/Pillow optimization; no Ghostscript dependency.
- HEIC/HEIF and AVIF codecs are not included.
- Production Creem billing: EUR 7 one-time plus applicable tax; one transferable active device.
- Signed update manifest, SHA-256 checksums and platform-specific dependency license archives.
- Prereleases require manual installation; the automatic updater offers stable releases only.
