# Frequently Asked Questions

## BME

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