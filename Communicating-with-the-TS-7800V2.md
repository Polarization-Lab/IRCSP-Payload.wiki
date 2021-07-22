### Communicating with the TS-7800V2
Communicating with the TS-7800V2 has been extensively [documented by Technologic Systems](https://docs.embeddedarm.com/TS-7800-V2). To start communications:
1. Connect the pins labelled "EN CON" (enable console) with a jumper. 
2. Using either the microUSB port or the DB9 port (serial port), physically connect the TS-7800V2 to the computer.
3. Connect the TS-7800V2 to your computer through the ethernet port.
4. Open either PuTTY or Linux and connect to the device.  Your computer should not be able to recognize the TS-7800V2 yet.
   * Both methods use RS232 at 115200 8n1 with no parity and no flow control.
   * Almost all modern Linux systems come preinstalled with a USB to RS232 driver that will typically cause the USB port to be **/dev/ttyUSB0** (teletypewriter USB 0)
   * For Linux users: Technologic Systems recommends three different packages to communicate with the computer, one of these packages should be installed using the apt install command - 
      * picocom: `picocom -b 115200 /dev/ttyUSB0`
      * screen: `screen /dev/ttyUSB0 115200`
      * minicom: `minicom -s`
5. Give the TS-7800V2 power through the **5 Volt** screw terminals adjacent to the DB9 port, connecting **positive to the terminal closest to the DB9 port**.
   * **WARNING:** The TS-7800V2 has no reverse polarity protection, make sure to connect **positive to the terminal closest to the DB9 port**.

See figure below:

`add picture`

If done correctly, the TS-7800V2 will automatically send device information to the user.