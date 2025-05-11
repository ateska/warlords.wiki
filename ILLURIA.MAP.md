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
