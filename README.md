# CCToolify

CCToolify is a macOS toolkit for developers by ChiChi Studio. It frees disk space taken by developer caches, shows which apps hold your ports, and lets you control which apps can reach the network.

This repository hosts the public release builds. Source is not published here.

## Download

[Download the latest DMG](https://github.com/ChiChi-Studio/cctoolify-releases/releases/latest/download/CCToolify.dmg) · [All releases](https://github.com/ChiChi-Studio/cctoolify-releases/releases)

Open the DMG, drag CCToolify to Applications, then launch it. Builds are signed with a Developer ID and notarized by Apple. CCToolify updates itself via Sparkle.

## Features

- **Smart Clean**: finds caches and build leftovers from Xcode, simulators, Android, package managers and Docker. You choose what goes; deletes go to the Trash and can be undone, and data from running apps is skipped.
- **Explore**: Folders and Largest Files views show where the rest of your disk space went.
- **Listening Ports**: lists listening ports grouped by app, names Docker containers, and frees a port in one click.
- **Network**: shows connections by app, applies allow and block rules, and can ask before new connections.
- **Menu bar companion**: Disk, Ports and Network tabs. Disk has a pinned watch list and low-space alerts; Ports lists your dev servers, databases and Docker with Open and Stop; Network shows filter status, what was blocked in the last hour and the busiest apps. Optionally shows free space and your dev tool port count next to the icon.

## System requirements

- macOS 15 (Sequoia) or later
- Apple silicon or Intel Mac (universal build)
- Languages: English, Vietnamese, Spanish, French, German, Italian, Portuguese (Brazil), Japanese, Korean and Simplified Chinese (follows your Mac's language; System Settings names are shown in English)
- The Network feature needs its network extension turned on: System Settings › General › Login Items & Extensions › Network Extensions › CCToolify

## Trial and license

Free 7-day trial, then a limited mode (sizes only) until a license is activated. One license covers 2 Macs. More at [cctoolify.com](https://cctoolify.com).

## Support

Open an issue in this repository.
