# TheTraderDesk

**TheTraderDesk** is a personal trading journal desktop app that helps traders track, analyse, and improve their performance. Log trades manually, import from CSV/JSON, or pull directly from a live MetaTrader5 terminal.

---

## Download the latest version

Go to the **[Releases](https://github.com/bankah-junior/TheTraderDesk-releases/releases/latest)** page and pick the installer for your platform.

| Platform | File |
|----------|------|
| Windows  | `TheTraderDesk Setup x.x.x.exe` |
| macOS    | `TheTraderDesk-x.x.x-arm64.dmg` |
| Linux    | `TheTraderDesk-x.x.x.AppImage`  |

---

## Installation

### Windows
1. Download and run `TheTraderDesk Setup x.x.x.exe`
2. Follow the installer prompts
3. The installer automatically checks for Python and the MetaTrader5 package — if either is missing you will be prompted to install them on the spot

### macOS
1. Download the `.dmg`, open it, and drag **TheTraderDesk** into Applications
2. First launch: right-click the app → **Open** to bypass Gatekeeper

### Linux
1. Download the `.AppImage`
2. Make it executable and run it:
```bash
chmod +x TheTraderDesk-x.x.x.AppImage
./TheTraderDesk-x.x.x.AppImage
```

---

## Features

- **Trade journal** — log entries, exits, PnL, strategy, emotions, screenshots, and more
- **Dashboard & stats** — win rate, profit factor, drawdown, and performance charts
- **Calendar view** — visualise daily PnL at a glance
- **Multiple profiles** — separate journals for different accounts or strategies
- **Direct MT5 import** — pull trade history straight from a running MetaTrader5 terminal
- **CSV / JSON import & export** — compatible with the web version too
- **Dark / light mode**
- **Password protection** — optional lock screen with PBKDF2 hashing and a recovery key

---

## MT5 Direct Import

Direct import from MetaTrader5 requires:

- MetaTrader5 running on your machine
- Python 3.7+
- MetaTrader5 Python package (`pip install MetaTrader5`)

On **Windows** the installer handles all of this automatically. On **macOS** and **Linux** the app will guide you through setup the first time you use MT5 import.

> MT5 runs natively on Windows and macOS. Linux users can run it via Wine.

---

## Web Version

A browser-based version (no MT5 integration) is available at **[thetraderdesk.netlify.app](https://thetraderdesk.netlify.app)**


MIT © Anthony Bekoe Bankah
