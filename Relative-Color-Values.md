Instead of using absolute values for color targets also relative values can be used. Relative values start with the characters `+` or `-`. Hue values will be mapped to a circle. When sending a hue value of `+40` when the current hue `340`will result in a target hue of `20`.
Saturation and brightness values will be capped to values of `0`to `100`.

**Example:**
```
{ "hsv" : { "h" : "+45", "v" : 70 } }
```

This would increase the current hue value by +45 and set the brightness to 70. The saturation value won't be affected.
