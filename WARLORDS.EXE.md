# Executable WARLORDS.EXE

It seems to be compressed using LZ91.

See:

* https://github.com/samrussell/unpacklzexe
* https://keenwiki.shikadi.net/wiki/UNLZEXE
* https://github.com/mywave82/unlzexe

1. Download `[UNLZEXE 16-bit]` and drop the `UNLZEXE.EXE` to the game directory, next to `WARLOARDS.EXE`.
2. in DOSBox, execute `UNLZEXE.EXE WARLOARDS.EXE` to decompress the file.


# Resources

## Castles

The list of castles is located at offset ~311857 at decompressed `WARLOARDS.EXE`.
Each entry is 100 bytes long.
There are 80 castles.

Structure:
- offset 0, 1 byte: 0 (constant)
- offset 1, 1 byte: **position X** on the map
- offset 2, 1 byte: 0 (constant)
- offset 3, 1 byte: **position Y** on the map
- offset 4, 1 byte: 0 (constant)
- offset 5 , 20 bytes: **name of the castle**, right padded with `0x00`
- offset 25, 1 byte: **castle level** (1..6)
- offset 26, 1 byte: **castle owner** (0..7 for empires, `0x0f` for Neutral)
- ...


## Ruins etc.

The list of castles is located at offset ~326342 at decompressed `WARLOARDS.EXE`.
Each entry is 28 bytes long.
There are 40 ruins/libraries/sages/healers.

Structure:
- offset 0, 1 byte: **position X** on the map
- offset 1, 1 byte: 0 (constant)
- offset 2, 1 byte: **position Y** on the map
- offset 3, 1 byte: 0 (constant)
- offset 4 , 20 bytes: **name of the object**, right padded with `0x00`
- offset 24, 1 byte: **type** (1..4) 1: "Library", 2: "Sage", 3: "Healers", 4: "Ruin"
- offset 25, 1 byte: 0 (constant)
- offset 26, 1 byte: 0 (constant)
- offset 27, 1 byte: 0 (constant)




