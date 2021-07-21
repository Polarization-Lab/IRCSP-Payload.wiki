There are 2 different ways to interface with the SBD, though USB-Serial using minicom, or over ethernet using SSH. Configuration is done using serial

## Viewing instrument output

Attach the USB serial device to the computer. Note that the board can be powered on before OR after this step. Make sure minicom is installed (brew install minicom in the terminal). Once you've opened the terminal the first step is to locate the device 

```ls \dev\tty*```

On a Linux machine, this is usually USB0, but on a mac it can be variations of tty.usbserial-###. Then, open this using minicom

```minicom -D \dev\tty\USB0```

Running this will display

``` Welcome to minicom 2.8
OPTIONS: 
Compiled on Jan  4 2021, 00:04:27.
Port /dev/tty.usbserial-0005, 11:16:29
Press Meta-Z for help on special keys
```

Once the computer is powered on, it will boot up and display its status

inet 192.168.127.50  netmask 255.255.255.0  broadcast 192.168.127.255

