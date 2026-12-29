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
| Infinix GT 20 Pro (X6871) | Dimensity 8200 (MT6896) / Mali-G610 MC6 | 8 GB | 16 | Extract | about 30-33 | Beta 4, 35 minutes of play. 0.0.1 at 1080p with a custom driver (panvk) and Frame Generation: about 20, and the picture flickered (see Known problems) |
| realme 8 Pro (RMX3081) | Snapdragon 720G / Adreno 618 | 8 GB | 13 | Extract | about 15-30 | 0.0.1 with GTA mods: 30 indoors, about 20 in the town |
| Redmi Note 12 Pro 4G (2209116AG) | Snapdragon 732G / Adreno 618 | - | 13 | Extract | about 26-30 | Playable, with issues |
| OPPO A76 (CPH2375) | Snapdragon 680 / Adreno 610 | 6 GB | 11 | Read from File (SD card) | about 15-25 | Loading pauses of 4.5-8.5 s when hot |
| Redmi 24040RN64Y | Helio G81 class (MT6769) / Mali-G52 MC2 | 8 GB | 16 | Extract | about 30 | 0.0.1. Preparing the shaders takes over 3 minutes the first time, with pauses of 1-3 s until it is done |
| realme C3 (RMX2020) | Helio G70 (MT6768) / Mali-G52 MC2 | 3 GB | 10 | Read from File (SD card) | about 22-30 | 0.0.1 at 1.5x, Low-End Mode. Short pauses of about 0.4 s while loading |

## Known problems on phones

| Problem | Where it was seen | What to do |
|---|---|---|
| Strong flicker with Frame Generation (Lossless Scaling): every other picture is black | Infinix GT 20 Pro with the custom driver panvk_faux123 v1.1.9 | Get the APK of 29 December or newer: it checks the generated pictures first and shows none that are black. This is not confirmed on that phone yet. If it still flickers, turn Frame Generation off or use the system driver |
| Pauses in the first minutes and in new areas | Redmi 24040RN64Y and other phones with a small GPU | Wait for the shaders on the first start. It is smooth the next time |
| The game is closed in the background | Redmi 24040RN64Y (the system's cleaner), Infinix GT 20 Pro (memory full, Beta 4) | Lock the app in the recent apps, close other apps, and lower the resolution |
| Pauses while the game reads from the SD card | realme C3, OPPO A76 | Use **Extract** to the phone's storage if there is room |

## Report a phone or a problem

Write in the **[Telegram group](https://t.me/manukbulanallmoddingameconsole)** or open an issue. Say what you were doing and the FPS you saw, and add the log: **Settings > System > Share Log**, or these files from `/sdcard/BullyWii/Logs/<start time>/`:

- `log/session_start.txt`: the phone, chip, GPU, RAM, Android version and settings
- `log/console.log`: what the game did
- the files in `crash/`, after a crash

## Credits and license

Code by [**manuk-bulan**](https://github.com/manuk-bulan), [**shiinobu**](https://github.com/shiinobu) and [**DeZer04**](https://github.com/DeZer04), built with [**WiiCompiled**](https://github.com/patchzyy/wiicompiled) and [**Aurora**](https://github.com/encounter/aurora). License: [GPL-3.0](LICENSE). Other parts: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

This is a non-commercial fan project. It is not affiliated with or endorsed by Rockstar Games, Take-Two Interactive or Nintendo. *Bully: Scholarship Edition* and its trademarks belong to their owners.
