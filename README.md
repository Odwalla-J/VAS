# VAS

*Vas* is Hungarian for iron. A mech game for 2 to 8 pilots, made for playing with friends.

This page holds the finished game only, not its source.

## Install

1. Download **VAS.zip** from the [latest release](https://github.com/Odwalla-J/VAS/releases/latest).
2. Unzip it into a folder of its own, such as Documents. Not into Program Files.
3. Start **VAS.exe** and press DOWNLOAD. It fetches the game, about 1 GB.

Windows may warn about an unknown publisher: choose "More info", then "Run anyway". If the Windows Firewall asks, choose "Allow access".

You need 64-bit Windows, a graphics card with Vulkan and about 5 GB of free space (updates need the extra room for a moment).

**Steam Deck:** use VAS_SteamDeck.zip. In Desktop Mode, right-click VAS.x86_64, choose Properties, Permissions, "Is executable", then "Add to Steam". This version has not been tested on a Deck yet.

## Updates

Always start the game with VAS.exe. It looks for a new version, says how large it is, and fetches only what changed. Everybody in a room needs the same version.

## Play

One player presses HOST and gives the room code to the others, who type it in and press JOIN. The host picks the map and the mode: free for all or Team Deathmatch. If somebody cannot get in, let another player host; turning a VPN off helps.

| Key | |
|---|---|
| W A S D, mouse | Move, aim |
| Left / right mouse button | Right-hand / left-hand weapon |
| Shift + W | Boost |
| Shift + A or D, Shift + S | Dodge, turn about |
| Space | Hover |
| F | Special move |
| E, R, Tab | Next target, reload (Scrapper, Ram), scoreboard |
| Z, V | Zoom, heat vision (Lynx) |
| M or 1 to 6 | Another mech, from your next respawn |
| H | List of keys |
| Esc twice | Back to the launcher |

## How players find each other

The game connects the players' PCs directly, so players in a room can see each other's internet address. It asks a public Google or Cloudflare server for your address and passes it on, encrypted with the room code, through public message servers (EMQX, HiveMQ, Mosquitto).

## License

Free to play, not for commercial use, all rights reserved: see [LICENSE.txt](LICENSE.txt). Parts made by others: [THIRD-PARTY.txt](THIRD-PARTY.txt).
