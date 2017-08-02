### Record device remote control IR pulses

In order to perform a quick test to see if LIRC is working properlly, you need to stop the LIRC daemon.

```
sudo /etc/init.d/lirc stop
```

Start mode2 to see the pulse/space length of infrared signals.

```
mode2 -d /dev/lirc0
```

[] aici console.img