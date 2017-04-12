# Overview about modifications to the original firmware
* seperated channels featuring independently controllable and animated queues
* JSON-RPC event server notfiying about current state changes and fade events via TCP
* flag "requeue" for animations to allow for custom designed animation loops
* fades can be assigned a name which is used in fade events
* relative values are allowed in color commands (e.g. +10 for hue)
* color commands are allowed to contain only selected channels (e.g. modifying saturation animation without touching hue animation)
* possible to send multiple commands in one HTTP request (for efficiency)
* new commands to "pause", "continue" and "stop" fades (also for individual channels)
* command "skip" to skip current animation and jump to next animation (also for individual channels)
* command "blink" to issue configurable instant blink actions (also for individual channels)
* new queue modes "front" and "front_reset" to insert animations at the front of the queue
* probably some more...

# JSON-RPC Event Server
A TCP server running on port 9090 publishes event messages to all connected clients (max. 4 clients).

## Color Status Message
Every 500 ms a color status message will be sent if the color status changed:
<example XML-RPC>

## Animation Finished Message
Every time an animation finished there will be a notification event sent. When a custom named was assigned to the animation then this name will be included in the message (see `Named Animations`).
<XML-RPC

## Requeue Flag
There is a special flag called `requeue`which can be assigned to animations. When an animation flagged by `requeue` finishes then it will immediately re-added to the back of the queue resulting in a looped animation queue. There can be several queue entries flagged with `requeue` which will result in different animations being looped.
In the JSON message a parameter named `r` is used to indicate a color command meant for requeueing.

## Named Animations
When using the parameter `name` in a JSON message a user-defined name can be assigned to an animation. This named will be included in `Animation Finished Message`. This is useful for detecting if particular animations are finished.

## Relative Color Values
Instead of using absolute values for color targets also relative values can be used. Relative values start with the characters `+` or `-`. Hue values will be mapped to a circle. When sending a hue value of `+40` when the current hue `340`will result in a target hue of `20`.
Saturation and brightness values will be capped to values of `0`to `100`.