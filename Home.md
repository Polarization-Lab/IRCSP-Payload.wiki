Welcome to the IRSCP-Payload wiki!

A compact long-wave infrared (LWIR) channeled spectropolarimeter (IRCSP) was developed for integration into the NASA Earth Science Technology Office (ESTO) funded Submm-Wave and LWIR Polarimeters (SWIRP) project to measure the microphysical properties of cloud ice. The IRCSP will not only measure H-V variance but will produce the first full linear Stokes measurements of upper-tropospheric cirrus clouds in the LWIR. An IRCSP approach was chosen to achieve full linear Stokes measurements in a compact housing without the need for moving components. Less than 10 cm in length, this prototype demonstrates that a LWIR channeled polarimeter concept is feasible to meet CubeSat form factor requirements. 

This system has been adapted for deployment on a high-altitude balloon, and this repository contains the code required for payload operation. A Single Board Computer (Ts7800v2-DWMI3) with Linux-Debian is utilized for environmental control and data acquisition and storage.

## System Overview
The system runs all of the software/code on the Single Board Computer (Ts7800v2-DWMI3) in a controlled & regulated environment. The Telemetry System is the most relevant as it directly controls the functionality, active and inactive states of the other subsystems. The Image Capture process will be continuously looping during flight in order to create an HDF5 file that contains image & temperature data in combination with the operating system time. The Data Management subsystem is responsible for ensuring the proper handling of data in non-volatile storage and the post-processing/parsing of the NMEA GPS text file which will be used to append additional data into the same HDF5 files produced by the Image Capture process. The Environmental subsystem is responsible for sending the Thermoelectric Coolercontroller (TEC) its initial parameters in order to activate the regulation of the internal environment temperature.

## Inputs and Outputs
The Instrument enclosure has to manage several different inputs and outputs and needs dedicated design decisions to manage the I/O. For External Interface connections see the Interface Control Package. 	

### IRCSP
The IRCSP is designed to be commanded and controlled over two USB ports in master-slave mode. The IRCSP takes thermal images and outputs the luminosity read by the FLIR Boson camera and the temperature of the FLIR Boson camera. The output bitstream by the IRCSP is then reduced to a lower resolution and then the image & temperature data is stored into an HDF5 file along with metadata.

### GPS Telemetry
The Consolidated Instrument Package (CIP) of the balloon gondola outputs GPS data in NMEA format to the SBC. The NMEA format is then decoded and processed by the Data Management System and the Telemetry System. The GPS data will be appended post-flight to its corresponding HDF5 file by the Data Management System for further analysis by the sponsor. 

### Environmental Regulation
The temperature of the IRCSP is managed by a thermoelectric cooler (TEC). The thermoelectric controller is powered and managed by a PID controller which attenuates its PWM based on the temperature of the controller's resistance thermistor. The purpose of the TEC is to move the cost of calculating the appropriate PWM from the SBC to the TEC controller. The TEC controller in turn is controlled by the SBC using TTL. 

## Software Overview 
There are 4 major subdirectories in the IRCSP repository. Two are c++ compilable libraries that dictate the IRCSP flight program and 2 directories that contain python scripts.

1. **IRCSP-Payload** - this contains the flight verified control software for the IRCSP
2. **SeniorDesignApp** - legacy code from the 2020 senior capstone team
3. **ImageCapture** - python scripts and modules for control of the FLIR bosons
4. **DataManagement** - post processing scripts 
