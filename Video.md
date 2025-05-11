# Video subsystem of Warlords

* Mode: 0x00E / `M_EGA` 16-color planar graphics mode.
* Resolution: 640x200
* Colors: 16 (palette)
* Palette: RGB 0..63 each color component

![VGA Planar mode](https://github.com/user-attachments/assets/6cb7d131-7644-4e46-b31b-ab75e644751e)



## Initialization

```
[0/F000:0000] VgaBios running INT 10 operation 0x00
[0/3947:0012] VgaBios INT 10 00 SetVideoMode - mode 0E, Legacy
```

## Color Palette

16 colors (0..15), 6 bits each component.

There is a different palette for:

- `MAIN.PCK`: Splashscreen
- Game
- ... ? 


From `dosbox-x` - extracting the palette from VGA card using a debugger.

The command is defined [here](https://github.com/joncampbell123/dosbox-x/blob/110759808842d064c4cb324204ab281af26fd4b5/src/debug/debug.cpp#L3186C30-L3186C36).

```
VGA DACPLT

VGA DAC info: bits=6 pel_mask=ffh pel_index[RGB]=00h
state=01h write_index=01h read_index=00h first_changed=256
hidac_counter=0 reg02=00h
VGA DAC palette (RGB):
00: 000000 3d3d3d 252525 1d1d1d-151515 000000 251500 190d00 <---- 0..7
08: 000000 00002a 002a00 002a2a-2a0000 2a002a 2a1500 2a2a2a
10: 002131 001531 001900 0a210a-152515 310000 312100 313100 <---- 8..15
18: 151515 15153f 153f15 153f3f-3f1515 3f153f 3f3f15 3f3f3f
20: 000000 00002a 002a00 002a2a-2a0000 2a002a 2a1500 2a2a2a
28: 000000 00002a 002a00 002a2a-2a0000 2a002a 2a1500 2a2a2a
30: 151515 15153f 153f15 153f3f-3f1515 3f153f 3f3f15 3f3f3f
38: 151515 15153f 153f15 153f3f-3f1515 3f153f 3f3f15 3f3f3f
40: 000000 000000 000000 000000-000000 000000 000000 000000
48: 000000 000000 000000 000000-000000 000000 000000 000000
...
```

The game uses entries from 00 (0..7) and then from 10 (8..15).
