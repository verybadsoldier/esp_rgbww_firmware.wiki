One or more devices can be synchronized in different ways. **You should not enable more than one color synchronization mode at once as it might lead to undesired results.** These mode are available:
* Command Synchronization: all color commands the master receives will be published to the MQTT broker. Any other device can subscribe to the command topic of the master and execute the same command. This will keep the slaves in sync.
* Direct Color Synchronization: the master publishes its current color values to the MQTT broker every time the color changes. Any other device can subscribe to that color topic and set itself to the same color.
* In case you are using a server-based solution to control the devices then you can just send all color commands to all devices. This is similar to the MQTT-based command synchronization but has lower command latency and does not require an MQTT broker. For FHEM look here: https://github.com/verybadsoldier/esp_rgbww_fhemmodule/wiki#slave-sync

**So what is the recommended way to use?**

The best results can currently be achieved by using the command synchronization with MQTT in combination with clock synchroniazion. Direct color commands should be disabled.

### Command Synchronization
For this operation mode one of the devices has to be configured as the command master. To do this the config setting `sync/cmd_master_enabled` has to be set to `true`.
The device will then publish all received color commands to the topic `<topic_prefix>/<device_name>/command`.

All devices meant to be slaves have to be configured to be command slaves. To do this the config setting `sync/cmd_slave_enabled` has to be set to `true`.
Also the topic to listen for commands has to be configured for the slaves. This can be done by setting `sync/cmd_slave_topic`.

**You will need to restart both master and slaves devices after changing those settings!**

For long-running fades you might experience color differences since master and slave devices are executing color fades on their own and might get out-of-sync due to drifting internal clocks. To fix this please follow the section [Clock Synchronization](https://github.com/verybadsoldier/esp_rgbww_firmware/wiki#clock-synchronization). 

**Example:**

Let's say we have three devices `myLed1`, `myLed2` and `myLed3`. We want `myLed2` and `myLed3` to be slaves of the master `myLed1`. Our example `topic_base` is `home/`.

So on `myLed1` we set `sync/cmd_master_enabled` to `true`. The master will now publish commands to the topic `home/myLed1/command`.
For both `myLed2` and `myLed3` we set `sync/cmd_slave_enabled` to `true`. And we set `sync/cmd_slave_topic` to `home/myLed1/command`.

After rebooting all devices should be in sync if send to commands to master.

### Clock Synchronization
All devices have their own internal clocks that do not run all exactly on the same speed. When using command-based device synchronization this might lead to slightly differently executed fades caused by different timings. Especially for long-running fades this can be a problem.
To compensate for this it is possible to synchronize the clocks of multiple devices. This will make sure that all devices will execute the (nearly) exact same fade timings. To use this one device has to be "clock master". The device will publish its current clock in regular intervals. Other devices then can be "clock slaves" by receiving the clock signal of the master and modify their clocks accordingly to match the clock of the master.

To make one device the "clock master" the setting `sync/color_master_enabled` has to be set to `true`. Clock message will then be published regularly to the topic `<topic_base>/<device_name>/clock`.
The publishing interval can be configured by the setting `sync/clock_master_interval`. The default value `30` should be fine in normal use though.

For all devices that should be clock slaves the setting `sync/color_slave_enabled` has to be set to `true`. In addition the MQTT topic for receiving clock messages has to be configured using the setting `sync/clock_slave_topic`.

To check if clock synchronization is working correctly on each received clock message on the slave a `clock_slave_status` message will be published. This message will contain the current step offset to the master and the current clock interval in microseconds.

A `clock_slave_status` message from the event server looks like this:
```
{"jsonrpc":"2.0","method":"clock_slave_status","params":{"offset":1,"current_interval":19941},"id":948}
```

**Example:**

Let's say we have three devices `myLed1`, `myLed2` and `myLed3`. We want `myLed2` and `myLed3` to be clock slaves of the master `myLed1`. Our example `topic_base` is `home/`.

So on `myLed1` we set `sync/clock_master_enabled` to `true`. The master will now publish clock messages to the topic `home/myLed1/clock`.
For both `myLed2` and `myLed3` we set `sync/clock_slave_enabled` to `true`. And we set `sync/clock_slave_topic` to `home/myLed1/clock`.

### Direct Color Sychronization
Another method to synchronize devices is to use direct color synchronization. With this option the master will publish regularly (every 20 ms if you want) its current color state. Slave devices receiving those message set their own color to the same value.

The settings for using this works quite exactly in the same way as the settings for clock synchronization. So just read that chaper for reference. The config settings involved for direct color synchronization are:
```
sync/color_master_enabled
sync/color_master_interval_ms
sync/color_slave_enabled
sync/color_slave_topic
```

_While testing this I personally had not much success in getting smooth and reliable color fades. So I cannot recommend this method. But feel free to test it and play around with it! Feedback is appreciated._