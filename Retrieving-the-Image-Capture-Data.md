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