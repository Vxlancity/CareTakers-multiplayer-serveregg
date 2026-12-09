# Caretakers Multiplayer - server egg

An **egg** is an install script for a game panel, such as [Pterodactyl](https://pterodactyl.io) or Pelican. This repo is meant to run a co-op host for **The Last Caretaker** with the [Caretakers Multiplayer mod](https://github.com/Bemno/Caretakers-Multiplayer), so no player has to keep their own PC on to host.

> **Status: work in progress.** The egg file is not here yet. This page links to the mod and explains how a session works.

## The mod lives in another repo

The mod is made by [Bemno](https://github.com/Bemno). All code, releases and bug reports are there:

**https://github.com/Bemno/Caretakers-Multiplayer**

| What | Where |
|---|---|
| Download (latest: 0.2.50, 9 Dec 2026) | [Releases](https://github.com/Bemno/Caretakers-Multiplayer/releases/latest) |
| Source code | [mod/CoopSync/Scripts](https://github.com/Bemno/Caretakers-Multiplayer/tree/main/mod/CoopSync/Scripts) |
| Change log | [CHANGELOG.md](https://github.com/Bemno/Caretakers-Multiplayer/blob/main/CHANGELOG.md) |
| Bugs, ideas, players to play with | [Discord](https://discord.gg/X2AnHgQB2X), [Issues](https://github.com/Bemno/Caretakers-Multiplayer/issues) |
| Contact | bemno@tutamail.com |

## Install the mod on your own PC

1. Download `Caretakers-Multiplayer-Setup-<version>.exe` from the releases page and run it.
2. Windows may say *Windows protected your PC*. Click **More info**, then **Run anyway**. The mod is free and not code signed.
3. Start the game and click **Multiplayer**. Both players need the same mod version.

Linux with Steam and Proton is experimental: run the `...AppImage` file instead.

## How a co-op session works

- One player is the host. The host has the save file and runs the game.
- The guest joins from the main menu and gets a copy of the host's save.
- The mod syncs players, the boat, doors, items, power and building.
- The game talks over Steam, or over LAN on UDP port 47020 (game) and 47021 (finding servers in the local network).
- Beta: 2 players.

## What the egg will do

1. Install the game and the mod on the server with Bemno's installer, so updates stay easy.
2. Keep the game running as the host.
3. Keep the save folder on the server, so a restart does not lose the world.

The files will appear here when they work. Nothing is published yet.

## Not official

This is a fan project. It is not made by Bemno and not by the developers of The Last Caretaker. The mod is licensed under GPL-3.0; see the [LICENSE](https://github.com/Bemno/Caretakers-Multiplayer/blob/main/LICENSE) in the mod repo.
