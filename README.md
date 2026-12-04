# MicroD

**Micro Desktop: every game and app on your PC, in one place.**

MicroD is a free Windows app that gathers everything you've installed into one clean,
good-looking library. Your Steam, Epic, Xbox, Battle.net and Riot games sit beside your everyday
programs, Store apps and favourite websites. You can open any of them from one window, without
hunting through launchers or a desktop full of shortcuts.

**[Download the latest version →](https://github.com/XDVisual/MicroD/releases/latest)**

> 🚧 **More updates are coming soon.** Emulator support is next, so your retro and console games
> will sit in the library beside everything else. See [Coming soon](#coming-soon) and the full
> [roadmap](ROADMAP.md).

---

## How it works

1. **It looks at what's on your PC.** When MicroD starts, it reads each launcher's own records:
   - **Game launchers:** Steam's library folders, Epic's manifests, and the install data for Riot, GOG, Ubisoft Connect, EA, Battle.net, Xbox / Game Pass and Rockstar.
   - **Windows:** the list of installed programs and the Start menu's Store apps.

   It needs no logins and doesn't ask you to point it at folders. A full scan takes a few seconds.
2. **It sorts what it finds.** Games go on the Games shelf. Apps go on the Apps shelf, grouped by what they're for: social, media, gaming, development and so on. Each item remembers which launcher it came from.
3. **It finds clean artwork.** Steam posters, banners and title logos come straight from Steam's cache on your PC, so they load instantly and are always the right game. Programs get sharp icons read from their own files and shown as brand-coloured cards. For other games, a free SteamGridDB key adds proper covers. Anything left over gets a designed title card.
4. **You launch from one place.** Click **Play** or **Open**, or press `Ctrl` + `K` and type a name. MicroD passes the launch to the right launcher, so your games still update, sync saves and track achievements as usual.
5. **It keeps track for you.** MicroD notices when a game is running and records your playtime. That feeds the Continue Playing shelf, your stats and a featured game each day.

Everything MicroD learns stays on your PC. It doesn't need an account and doesn't upload anything.

## Features

- **Games from every launcher:** Steam, Epic Games, Riot (including Teamfight Tactics), GOG, Ubisoft Connect, EA, Battle.net, Xbox / Game Pass and Rockstar.
- **Games you haven't installed, too:**
  - **Steam:** with a free Steam Web API key, every Steam game you own.
  - **Epic Games:** games your Epic launcher knows about, with Epic's own artwork.
  - **Riot:** Riot games you haven't installed yet.

  Each one has a one-click **Install** that opens its own launcher.
- **Apps too:** installed programs (Discord, Chrome, OBS…), Store apps (Netflix, Disney+…) and any website you add.
- **Make it yours:**
  - Rename, hide, favourite or re-categorise anything.
  - Change any picture.
  - Use **+ Add** for any game, program or shortcut it missed.
- **Looks good:** themes, light or dark mode, accent colours and subtle motion effects.
- **Playtime and stats:** per-game playtime, a Continue Playing shelf, library stats and a daily featured game.
- **Keyboard-first search:** press `Ctrl` + `K` to find and launch anything.
- **Start with Windows** if you want it, which you can turn on in Settings.

## Install

1. Go to [Releases](https://github.com/XDVisual/MicroD/releases/latest) and download `MicroD-vX.Y.Z-win-x64.zip`.
2. Extract it anywhere, for example `Documents\MicroD`.
3. Run `MicroD.exe`.

Windows may say *"Windows protected your PC"*. MicroD isn't code-signed (signing costs money).
Click **More info → Run anyway**.

To update, download the new zip and extract it over the old folder. Your library, settings and
keys are stored separately, so they stay.

## Optional setup

MicroD works with no setup at all. The first-run screen offers two optional keys. You can
change either of them later in **Settings**:

| Extra | What it adds | Where to get it |
|---|---|---|
| SteamGridDB key | Proper covers and banners for games that aren't from Steam | [steamgriddb.com → Preferences → API](https://www.steamgriddb.com/profile/preferences/api) (free) |
| Steam Web API key | Your *whole* Steam library, including games you've never launched | [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey) (free, domain: `localhost`) |

You only enter these once. MicroD remembers them across restarts and updates.

## Coming soon

- **🎮 Emulators (next up):**
  - MicroD will find the emulators you already have, such as RetroArch, Dolphin, PCSX2, RPCS3, DuckStation, PPSSPP and Cemu.
  - You add a ROM folder per console, and your games appear on their own shelf with box art.
  - MicroD will never include or download games or BIOS files.
- **📚 Your full Epic library:** every game on your Epic account, including free games you've claimed but never installed.
- **⬆️ In-app updates:** MicroD will tell you when a new version is out and update in one click. A proper installer will also be offered.
- **💡 Also planned:**
  - Collections and smart filters.
  - A controller-friendly couch mode for the TV.
  - Steam achievements.
  - Launch options.
  - Discord status.
  - Moving your setup to a new PC.

See the [roadmap](ROADMAP.md) for details.

## Privacy

- **Everything stays on your PC.** Your library, playtime, settings and keys are stored in your own Windows profile (`%LOCALAPPDATA%\GameHub`). Nothing is uploaded and there is no account.
- **Your keys are protected.** API keys are also kept in an encrypted backup (Windows DPAPI). Only your Windows account on your PC can read it, and MicroD uses it to restore them if a file ever goes missing.
- **MicroD only talks to the services it needs.** It contacts Steam, SteamGridDB and Simple Icons only to fetch artwork and game info, using the keys *you* gave it.
- **The download contains nobody's data.** Each release is scanned before publishing, and a fresh install starts empty and fills in only from your own PC.

## Uninstall

Delete the MicroD folder. To also remove your library and settings, delete
`%LOCALAPPDATA%\GameHub` and `%APPDATA%\GameHub`. If you turned on *Start with Windows*, turn
it off in Settings first.

## Requirements

Windows 10 or 11, 64-bit.

## Licence and trademarks

MicroD is free to download and use. See [LICENSE](LICENSE). It's provided as is, with no warranty.
The open-source components it includes are listed, with their licences, in
`THIRD_PARTY_NOTICES.txt` in every download.

MicroD is an independent project. It is **not affiliated with, endorsed by or sponsored by**
Valve (Steam), Epic Games, Riot Games, GOG, Ubisoft, Electronic Arts, Blizzard (Battle.net),
Microsoft (Xbox), Rockstar Games or any other company whose products it can launch. All
product names, logos and artwork belong to their respective owners. Artwork is fetched on your
own PC, from your own launchers and the services you connect, for your own use. MicroD does not
distribute it.
