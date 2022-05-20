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

