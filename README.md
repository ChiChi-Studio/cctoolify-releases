# CCToolify

<p align="center">
  <a href="https://cctoolify.com"><img src="assets/cctoolify-banner.png" alt="CCToolify for Mac: four dev tools in one Mac app. Smart Clean, Ports, Network and Local Proxy" width="800"></a>
</p>

CCToolify is a macOS toolkit for developers by ChiChi Studio. It frees disk space taken by developer caches, shows which apps hold your ports, lets you control which apps can reach the network, and records your apps' API calls through a local proxy so you can replay them in Postman or JMeter.

This repository hosts the public release builds. Source is not published here.

## Download

[Download the latest DMG](https://github.com/ChiChi-Studio/cctoolify-releases/releases/latest/download/CCToolify.dmg) · [All releases](https://github.com/ChiChi-Studio/cctoolify-releases/releases)

Open the DMG, drag CCToolify to Applications, then launch it. Builds are signed with a Developer ID and notarized by Apple. CCToolify updates itself via Sparkle.

## Features

- **Smart Clean**: finds caches and build leftovers from Xcode, simulators, Android, package managers and Docker. You choose what goes; deletes go to the Trash and can be undone, and data from running apps is skipped.
- **My Storage**: one whole-disk scan, two tabs. The Folder map shows your disk as a Treemap or an Icicle, coloured by folder or by age; Largest Files lists the biggest files. Open, show in Finder or move to the Trash from either.
- **Listening Ports**: lists listening ports grouped by app, names Docker containers, and frees a port in one click.
- **Network**: shows connections by app, applies allow and block rules, and can ask before new connections.
- **Local Proxy**: shows the HTTP and HTTPS requests your apps send through it, with the app that sent each one. HTTPS is decrypted only for the hosts you choose, using a root certificate made on your Mac. Search, filter and inspect requests, and copy any of them as cURL. One switch makes it the macOS proxy, and the Connect menu sets up the terminal, the iOS Simulator and the Android Emulator.
- **Record Session and Flows**: record only the apps and endpoint regex you pick, then Build Flow turns the recording into an ordered API flow, with tokens, IDs and cookies passed from one step to the next. Export it as a Postman collection and environment, or a JMeter test plan.
- **Menu bar companion**: Disk, Ports and Network tabs. The icon shows a signal while the Local Proxy is listening. Disk has a pinned watch list and low-space alerts; Ports lists your dev servers, databases and Docker with Open and Stop; Network shows filter status, what was blocked in the last hour and the busiest apps. Optionally shows free space and your dev tool port count next to the icon.

## System requirements

- macOS 15 (Sequoia) or later
- Apple silicon or Intel Mac (universal build)
- Languages: English, Vietnamese, Spanish, French, German, Italian, Portuguese (Brazil), Japanese, Korean and Simplified Chinese (follows your Mac's language; System Settings names are shown in English)
- The Network feature needs its network extension turned on: System Settings › General › Login Items & Extensions › Network Extensions › CCToolify
- HTTPS decryption in the Local Proxy needs its root certificate trusted in your Keychain. You can export or remove the certificate at any time from Settings › Local Proxy

## Privacy

CCToolify has no account, analytics or telemetry. The Local Proxy listens on 127.0.0.1 only, and what it captures stays in memory on your Mac: nothing is sent to ChiChi Studio. The app only goes online to check your license, look for updates, fetch app settings, count installs anonymously, and forward the traffic you send through the Local Proxy.

## Trial and license

Free 7-day trial, then a limited mode until a license is activated: disk sizes stay visible, and the Local Proxy keeps capturing, recording sessions and building flows. HTTPS decryption, the macOS proxy switch and Postman/JMeter export need a license. One license covers 2 Macs. More at [cctoolify.com](https://cctoolify.com).

## Support

Open an issue in this repository.
