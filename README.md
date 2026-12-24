# Slayers Wonderful English Patch

## Quick start

You’ll need the original Japanese PlayStation **BIN** (SLPS-01599) and
[Python 3.10 or newer](https://www.python.org/downloads/). The patcher
creates a new BIN and CUE and leaves your original image untouched.

1. [Download the patch ZIP](https://github.com/gourry-hacks/slayers_wonderful_patch/archive/refs/heads/main.zip)
   and extract the whole folder.
2. Open a terminal in the folder containing `patch.py`. Run the command
   for your system, replacing the example path with the path to your BIN.

   **Windows**
   ```powershell
   py -3 patch.py --bin "C:\Games\sw.bin"
   ```

   **Linux or macOS**
   ```sh
   python3 patch.py --bin "/path/to/sw.bin"
   ```

3. Open **`output/wonderful_patched.cue`** in your emulator. Keep
   `wonderful_patched.bin` beside it.

If you’re upgrading, disable automatic state resume and load a memory-card
save after a fresh boot. In PCSX-Redux, enable **SPU IRQ** to avoid a
freeze during the prologue.

## What’s included in 2026-12-24.4

- English dialogue, menus, item and spell names, map labels and movie subtitles.
- A title-screen **Movie Gallery** with all 24 story clips, including the ending.
- A permanent **Fog Lamp** that toggles random encounters. Scripted fights still occur.
- Right-stick camera turns in DualShock analog mode and interactions while moving.
- Fixes for text layout, battle menus and delays before actions and enemy defeats.

[File checksums](release_manifest.json) · [Testing notes](QA.md) · [Localization tools](localization/README.md)

## Credits

Original work by Hajime Kanzaka. Character design by Rui Araizumi.
PlayStation patch by Gourry. Localization reference from the Slayerites
Ren’Py Edition by Pavel Char, Aregnaz, Gerion and Mafoo343.
