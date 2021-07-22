Storage is located on the single board computer as a non-volatile storage medium. The Image Capture executable program/file is responsible for creating and storing a HDF5 file each time the executable program/file is launched by the Control System which creates a “measurement”. The initial HDF5 file created by the Image Capture executable program/file will contain image & focal plane array temperature data from the FLIR Boson cameras in combination with the operating system time.


The total file size of one measurement is approximately 0.3320 Megabytes. The current file creation rate is estimated to be 1 HDF5 file per minute. The Image Capture executable program/file is expected to produce data for 32 hours of flight. At the current rate of file creation frequency multiplied by the max length of flight time, the non-volatile storage medium shall have greater than or equal to 0.6374 Gigabytes storage capacity to save at least 32 hours of flight data.

The table below represents an analysis performed to calculate the total amount of data storage capacity required for 32 hours of flight data produced from the Image Capture executable program/file. The table below does not factor the additional GPS NMEA data as it is appended to the HDF5 files during post-processing by the sponsor. The non-volatile storage medium shall be removed from the single board computer by the sponsor for further analysis.

![](https://github.com/Polarization-Lab/IRSCP-Payload/blob/master/wiki_images/Screen%20Shot%202021-07-20%20at%204.20.20%20PM.png)

