description


## Main()
**Function**
> _Summary_
>Prints current working directory files. Opens GPS NMEA text file and passes it to parse_nmea() function.

>_Input_
>* N/A

>_Output_
>* N/A

## os_timestamp()
**Function**
> _Summary_
>Appends GPS NMEA message variables to existing HDF5 files in the current working directory.

>_Input_
>* GPS NMEA text file

>_Output_
>* N/A


## os_timestamp()
**Function**
> _Summary_
>Helper function used to retrieve the Operating System timestamp from the HDF5 file stored in flight. The variable for the OS timestamp searches for “OS_time” in order for it to retrieve properly.

>_Input_
>* filename

>_Output_
>* String Literal

## increment_time()
**Function**
> _Summary_
>Helper function is designed to increment the OS Timestamp in the event that parse_nmea() function is unable to find an exact matching timestamp within the GPS_NMEA text file. It will increment by 1-minute until the next timestamp is found with a match.


>_Input_
>* os_time

>_Output_
>* String Literal

