The finite state machine is the algorithm that controls the IRCSP enclosure automata. Its purpose is to analyze the telemetry incoming to the IRCSP and execute commands based on the results. The Finite State Machine progresses through several states, after the SBC is booted the FSM is started and runs initialization operations. Once the Boot sequence has finished executing the FSM enters the preflight state, in which the EU monitors the GPS stream, the Accelerometer, and the Time elapsed since boot. The EU then synchronizes its time with the GPS Time. Once the rate of ascent, derived from the GPS stream, is greater than 100ft/min or if the accelerometer has detected an acceleration of greater than 1.25g or if the elapsed time since boot is greater than 4hr then the FSM enters the Takeoff state. In the takeoff state the EU enables the Data Management System and the Environmental Management System which in turn activates the IRCSP and the TEC controller. Once the Balloon reaches cruising altitude the EU should have reached a steady state for the next several hours and only need to monitor the Accelerometer, and IRCSP temperature. Once the Balloon enters free fall, the EU will close all open files and shut off. The EU also monitors the IRCSP to ensure that it does not fall below -40C, if it does the EU will rapidly heat the IRCSP. 

## Boot
**state**
> _Summary:_
> Opens and establishes connection with the various interfaces.

>_Input_
> * Void

>_Output_
>* File descriptors
>* Timestamp

## Preflight
**state**
> _Summary:_
> Sets the OS time to be inline with the GPS time
> Monitors the altitude, acceleration, and elapsed time

>_Input_
> * Boot Finished 

>_Output_
> * OS time

## Takeoff
**state**
> _Summary:_
> Causes the Data Management System to start recording. Sends the TEC controller its initial parameters and turns the controller on.

>_Input_
> * Altitude rate of change > 100ft/min
>* Acceleration flag raised
>* Elapsed time > 4hr

>_Output_
>* Data management, PID parameters


## Cruising
**state**
> _Summary:_
> Monitors telemetry for emergency handling

>_Input_
> * Altitude rate of change < 100ft/min

>_Output_
>* Data management, PID parameters

## Falling
**state**
> _Summary:_
> Close all, shut down SBC

>_Input_
> * Free fall acceleration flag
>* Elapsed time > 36hr

>_Output_
>* System Control Signals


## SBC Temperature Warning
**state**
> _Summary:_
> Logs Temperature warning with Data Management, Closes open files to minimize chance of corruption. 

>_Input_
> * SBC Temp< 40

>_Output_
>* Temp warning








| Name|	Type|	Input|	Output|	Description  |
| ------------- | ------------- |------------- |------------- |------------- |
Boot|	State|	void	|File descriptors, timestamp|	Opens and establishes connection with the various interfaces|
Preflight|	State	|Boot finished	|OS time|	Sets the OS time to be inline with the GPS time, then monitors the altitude, acceleration, and elapsed time|
Takeoff	|State	|Altitude rate of change > 100ft/min , acceleration flag raised ,elapsed time > 4hr|	Data management, PID parameters|	Causes the Data Management System to start recording. Sends the TEC controller its initial parameters and turns the controller on.
Cruising|	State|	Altitude rate of change < 100ft/min|		|Monitors telemetry for emergency handling|
Falling|	State|	Free fall acceleration flag , elapsed time > 36hr|	void|	Close all, shut down SBC|
IRCSP Temp Warning|	State	|IRCSP Temp <40	|PID parameters|	Sets the TEC controller to rapidly heat the IRCSP|
SBC Temp Warning|	State|	SBC Temp< 38	|Temp warning|	Logs Temperature warning with Data Management, Closes open files to minimize chance of corruption. 
