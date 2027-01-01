# Changelog

## 1.1.0 — 2027-01-01

- Make every PDF feature free, including batch exports, page exclusions and selected page exports.
- Replace licence activation with optional support, help and signed updates in all ten UI languages.
- Remove startup licence checks and credential access; preserve existing licence records.
- Add a separate, optional contribution checkout setting; never reuse the previous paid checkout.

## 1.0.3 — Unreleased

- Show a translated, nonmodal update banner in the main window after a newer
  compatible package has been downloaded and verified. View opens the existing
  update dialog; installation and restart still require confirmation.
- Retry failed automatic network checks with bounded backoff (1, 5, 15, 30 min),
  then return to daily checks after success. Rate limits wait at least 15 min.
- Keep no-update, offline and unverified-package cases quiet and preserve licenses.
- Release theme images on the Tk owning thread when closing the window, and
  collect destroyed test interpreters before later PDF tests start worker threads.
- Withdraw the old public beta release; stable 1.0.1 and 1.0.2 remain available.

## 1.0.2 — 2026-12-20

- Refresh the desktop UI with teal accents, the application icon in the header,
  rounded buttons and document/preview/export cards, and consistent licensing styling.
- Keep every tab visible and reflow file controls for longer translations.
  The workspace scrolls on small screens; keyboard focus reveals export controls.
- Reveal focused controls with pixel-accurate scrolling so Windows font and
  viewport sizes cannot leave buttons clipped by a coarse scroll increment.
- Use English on first launch or when language settings are missing or invalid.
  Keep English first and sort the remaining languages by their displayed names;
  preserve the user's saved language selection.
- Include the configured production Creem store ID alongside the existing product
  and checkout settings. Purchases continue to use production Creem.
- Exercise all ten languages at 1180 × 860 and 760 × 580, checking visible tabs,
  complete file-button labels and keyboard access to each export action.

Windows installers remain unsigned with Authenticode. Signed update manifests
verify downloaded updates but do not establish a Windows publisher identity or
remove the Windows internet-download marker (Properties → Unblock).
Microsoft Store distribution is deferred.

## 1.0.1 — 2026-12-20

- Accept the production checkout domain pay.pdftool.eu alongside www.creem.io.
  Test-mode checkout stays restricted to www.creem.io; HTTPS, port and host checks remain in place.
- Validate the shipped licensing configuration in CI before packaging.
- New package version avoids replacing the already published 1.0.0 beta artifacts.

## 1.0.0 — 2026-12-20 (PDF Tools Pro, public beta 1)

New product version line, separate from the legacy PDF Orodja 2.1.2 line.

- Free: single PDF compression, merging two PDFs without page exclusions,
  basic splitting into two parts, and one image to PDF.
- Pro: batch compression, unrestricted merge count and page exclusions,
  selected-page export, and multiple images to PDF.
- Creem test/production client licensing with activation, validation, deactivation,
  OS credential storage and a seven-day offline grace period.
- One-device offer with self-service deactivation and transfer; deactivation
  frees the seat without invalidating the purchase. Named-user login is not implemented.
- License dialog with checkout and support links.
- Ten European UI/help languages with saved selection: Slovenian, English,
  German, French, Spanish, Italian, Portuguese, Polish, Dutch and Croatian.
- Automatic stable 1.x update checks and signed background downloads for Windows
  x64 and Linux x86_64, with confirmed installation and restart.
- Ed25519 manifest verification, package integrity checks, platform/glibc gates,
  atomic AppImage replacement with backup, and the Windows installer/UAC helper.
- Offline release-metadata signing tool; only the public verification key ships.
- Automated licensing/PDF regression tests and Windows artifact workflow.
- Public download metadata and a GitHub Actions workflow for unpublished release
  drafts; the first testing draft is v1.0.0-beta.1, without installer assets.
- Inno Setup installer for all Windows users, Start menu/optional desktop
  shortcuts, uninstall entry, upgrade/downgrade checks and optional signing.
- One Windows activation per machine using shared DPAPI-protected records,
  cross-process locking and periodic synchronization between user accounts.
- Windows CI installation/reinstallation/removal smoke test.
- Experimental Linux x86_64 AppImage with PDFium, Python/Tk and all UI languages;
  per-user keyring licensing. Ghostscript is no longer bundled or invoked.
- PDF optimization with pypdf/Pillow preserves text, vectors and document structure;
  conservative image downsampling and stream compression never enlarge the output.
- HEIC/HEIF codecs are excluded from desktop bundles; convert these images first.
- Runtime dependency versions and license texts are bundled with each platform.
- Packaged PDF optimization/rendering self-test runs without a display or network.
- Production Creem configuration and EUR 7 one-time price plus applicable tax.
- Installed builds use an unpacked runtime to avoid extracting Python libraries
  and PDFium on every launch; the standalone portable EXE remains available.

No installer release published. Test product and checkout are unconfigured.
The public downloads repository `peterT1D/pdf-tool-downloads` is live with download
information and a changelog; signed packages have not been published.
Commercial redistribution of Ghostscript and bundled codecs needs review before release.
