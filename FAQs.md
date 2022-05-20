# Frequently Asked Questions

## Linux Basics
Q:  How do I list the connected USB devices? <br>
A : `root@ts7800:root# lsusb`  <br>
This will also tell you the /dev address of your devices
<br>

Q:  How do I list the connected USB and storage devices with more information? <br>
A : `root@ts7800:root# sudo fdisk -l`  <br>
<br>


## Thermistor and ADC

1. How do you read data from different ADC ports?
>Information about the SiLabs ADC functionality as well as bash examples can be found on the TS website [here](https://docs.embeddedts.com/TS-7800-V2#ADC_Sampling). <br>
>When connected to the SBC using Putty or screen, this information can be accessed with the command <br>
`root@ts7800:root# ts7800ctl -S 0,1` <br>
This returns <br>
`[Hex counter, Channel]=Value` <br>
You can find the source code for the TS utilities [here](https://github.com/embeddedTS/ts7800v2-utils)

## File I/O
1. How do you upload code to the SBC?
> See the wiki page on communicating with the SBC [here](https://github.com/Polarization-Lab/IRCSP-Payload/wiki/Communicating-with-the-TS-7800V2). If you want to upload code via putty (or screen) you need to put it on a USB stick, insert that into the SBC, and then copy it over via the command line. SSH is much easier for copying over files and be configured following the instructions in the TS user manual [here](https://docs.embeddedts.com/TS-7800-V2#Debian_Setting_Up_SSH).

2. Where do the child Python processes write data? 
>For the Summer 2021 flight, both the BMEs and Boson FPA temperatures were taken using child python processes `take_image.py` and `read_therm.py` saved the current values as .txt files on the SDC card. These were subsequently read into allocated memory in [main.exe](https://github.com/Polarization-Lab/IRCSP-Payload/blob/2d35a6e573660c1bec2ad3fc09197b459f1d4123/IRCSP-Payload/main.cpp#L97-L98) using functions defined in [IRCSP.cpp](https://github.com/Polarization-Lab/IRCSP-Payload/blob/2d35a6e573660c1bec2ad3fc09197b459f1d4123/IRCSP-Payload/IRCSP.cpp#L31-L43)<br>

    //camera temperatures from .txt file
    std::fstream myfile1("/mnt/sdcard/image_data/temp1.txt", std::ios_base::in);
    myfile1 >> cam1_t;
    std::fstream myfile2("/mnt/sdcard/image_data/temp2.txt", std::ios_base::in);
    myfile2 >> cam2_t;
    
    //BME280 readings from .txt file
    std::fstream myfile3("/mnt/sdcard/image_data/hum.txt", std::ios_base::in);
    myfile3 >> humidity;
    std::fstream myfile4("/mnt/sdcard/image_data/temp.txt", std::ios_base::in);
    myfile4 >> t_ircsp;
    std::fstream myfile5("/mnt/sdcard/image_data/pres.txt", std::ios_base::in);
    myfile5 >> pressure;

> This enables the BME and FPA temperature data to be logged in the same telemetry.csv file as the on chip telemetry data. When BME and Boson operation are handled inside the main function this method will not be nessesary.