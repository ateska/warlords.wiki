`PICTS/FANT.PCK` is a game font.

Font size is 16 px wide and 18 px height (aka character sprite).
But it uses variable width, the width of the character is calculated by finding the rightmost non-transparent pixel within the character sprite.
The file uses ASCII character set, starting with character number 32 up to 128.

There are 16 columns and 8 rows of character sprites in the `PICTS/FANT.PCK` file.

## Convert to PNG

The transparent color index is 3.

```
% python3 pck/warlords-pck.py -S .../game/PICTS/FANT.PCK -t 3 -o FANT.PNG
```


