# Reverse engineering of the Warlords

## Tools

### [Spice86](https://github.com/OpenRakis/Spice86)

A PC emulator for real mode reverse engineering.

The Warlords game launches into a first screen and then the tool crashes.
This was however good enough for reverse engineering of how `.PCK` images files are loaded and decompressed.
I used the "Debug" mode to step thru the game code.
Breakpoints on various conditions are quite useful, especially with `--VerboseLogs` switch.

I had to push one fix to Spice86: https://github.com/OpenRakis/Spice86/pull/1177

Installation:

The tool must be cloned locally and compiled by `dotnet` (you must install one):

```
dotnet build
```

Execution:

```
Spice86/src/Spice86/bin/Debug/net8.0/Spice86 \
    --Debug \
    --AudioEngine Dummy \
    --InitializeDOS \
    --VerboseLogs \
    -e /Applications/Warlords.app/Contents/Resources/game/WARLORDS.EXE
```


### [dosbox-x](https://dosbox-x.com)

DOSBox-X is an open-source DOS emulator for running DOS applications and games.

The Warlords game runs nicely.

Execution:

Run `dosbox-x` from the terminal!
It enables the Debugger - I discovered this quite late in the process.
I used it to dump the palette from VGA.

```
/Applications/dosbox-x.app/Contents/MacOS/dosbox-x
```

Then in the DOS:

```
MOUNT C /Applications/Warlords.app/Contents/Resources/game/
C:
WARLORDS.EXE
```

To start debugging, use Menu to "Start DOSBox-X Debugger" (must be launched from the terminal).

Example of the work with debugger - extracting the palette from VGA card.
The command is defined [here](https://github.com/joncampbell123/dosbox-x/blob/110759808842d064c4cb324204ab281af26fd4b5/src/debug/debug.cpp#L3186C30-L3186C36).

```
VGA DACPLT

VGA DAC info: bits=6 pel_mask=ffh pel_index[RGB]=00h
state=01h write_index=01h read_index=00h first_changed=256
hidac_counter=0 reg02=00h
VGA DAC palette (RGB):
00: 000000 3d3d3d 252525 1d1d1d-151515 000000 251500 190d00
08: 000000 00002a 002a00 002a2a-2a0000 2a002a 2a1500 2a2a2a
10: 002131 001531 001900 0a210a-152515 310000 312100 313100
18: 151515 15153f 153f15 153f3f-3f1515 3f153f 3f3f15 3f3f3f
20: 000000 00002a 002a00 002a2a-2a0000 2a002a 2a1500 2a2a2a
28: 000000 00002a 002a00 002a2a-2a0000 2a002a 2a1500 2a2a2a
30: 151515 15153f 153f15 153f3f-3f1515 3f153f 3f3f15 3f3f3f
38: 151515 15153f 153f15 153f3f-3f1515 3f153f 3f3f15 3f3f3f
40: 000000 000000 000000 000000-000000 000000 000000 000000
48: 000000 000000 000000 000000-000000 000000 000000 000000
50: 000000 000000 000000 000000-000000 000000 000000 000000
58: 000000 000000 000000 000000-000000 000000 000000 000000
60: 000000 000000 000000 000000-000000 000000 000000 000000
68: 000000 000000 000000 000000-000000 000000 000000 000000
70: 000000 000000 000000 000000-000000 000000 000000 000000
78: 000000 000000 000000 000000-000000 000000 000000 000000
80: 000000 000000 000000 000000-000000 000000 000000 000000
88: 000000 000000 000000 000000-000000 000000 000000 000000
90: 000000 000000 000000 000000-000000 000000 000000 000000
98: 000000 000000 000000 000000-000000 000000 000000 000000
a0: 000000 000000 000000 000000-000000 000000 000000 000000
a8: 000000 000000 000000 000000-000000 000000 000000 000000
b0: 000000 000000 000000 000000-000000 000000 000000 000000
b8: 000000 000000 000000 000000-000000 000000 000000 000000
c0: 000000 000000 000000 000000-000000 000000 000000 000000
c8: 000000 000000 000000 000000-000000 000000 000000 000000
d0: 000000 000000 000000 000000-000000 000000 000000 000000
d8: 000000 000000 000000 000000-000000 000000 000000 000000
e0: 000000 000000 000000 000000-000000 000000 000000 000000
e8: 000000 000000 000000 000000-000000 000000 000000 000000
f0: 000000 000000 000000 000000-000000 000000 000000 000000
f8: 000000 000000 000000 000000-000000 000000 000000 000000
```