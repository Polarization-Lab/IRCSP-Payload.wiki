The accelerometer component is a header file written in c++ that handles the i2c communication between the SBC and the Freescale chip. The accelerometer imports the i2c-dev.h file developed by technologic systems for the sbc and implements helper methods for executing specific commands to and reading specific values from the accelerometer

## AccelerometerProcess
**Header**
> _Summary_
>Header file that has methods to communicate with accelerometer 

>_Input_
>* none

>_Output_
>* none

## accelerometer_init
**function**
> _Summary_
>Opens the /dev/i2c-0 file and initializes control of the accelerometer

>_Input_
>* void

>_Output_
>* File descriptor

## accelerometer_read
**function**
> _Summary_
>Asks the accelerometer for values at the passed address

>_Input_
>* File descriptor, char ptr, data address, length of read

>_Output_
>* Data array

## accelerometer_write
**function**
> _Summary_
>Sends values to the accelerometer to be entered into the designated register

>_Input_
>* File descriptor, char ptr, data register, length of read

>_Output_
>* void

## accelerometer_reset
**function**
> _Summary_
>Resets the accelerometer

>_Input_
>* File descriptor

>_Output_
>* void

## getAcceleration
**function**
> _Summary_
>Gets the acceleration when the accelerometer is in default mode

>_Input_
>* File descriptor

>_Output_
>* acceleration

## accelerometerSetNormalRead
**function**
> _Summary_
>Sets the accelerometer to normal read mode

>_Input_
>* File descriptor

>_Output_
>* void

## getFastAcceleration
**function**
> _Summary_
>Gets the acceleration when the accelerometer is in fast read mode

>_Input_
>* File descriptor

>_Output_
>* acceleration

## getFastAcceleration
**function**
> _Summary_
>Gets the acceleration when the accelerometer is in fast read mode

>_Input_
>* File descriptor

>_Output_
>* acceleration

## accelerometerSetFastRead
**function**
> _Summary_
>Gets the acceleration when the accelerometer is in fast read mode

>_Input_
>* File descriptor

>_Output_
>* void

## accelerometerCheckInterrupt
**function**
> _Summary_
>Checks the accelerometer to see if the acceleration has exceeded a set value

>_Input_
>* File descriptor

>_Output_
>* boolean

## accelerometerSetInterrupt
**function**
> _Summary_
>Sets accelerometer to set a flag if an acceleration value is reached

>_Input_
>* File descriptor, acceleration

>_Output_
>* void




