<div align="center">

# WowAuto

**A Windows companion that plays the grind for you.**

WowAuto watches your game, keeps your characters farming, selling, healing and
staying alive — and logs them back in when they drop — so you don't have to babysit the screen.

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6?logo=windows&logoColor=white)
![Language](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![Framework](https://img.shields.io/badge/Qt-6-41CD52?logo=qt&logoColor=white)
![Build](https://img.shields.io/badge/build-CMake%20%2B%20Ninja-064F8C?logo=cmake&logoColor=white)
![Version](https://img.shields.io/badge/version-1.3.1.4-blue)

</div>

---

## Overview

WowAuto is a desktop app for a 3D MMORPG client (`client.exe`). It attaches to each
running game window, reads the character's live state straight from the client, and
drives it with ordinary keyboard and mouse input — the same actions you'd make by hand,
just tireless and consistent.

Run one character or forty. Each client gets its own worker, its own settings, and its own
spot in a single tidy window: tick a character to start it, untick to stop, and watch gold,
XP and HP tick by in real time.

> **Heads up:** WowAuto is a personal automation project built for learning and private use.
> Automating a game may breach its terms of service — read the [disclaimer](#disclaimer)
> before you use it.

---

## Features

### 🌾 Farming that runs itself
- A full combat loop: skill rotation, target selection, and a mob filter so it only fights what you choose.
- Healing that follows a **percentage of your HP and MP**, in and out of combat.
- Pet upkeep — summon, buff, attack, and feeding by happiness.
- **Spots with a radius**, so a character farms its patch instead of wandering off.
- Auto-return to the spot after a death, with mount support.
- An **XP goal**: stop (or switch to lure-only) once a character hits the level you set.

### 🛒 Selling & travel
- **Auto-sell** when the bag fills — walk to Dragon Moon by Teleport Stone, or to the *nearest* merchant on the map, then walk back.
- Shops are discovered automatically: every running client shares merchant sightings, so routes improve over time.
- **Auto-junk**: quietly destroys bag clutter that matches icons you've saved.

### 🔐 Auto-login
- Add each account once; passwords are encrypted for your Windows account and never leave the PC.
- **Keep in game** starts the client, logs in, and brings it back after a disconnect — one at a time, so logins don't collide.
- **Catalogs** group accounts (one per game, say) with a filter, and the *same login* can live in more than one game.
- A **master password** lets you export accounts and unlock them on another PC.
- Once in game, a client can stay on screen, **park off-screen** (still selling), or **hide** itself.

### ⚔️ Playing with others
- **PK**: fight back against attackers, or hunt the players you tick first; a Fairy can heal and revive allies.
- **Team**: a leader invites its roster, members accept only their leader, and a broken team re-forms itself.

### 🛎️ Stay informed
- A sleek **in-game overlay** — a pill on the window's edge that expands into controls and a music player.
- Windows **notifications** for what needs a look: a death, low HP, a rising PK value, a failed login, and **running out of pet food**.
- A **"Needs attention"** panel on Home, a desktop widget, a system-tray presence, and **phone remote control**.
- Per-character and per-session **stats**, an **XP-over-time chart**, and live pet-food counts.

### 🎨 Made to look right
- Light, dark and follow-Windows themes, accent colours, and a choice of built-in fonts
  (Poppins, Atkinson Hyperlegible, Inter, Roboto, Quicksand, JetBrains Mono).

---

## Editions

WowAuto builds into several focused apps from the same codebase:

| Edition | What it's for |
| --- | --- |
| **Full** | Everything above, with the modern UI. |
| **PK** | A lean, offline build with only the PK pages. |
| **Farm + PK** | Farming and PK, nothing else. |
| **Auto Sell** | Camera-free auto-selling, trimmed down. |
| **Mining** | Mines Blood Palace nodes. |
| **Headless** | No window — automation only. |

---

## Requirements

- **Windows 10 or 11** (x64).
- The game client, run at **1024 × 768** — several features click fixed spots in the window.
- To build: **Qt 6** (6.8.x), a **C++17** compiler (MinGW-w64 or MSVC), **CMake 3.21+**, and **Ninja**.

---

## A note on origins

This source was **reconstructed from a Ghidra decompilation** of the owner's own
`wowauto.exe`, lost to a desktop wipe. It focuses on the app's *functionality*; the
login / registration / account-verification paths were intentionally left out and
appear only as stubs. The farming engine follows **TTDAuto**, a working .NET bot for
the same client, and in-code comments keep that lineage. For the gritty details —
coverage, known gaps and offset maps — see [`NOTES.md`](NOTES.md) and
[`RECONSTRUCTION_BRIEF.md`](RECONSTRUCTION_BRIEF.md).

---

## Disclaimer

WowAuto is shared for **educational and personal use**. Automating a game, reading its
memory, or sending it synthetic input may violate that game's **terms of service** and
can get your account suspended. You are responsible for how you use it. The authors
provide no warranty and accept no liability for anything that happens as a result.

---

## License

No public license is granted at this time — all rights reserved by the owner. If you'd
like to use or build on this code, please get in touch first.
