# Game map of Warlords

The game map of Warlords is stored in the file `ILLURIA.MAP`.

* It is an uncompressed, raw tile map.
* The map dimensions are 156 tiles high by 109 tiles wide.
* Each tile is represented by a 16-bit little-endian integer.
* The file contains no header or footer—it consists purely of tile data.

This layout results in a total of 156 × 109 = 17,004 tiles, matching the file size of 34,008 bytes.