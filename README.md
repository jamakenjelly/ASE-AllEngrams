# ASE-AllEngrams

An easy way to learn all engrams on ARK: Survival Evolved servers (ArkApi 3.56).

Based on the original **All Engrams** plugin from the official ARK Server API plugins (ArkServerApi/ASE-Plugins, originally by Michidu; resource #6).
Original source: https://github.com/ArkServerApi/ASE-Plugins/tree/master/AllEngrams

This is my copy as it runs on my servers.

- [`release`](release): the DLL and configs. Needs the **Permissions** plugin.

## How it works
(1.8) easy way to learn all engrams

**Commands**
- `/GiveEngrams` (chat)
- `DumpEngrams` (console, admin)
- `AllEngrams.Reload` (console, admin)
- `AllEngrams.Reload` (RCON, admin)
- `DumpEngrams` (RCON, admin)

Needs: Permissions.

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/AllEngrams/` and run `plugins.load AllEngrams` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
