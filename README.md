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

One player presses HOST and gives the room code to the others, who type it in and press JOIN. The host picks the map and the mode: free for all, Team Deathmatch or King of the Hill. If somebody cannot get in, let another player host; turning a VPN off helps.

**King of the Hill:** a cargo drone lands somewhere on the map under a shield. Get close and hold E (Y on a controller) to hack him. Once the shield falls, the side that hacked him stays near to collect his cargo, and everyone else tries to destroy him. He carries 120, and 240 wins, so two full deliveries. A beacon on your front glass shows where he lands.

**Ground Zero:** the map with the lake of molten metal. Standing in it overheats your guns in about five seconds.

| Key | |
|---|---|
| W A S D, mouse | Move, aim |
| Left / right mouse button | Right-hand / left-hand weapon |
| Shift + W | Boost |
| Shift + A or D, Shift + S | Dodge, turn about |
| Space | Hover |
| F | Special move |
| E, R, Tab | Next target (near the drone: hold to hack), reload (Scrapper, Ram), scoreboard |
| Z, V | Zoom, heat vision (Lynx) |
| M or 1 to 6 | Another mech, from your next respawn |
| H | List of keys |
| Esc twice | Back to the launcher |

### Controller

Any Xbox-type (XInput) controller works, and so do PlayStation and Switch pads and the Steam Deck. Plug it in and press a button: the menus, the on-screen keyboard and the game all follow it.

| Controller | |
|---|---|
| Left stick, right stick | Move, aim |
| RT / LT | Right-hand / left-hand weapon |
| LB, or click the left stick | Boost |
| A | Hover, press buttons in menus |
| B | Turn about; with the left stick sideways, dodge |
| X, Y | Reload (Scrapper, Ram), next target (near the drone: hold to hack) |
| RB | Special move |
| Click the right stick | Zoom (Lynx) |
| D-pad left / right, up | Another mech, heat vision (Lynx) |
| D-pad down | List of buttons; there you also set aiming speed, up-down direction and vibration |
| View, Menu twice | Scoreboard, back to the launcher |

On a Steam Deck, choose a **Gamepad** layout in Steam's controller settings for VAS, not a keyboard-and-mouse one.

## How players find each other

The game connects the players' PCs directly, so players in a room can see each other's internet address. It asks a public Google or Cloudflare server for your address and passes it on, encrypted with the room code, through public message servers (EMQX, HiveMQ, Mosquitto).

## License

Free to play, not for commercial use, all rights reserved: see [LICENSE.txt](LICENSE.txt). Parts made by others: [THIRD-PARTY.txt](THIRD-PARTY.txt).
