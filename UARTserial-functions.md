This short c++ file organizes the functions for opening devices files associated with the FPGA. Due to the nature of FPGA this header function is relatively short. These files are controlled using fctl.h (file control).

## UARTserial
**Header**
> _Summary_
>Header file that has helper methods to open and manage /dev/tttsn files

>_Input_
>* none

>_Output_
>* none

## initTTLDIO
**Function**
> _Summary_
>Opens the /dev/ttts6 file for TTL on the DIO header and returns the file descriptor.

>_Input_
>* Void

>_Output_
>* File descriptor


## initRS232COM2
**Function**
> _Summary_
>Opens the /dev/ttyS1 file for RS232 on the COM2 header and returns the file descriptor. 

>_Input_
>* Void

>_Output_
>* File descriptor


