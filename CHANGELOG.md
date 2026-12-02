# FreeXiod changelog

## 1.0.0-preview.5 · Build 5 · public beta

### December 2, 2026

Settings → About and diagnostics identify this release as “FreeXiod 1.0.0-preview.5 · public beta, build 5”. Both use the version and build number in the app bundle. This release includes build 4’s engine-version check fix and uses the same connection service.

## 1.0.0-preview.4 · Build 4 · public beta

### December 2, 2026

Fixed a timing bug that could make the app report a version mismatch when the engine had returned its correct version. The app now reads all output through the end of the pipe and waits for the process to finish. The engine remains at 1.0.0-preview.2. The release ZIP is the tested build whose About panel says “local preview, build 4.”

## 1.0.0-preview.3 · Build 3 · public beta

### November 28, 2026
Published build 3 as a free, ad-hoc signed public beta. It keeps the build 2 networking engine and connection service byte for byte, so an installed service does not need reinstalling. The app executable no longer contains development-machine paths. The app carries the public beta license, with correct locations for the third-party license texts, a good-faith testing permission and contribution terms. The About tab and diagnostics show the new version. Opened the FreeXStudio Bug Hunter and Contributor Rewards programme.

Not yet verified on hardware: first-attempt DHCP, sleep and wake, repeated reconnects and replug, extended stability, and Intel and macOS 13 runtime. Build 2 and its checksum are unchanged.

## 1.0.0-preview.2 · Build 2

### November 28, 2026
Published build 2 as a free, ad-hoc signed macOS preview with a SHA-256 checksum. Opened the public documentation and feedback repository. Documented the current free preview terms, security contact, compatibility and third-party licenses.

### November 10, 2026
Verified Samsung USB internet access after retrying the first DHCP negotiation. Verified switching from phone preference back to automatic routing, closing the window, quitting, reopening disabled and cleanup after an app crash. Wi-Fi internet access was restored. Extended stability, sleep/wake, repeated replug and Intel runtime testing remain open.

### November 9, 2026
Established the native macOS project and recorded component provenance. Integrated the MIT-licensed RNDIS engine and portable sanitizer tests. Added the Cable Arc artwork, universal preview packaging, bundled fonts, menu-bar access and optional donation information. Refined the layout and exposed phone routing preference separately from enabling tethering. Added an explicit enable switch, app-lifetime control and watchdog cleanup. Quieted routine status polling so it no longer interrupts controls.

### November 28, 2026 documentation update
Added the build 2 privacy notice and user acknowledgment, including what diagnostic exports contain, how routing affects mobile data usage and how the public preview license applies to this build. The binary and its published checksum are unchanged.

The build 2 audit identified development-machine paths in executable metadata. See [privacy](PRIVACY.md). A clean successor package needs a distinct build identity, signature, checksum and validation.
