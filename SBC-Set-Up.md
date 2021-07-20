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

### Backup/Restoring Debian
During the development or operation of the board, it may become necessary to change or reinstall the instance of debian. By default the computer boots from its eMMC, however, to restore debian on the eMMC the computer must be booted from external media typically SD, USB, or SATA. An SD card uses low power and is recommended to reduce the chance of a power-related issue. 

### Preparing the backup media
Requirements:
* Linux PC to install image 
* 4GB or greater storage media (USB Drive or SD Card)

1. Locate the backup of the image in your directory or use:

`wget ftp://ftp.embeddedarm.com/ts-arm-sbc/ts-7800-v2-linux/distributions/ts7800v2-deb_stretch-latest.tar.xz`

To get the latest unmodified version of the Debian Stretch - (ts7800v2-deb_stretch-latest.tar.xz) You can download the unmodified version by copying and pasting the below into your web browser address bar and save to your desktop.

	ftp.embeddedarm.com/ts-arm-sbc/ts-7800-v2-linux/distributions/ts7800v2-deb_stretch-latest.tar.xz


2. Locate your storage media (USB or SD Card) using Terminal Command: 

`sudo fdisk -l`


The storage media should have the name of /dev/sd#1 where # is an instance-specific letter. (ex. /dev/sdb1 OR /dev/sda1). Verification for the name can be used with ‘Disks’ application for GUI/Visual reference as alternatively.

3. Format your storage media to ext4 file system:
	
`sudo mkfs.ext4 /dev/sd#1 `

To partition your device, this will erase all files on the media.

4. Prepare the storage media for booting use:

`sudo mkdir mount`

`sudo mount /dev/your_usb_or_sata_drive_partition_1 mount`

`cd mount`

`sudo tar -xJf ../ts7800v2-deb_stretch-latest.tar.xz -C . --numeric-owner`

`sudo cp ../ts7800v2-deb_stretch-latest.tar.xz root/`

`cd ..`

`sync`

Sync command in the terminal may take a few minutes.. Patiently wait until complete. Alternatively replace /ts7800v2-deb_stretch-latest.tar.xz with the path to your backup from root.

5. Lastly unmount the storage media safely before removal:

`sudo umount mount `

If you are using a virtual machine be sure it is using the appropriate USB driver for your usb as an incorrect driver can cause the tar to fail.

### Restoring eMMC
To restore the eMMC simply insert the external storage media and connect the USB boot jumper or SD boot jumper as appropriate. Since we didn’t install a /tsInit.ub on the drive the computer will boot to its u-boot helper. 

1. Booting from USB - (storage media) - Type Command Below:

`run usbboot `

2. Booting from SD Card - (storage media) - Type Command Below:

`run sdroot `

If booting from storage media is successful the computer will prompt for a login:
username: root 
*by default no password is required, alternative root will be password.

If unsuccessful try restarting the computer, if the consistently unsuccessful check your boot media for errors (OR) prepare the boot media once more.

After Successful Boot via Storage Media:
First clear & Prepare the eMMC for tar then tar the Debian image:

` mkfs.ext4 /dev/mmcblk0p1 `
` mount /dev/mmcblk0p1 mount `
` (umount /dev/mmcblk0p1 `
` mount /dev/mmcblk0p1 mount) //this may reduce the chance of failure when using tar `
` cd mount `
` tar -xJf ../ts7800v2-deb_stretch-latest.tar.xz -C . --numeric-owner `
` cd `
` umount /dev/mmcblk0p1 //this must be done to save the changes to the eMMC `
` sync `

*a successful tar will return no errors and return to console.

### Developing for the TS7800-V2
The most likely hurdle for developing for the TS7800-V2 is that most computers have an Intel CPU while the TS7800-V2 utilizes an ARM CPU; this means that when a linker generates a run file for the Intel CPU it will not run on the ARM CPU due to fundamental differences in CPU design. I have identified three ways to overcome this hurdle. The most direct way is to copy over the source code and natively compile the code on the SBC, however due to the nature of single board computers this can be cumbersome. The recommended way is to use SSH to remotely compile from a host computer, visual studio has explicit ssh functionality, but this method requires the SBC to be connected to the host computer. The third way is to use the GNU-ARM-Toolchain with further instructions on the TS7800v2 manual and have a remote system build the files for the TS7800v2.

### Kernel Modifications
The Kernel installed on the TS7800v2 is a modified version of the default technologic kernel. The currently installed version has the USB Video Class (uvcvideo) installed and was compiled using makemenu and make. To further modify the kernel see the technologic system manual to make further modifications. A standalone extension tarball and a modified kernel tarball have been created and archived and are a part of the deliverable package.

### Accessing the Freescale MM8451 chip and SiLabs C8051F381 microcontroller
The SBC has two devices critical to the IRCSP project that use i2c communication to interface with the board. The debian instance provided by Technologic Systems has a control module TS7800v2ctl that can be used to interact with the Accelerometer and ADC, among other things. Both the control module and the developed source code accomplish i2c communication by opening an i2c device file “i2c-0” and using ioctl to communicate with the device at the slave address provided to ioctl. Currently implemented in “AccelerometerProcess.h” are methods to initialize the connection with the Freescale MM8451 chip, send commands to the chip, receive values from the chip, and reset the chip. Furthermore dedicated setter and getter methods for the acceleration have been implemented, these methods can be called to receive the raw bits from the accelerometer either in fast read mode or high precision read mode (default).

### Utilizing the External Interfaces
The SBC provides several ways of modifying the external interfaces, Individual pins can be altered in one of two ways. The pins can be modified and read by directly accessing the memory and data registers associated with the pin, or by using system calls refer to the SBC documentation for the specifics associated with the individual pin. Furthermore be sure to double check the code for typos and that all system calls have been properly sanitized to prevent erroneous executions, in theory user permissions should prevent any instability due to typos. Modifying and reading memory registers can be easily accomplished in any C language based and is recommended for high volumes or algorithms which need to regularly access registers, for other languages system calls may be easier. Note the GPIO will be blocked by the TS-13W.

The SBC utilizes its FPGA to handle several common functions, the benefit of the FPGA is that it reduces the energy and processing costs by offloading the function onto a designated preconfigured circuit. Specifically UART processes such as TTL and RS232 are offloaded onto the FPGA, the recommended way of interacting with the desired UART is by opening the associated /dev/tttsn file, once open the associated pins become exclusive the driver file and should not be modified by an external program. Furthermore reading and writing should be handled using the read and write methods for files. 

### Retrieving the Image Capture Data
The image_capture.py program will create and store the HDF5 files in the current working directory (the location where the file exists). The HDF5 files should be stored with a CaptureN.hdf5 naming convention on the SD Card located at the following path location (/mnt/sdcard/imagecapture) on the Single Board Computer. In the event, the sponsor is unable to use the SD Card on their computer to retrieve/copy the files onto the lab PC. The sponsor can use an external USB storage media device to copy the files over by performing the following commands in the terminal.

1. Connect USB Storage Media to Single Board Computer

2. Locate your storage media (USB or SD Card) using Terminal Command:

    a. ` sudo fdisk -1 `
    
    b. The storage media should have the name of /dev/sd#1 where # is an instance specific letter. (ex. /dev/sdb1 OR /dev/sda1)

3. Mount Storage Media to Mount Point

    a. ` sudo mount /dev/sd#1 mount `

    b. *note that the last mount on above command can be any location you choose.

4. Change Driectory Location where HDF6 files are located:

    a. ` cd /mnt/sdcard/imagecapture `

5. Check & Verify All Capture HDF5 Files Exist & Copy Them Over

` ls`

` cp Capture*~/mount `

*The above command copies all of the files named Capture with the asterisk to the location where you mounted the USB storage media ~/mount

6. Lastly unmount the storage media safely before removal:

` sudo umount mount `