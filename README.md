# Ultima III: Exodus NES Fixes v1.1

**By RetchERezzed**

A standalone quality-of-life patch for the original USA NES release. Original gameplay, maps, story, difficulty and balance are retained.

![Native emulator gameplay preview](Ultima_III_Exodus_NES_Fixes_v1.0.gif)

[Download the v1.1 BPS patch ZIP](Ultima_III_Exodus_NES_Fixes_v1.1.zip)

## Features

- Full-screen scrolling repair and corrected incoming terrain drawing.
- Reduced actor flicker and fixed overworld status, dialogue and command-window redraw corruption.
- Dungeon object sprites restored after viewing the map.
- Faster menu navigation: hold a D-pad direction for repeat.
- Original timed castle escape compensated for extra rendering preparation.

## v1.1 update

Rebuilt for the clean USA dump with the NES 2.0 header (CRC32 DBD44D33). The patched ROM is byte-for-byte identical to v1.0, verified by two independent BPS application checks. No gameplay changes. This release does not accept the older AF09AF09 header or other header variants.

## Installation

Apply the BPS patch included in the ZIP to your own clean, headered USA NES ROM. The ZIP includes the full readme.txt.

| Check | CRC32 |
|---|---|
| Clean headered ROM | DBD44D33 |
| Headerless PRG (identification only) | A4062017 |
| Patched ROM | BD59D986 |

## Compatibility

Requires an emulator supporting MMC3 (mapper 4), 512 KB PRG, 8 KB CHR RAM, four-screen nametable memory and battery SRAM. Extended/unlimited sprites are recommended to reduce hardware-limit sprite dropout. Physical NES cartridges are unverified. Walking and progressive window reveals may be slower because of the revised rendering preparation. Do not stack with Vice & Virtue or other patches. Back up native saves and do not reuse old emulator save states.

This is an unofficial fan patch. No ROM, BIOS or emulator is included.

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
