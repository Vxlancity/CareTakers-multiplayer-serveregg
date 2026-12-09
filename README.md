<div align="center">

# 🚢 Caretakers Multiplayer · Server Egg

**A co-op host for The Last Caretaker that runs on a game server, not on your PC.**

[![Mod](https://img.shields.io/badge/mod-Caretakers%20Multiplayer%200.2.50-2ea44f?logo=github)](https://github.com/Bemno/Caretakers-Multiplayer/releases/latest)
[![Panel](https://img.shields.io/badge/panel-Pterodactyl%20%2F%20Pelican-1f6feb)](https://pterodactyl.io)
[![Players](https://img.shields.io/badge/players-2%20(beta)-8957e5)](#-limits)
[![Status](https://img.shields.io/badge/status-work%20in%20progress-orange)](#-what-the-egg-does)

[What it does](#-what-the-egg-does) · [Play](#-play) · [The mod](#-the-mod-lives-in-another-repo) · [Limits](#-limits) · [Help](#-help)

</div>

> [!IMPORTANT]
> The Last Caretaker has **no dedicated server**. It is a single-player Steam game, and the co-op comes from a mod. So this egg does not start a game server binary. It runs a **full Steam copy of the game with the Caretakers Multiplayer mod on the server**, and that copy is the host in the session.

> [!NOTE]
> The egg file is not published yet. The text below describes what the egg does. The files land here as soon as they work.

## 📦 What the egg does

| Step | Action |
|:--:|---|
| 1 | **Installs the game.** Downloads The Last Caretaker into the server's file storage with SteamCMD. The server needs a Steam account that owns the game. |
| 2 | **Installs the mod.** Puts UE4SS v4.0.0 into `Voyage\Binaries\Win64`, then the mod from [Bemno's releases](https://github.com/Bemno/Caretakers-Multiplayer/releases/latest) into `Voyage\Binaries\Win64\ue4ss\Mods\CoopSync`. You choose the mod version in a variable, so host and guest can match. |
| 3 | **Starts the host.** Launches the game with Proton/Wine on a virtual display and keeps it running as the co-op host. |
| 4 | **Stays up.** Restarts the game when it closes or crashes. The console shows the game and mod output. |
| 5 | **Keeps the world.** The save folder stays on the server, so a restart does not lose the world. The mod also keeps a copy of the single-player saves, so a session never changes them. |
| 6 | **Opens the ports.** UDP `47020` for the game and `47021` for finding hosts on the same network. Online play goes through Steam networking and needs no open port. |

## 🎮 Play

1. Install the mod on your own PC: download `Caretakers-Multiplayer-Setup-0.2.50.exe` from [Releases](https://github.com/Bemno/Caretakers-Multiplayer/releases/latest) and run it.
2. Windows may warn *Windows protected your PC*. Click **More info**, then **Run anyway**. The mod is free and not code signed.
3. Start the game and click **Multiplayer**. Your mod version must equal the host's version.

<details>
<summary>Manual install (no installer)</summary>

1. Install [UE4SS v4.0.0](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/v4.0.0) into `Voyage\Binaries\Win64`.
2. Extract `Caretakers-Multiplayer-0.2.50-manual.zip` into the game folder (the one with `Voyage.exe`) and let it merge the `Voyage` folder.
3. Start the game and click **Multiplayer**.

Linux with Steam and Proton is experimental: run `Caretakers-Multiplayer-Setup-0.2.50.AppImage` instead (made by WeslieDE).

</details>

## 🔗 The mod lives in another repo

The mod is made by [Bemno](https://github.com/Bemno). All code, releases and bug reports are there.

**➡️ https://github.com/Bemno/Caretakers-Multiplayer**

| What | Where |
|---|---|
| Download | [Releases](https://github.com/Bemno/Caretakers-Multiplayer/releases/latest) |
| Source (plain Lua) | [`mod/CoopSync/Scripts`](https://github.com/Bemno/Caretakers-Multiplayer/tree/main/mod/CoopSync/Scripts) |
| Change log | [`CHANGELOG.md`](https://github.com/Bemno/Caretakers-Multiplayer/blob/main/CHANGELOG.md) |
| Bugs, ideas, players | [Discord](https://discord.gg/X2AnHgQB2X) · [Issues](https://github.com/Bemno/Caretakers-Multiplayer/issues) |
| Contact | bemno@tutamail.com |

## ⚙️ Requirements

- A game panel that can import eggs: Pterodactyl 1.x/2.x or Pelican.
- A Docker image that runs Windows games with Wine or Proton and a virtual display.
- A Steam account that owns The Last Caretaker, and room for the game files on the node.
- UDP `47020` and `47021` free, if you want LAN play.

## ⚠️ Limits

- **Beta.** 2 players. Expect bugs.
- The game has no headless mode. The host runs the full game.
- Host and guest must use the same mod version.
- The egg is young. Check the console after the first start.

## 🧾 Credits

| Part | Author | License |
|---|---|---|
| Caretakers Multiplayer mod | [Bemno](https://github.com/Bemno) | GPL-3.0 |
| UE4SS v4.0.0 | [UE4SS team](https://github.com/UE4SS-RE/RE-UE4SS) | MIT |
| This server egg | Vxlancity | - |

## 💬 Help

Bugs and ideas about the **mod** → [Discord](https://discord.gg/X2AnHgQB2X) or [Issues](https://github.com/Bemno/Caretakers-Multiplayer/issues).
Bugs about the **egg** → open an issue in this repo.

<div align="center">

<sub>Fan project. Not made by Bemno and not made by Channel37, the developers of The Last Caretaker.</sub>

</div>
