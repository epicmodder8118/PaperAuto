# PaperBoat — EZ Robot Edition

> **Community modification / fork of [HarbourMasters/PaperBoat](https://github.com/HarbourMasters/PaperBoat).**
> This repository preserves the upstream PaperBoat project as its foundation and develops an additional gameplay option called **EZ, Robot do for me**, focused on automating Paper Mario 64 battle action commands.
>
> This is **not an official Harbour Masters release** and is not affiliated with Nintendo. The original PaperBoat project, its developers, assets, and licenses remain credited to their respective owners.

## About this fork

The goal of this fork is to offer an optional assist feature while retaining PaperBoat's original game, configuration, and platform foundations.

### EZ, Robot do for me

The planned/in-progress feature set includes:
- Automatic success for supported attack action commands.
- Automatic success for supported timed defensive blocks.
- Automatic completion of button-mashing commands.
- Automated completion of the Tidal Wave sequence.
- An in-game toggle under **Enhancements → Gameplay → EZ, Robot do for me**.

The feature is intended to be optional: players can enable or disable it in the game's menu.

**Development status:** this fork is being prepared. Release binaries and the feature branch will be published here after integration and testing. Until then, the upstream `develop` branch remains the starting point.

## Downloads

When a build is ready, releases will be published on the [PaperAuto Releases page](https://github.com/epicmodder8118/PaperAuto/releases).

## ROM and copyright notice

PaperBoat does not include copyrighted game data. You must provide your own legally obtained, compatible Paper Mario 64 ROM. This repository and its releases do not include ROM images, personal save files, or third-party translation mods.

## Upstream project

- **Original repository:** https://github.com/HarbourMasters/PaperBoat
- **Official website:** https://www.harbourmasters.org/
- **Official Discord:** https://discord.gg/harbourmasters

Changes in this fork are separate from the upstream project. Please report issues specific to this modification in this repository; for issues affecting unmodified PaperBoat, consult the upstream project.

---

## Original PaperBoat project

*Harbour Masters port of Paper Mario 64*

Developers:
* Bass3l
* JeodC
* KiritoDv
* Caladius

## Website & Discord
Official Website: https://www.harbourmasters.org/

Official Discord: https://discord.gg/harbourmasters

*If you're having any trouble after reading through this `README`, feel free ask for help in the PaperBoat text channels. Please keep in mind that we do not condone piracy.*

# Quick Start

This fork currently provides **Linux x86_64 only**.

PaperBoat does not include any copyrighted assets. You must provide your own legally obtained, supported copy of the game.

### 1. Verify your ROM dump
US SHA1 Hash: `3837f44cda784b466c9a2d99df70d77c322b97a0`

You can verify that you have a supported copy of the game using the compatibility checker at https://paperboat.equipment/.

### 2. Download the Linux build
Download the latest Linux AppImage from the [PaperAuto Releases](https://github.com/epicmodder8118/PaperAuto/releases).

### 3. Launch the game
- Place your supported ROM in the same folder as the AppImage.
- Make the AppImage executable in your file manager's properties if needed.
- Run the AppImage and allow PaperBoat to generate its game files.

### 4. Enable EZ Robot
In-game, open **Enhancements → Gameplay** and enable **EZ, Robot do for me**.

Have fun, and remember this is an experimental community modification!

# Configuration

### Default keyboard configuration
| N64 | A | B | Z | Start | Analog stick | C buttons | D-Pad |
| - | - | - | - | - | - | - | - |
| Keyboard | X | C | Z | Space | WASD | Arrow keys | TFGH |

### Other shortcuts
| Keys | Action |
| - | - |
| Esc | Toggle menubar |
| F11 | Fullscreen |
| Tab | Toggle Alternate assets |
| Ctrl+R | Reset |

### Graphics Backends
Currently, there are three rendering APIs supported: DirectX 11 (Windows), OpenGL (all platforms), and Metal (macOS). You can change which API to use in the `Settings` menu of the menubar, which requires a restart.

If you're having an issue with crashing, you can also change the API manually in the `paperboat.cfg.json` file by finding the `"Backend": {` section and updating the backend ID and name. Be sure to use one of the valid values:

- `0` = DirectX 11 (default on Windows)
- `1` = OpenGL
- `2` = Metal (default on macOS)

# Custom Assets

Custom assets are packed in `.o2r` or `.otr` files. To use custom assets, place them in the `mods` folder.

If you're interested in creating and/or packing your own custom asset `.o2r`/`.otr` files, check out the following tools:
* [**retro - OTR and O2R generator**](https://github.com/HarbourMasters64/retro)
* [**fast64 - Blender plugin (Note that PM64 is not fully supported at this time)**](https://github.com/HarbourMasters/fast64)

# Development

### Building
If you want to manually compile PaperBoat, please consult the [building instructions](docs/BUILDING.md).

### Playtesting
If you want to playtest a continuous integration build, you can find them at the links below. Keep in mind that these are for playtesting only, and you will likely encounter bugs and possibly crashes.

* [Windows](https://nightly.link/HarbourMasters/PaperBoat/workflows/build/develop/Paperboat-windows.zip)
* [macOS](https://nightly.link/HarbourMasters/PaperBoat/workflows/build/develop/Paperboat-mac.zip)
* [Linux](https://nightly.link/HarbourMasters/PaperBoat/workflows/build/develop/Paperboat-linux.zip)

<a href="https://github.com/Kenix3/libultraship/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/poweredbylus.darkmode.png">
    <img alt="Powered by libultraship" src="./docs/poweredbylus.lightmode.png">
  </picture>
</a>

# Special Thanks:

This wouldn't have been possible without your amazing work:

* [The Paper Mario decomp team](https://github.com/pmret/papermario)
* [The Paper Mario DX team](https://github.com/bates64/papermario-dx)

# AI Disclosure

PaperBoat accepts pull requests that use AI, within policy guidelines. For more information please see the HarbourMasters [AI Policy](https://github.com/HarbourMasters/code-of-conduct/blob/main/AI_POLICY.md).
