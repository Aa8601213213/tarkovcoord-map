# TarkovCoord Map V2.0 — Escape from Tarkov Companion Utility

[![Download Free (Name Your Own Price) on itch.io](https://img.shields.io/badge/Download_on_itch.io-Free_%2F_Name_Your_Own_Price-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white)](https://yjynkiaw.itch.io/tarkovcoord-map)

> **Official Download (Free / Name Your Own Price on itch.io):** [https://yjynkiaw.itch.io/tarkovcoord-map](https://yjynkiaw.itch.io/tarkovcoord-map)  
> Portable Windows build is hosted exclusively on **itch.io** ($0 or optional donation to support development). No GitHub binary attachments.

![TarkovCoord Map Banner](./banner.png)

> **V2.0 BattlEye-safe Tarkov HUD: 4K click-through mini-radar, 5-point trail, extract compass, Keep-Quest vs Flea-Net vs Trader decision tree & 8-caliber armor pen chart.**

![Version 2.0](https://img.shields.io/badge/Release-V2.0%20Hardcore-7c3aed?style=for-the-badge)
![Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078d4?style=for-the-badge)
![Zero Memory Read](https://img.shields.io/badge/Architecture-Zero%20Memory%20%7C%20Zero%20Hooks-2ea44f?style=for-the-badge)

---

## Official V2.0 Download — Free / Name Your Own Price on itch.io)

Get the standalone portable Windows `.exe` (9.04 MB, no installer, no subscription, no Overwolf) directly from the official itch.io store page at the **Free / Name Your Own Price on itch.io

**👉 [https://yjynkiaw.itch.io/tarkovcoord-map](https://yjynkiaw.itch.io/tarkovcoord-map)**

*(Note: This GitHub repository is the official English documentation & showcase hub. Official V2.0 builds and devlogs are distributed exclusively on itch.io.)*

---

## What's New in V2.0

- **4K Click-Through Mini-Radar + 5-Point Trail**: Plots your last 5 screenshot positions as a connected movement trail with live facing vector on a transparent click-through HUD.
- **Live Extract Compass**: Instantly calculates bearing and distance from your latest screenshot coordinate to nearby extracts.
- **Keep-Quest vs. Flea-Net vs. Trader Decision Tree**: One-glance loot triage showing whether to keep an item for Hideout/Quests, sell on Flea (after fee), or vendor to Trader.
- **8-Caliber Armor Penetration Chart**: Fast offline reference covering the 8 core Tarkov calibers against Class 1–6 armor plates.

---

## Core Features

- **Live Tactical Map via Screenshot Coordinates**: Watches your official Tarkov `Screenshots` folder and parses built-in X/Y/Z coordinates & quaternion heading from filenames.
- **Flea Market Value / Slot Lookup**: Instant offline search of high-value barter items, keys, and injectors sorted by roubles-per-slot.
- **4K 0-Idle-Redraw Native Win32 HUD**: ~9.0 MB standalone portable `.exe` with zero browser RAM overhead.

---

## Quick Hotkeys

| Hotkey | Action |
| :--- | :--- |
| `PrintScreen` (in-game) | Saves an official Tarkov screenshot — TarkovCoord Map plots your pin, 5-point trail & extract bearing |
| `F4` | Toggle Always-on-Top click-through compact mini-radar |

---

## Architecture & Anti-Cheat Compliance

100% BattlEye-safe external utility. Never touches `EscapeFromTarkov.exe`, never reads process memory, never injects DLLs, and never intercepts network packets. Works strictly by reading filenames in your local Screenshots folder.

- **4K 0-Idle-Redraw Engine**: Built with a native Win32/Tkinter dirty-flag loop (`4k_idle_redraws=0`) so your GPU and CPU stay dedicated to frame rates.
- **Portable Single-File Build**: Runs directly from any folder with zero registry pollution and zero background updater services.
- **100% Privacy-First**: No account registration, no analytics beacons, no adware.

---

## System Requirements

- **OS**: Windows 10 / Windows 11 (64-bit)
- **Display**: Borderless Windowed mode recommended for Always-on-Top click-through HUD overlays (1080p / 1440p / 4K DPI-aware)
- **Footprint**: ~9.04 MB portable executable, < 35 MB RAM

---

## Support & Releases

All official V2.0 releases, changelogs, and devlogs are published exclusively on itch.io:

- **Store Page & V2.0 Download (Free / Name Your Own Price on itch.io)**: [https://yjynkiaw.itch.io/tarkovcoord-map](https://yjynkiaw.itch.io/tarkovcoord-map)
- **Bug Reports / Feature Requests**: Open an issue in this repository.
