# Bully: Scholarship Edition (Wii) for Windows and Android

An unofficial static recompilation of *Bully: Scholarship Edition* (Wii, USA, `RB7E54`) for **Windows (x64)** and **Android (arm64)**. The game's code is turned into a native program, so nothing is emulated while you play.

> [!IMPORTANT]
> **No game files are included.** You need your own legally made copy of *Bully: Scholarship Edition* for Wii (USA, `RB7E54`).

## Download

**[Latest release](https://github.com/manuk-bulan/BullyScholarshipEdition-WiiRecomp/releases/latest)**: the APK for Android and the ZIP for Windows.

## Features

**Graphics**
- Resolution from 480p up to 8x, aspect ratio (full screen, 4:3, 16:9, 21:9 and more), field of view and camera distance, changed while you play
- Fog, bloom, blur and people's shadows on or off
- FPS overlay, frameskip, a Low-End Mode and, on Android, custom Vulkan drivers for Adreno

**Controls**
- Touch buttons you can move and replace with your own pictures, gamepad, and keyboard with mouse on Windows
- Look around while driving, with a camera you can set

**Languages**
- English, Indonesian, Portuguese and Sundanese, for the menus and the game's text

**Cheats**
- God Mode, unlimited ammo, all weapons, max cash, one-hit knockout, never tired, all clothes, Friendly Teachers and No Clip (fly)
- Skin Selector with 242 characters, and a Vehicle Spawner with 23 bikes, cars, the mower and the go-kart
- Time of day, weather, season, any mission or mini-game, and places to go to
- Chemistry, Shop and Music press their buttons by themselves, if you like
- Skip Intro, Skip Cutscenes and Finish Game (100%)

**Mods made for GTA San Andreas**
- Add motorbikes, cars and characters from a `.zip`, or from a `.dff` with its `.txd` or pictures
- The import shows its progress, then the model turning in a window
- Models keep all their polygons; textures are limited to 256, 512 or 1024
- They stand beside the game's own and replace nothing. No mods are included.

**Saves**
- Copy, import and back up your saves from the menu

## Install on Android

Needs a 64-bit phone (arm64) with Android 10 or newer and Vulkan.

1. Install `BullyWii-0.0.1-android-arm64.apk` and allow file access when it asks.
2. Choose your own ISO or RVZ, then **Extract** (unpacks once, about 4 GB) or **Read from File** (no extra space).
3. The first start prepares shaders for a few minutes. Later starts are quick.

## Install on Windows

Needs 64-bit Windows.

1. Unpack `BullyWii-0.0.1-windows-x64.zip`.
2. Put the folders `sys` and `files` of your game in the `game` folder. Dolphin can unpack them: right-click the game > Properties > Filesystem > Extract Entire Disc.
3. Start `BullyWii.exe`. **F10** opens the menu.

## Add a GTA San Andreas mod

- **Android:** Settings > Cheats > Mods > Add a Mod
- **Windows:** F10 > Mods > Import

Then pick it in the Skin Selector or the Vehicle Spawner, in the tab **GTA Mods**. Vehicles work outdoors only.

## Known issues

- The game has not been tested from start to end.
- The first visit to a new area can stutter while its shaders are prepared.
- Mirrors show no reflection.
- A mod motorbike did not move off in one test on a phone; this is still being looked at.
- A mod character may stand with the arms spread after a crash.
- Mods with 100,000 polygons or more can be slow on phones.
- Saving while playing as another character is not tested: go back to Jimmy first.

## Report a problem

Write in the **[Telegram group](https://t.me/manukbulanallmoddingameconsole)** or open an issue, and say what you were doing. On Android, add the files from `/sdcard/BullyWii/Logs/<start time>/`.

## Credits and license

- Code by **manuk-bulan**, **shiinobu** and **DeZer04**
- Built with **WiiCompiled** and **Aurora**
- License: GPL-3.0

This is a non-commercial fan project. It is not affiliated with or endorsed by Rockstar Games, Take-Two Interactive or Nintendo. *Bully: Scholarship Edition* and its trademarks belong to their owners.
