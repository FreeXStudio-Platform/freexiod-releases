# FreeXiod

FreeXiod connects a Mac to an Android phone’s mobile data over a USB cable. Its native menu-bar app controls a userspace RNDIS networking engine. You decide when tethering starts and whether the Mac should prefer the phone over Wi-Fi.

Preview 1.0.0-preview.2 (bundle version 1.0.0, build 2) targets macOS 13 or later on Apple silicon and Intel, and RNDIS-capable Android 10 or later. The preview is free. Future versions may be paid. [Download build 2](https://github.com/FreeXStudio-Platform/freexiod-releases/releases/tag/v1.0.0-preview.2). This preview is ad-hoc signed and has no Apple Developer ID signature or notarization. macOS may block first launch. Keep Gatekeeper enabled.

## Verify your download

Download the ZIP and SHA256SUMS from the same release. In the download folder run `shasum -a 256 -c SHA256SUMS`. Continue only if the ZIP reports OK. The checksum confirms the archive matches the published bytes.

## Using the preview

Use a data-capable cable and unlock the phone. The app uses macOS Installer to request administrator approval for its background connection service. Enable USB tethering on the phone and select **Enable tethering** in FreeXiod. A cable connection alone does not mean the Mac is using mobile data. Check the selected route before enabling **Prefer the phone’s internet**.

Closing the window leaves the menu-bar app running. Quitting ends tethering. Reopening starts disabled. To remove the service, turn off tethering and run `sudo /Library/PrivilegedHelperTools/com.freexstudio.freexiod.engine uninstall`, then quit and remove the app.

## Compatibility and feedback

A Samsung phone completed a phone-bound HTTPS request after one USB tethering off/on retry. Sleep/wake, repeated reconnects, extended stability and Intel runtime compatibility remain open. The app performs no automatic internet probes. USB debugging and a phone-side companion app are unnecessary.

Use Issues for reproducible bugs and Discussions for comments. Include your macOS and Android versions, phone model, expected result and what happened. Remove network addresses, device identifiers and credentials. See [security reporting](SECURITY.md), [release history](CHANGELOG.md), [terms](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.md).

Before installing, read the [user acknowledgment](USER_ACKNOWLEDGMENT.md) and [privacy notice](PRIVACY.md). [Report a problem](https://github.com/FreeXStudio-Platform/freexiod-releases/issues) or [leave a comment](https://github.com/FreeXStudio-Platform/freexiod-releases/discussions).
