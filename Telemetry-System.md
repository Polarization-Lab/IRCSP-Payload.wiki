The block diagram below depicts the Telemetry System source code files and describes its purpose & relational properties with the components inside the Telemetry System along with its relation to Physical Components of the TS7800v2, the Image Capture Subsystem and the Data Management System. 

![](https://github.com/Polarization-Lab/IRSCP-Payload/blob/master/wiki_images/telemetry.png)

The Telemetry System consists of the following components: 

## Boot Handler
> _Purpose:_
> Starts important components

>_Input_
> * Root

>_Output_
>* System Calls

## Finite State Machine
> _Purpose:_
> Gathers, parses, and executes on telemetry. Passes values  

>_Input_
> * Temperatures, GPS, Acceleration Data

>_Output_
>* PID coefficients, R/W commands, Motor commands, GPS, Software commands


## ADC
> _Purpose:_
> Handles i2c with SiLabs Chip
>_Input_
> * ADC chip commands

>_Output_
>* Commands over i2c, data

## SiLabs Chip
> _Purpose:_
> Turns analog voltage into digital out

>_Input_
> * Commands over i2c, analog voltage of thermistors

>_Output_
>* Thermistor data over I2C

## Accelerometer.H
> _Purpose:_
> Handles i2c with Freescale Chip

>_Input_
> * Accelerometer Commands

>_Output_
>* Commands over i2c, data


## Freescale Chip
> _Purpose:_
> Measures acceleration

>_Input_
> * Commands over i2c

>_Output_
>* Acceleration data over I2C

## /dev/tttsn
> _Purpose:_
> Handles device files associated with the FPGA

>_Input_
> * File read/write commands, strings

>_Output_
>* Strings, RS232, TTL

## FPGA
> _Purpose:_
> Handles turning data registers into signals and vice versa

>_Input_
> * Strings, RS232, TTL

>_Output_
>* Strings, RS232, TTL

## Balloon Decoder
> _Purpose:_
> Decodes NMEA messages into GPS data

>_Input_
> * NMEA string

>_Output_
>* GPS values










