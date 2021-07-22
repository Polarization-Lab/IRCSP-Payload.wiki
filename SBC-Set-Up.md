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