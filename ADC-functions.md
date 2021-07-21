The ADC component is a header file written in c++ that handles the i2c communication between the SBC and the SiLabs chip. The ADC imports the i2c-dev.h file developed by technologic systems for the sbc and implements helper methods for executing specific commands to and reading specific values from the accelerometer. 

## ADCProcess
**header**
> _Summary:_
> Header file that has methods to communicate with ADC chip

>_Input_
> * none

>_Output_
>* none

## ADC_init
**function**
> _Summary:_
> Opens the /dev/i2c-0 file and initializes control of the ADC chip

>_Input_
> * void

>_Output_
>* file descriptor

## ADC_read
**function**
> _Summary:_
> Asks the ADC chip for values at the passed address

>_Input_
> * File descriptor, char ptr, data address, length of read

>_Output_
>* Data array

## ADC_write
**function**
> _Summary:_
> Sends values to the ADC chip to be entered into the designated register

>_Input_
> * File descriptor, char ptr, data register, length of read

>_Output_
>* void

## getADC
**function**
> _Summary:_
> Gets the digital out when the ADC chip is in default mode

>_Input_
> * File descriptor

>_Output_
>* Acceleration

