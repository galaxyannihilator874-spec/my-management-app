# ApexLedger

**Offline-first desktop ledger for managing products, customers, and transactions.**

[![Latest release](https://img.shields.io/github/v/release/galaxyannihilator874-spec/my-management-app?style=flat-square)](https://github.com/galaxyannihilator874-spec/my-management-app/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2B-blue?style=flat-square)](#installation)
[![License](https://img.shields.io/badge/license-Proprietary-red?style=flat-square)](https://github.com/galaxyannihilator874-spec/my-management-app/blob/main/LICENSE)
[![Made with Electron](https://img.shields.io/badge/made%20with-Electron-47848F?style=flat-square&logo=electron&logoColor=white)](#for-developers)

---
## License

**Proprietary — Copyright © 2025 ApexLedger. All rights reserved.**

No redistribution, modification, or derivative works without written permission from the author.

See [LICENSE](https://github.com/galaxyannihilator874-spec/my-management-app/blob/main/LICENSE) for the full terms.

## Overview

ApexLedger is a Windows desktop application for small-business record-keeping — products, customers, and transactions — that works entirely offline. All data lives on your computer in a local SQLite database. There is no account, no cloud, and no telemetry.

## Features

- **Works fully offline** — no internet connection needed to run the app
- **Local SQLite database** — data persists on your machine and survives restarts
- **Automatic update notifications** — the app quietly checks GitHub Releases at launch and shows a small badge if a newer version exists
- **Manual "Check for updates"** — check for updates any time from the Settings panel
- **Notify-only updates** — the app never downloads or restarts without your permission
- **Clean installer** — NSIS wizard with custom install path and license page
- **Hardened Electron runtime** — `contextIsolation`, `nodeIntegration: false`, IPC validation, backend bound to `127.0.0.1`
- **Proprietary license** — all rights reserved

---

## Installation

### Download

Get the latest installer from the **[Releases page](https://github.com/galaxyannihilator874-spec/my-management-app/releases/latest)**.

1. Download `ApexLedger-<version>-win.exe`
2. Run the installer — choose any installation folder (default: `%LOCALAPPDATA%\Programs\ApexLedger`)
3. Launch from the Start menu or the desktop shortcut

### First launch

On first launch, the app creates its local database at:
