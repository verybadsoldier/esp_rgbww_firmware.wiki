Push buttons can be connected to arbitrary GPIOs to toggle the device on and off and can be configured using the config setting `general/buttons_config`. Enter a comma-separated list of pin (GPIO pin numbers) that should be used as hardware buttons (e.g. `2,16`). **After changing this setting a restart is required.**

Debounce timeout can be configured with config setting `general/buttons_debounce_ms` (default: `50` ms).

_NOTE_: Due to internal pull-up resistors there is no need to connect your own external resistors.

**BEWARE: Make sure that the pins you are setting up here are meant to be used for this purpose. Otherwise the controller might fail to boot and you have to wipe the config to get it runnign again.**

***

Versions: `>= 4.2.0`