The Balloon Decoder decodes the NMEA messages the balloon outputs over RS232 and extracts the GPS data and creates a GPSdata struct that the FSM uses to change states. The file then writes the Data to GPS.txt for post-flight processing. 


## GPSdata
**Struct**
> _Summary_
>Holds gps data for use in FSM

>_Input_
>* none

>_Output_
>* none

## decodeNMEA
**Function**
> _Summary_
>Decodes NMEA message, extracts GPS data, appends data to GPS.txt

>_Input_
>* NMEA string

>_Output_
>* GPS string, GPS variables


