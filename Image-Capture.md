The software block diagram below depicts the Image Capture executable program/file and describes its purpose & relational properties with the data storage component inside the Data Management subsystem. The Data Management post-flight processing is also represented in the software block diagram as it parses the GPS NMEA text file and appends the additional data into the same HDF5 files produced by the Image Capture executable program/file.


## Main()
**Function**
> _Summary_
>Prints a list of all the file names in the Current Working Directory (CWD). Creates the HDF5 file name with count control variable. Function will increment filename, if file name already exists in CWD and create a new file with next available name.

>_Input_
>* N/A

>_Output_
>* N/A

## take_image()
**Function**
> _Summary_
>Configures the FLIR Boson cameras using the Software Development Kit API’s function calls. Creates variables for Focal Plane Array temperatures, Images and stores them in an HDF5 file.

>_Input_
>* N/A

>_Output_
>* N/A


![](https://github.com/Polarization-Lab/IRSCP-Payload/blob/master/wiki_images/imagecaptureflowchart.png)

![](https://github.com/Polarization-Lab/IRSCP-Payload/blob/master/wiki_images/softwareblockdiagram.png)