---
title: "SpoolKid"
tags:
  - guides
  - spoolkid
  - spoolman
  - filament
  - nfc
  - ios
  - android
  - snapmaker-u1
---

To access the SpoolKid project, click [here](https://github.com/marko-p/SpoolKid). The app website is [spoolkid.com](https://www.spoolkid.com/), and the public iOS beta is on TestFlight: [testflight.apple.com/join/Y4BmejQk](https://testflight.apple.com/join/Y4BmejQk).

SpoolKid is a free, open-source iOS app that keeps filament spools, their NFC tags and the printer in sync. It started as a way to manage the Snapmaker U1 with [[paxx12 Extended Firmware]] and its OpenSpool support, and it now works as a companion for a self-hosted [[Spoolman]] or FilaMan server. You can also use an on-device library with no server at all, then migrate it later.

## What it does

- **Filament library:** spools, filaments, manufacturers and storage locations, grouped by filament, material, manufacturer, location or colour. Empty-spool weights per brand let a weighed spool report how much filament is left.
- **Three backends:** an on-device library, Spoolman, or FilaMan. Spoolman supports Basic Auth, an API key or OpenID Connect.
- **NFC tags:** reads and writes NTAG213/215/216 tags in six formats — OpenSpool (the default), OpenPrintTag, OpenTag3D, Anycubic ACE, ELEGOO and TigerTag. Reading auto-detects the format.
- **SpoolmanDB import:** pulls filament definitions from the community catalogue so you do not retype every material and temperature range.
- **Snapmaker U1 tab:** connects over Moonraker (stock firmware, Extended Firmware or Bespok3d) and shows what each of T1–T4 holds, live, including where the value came from. It flags disagreements between the tag, the printer and your library, and can assign a spool to a toolhead.
- **Camera and scale:** scans QR codes and printed filament labels with OCR, reads colours from the camera, and records remaining weight from a Bluetooth scale.
- **Tag ownership:** links any number of tags to a spool. Links are stored in Spoolman's `card_uids` field for SpoolLink compatibility, in Spoolman's native tags on 0.27+, or in FilaMan's `rfid_uid`.

> [!note] U1 RFID readers
> SpoolKid can read and write tags at the U1's own four RFID readers, without holding the phone against the spool, but that needs the separate [SpoolKid RFID Writer](https://github.com/marko-p/SpoolKid-RFID-Writer) plugin and a Bespok3d-based setup. The normal phone-to-tag NFC flow works without it.

## Install on iOS

SpoolKid is distributed as a TestFlight beta, not through the App Store.

1. Install **TestFlight** from the App Store: [apps.apple.com/app/testflight/id899247664](https://apps.apple.com/app/testflight/id899247664).
2. Open the public beta link **on the iPhone**: [testflight.apple.com/join/Y4BmejQk](https://testflight.apple.com/join/Y4BmejQk).
3. Tap **Accept**, then **Install**, and open SpoolKid.
4. Allow **NFC** when iOS asks. Allow **Bluetooth** if you want to use a scale, and **Camera** if you want label scanning or colour capture.
5. In the app's settings, choose the backend. For Spoolman, enter the full URL including the port, for example `http://192.168.1.50:7912`, then test the connection.
6. On the U1, add the printer through Moonraker and use the Printer tab to check T1–T4 or assign a scanned spool to a toolhead.

An NFC-capable iPhone (iPhone 7 or newer) is required for tag reading and writing. Check the TestFlight page for the current minimum iOS version, and keep in mind that TestFlight builds expire after 90 days — install updates through TestFlight to keep the beta working.

If the beta is full, the source can be built with Xcode 16 or newer for iOS 18 or newer. That needs an Apple Developer account, and NFC and the camera only work on a physical device, not the Simulator. The build steps are in the [README](https://github.com/marko-p/SpoolKid#install).

## Android alternative: SpoolPainter

[SpoolPainter](https://play.google.com/store/apps/details?id=com.spoolpainter.app) is the Android counterpart for the Spoolman and NFC workflow. It is free, open source (GPL-3.0), and made by ni4223: [source on GitHub](https://github.com/ni4223/SpoolPainter).

- **Inventory:** browse, create and edit spools and filaments directly in Spoolman, including colour, weights, density, temperatures and per-spool price.
- **NFC:** reads and writes OpenSpool tags, creates a filament and spool in Spoolman and pairs the tag in one flow, and can pair a second tag on the other side of the same spool.
- **Vendor tags:** reads Bambu Lab, Snapmaker, QIDI, Anycubic, Elegoo and Creality tags. Snapmaker, QIDI, Anycubic and Elegoo work out of the box; Bambu Lab and Creality need a one-time setup.
- **Offline-ish use:** with no Spoolman URL configured, it can still write OpenSpool tags; Spoolman unlocks the inventory features.
- **Privacy:** no account, cloud, analytics or telemetry. The Spoolman URL is the only network destination.

Install it from [Google Play](https://play.google.com/store/apps/details?id=com.spoolpainter.app). There is also an [open testing beta track](https://play.google.com/apps/testing/com.spoolpainter.app), and releases and APKs are on [GitHub](https://github.com/ni4223/SpoolPainter/releases). It needs Android 10 or newer and an NFC-capable phone.

The two apps are not feature-for-feature identical. SpoolPainter focuses on Spoolman and NFC tag management; SpoolKid adds the local library, FilaMan, label OCR, Bluetooth scales, colour matching and the U1 toolhead view. Both write the same OpenSpool data and pair tags by UID, so they can be used against the same Spoolman instance.

## See also

- [[Spoolman]] — the self-hosted inventory server both apps can use
- [[PaxxMaker App]] — iOS printer monitor with Spoolman spool and cost tracking
- [[paxx12 Extended Firmware]] — U1 firmware with OpenSpool and SpoolLink support
