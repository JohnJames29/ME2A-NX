# 🦁 ME2A-NX

**Unofficial native Nintendo Switch port of Madagascar: Escape 2 Africa (Xbox 360), featuring stable 60 FPS at 720p handheld and 1080p docked, local multiplayer, native Switch controls, and an automated Windows asset packager.**

## ⚠️ Disclaimer

ME2A-NX is an unofficial fan-made Nintendo Switch port and is not affiliated with, authorized by, or endorsed by Nintendo or the original game's rights holders.

All original game assets, characters, trademarks, artwork, music, and intellectual property belong to their respective owners.

Users must provide their own lawfully obtained original game files.

**ME2A-NX IS FREE AND NOT FOR SALE.**

**IF YOU PAID FOR THIS PORT, YOU GOT SCAMMED.**

---

ME2A-NX brings the original Madagascar: Escape 2 Africa experience to Nintendo Switch through native recompilation, preserving the original gameplay, visuals, characters, music, and multiplayer experience.

The project aims to deliver an experience as faithful to the original game as possible while taking advantage of Nintendo Switch hardware.

**📦 [Download the Latest Release](https://github.com/JohnJames29/ME2A-NX/releases/latest)**

## 🎮 Features

- Original Xbox 360 gameplay on Nintendo Switch.
- Original story mode and arcade minigames.
- Local multiplayer support.
- Nintendo Switch controller support.
- Nintendo Switch button prompts.
- Original game graphics, characters, music, and sound effects.
- Saving and loading game progress.
- Configurable game settings.
- Native ARM64 recompilation and optimized deko3d rendering.
- Optional game asset compression.
- Automated Windows asset packager with ISO and extracted-folder support.

## 🚀 Performance

ME2A-NX delivers smooth gameplay thanks to native ARM64 recompilation and optimized deko3d rendering.

- **Stable 60 FPS at native 720p handheld.**
- **Stable 60 FPS at native 1080p docked.**
- Optimized CPU, GPU, and memory utilization.
- Automatic clock configuration.

### Default Clock Settings

The game automatically applies the following clock settings:

| Component | Frequency |
| --------- | --------: |
| CPU       |  1020 MHz |
| GPU       |   460 MHz |
| RAM       |  1331 MHz |

**Performance has been tested on a Nintendo Switch OLED, achieving stable 60 FPS in both handheld and docked modes using the game's default clock settings.**

## 💿 Required Game Version

**Madagascar: Escape 2 Africa (Xbox 360)**

- **Region:** USA, Europe
- **Title ID:** `4156081D`
- **Media ID:** `32998317`

Other regional releases and game revisions have not been verified. PC, PlayStation, and Wii versions are not supported.

**You must provide your own lawfully obtained original Xbox 360 game files.**

## 📦 Asset Compression

ME2A-NX includes a standalone Windows asset packager that automatically extracts, converts, compresses, and verifies your original Xbox 360 game files.

The packager supports:

- Xbox 360 ISO extraction.
- Already extracted Xbox 360 game folders.
- HEVC video compression.
- Opus audio compression.
- LZ4 and ZXC asset compression.
- Automatic destination folder creation.
- Direct microSD card output.
- Packing progress and verification.

### Storage Requirements

| Installation Method               | Approximate Game Size |
| --------------------------------- | --------------------: |
| Original, uncompressed game files |              4.76 GiB |
| Compressed game files             |              3.55 GiB |
| Storage saved                     |              1.21 GiB |

The asset packager reduces game storage requirements by approximately **25%**.

**Compression is entirely optional. ME2A-NX also supports the original, uncompressed Xbox 360 game files.**

## 📥 Installation

### Option 1: Windows Asset Packager (Recommended)

1. Visit the [**Latest Release**](https://github.com/JohnJames29/ME2A-NX/releases/latest) page.
2. Download and extract `ME2A-NX-v1.0.2.zip`.
3. Open `ME2A-NX-Packager.exe`.
4. Select your compatible Xbox 360 ISO or extracted game folder containing `default.xex`.
5. Set the destination to the `switch/me2a-nx/game_root` folder.
6. Press **Pack** and wait for the process to complete.
7. Copy the prepared `switch` folder to the root of your Nintendo Switch microSD card.
8. Launch ME2A-NX through the Homebrew Menu.

Alternatively, you can copy the included `switch` folder to your microSD card first and select the microSD card directly as the packager destination.

The packager will automatically prepare the game files inside `switch/me2a-nx/game_root`.

**Important:** Extraction and compression may take a considerable amount of time depending on your computer's performance. Do not close the application or disconnect the destination drive while packing is in progress.

Ensure that sufficient free storage is available for temporary extraction and compression. The destination `game_root` folder must be empty or not already exist before packing.

### Option 2: Manual Installation (Without Compression)

1. Visit the [**Latest Release**](https://github.com/JohnJames29/ME2A-NX/releases/latest) page.
2. Download and extract `ME2A-NX-v1.0.2.zip`.
3. Extract your compatible Xbox 360 ISO using an Xbox 360 game extraction tool.
4. Place the extracted game files directly inside `switch/me2a-nx/game_root/`.
5. Copy the prepared `switch` folder to the root of your Nintendo Switch microSD card.
6. Launch ME2A-NX through the Homebrew Menu.

If you already have the extracted Xbox 360 game files, you can skip the ISO extraction step.

Manual installation avoids the additional compression processing time but requires more storage space.

### 📁 Required Folder Structure

Your Nintendo Switch microSD card should have the following folder structure:

```text
SD Card/
└── switch/
    └── me2a-nx/
        ├── game_root/
        ├── deko3d_shaders.bin
        ├── ME2A-NX.nro
        └── renut.toml
```

All original or compressed game files must be placed directly inside the `game_root` folder.

## 🔄 Updating

1. Visit the [**Latest Release**](https://github.com/JohnJames29/ME2A-NX/releases/latest) page.
2. Download and extract the latest release package.
3. Copy the updated Switch files to your existing installation.
4. Preserve your existing `game_root` folder and save data.
5. Launch the updated game through the Homebrew Menu.

Repacking your original game files is only necessary if specifically mentioned in the release notes.

**Important:** Back up your existing saves and settings before updating.

## 🛠️ Source Code

The source code for ME2A-NX is available alongside the compiled Nintendo Switch release.

Visit the [**Releases Page**](https://github.com/JohnJames29/ME2A-NX/releases) to download the corresponding source code package.

Refer to the included source documentation, license, and third-party notices for additional technical information and build instructions.

## ❤️ Credits

Special thanks to [ChanseyIsTheBest](https://github.com/ChanseyIsTheBest) for the [reNut NX Ultimate Base](https://github.com/ChanseyIsTheBest/renut_nx_ultimate_base), which serves as the foundation for this Nintendo Switch port.

Special thanks to the Xbox 360 recompilation community, the Nintendo Switch homebrew community, and everyone who contributed to the tools and resources that made this project possible.

Full credit for the original Madagascar: Escape 2 Africa game goes to its original developers and respective rights holders.

---

**Enjoy Madagascar: Escape 2 Africa on Nintendo Switch! 🦁🦓🦒🦛**
