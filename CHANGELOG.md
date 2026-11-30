# Changelog

Release notes are taken from the matching `## [<platform> X.Y.Z]` section (windows, android, linux) when that platform is released.
Write user-facing text only: this file is published to the public repository.

## [windows 3.0.1] - 2026-11-30
- Paired devices now stay on the Devices page when they are offline. Send files or folders to an offline paired
  device and they wait in a queue, then go out as soon as the device is back online.
- Each paired device remembers every address it was reached at (Wi-Fi, Ethernet, VPN), so it can be found again
  even where automatic discovery does not work. The saved addresses are listed in Settings, under Paired devices.
- New option to hide nearby devices that are not paired.
- More reliable device discovery: a device that went to sleep or left without saying goodbye now shows as offline
  within seconds, and discovery recovers on its own when you switch networks, reconnect Wi-Fi or connect a VPN.
- Fixed: files sent from the Explorer right-click menu could be lost if OmniFerry was still starting.

## [windows 0.1.1] - 2026-11-16
- Stability and maintenance improvements.

## [windows 0.1.0] - Unreleased
- First release: device discovery, encrypted multi-lane transfers with pause/resume, 1-to-many sending,
  clipboard sync, QR web gateway, dark/light themes.
- Installer with uninstaller (per-user, no administrator needed) plus a portable zip.