<p align="center">
  <img src="assets/KeyFraps.png" alt="KeyFraps icon" width="160">
</p>

<h1 align="center">KeyFraps</h1>

<p align="center">
  A lightweight keyboard &amp; mouse input overlay for Windows, made for gameplay clips.
</p>

<p align="center">
  <a href="https://github.com/ytJ0shi/KeyFraps/releases/latest"><img src="https://img.shields.io/github/v/release/ytJ0shi/KeyFraps?label=latest" alt="Latest release"></a>
  <a href="https://github.com/ytJ0shi/KeyFraps/releases"><img src="https://img.shields.io/github/downloads/ytJ0shi/KeyFraps/total" alt="Downloads"></a>
</p>

> [!IMPORTANT]
> **KeyFraps is open source now and has moved to [ytJ0shi/KeyFraps](https://github.com/ytJ0shi/KeyFraps).**
> Get new versions, the source code and support there. Version 1.5.1 is the last release in this repository;
> older installations update to it and then switch to the new repository automatically.

---

## About

KeyFraps shows your key presses, CPS and mouse movement as a transparent,
click-through overlay on top of your game, so they show up in recordings and
clips (e.g. SteelSeries GG Moments). It runs from the system tray and is
configured through a normal settings window.

- **Live key overlay** with optional 3D keycaps and press animation
- **Mouse circle** with smoothed movement trail and adjustable sensitivity
- **Heatmap mode** for keys and mouse that shows what you use most
- **Custom layout**: add any key or mouse button, then drag, resize and snap to a grid
- **Colors & rainbow mode**, plus controller and graphics tablet displays
- **Profiles and press statistics** per game
- **Automatic updates**

KeyFraps only reads input state through standard Windows APIs
(`GetAsyncKeyState`, Raw Input). It uses no hooks, no DLL injection and no
input automation, and never touches the game process.

## Download

| | |
|---|---|
| **Installer** (recommended, auto-updates) | [KeyFraps-win-Setup.exe](https://github.com/ytJ0shi/KeyFraps/releases/latest/download/KeyFraps-win-Setup.exe) |
| **Portable** | [KeyFraps-win-Portable.zip](https://github.com/ytJ0shi/KeyFraps/releases/latest/download/KeyFraps-win-Portable.zip) |

All versions are listed on the [Releases](https://github.com/ytJ0shi/KeyFraps/releases) page.

> **Tip:** For the overlay to appear in clips, run your game in
> borderless windowed mode. If it still doesn't show up, switch your capture
> software to screen/desktop capture.

## Feedback

Found a bug or have a wish? Fill in the [feedback form](https://forms.gle/7MhNZbYrzYPLuUXE8), no account needed.

## Check out Streak

[**Streak**](https://github.com/ytJ0shi/Streak) is a lightweight, open-source game clipper for Windows 11
with a replay buffer, separate audio tracks and automatic clips. Turn on Streak mode in KeyFraps
(1.5.0 or newer) and you can show, hide, move or resize the overlay in Streak's editor after the clip was made.

---

<sub>This repository only hosts installer and update packages up to 1.5.1. The source code is in [ytJ0shi/KeyFraps](https://github.com/ytJ0shi/KeyFraps).</sub>
