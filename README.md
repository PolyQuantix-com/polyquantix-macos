<div align="center">

<img src="https://img.shields.io/badge/macOS-12%2B-000000?style=for-the-badge&logo=apple&logoColor=white" />

# PolyQuantix for macOS

**Automated Polymarket Trading — Native macOS Application**

[![Download](https://img.shields.io/badge/Download-Latest%20Release-brightgreen?style=for-the-badge)](https://github.com/PolyQuantix-com/polyquantix-macos/releases/latest)
[![Platform](https://img.shields.io/badge/polyquantix.com-purple?style=for-the-badge)](https://www.polyquantix.com)

---

### [⬇️ Download PolyQuantix for macOS](https://github.com/PolyQuantix-com/polyquantix-macos/releases/latest)

</div>

---

## Features

- **Native macOS App** — `.dmg` disk image, drag to Applications
- **Menu Bar Integration** — lives in your menu bar, always accessible
- **macOS Notifications** — native notification center alerts for signals and trades
- **Auto-Trade Engine** — set it and forget it, trades execute automatically
- **Live Dashboard** — real-time signals, positions, PnL charts
- **Paper Trading** — simulate trades risk-free before going live
- **Safety Guards** — position limits, loss limits, emergency stop
- **Apple Silicon** — native support for M1/M2/M3/M4 chips

## System Requirements

| Requirement | Minimum |
|-------------|---------|
| **OS** | macOS 12 Monterey or later |
| **Chip** | Intel or Apple Silicon (M1+) |
| **RAM** | 4 GB |
| **Disk** | 200 MB |
| **Network** | Internet connection required |

## Installation

1. Download `PolyQuantix-x.x.x.dmg` from [Releases](https://github.com/PolyQuantix-com/polyquantix-macos/releases/latest)
2. Open the `.dmg` file
3. Drag **PolyQuantix** to your **Applications** folder
4. Launch from Applications or Spotlight
5. Enter your API key from [platform.polyquantix.com](https://platform.polyquantix.com)

## Getting Started

1. **Create a free account** at [platform.polyquantix.com/register](https://platform.polyquantix.com/register)
2. **Get your API key** from the Signal API page on the platform
3. **Connect** — paste your API key in the app
4. **Paper trade** first to see how strategies perform
5. **Go live** — add your Polymarket credentials to execute real trades

## Data Location

```
~/Library/Application Support/polyquantix-bot/data/
├── positions.json      # Trade history
├── processed.json      # Signal dedup state
├── health.json         # Health status
└── desktop.log         # Application logs
```

## Uninstall

Drag **PolyQuantix** from Applications to Trash. Optionally delete data:
```bash
rm -rf ~/Library/Application\ Support/polyquantix-bot
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| **"App can't be opened"** | System Settings → Privacy & Security → "Open Anyway" |
| **Gatekeeper warning** | Right-click → Open (first launch only) |
| **App won't start** | Check `~/Library/Application Support/polyquantix-bot/data/desktop.log` |
| **No signals** | Verify API key at [platform.polyquantix.com](https://platform.polyquantix.com) |

---

<div align="center">

**[PolyQuantix](https://www.polyquantix.com)** — Quantitative Trading on Polymarket

[Create Free Account](https://platform.polyquantix.com/register) · [View Strategies](https://polyquantix.com/pages/strategies.html) · [Signal API](https://www.polyquantix.com/pages/api.html)

*Copyright © 2026 PolyQuantix. All rights reserved.*

</div>
