There are some new commands available to control processing of animation channels. These commands are available:
* `pause`: Freezes the current animation immediately by stopping the processing of the current animation. The content of the animation queue is not affected and will continue to run on the next color command which uses a queue policy different from `back`. Also command `continue` can be used to continue processing.
* `continue`: This will continue the processing of a paused animation
* `stop`: Stops the current animation immediately and also wipes the queue completely
* `skip`: The currently running animation will be skipped by removing it from the queue. The next animation in the queue will immediately start to process.

All these commands can be parameterized by a parameter `channel` which is a JSON array of one or more channel abbreviations (`h`, `s`, `v`, `r`, `g`, `b`, `cw` and `ww`). If this parameter is passed then the command is only executed for individual channels. If no channel parameters are passed (or the array is empty) then the command is executed for all channels:

### Examples
```
{
  "channels":["s", "v"]
}
```

The channel command will only be executed on the hue and the brightness channel. Saturation channel will not be affected.

`{channels:[]}`

Despite there is a channel parameter this command will affect all channels.