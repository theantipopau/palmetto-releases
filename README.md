<!-- Template for the README of theantipopau/palmetto-releases.
     scripts\publish-public-release.ps1 fills the {{...}} placeholders.
     Edit the text here when the release contents change (build, mods, profiles). -->
<p align="center"><img src="https://theantipopau.github.io/palmetto/apps/launcher/assets/palmetto-wordmark.png" width="460" alt="Palmetto"></p>

<p align="center"><strong>Run the city from your desk.</strong><br>A Rust compatibility layer that runs the Xbox build of GTA VI on Windows, over Direct3D 12.</p>

<p align="center">
  <a href="https://theantipopau.github.io/palmetto/"><img src="https://img.shields.io/badge/Website-theantipopau.github.io%2Fpalmetto-ffb2c6?style=for-the-badge&labelColor=18182d" alt="Project website"></a>
  <a href="https://github.com/theantipopau/palmetto-releases/releases/latest"><img src="https://img.shields.io/github/v/release/theantipopau/palmetto-releases?style=for-the-badge&label=latest&color=ffb2c6&labelColor=18182d" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/License-GPL--3.0--or--later-ffb2c6?style=for-the-badge&labelColor=18182d" alt="License: GPL-3.0-or-later">
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-ffb2c6?style=for-the-badge&labelColor=18182d" alt="Windows 10 / 11">
</p>

<p align="center"><a href="https://github.com/theantipopau/palmetto-releases/releases/latest"><img src="https://theantipopau.github.io/palmetto/apps/launcher/assets/steam/hero.jpg" width="100%" alt="Palmetto hero art: GTA VI characters over a sunset city"></a></p>

> **Public downloads; private source.** This repository holds only the release downloads. The source code is in a private repository; [contact the owner on GitHub](https://github.com/theantipopau) if you need it. No GitHub account is needed to download. No game files are included: you need your own copy of the game.

## Download

**Latest release:** [`launcher-v0.2.19`](https://github.com/theantipopau/palmetto-releases/releases/tag/launcher-v0.2.19) · 17 Dec 2026

| Zip | What is inside | Size |
|---|---|---|
| **[Palmetto-0.2.19-win64-full.zip](https://github.com/theantipopau/palmetto-releases/releases/download/launcher-v0.2.19/Palmetto-0.2.19-win64-full.zip)** | All-in-one: `Palmetto.exe`, the LARP runtime (build 82), four mods and three starter profiles | 141.9&nbsp;MB |
| [Palmetto-0.2.19-win64.zip](https://github.com/theantipopau/palmetto-releases/releases/download/launcher-v0.2.19/Palmetto-0.2.19-win64.zip) | Launcher only, for an existing LARP folder | 4.9&nbsp;MB |

- **All-in-one zip:** unzip it and run `Palmetto.exe`. It finds the `Larp` folder next to it. The first start builds the shader cache (30–60 minutes).
- **Launcher only:** put `Palmetto.exe` next to your existing `Larp` folder.
- **Starter profiles:** both zips carry `profiles\` with Desktop 1440p, TV 1440p and TV 4K. Run `profiles\Add starter profiles.cmd` after you save your game folder once.
- **Mods:** Variable Weather 0.2.0, ViceHook 0.13.0, ViceSave 0.2.0 and Safehouses 0.3.0. Set `LARP_NO_MODS=1` to turn them off.

**SHA-256**

| File | Bytes | SHA-256 |
|---|---|---|
| `Palmetto-0.2.19-win64-full.zip` | 148,741,212 | `15B2FCA2C5543C3697D23EF069045F3AB4180627C6E04321F28F2EEBE853AD3F` |
| `Palmetto-0.2.19-win64.zip` | 5,158,560 | `3FC2C72638ED9D9FEB4AABF996F12F4973DD6D9ADF51F975C90E4F1FD4C84565` |

## A look at the launcher

<table>
  <tr>
    <td width="50%"><img src="https://theantipopau.github.io/palmetto/docs/launcher-home.png" alt="Palmetto Home screen: STORY MODE heading, PLAY, status cards, four mods and the last run"><br><sub><b>Home</b> · title card, four mods and the last run</sub></td>
    <td width="50%"><img src="https://theantipopau.github.io/palmetto/docs/launcher.png" alt="Palmetto Simple view: THE GAME, THE LOOK and YOUR PROFILE cards"><br><sub><b>Simple</b> · one screen of the stock-standard run</sub></td>
  </tr>
  <tr>
    <td><img src="https://theantipopau.github.io/palmetto/docs/launcher-play.png" alt="Palmetto Play tab: dump folder, console, profile picker and new game"><br><sub><b>Play</b> · dump folder, console, profile and new game</sub></td>
    <td><img src="https://theantipopau.github.io/palmetto/docs/launcher-graphics.png" alt="Palmetto Graphics tab: resolution, display mode and the LARP graphics block"><br><sub><b>Graphics</b> · upscaler, frame generation, frame cap, sharpening</sub></td>
  </tr>
  <tr>
    <td><img src="https://theantipopau.github.io/palmetto/docs/launcher-saves.png" alt="Palmetto Saves tab: save folder, back up saves and restore latest backup"><br><sub><b>Saves</b> · back up saves and restore the latest backup</sub></td>
    <td><img src="https://theantipopau.github.io/palmetto/docs/launcher-advanced.png" alt="Palmetto Advanced tab: extra LARP_* rows, bug report and dump check"><br><sub><b>Advanced</b> · extra LARP_* rows, bug report and dump check</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="34%" align="center"><img src="https://theantipopau.github.io/palmetto/docs/overlay-preview-perf.png" alt="In-game performance pill: 98 FPS, 49 BASE, 20.4 MS"><br><sub><b>In-game pill</b> · rendered, base and shown fps, frame time and 1% low</sub></td>
    <td width="30%" align="center"><img src="https://theantipopau.github.io/palmetto/docs/overlay-preview-compile.png" alt="Shader preparation card: 83,491 pipelines in 12 s"><br><sub><b>Shader prep</b> · pipeline progress while shaders compile</sub></td>
    <td width="36%" align="center"><img src="https://theantipopau.github.io/palmetto/docs/overlay-preview-loading.png" alt="Palmetto loading layer: striped sunset, sea and palm silhouettes"><br><sub><b>Loading layer</b> · generated sunset art</sub></td>
  </tr>
</table>

## Links

- [Website](https://theantipopau.github.io/palmetto/): launcher screens, overlays, measured data and docs
- [Latest release](https://github.com/theantipopau/palmetto-releases/releases/latest)
- [Launcher guide](https://theantipopau.github.io/palmetto/docs/launcher.md) · [Steam Link guide](https://theantipopau.github.io/palmetto/docs/steam-link.md) · [Changelog](https://theantipopau.github.io/palmetto/docs/changelog.md)

## Licence and source

- Palmetto is GPL-3.0-or-later, as VIctory. The launcher's own source is in a private repository; [contact the owner on GitHub](https://github.com/theantipopau) if you need the source.
- The bundled runtime is the official [larpcity/larp](https://github.com/larpcity/larp) v1.4-amd-rc.1 package (public source) with a local build 82. `BUILD.txt` in the full zip records the build, and `Larp/source-patches/0001-local-v1.4.patch` holds the local patch.
- The four mods are GPL-3.0-or-later; their notices are in `Larp/mods/licenses/`.

Palmetto is an unofficial fan project. It is not affiliated with or endorsed by Rockstar Games, Take-Two Interactive, the upstream projects' authors or the game's developer or publisher.
