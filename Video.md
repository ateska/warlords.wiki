# Video subsystem of Warlords

* Mode: 0x00E / `M_EGA` 16-color planar graphics mode.
* Resolution: 640x200
* Colors: 16 (palette)
* Palette: RGB 0..63 each color component

![VGA Planar mode illustration](https://scalibq.wordpress.com/wp-content/uploads/2011/11/fujifigure2.jpg)


## Initialization

```
[0/F000:0000] VgaBios running INT 10 operation 0x00
[0/3947:0012] VgaBios INT 10 00 SetVideoMode - mode 0E, Legacy
```

