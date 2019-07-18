When using the parameter `name` in a JSON message a user-defined name can be assigned to an animation. This named will be included in `Animation Finished Message`. This is useful for detecting if particular animations are finished.
```
{
  "hsv":{"ct":2700,"v":"100"},
  "d":1,
  "t":2000,
  "cmd":"fade",
  "name":"makebright"
}
```