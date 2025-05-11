# Game map of Warlords

The game map of Warlords is stored in the file `ILLURIA.MAP`.

* It is an uncompressed, raw tile map.
* The map dimensions are **156 tiles high** by ****109 tiles wide****.
* Each tile is represented by a **16-bit integer**.
* The file contains no header or footer; it consists purely of tile data.

This layout results in a total of 156 × 109 = 17,004 tiles, matching the file size of 34,008 bytes.

## Game map as an image

There is also a bitmap file, `PICTS/STRAT.PCK`, that contains a visual representation of the game map as rendered on screen.
Once cropped from its decorative border, the dimensions of this bitmap are:

* Width: 218 pixels (109 tiles × 2)
*  Height: 156 pixels (1:1 ratio with tile rows)

This image serves as the strategic view of the game map used during gameplay.


## Tile

```
  8   7   6   5   4   3   2   1
+---+---+---+---+---+---+---+---+
|   |   |   |   |   |   |   |   |  1st byte
+---+---+---+---+---+---+---+---+
| 1†|       Tile Id             |  2nd byte, contains a tile ID
+---+---+---+---+---+---+---+---+
```

_Note_ †: Tile ID `0x00` is apparently  equal to Tile ID `0x80`, both being plain grass. The `0x00` tile is the only tile with 8th bit of 2nd byte set to 0.

Tile ID can be directly mapped to a graphic representation of a tile from `PICTS/SCENERY.PCK`.
Graphical tiles are 40x40 pixels.
