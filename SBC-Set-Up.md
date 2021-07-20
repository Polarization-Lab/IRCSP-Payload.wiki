### Communicating with the TS-7800V2
Communicating with the TS-7800V2 has been extensively documented by Technologic Systems. To communicate with the computer the EN CON (enable console) jumper must be connected. Then either connect to the DB9 port or the microUSB port ideally with either a USB to DB9 or USB to microUSB port both methods use RS232 at 115200 8n1. Almost all modern linux systems come preinstalled with a USB to RS232 driver that will typically cause the USB port to be /dev/ttyUSB0 (teletypewriter USB 0). Technologic Systems recommends three different packages to communicate with the computer, picocom, screen, or minicom, one of these packages should be installed using the apt install command. The communication system should be set up before powering on the board but can be set up after.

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