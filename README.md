# Smart Particles for Horizon

Limits how many particles there are and drops the least important ones first.

This is an unofficial port of the Fabric mod **[Smart Particles](https://modrinth.com/mod/smart-particles)** by **Andrew Chedid** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-smart-particles/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/smart-particles> |
| Source code | <https://github.com/chedidandrew/Smart_Particles> |

![Campfire smoke within the limit](screenshots/campfires.jpg)

## What it does

- **A particle limit you set**, so farms and explosions stop flooding the game.
- **The right ones go first**: particles you can't see, then the ones farthest away.
- **Its own settings screen**, on a key you choose.

## How to use it

Bind *Open Smart Particles Settings* under **Options > Mods > Smart Particles**, then press the key in game.

## Screenshots

All taken in game with this port.

| ![The settings screen](screenshots/config.jpg) |
| --- |
| The settings screen |

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `smart_particles-1.16.0-horizon.2.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-smart-particles/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-smart-particles`

## Credits and licence

- **Smart Particles** by Andrew Chedid, MIT. 
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **MIT**, the original's licence: [LICENSE](LICENSE). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
