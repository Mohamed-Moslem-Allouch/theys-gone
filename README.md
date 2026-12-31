<div align="center">

![Theys Gone — Days Gone PC Two-Player Co-Op Mod](./docs/theys_gone.avif)

# 🏍️ Theys Gone — Days Gone (PC) Co-Op ASI Mod (Windows Enhanced Edition)

[![Latest Release](https://img.shields.io/github/v/release/Mohamed-Moslem-Allouch/theys-gone?style=for-the-badge&color=brightgreen)](https://github.com/Mohamed-Moslem-Allouch/theys-gone/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Mohamed-Moslem-Allouch/theys-gone/total?style=for-the-badge&color=blue)](https://github.com/Mohamed-Moslem-Allouch/theys-gone/releases)
[![CI](https://github.com/Mohamed-Moslem-Allouch/theys-gone/actions/workflows/ci.yml/badge.svg)](https://github.com/Mohamed-Moslem-Allouch/theys-gone/actions/workflows/ci.yml)
[![Upstream](https://img.shields.io/badge/Upstream-DrSkunk%2Ftheys--gone-0366d6?style=for-the-badge&logo=github)](https://github.com/DrSkunk/theys-gone)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=for-the-badge&logo=windows)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

**High-performance Windows-optimized fork of the unofficial two-player co-op ASI mod for *Days Gone* (PC) over Steam P2P (Spacewar) or LAN — featuring 144Hz+ decoupled interpolation, zero-stutter Win32 memory caching, dynamic lighting & bike collision sync, and native Slate UI.**

<p>
  <a href="https://github.com/Mohamed-Moslem-Allouch/theys-gone/releases/latest"><strong>⬇ Download v0.5.2 (Windows Enhanced)</strong></a>
  &nbsp;·&nbsp;
  <a href="#-what-makes-this-edition-special">Key Enhancements</a>
  &nbsp;·&nbsp;
  <a href="#-master-co-op-roadmap">Roadmap</a>
  &nbsp;·&nbsp;
  <a href="#-quick-start-installation">Installation</a>
  &nbsp;·&nbsp;
  <a href="#-controls-reference">Controls</a>
  &nbsp;·&nbsp;
  <a href="#-building-from-source-windows">Build</a>
</p>

</div>

> [!NOTE]
> **Upstream Collaboration:** Built on the foundational UE4.11 co-op architecture created by **[DrSkunk](https://github.com/DrSkunk/theys-gone)** and maintained in active sync. Core engine fixes pioneered in this fork (256-slot `VirtualQuery` cache, `GNames` miss backoff, and persistent passenger interaction actors) have been contributed upstream via [PR #10](https://github.com/DrSkunk/theys-gone/pull/10) and [PR #15](https://github.com/DrSkunk/theys-gone/pull/15).

> 💡 Building your own *Days Gone* ASI mod? Pair this with our byte-exact UE 4.11 reflection headers: [**Days-Gone-SDK**](https://github.com/Mohamed-Moslem-Allouch/Days-Gone-SDK).

---

## ⚡ What Makes This Edition Special?

Engineered and stress-tested in **live, real-hardware 2-player Windows co-op sessions** on Steam build `19221447`:

### 1. Zero-Stutter Native Windows Engine Performance
- **Kernel-Level `VirtualQuery` Caching:** Direct-mapped 256-slot `ReadableRegionCache` eliminates thousands of Ring-0 Win32 context switches per second that cause micro-freezes on Windows.
- **Global Name Table (`GNames`) Optimization:** Caches unresolved names with exponential retry backoff, removing the 19.6-second freeze during world loading and UI init.
- **144Hz+ Decoupled Visual Interpolation:** Decouples character and motorcycle transforms from the 60 Hz network tick for silky-smooth rendering on high-refresh monitors.
- **TAA Anti-Ghosting:** Uses native UE4 Temporal Anti-Aliasing velocity vector reprojection (`bTeleport: false`) to eliminate shadow trails and motion smearing.

### 2. High-Efficiency Steam P2P & Bandwidth Optimization
- **Kinematic Bone Whitelisting:** Streams ~140 essential kinematic joints while pruning ~350 micro-facial bones — slashing pose traffic from `136 pkt/s` to `~30 pkt/s`, eliminating Steam P2P socket overflows (`result 25 k_EResultLimitExceeded`) and rubberbanding.
- **Procedural IK Bone Alignment:** Streams pure rotational quaternions for child bones while preserving root translation so weapon sights and motorcycle handlebars align cleanly.
- **Zero-Config Steam P2P Relay (Spacewar AppID 480):** Play over the internet with zero port forwarding or VPNs, complete with Steam In-Game Overlay invite dialog, desktop Friends list trigger, and clipboard join link.
- **60 Hz State Throttling & Phase 2 Sync:** Caps enemy replicas cleanly to avoid socket bloat, plus live **dynamic flashlight/headlight synchronization** and **motorcycle collision physics**.

### 3. Native Slate UI, Input Stability & Cheats Submenu
- **350 ms Input Debounce & Anti-Loop:** Eliminates accidental double-clicks, audio spam loops, and unwanted lobby disconnects in `PauseUpdate`.
- **In-Game Cheats Submenu (`CO-OP → CHEATS`):** Toggle **God Mode**, **Infinite Stamina**, and instant **Repair & Refuel Bike** straight from the pause menu.
- **Slate Layout Protection:** Strictly clamps menu entries to 10 rows to prevent UE4 `OptionsCategoryWidget` bounds overflows.

### 4. Crash Prevention & Seamless Save Sync
- **Persistent Passenger Interaction Actors:** Toggles actor visibility (`SetActorHiddenInGame`) instead of rapid Blueprint spawn/destroy cycles, fixing `0xC0000005` access violations when boarding a partner's bike.
- **Atomic World Save Transfer:** Bundles `autosave*.sav`, `checkpoint.sav`, and `profile.sav` so guests drop straight into the host's live campaign.

---

## 🗺️ Master Co-Op Roadmap

| Phase | Focus Area | Status | Key Deliverables |
| :---: | :--- | :---: | :--- |
| **Phase 1** | **Movement & Physics** | ✅ **COMPLETED** | 144Hz interpolation, clothing sync, whitelisted bone streaming, bike/passenger sync, atomic save transfer, Spacewar P2P. |
| **Phase 2** | **RPCs, Lighting & Vehicles** | 🚧 **IN PROGRESS** | Dynamic flashlight/headlight sync & motorcycle collisions *(landed)*; gunshot audio, muzzle FX, weapon reload anims. |
| **Phase 3** | **World Triggers & Doors** | 📋 *Planned* | Synchronized gates, quest doors, bunkhouse beds, NERO checkpoint generators. |
| **Phase 4** | **Time & Weather** | 📋 *Planned* | Host-authoritative 24h clock, synchronized rain, snow accumulation, fog, and mud physics. |
| **Phase 5** | **AI & Horde Sync** | 📋 *Planned* | Synchronized Freaker swarms, Horde density, unified aggro triggers, marauder camps. |

---

## 🚀 Quick Start (Installation)

### Prerequisites
- **Game Version:** *Days Gone* on PC (Steam build `19221447`).
- **ASI Loader:** [Ultimate ASI Loader x64](https://github.com/ThirteenAG/Ultimate-ASI-Loader) placed as `version.dll` in `BendGame/Binaries/Win64/`.

### Install Steps
1. **Back up your saves** from `%LOCALAPPDATA%\BendGame\Saved\`.
2. Download [**`TheysGone_Coop.zip`**](https://github.com/Mohamed-Moslem-Allouch/theys-gone/releases/latest) and copy `TheysGone.asi` and `TheysGone.ini` into `BendGame/Binaries/Win64/` (next to `DaysGone.exe`).
3. *(Optional Branding)* Copy `pakchunk99-TheysGone_Brand_P.pak` into `BendGame/Content/Paks/` for custom co-op menu logos.
4. Launch *Days Gone* on both PCs → **CO-OP → HOST ONLINE GAME → INVITE FRIENDS → START GAME**.

---

## 🎮 Controls Reference

| Action | Keyboard / Mouse | Gamepad (XInput) |
| :--- | :--- | :--- |
| **Open CO-OP Menu** | Title / Pause Menu or `F8` | Pause Menu / `View + Y` |
| **Board / Ride Partner's Bike** | Hold Interact (`E`) or `F9` | Hold `Square` / `X` |
| **Teleport to Partner** | `F7` (`TeleportKey`) | `View` / `Back` |
| **Emergency Recall Bike** | In CO-OP Menu | In CO-OP Menu |
| **Toggle Co-Op Cheats** | Pause Menu → `CO-OP` → `CHEATS` | Pause Menu → `CO-OP` → `CHEATS` |

---

## 🛠️ Building from Source (Windows)

This fork ships a standalone Windows MinGW GCC build script (`build_win.py`):

```cmd
python build_win.py
```

Compiles all C++20 modules, links Windows system libraries, and outputs `package/TheysGone.asi`.

---

## 🤝 Credits & License

- **[DrSkunk](https://github.com/DrSkunk/theys-gone)** — Original creator and upstream maintainer of *Theys Gone*.
- **[Mohamed Moslem Allouch](https://github.com/Mohamed-Moslem-Allouch)** — Windows Enhanced Edition maintainer (144Hz decoupling, Win32 memory caching, bone bandwidth pruning, Phase 2 lighting/collisions, Slate UI & cheats).
- **Aziz (`alloucheaziz25`)** — Co-op partner and real-hardware stress tester.

Licensed under the [MIT License](LICENSE). *Days Gone* is © Sony Interactive Entertainment and Bend Studio. Unofficial non-commercial fan mod.
