# Privacy

TEMPLATE: review before publishing and update it before any release that adds ads or analytics.

**What OmniFerry does with your data**
- Files and clipboard content go directly from one of your devices to another over your local network, encrypted with TLS.
  They are never uploaded to a server operated by the author.
- The app stores on your device: settings, a list of paired devices (with the addresses they were reached at), its own certificate
  and key, unfinished transfers, files waiting to be sent to a device that is offline, and a log file. Nothing is sent anywhere
  automatically, except the update check described below.
- While running, the app announces its name, OS and certificate fingerprint to the local network (mDNS) so your devices can find it.
  Anyone on the same network can see this.
- The browser gateway, when enabled, is reachable by anyone on your network who has its link.

**Update check (Android and Windows apps)**
- Unless you switch off *Check automatically* (Android: Settings; Windows: the Software update window, Ctrl+U), the app asks
  GitHub (`api.github.com`) for the list of this project's releases and this project's website (`rhshourav.github.io`) for its
  `latest.json`, at most about twice a day, and when you ask it to check. The requests carry the app's name and version and your
  network's IP address, like any visit to a web page. No account, no identifier, and nothing about your files or devices is
  sent. If you choose to install an update, the app downloads it from `github.com` and checks it against a published SHA-256
  checksum before it is used. The Windows app also remembers when it last checked and which version you skipped, in a small
  file next to its other settings.

**Android app only**
- Camera: used only to read a QR code, and only while the scanner is open. Pictures are not saved or sent anywhere.
- Tap to send: two phones exchange a short one-time ticket by NFC or QR code. Anyone who can see the QR code on the receiving
  phone's screen while it is shown could use it to send files to that phone, so show it only to the person sending.

**Accounts, analytics, ads**
- This version has no accounts, no analytics and no advertising.
- If a future version adds ads or analytics, this document will be updated first and the release notes will say so.

**Contact**: open an issue on this repository.
