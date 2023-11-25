The Bluetooth configuration for the RPi zero w 1 comes with some limitations and problems. Some known quirks are documented in here.

## Limitations

- Only one Bluetooth device can be connected at a time, otherwise interruptions may occur.
- The device is always open, new clients can connect at any time without authentication.
- To permanently save paired devices when using read-only mode, the Raspberry has to be switched to read-write mode until all devices have been paired once.
- You might want to use a Bluetooth USB dongle or have the script disable Wi-Fi while connected (see `bluetooth-udev`), as the BCM43438 (Raspberry Pi 3, Zero W) has severe problems with both switched on, see [raspberrypi/linux/#1402](https://github.com/raspberrypi/linux/issues/1402).
- The Pi Zero may not be powerful enough to play 192 kHz audio, you may want to change the values in `/etc/asound.conf` accordingly.

## Known problems

### Connection refused
In case of problems with accepting the connections (if the client asks you to accept a passcode), they can be added manually with

```sudo bt-agent```

This might likely be the case, that the RPi has difficulties once it know a device which wants to repair again (see [here](https://github.com/nicokaiser/rpi-audio-receiver/issues/99)). Another way to circumvent this is to remove the existing device and then pair again, which should now work without troubles:

```
bluetoothctl
devices
remove [MAC of your device]
```


### Device not visible
In case the device is not visible, the services might not be running. Check with `sudo systemctl` if hciuart and bt-agent@... are running. In case anyone failed, it can be restarted with `sudo service [Name] restart`. If hciuart keeps on failing after reboot, a restart policy can be added by adding the following lines to `/lib/systemd/system/hciuart.service`

```
RestartSec=5
Restart=always
```