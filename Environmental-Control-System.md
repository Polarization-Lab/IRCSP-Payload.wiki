The TECTTL C++ class handles communicating with the TEC controller using TTL. The class is written in C++ and stores the file descriptor, the PID coefficients, the max and min temperatures. The class handles combining all the TEC parameters into a character array that is then sent to the TEC controller, and handles requesting readouts from the controller and parsing the character array into its component values.


## TECTTL
**Function**
> _Summary_
>Stores TEC controller parameters and sends them to controller


>_Input_
>* File descriptor, TEC controller parameters

>_Output_
>* TTL to the TEC controller

## SendParam
**Function**
> _Summary_
>Formats TEC parameters into a string to send to the controller

>_Input_
>* void

>_Output_
>* String TTL to TEC controller

## SingleByteCommand
**Function**
> _Summary_
>Sends single byte command

>_Input_
>* void

>_Output_
>* char


## getPrintOut
**Function**
> _Summary_
>Receives and Stores TEC controller readout

>_Input_
>* String pointer

>_Output_
>* String

## setParams
**Function**
> _Summary_
>Sets all tec params at once

>_Input_
>* TEC parameters

>_Output_
>* void

## initTTLDIO
**Function**
> _Summary_
>Opens the /dev/ttts6 file for TTL communication 

>_Input_
>* void

>_Output_
>* File descriptor






