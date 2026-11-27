# Privacy in FreeXiod builds 2 and 3

FreeXiod uses the USB connection to pass your Mac’s network traffic through the phone. The phone’s carrier, your DNS provider and the services you contact can receive information in the normal course of that traffic. Phone preference can change which connection carries other apps’ traffic. Mobile data and roaming charges may apply.

The connection service reads device and interface information to establish the link. It maintains local configuration and operating status, including byte counters. Installer and service logs can contain device or network details. Upgrades may retain local backups of service files. The app does not run automatic internet probes.

**Export redacted diagnostics** opens a save dialog. The report contains the app and OS version, simulation flag, connection state, route selection and traffic counters. Saving it creates a local text file. You decide whether to share it. Inspect reports before posting. Avoid posting raw logs, packet contents, IP addresses, passwords or device identifiers.

Opening the support website or using GitHub takes you to an external service. GitHub issues and discussions are public. Report sensitive matters using the contact in SECURITY.md. Donation addresses are bundled with the app. Any transaction you choose to initiate is subject to the wallet and network you use.

## Known build metadata

The published build 2 executable contains development-machine source paths in its debug metadata. These identify the build environment. They are separate from information on the Mac running the app. Build 3 removes them before signing.

## Bug reports and rewards

When you email a report, we use your email address, the report and any wallet address you send only to assess the report, contact you and deliver a reward. We keep them as long as needed for those purposes and for our records. Ask Admin@freexstudio.com to delete them once any reward is settled.
