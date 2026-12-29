# Bully: Scholarship Edition (Wii) for Windows and Android

An unofficial static recompilation of *Bully: Scholarship Edition* (Wii, USA, `RB7E54`). The game runs as a native program on **Windows (x64)** and **Android (arm64)**, without an emulator.

> [!IMPORTANT]
> **No game files are included.** You need your own legally made copy of the game.

## Download

**[Get the latest release](https://github.com/manuk-bulan/BullyScholarshipEdition-WiiRecomp/releases/latest)**

The release page has the files, the features, how to install, how to add mods and the known issues, in English and Indonesian.

## Tested phones

Android needs a 64-bit phone (arm64) with Android 10 or newer and Vulkan. Phones that are not in the list may work too.

| Phone | Chip / GPU | RAM | Android | Mode | FPS in the game | Notes |
|---|---|---|---|---|---|---|
| Infinix GT 20 Pro (X6871) | Dimensity 8200 (MT6896) / Mali-G610 MC6 | 8 GB | 16 | Extract | about 30-33 | Beta 4, 35 minutes of play |
| realme 8 Pro (RMX3081) | Snapdragon 720G / Adreno 618 | 8 GB | 13 | Extract | about 15-30 | 0.0.1 with GTA mods: 30 indoors, about 20 in the town |
| Redmi Note 12 Pro 4G (2209116AG) | Snapdragon 732G / Adreno 618 | - | 13 | Extract | about 26-30 | Playable, with issues |
| OPPO A76 (CPH2375) | Snapdragon 680 / Adreno 610 | 6 GB | 11 | Read from File (SD card) | about 15-25 | Loading pauses of 4.5-8.5 s when hot |

## Report a phone or a problem

Write in the **[Telegram group](https://t.me/manukbulanallmoddingameconsole)** or open an issue. Say what you were doing and the FPS you saw, and add the log: **Settings > System > Share Log**, or these files from `/sdcard/BullyWii/Logs/<start time>/`:

- `log/session_start.txt`: the phone, chip, GPU, RAM, Android version and settings
- `log/console.log`: what the game did
- the files in `crash/`, after a crash

## Credits and license

Code by [**manuk-bulan**](https://github.com/manuk-bulan), [**shiinobu**](https://github.com/shiinobu) and [**DeZer04**](https://github.com/DeZer04), built with [**WiiCompiled**](https://github.com/patchzyy/wiicompiled) and [**Aurora**](https://github.com/encounter/aurora). License: [GPL-3.0](LICENSE). Other parts: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

This is a non-commercial fan project. It is not affiliated with or endorsed by Rockstar Games, Take-Two Interactive or Nintendo. *Bully: Scholarship Edition* and its trademarks belong to their owners.
