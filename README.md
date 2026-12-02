# FreeXiod

FreeXiod connects a Mac to an Android phone’s mobile data over a USB cable. Its native menu-bar app controls a userspace RNDIS networking engine. You decide when tethering starts and whether the Mac should prefer the phone over Wi-Fi.

**Public beta 1.0.0-preview.4 (bundle version 1.0.0, build 4)** targets macOS 13 or later on Apple silicon and Intel, and RNDIS-capable Android 10 or later. The beta is free. Future versions may be paid. [Download build 4](https://github.com/FreeXStudio-Platform/freexiod-releases/releases/tag/v1.0.0-preview.4). The app is ad-hoc signed. macOS may block first launch because the beta lacks Developer ID signing and Apple notarization. Keep Gatekeeper enabled.

Build 4 fixes an intermittent engine-version check failure. It uses the same connection engine as build 3. The About panel says “local preview, build 4” because the tested ZIP was promoted directly to public beta. Companion service installation is only needed on Macs that lack the matching service.

> **Not yet verified on real hardware:** first-attempt DHCP (the first connection may need one USB tethering off/on retry), sleep and wake, repeated reconnects and replug, extended stability, and Intel and macOS 13 runtime. These parts are included so testers can try them, report problems and suggest fixes. Keep another internet connection available while testing.

## Verify your download

Download the ZIP and SHA256SUMS from the same release. In the download folder run `shasum -a 256 -c SHA256SUMS`. Continue only if the ZIP reports OK. The checksum confirms the archive matches the published bytes.

## Using the preview

Use a data-capable cable and unlock the phone. The app uses macOS Installer to request administrator approval for its background connection service. Enable USB tethering on the phone and select **Enable tethering** in FreeXiod. A cable connection alone does not mean the Mac is using mobile data. Check the selected route before enabling **Prefer the phone’s internet**.

Closing the window leaves the menu-bar app running. Quitting ends tethering. Reopening starts disabled. To remove the service, turn off tethering and run `sudo /Library/PrivilegedHelperTools/com.freexstudio.freexiod.engine uninstall`, then quit and remove the app.

## Find bugs, send fixes, earn rewards

We welcome testers, bug hunters and developers. Report a bug, a security problem or a fix privately to **Admin@freexstudio.com** and include your wallet address in that email if you want a reward. Accepted reports and fixes earn special FreeXStudio rewards, and donors receive special supporter rewards. Never post wallet addresses or security details publicly. Rewards are discretionary; read the [Bug Hunter and Contributor Rewards terms](REWARDS.md) and [how to contribute](CONTRIBUTING.md).

## Compatibility and feedback

A Samsung phone completed a phone-bound HTTPS request after one USB tethering off/on retry. Sleep/wake, repeated reconnects, extended stability and Intel runtime compatibility remain open. The app performs no automatic internet probes. USB debugging and a phone-side companion app are unnecessary.

Use Issues for reproducible bugs and Discussions for comments. Include your macOS and Android versions, phone model, expected result and what happened. Remove network addresses, device identifiers and credentials. See [security reporting](SECURITY.md), [release history](CHANGELOG.md), [terms](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.md).

Before installing, read the [user acknowledgment](USER_ACKNOWLEDGMENT.md) and [privacy notice](PRIVACY.md). [Report a problem](https://github.com/FreeXStudio-Platform/freexiod-releases/issues) or [leave a comment](https://github.com/FreeXStudio-Platform/freexiod-releases/discussions).
