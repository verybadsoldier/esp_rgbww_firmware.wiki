Push buttons can be connected to arbitrary GPIOs to toggle the device on and off and can be configured using the config setting `general/buttons_config`. Enter a comma-separated list of pin (GPIO pin numbers) that should be used as hardware buttons (e.g. `2,9,16`). **After changing this setting a restart is required.**

Hardware: Connect a button with 10k resistor from selected pin to ground.

Debounce timeout can be configured with config setting `general/buttons_debounce_ms` (default: `50` ms).

***

Versions: `>= 4.2.0`