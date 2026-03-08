The initial color shown after boot can be configured using the config parameter `color/startup_color`. When the value is `last` then the the controller will regularly save the current color to the flash and will restore this last seen color upon boot. 

**NOTE:**
`last` only targets the HSV mode. So, using `last` will start the controller in last HSV mode even though the controller was in raw mode when before the restart.

Otherwise, the value can either be a HSV or a raw value. For HSV, the value has to be a color string matching the format `<hue>,<sat>,<val>` or `<hue>,<sat>,<val>,<ct>`. This will result in a fixed color which is shown on every boot. In this mode no color states will be written to flash at runtime.

For raw, the string has to be in the format `r:<r>,<g>,<b>,<ww>,<cw>`.

**NOTE:**
Using the raw syntax is only available with firmware version >= `6.0.0-rc3`.

*WARNING for firmwares vbs33b to vbs35b*
When supplying a malformed color string then it will crash the controller resulting in an infinite boot loop which needs to be fixed by a serial flash. So make sure to only supply a color string in the format described above!


***
Version: `>= vbs33`