During the development or operation of the board, it may become necessary to change or reinstall the instance of debian. By default the computer boots from its eMMC, however, to restore debian on the eMMC the computer must be booted from external media typically SD, USB, or SATA. An SD card uses low power and is recommended to reduce the chance of a power-related issue.

## Preparing the backup media

Requirements:

Linux PC to install image
4GB or greater storage media (USB Drive or SD Card)
Locate the backup of the image in your directory or use:
wget ftp://ftp.embeddedarm.com/ts-arm-sbc/ts-7800-v2-linux/distributions/ts7800v2-deb_stretch-latest.tar.xz

To get the latest unmodified version of the Debian Stretch - (ts7800v2-deb_stretch-latest.tar.xz) You can download the unmodified version by copying and pasting the below into your web browser address bar and save to your desktop.

ftp.embeddedarm.com/ts-arm-sbc/ts-7800-v2-linux/distributions/ts7800v2-deb_stretch-latest.tar.xz
Locate your storage media (USB or SD Card) using Terminal Command:
sudo fdisk -l

The storage media should have the name of /dev/sd#1 where # is an instance-specific letter. (ex. /dev/sdb1 OR /dev/sda1). Verification for the name can be used with ‘Disks’ application for GUI/Visual reference as alternatively.

Format your storage media to ext4 file system:
sudo mkfs.ext4 /dev/sd#1

To partition your device, this will erase all files on the media.

Prepare the storage media for booting use:
sudo mkdir mount

sudo mount /dev/your_usb_or_sata_drive_partition_1 mount

cd mount

sudo tar -xJf ../ts7800v2-deb_stretch-latest.tar.xz -C . --numeric-owner

sudo cp ../ts7800v2-deb_stretch-latest.tar.xz root/

cd ..

sync

Sync command in the terminal may take a few minutes.. Patiently wait until complete. Alternatively replace /ts7800v2-deb_stretch-latest.tar.xz with the path to your backup from root.

Lastly unmount the storage media safely before removal:
sudo umount mount

If you are using a virtual machine be sure it is using the appropriate USB driver for your usb as an incorrect driver can cause the tar to fail.

## Restoring eMMC

To restore the eMMC simply insert the external storage media and connect the USB boot jumper or SD boot jumper as appropriate. Since we didn’t install a /tsInit.ub on the drive the computer will boot to its u-boot helper.

Booting from USB - (storage media) - Type Command Below:
run usbboot

Booting from SD Card - (storage media) - Type Command Below:
run sdroot

If booting from storage media is successful the computer will prompt for a login: username: root *by default no password is required, alternative root will be password.

If unsuccessful try restarting the computer, if the consistently unsuccessful check your boot media for errors (OR) prepare the boot media once more.

After Successful Boot via Storage Media: First clear & Prepare the eMMC for tar then tar the Debian image:

mkfs.ext4 /dev/mmcblk0p1 mount /dev/mmcblk0p1 mount (umount /dev/mmcblk0p1 mount /dev/mmcblk0p1 mount) //this may reduce the chance of failure when using tar cd mount tar -xJf ../ts7800v2-deb_stretch-latest.tar.xz -C . --numeric-owner cd umount /dev/mmcblk0p1 //this must be done to save the changes to the eMMC sync

A successful tar will return no errors and return to console.