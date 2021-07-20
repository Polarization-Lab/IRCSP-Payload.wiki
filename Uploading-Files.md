To restore the eMMC simply insert the external storage media and connect the USB boot jumper or SD boot jumper as appropriate. Since we didn’t install a /tsInit.ub on the drive the computer will boot to its u-boot helper. 

### Booting from USB - (storage media) - Type Command Below:
	run usbboot
### Booting from SD Card - (storage media) - Type Command Below:
	run sdroot

If booting from storage media is successful the computer will prompt for a login:
username: root 
*by default no password is required, alternative root will be password.

If unsuccessful try restarting the computer, if the consistently unsuccessful check your boot media for errors (OR) prepare the boot media once more.

After Successful Boot via Storage Media:
First clear & Prepare the eMMC for tar then tar the Debian image:

mkfs.ext4 /dev/mmcblk0p1
mount /dev/mmcblk0p1 mount
	(umount /dev/mmcblk0p1
	mount /dev/mmcblk0p1 mount) //this may reduce the chance of failure when using tar
	cd mount
	tar -xJf ../ts7800v2-deb_stretch-latest.tar.xz -C . --numeric-owner
	cd
	umount /dev/mmcblk0p1 //this must be done to save the changes to the eMMC
	sync

*a successful tar will return no errors and return to console.
