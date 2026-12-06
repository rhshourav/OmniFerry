# Changelog

Release notes are taken from the matching `## [<platform> X.Y.Z]` section (windows, android, linux) when that platform is released.
Write user-facing text only: this file is published to the public repository.

## [android 3.0.1] - 2026-12-01
- First Android release: find OmniFerry devices on your network and send files or folders to Windows PCs and other
  phones, to one device or several at once. Transfers are encrypted and can be paused and resumed. Clipboard text
  syncs between your devices.
- Tap to send between two phones: hold them together (NFC) or scan a QR code, with or without a shared Wi-Fi network.
- Paired devices stay on the Devices page when they are offline. Send files or folders to an offline paired device and
  they wait in a queue, then go out as soon as the device is back online.
- Each paired device remembers every address it was reached at, so it can be found again even where automatic
  discovery does not work.
- New option to hide nearby devices that are not paired, and a blocklist for devices you never want to hear from.
- Received files can be sorted by type (photos to Pictures, videos to Movies, and so on) or saved to a folder you
  pick.
- A Quick Settings tile turns OmniFerry on and off from the notification shade, and the notification has a Stop
  button.
- Dark and light themes with an accent colour of your choice, and a share-sheet entry to send from any app.
- The app checks GitHub for a newer version at most about twice a day (switch it off in Settings) and installs an
  update only after you confirm it.
- Every release has one universal APK and one APK per architecture (arm64-v8a, armeabi-v7a, x86_64, x86), named
  OmniFerry-<version>-<architecture>.apk. If you are not sure which to install, use the universal one.

## [windows 3.0.1] - 2026-11-30
- Paired devices now stay on the Devices page when they are offline. Send files or folders to an offline paired
  device and they wait in a queue, then go out as soon as the device is back online.
- Each paired device remembers every address it was reached at (Wi-Fi, Ethernet, VPN), so it can be found again
  even where automatic discovery does not work. The saved addresses are listed in Settings, under Paired devices.
- New option to hide nearby devices that are not paired.
- More reliable device discovery: a device that went to sleep or left without saying goodbye now shows as offline
  within seconds, and discovery recovers on its own when you switch networks, reconnect Wi-Fi or connect a VPN.
- OmniFerry checks for a newer version (press Ctrl+U, or see Settings, Updates). It can download the installer,
  verify it against the published checksum and run it, but never installs anything until you click. The automatic
  check can be switched off in the update window, and sends nothing but the app name and version.
- Fixed: files sent from the Explorer right-click menu could be lost if OmniFerry was still starting.

## [windows 0.1.1] - 2026-11-16
- Stability and maintenance improvements.

## [windows 0.1.0] - Unreleased
- First release: device discovery, encrypted multi-lane transfers with pause/resume, 1-to-many sending,
  clipboard sync, QR web gateway, dark/light themes.
- Installer with uninstaller (per-user, no administrator needed) plus a portable zip.