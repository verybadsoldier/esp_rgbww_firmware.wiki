Welcome to the esp_rgbww_firmware wiki!

Overview about modifications to the original firmware:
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
