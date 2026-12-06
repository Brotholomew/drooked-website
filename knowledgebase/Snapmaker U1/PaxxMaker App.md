---
title: "PaxxMaker App"
tags:
  - snapmaker-u1
  - paxxmaker
  - app
  - ios
  - android
  - klipper
  - monitoring
  - spoolman
---

To access the PaxxMaker App on the App Store, click [here](https://apps.apple.com/app/paxxmaker/id6770208998). The source is on [GitHub](https://github.com/DanielR1c/Paxxmaker-iOS-App).

PaxxMaker is an independent iPhone, iPad and Apple Watch companion app for the Snapmaker U1, built by Daniel Richter. It is designed around the printer running [[paxx12 Extended Firmware]], which exposes Moonraker, but it also works with other Klipper-based single-nozzle printers. It is free with optional in-app support purchases, and it runs locally on your network by default.

## What it does

- **Live monitoring:** print progress, percentage, ETA, layer, temperatures for the extruder, bed, motors and chamber, and a live camera stream.
- **Control:** pause, resume, stop and emergency stop, browse files and start prints, run custom G-code macros, and change firmware configuration and calibration from the app.
- **Notifications:** print finished, cancelled, paused and empty filament, including which toolhead ran out on the U1. Live Activities and Dynamic Island show progress, and there is an Apple Watch app with complications.
- **Filament tracking:** connects to Spoolman for spool inventory and remaining weight. On the U1 it can assign a spool to each nozzle, deduct filament from the right spool when a tool change happens, and follow a spool's RFID tag between toolheads through SpoolLink.
- **NFC:** reads and writes filament spools over NFC using the OpenSpool format.
- **Smart plugs:** controls Tuya and Shelly plugs, shows live wattage, and can switch the printer off automatically after a print. With a smart plug and Spoolman, it calculates the electricity plus filament cost of each print.
- **Multiple printers:** saves several printers, each with its own colour theme, and discovers printers on the local network. Remote access is available through OctoEverywhere.
- **Slicing (beta):** PaxxMaker Slicer can arrange, scale and paint models on the phone. PaxxMaker Connect hands the job to OrcaSlicer on a Mac or Windows PC and sends the finished G-code back to the phone.

> [!note] Firmware and hardware requirements
> The full feature set needs the paxx12 custom firmware on the U1. Smart-plug features, auto shutdown and cost tracking need a compatible Tuya or Shelly plug. The App Store listing currently requires iOS 18.4 or later. PaxxMaker is not made by Snapmaker; use it at your own risk.

## Android alternatives

PaxxMaker is iOS-only. These Android apps cover the same monitoring and control job on a U1 running paxx12 firmware:

| App | What it is | Install |
|---|---|---|
| **Helix** | The closest U1-specific alternative. A Fluidd-style Moonraker client with live progress, bed and toolhead temperatures, macro groups, files, camera, bed mesh, history, timelapse, multiACE controls, Tailscale support, ntfy notifications and on-device slicing. Open source (AGPL-3.0). | [Android APK](https://github.com/FatBoy721/Helix/releases/latest) — sideload it, since it is not on the Play Store. |
| **Mobileraker** | A general-purpose Klipper/Moonraker client for Android and iOS. Pause, resume and stop jobs, control heaters, axes, fans and pins, send macros, browse files, watch cameras and manage multiple printers. Push notifications need the separate Mobileraker Companion. | [Google Play](https://play.google.com/store/apps/details?id=com.mobileraker.android) · [GitHub](https://github.com/Clon1998/mobileraker) |
| **Klipperoid** | A simpler, older Android-only Moonraker client. Monitors progress and temperatures, starts prints, shows a camera and sends notifications. A useful fallback on a spare phone or tablet, but its interface is more dated than Helix or Mobileraker. | [Google Play](https://play.google.com/store/apps/details?id=com.didwkrrk.klipperoid) |

None of these three reads or writes filament NFC tags the way PaxxMaker does. For the Spoolman and tag side on Android, use [SpoolPainter](https://play.google.com/store/apps/details?id=com.spoolpainter.app) — see [[SpoolKid]] — or paxx12's [SpoolLink proof of concept](https://github.com/paxx12-snapmaker-u1/spool-link-apps). Spoolman itself is covered in [[Spoolman]].

## See also

- [[paxx12 Extended Firmware]] — the firmware PaxxMaker is built around
- [[SpoolKid]] — iOS filament and NFC companion, with the Android SpoolPainter alternative
- [[Spoolman]] — self-hosted filament inventory backend
