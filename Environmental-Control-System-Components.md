![](https://github.com/Polarization-Lab/IRSCP-Payload/blob/master/wiki_images/ECScomponents.png)

## TECTTL
> _Purpose_
>Handles communication and configuration of PID controller

>_Input_
>* File descriptor, Temperature setpoint, PID parameters 

>_Output_
>* TTL of setpoint and PID values, RTD temperature



## TEC Controller
> _Purpose_
>Manages the output of the TEC according to the temperature trend of the RTD

>_Input_
>* TTL of setpoint and PID values, RTD voltage

>_Output_
>* PWM, RTD temperature


## TEC
> _Purpose_
>Moves heat using Peltier effect. Efficiency is determined by temperature difference

>_Input_
>* Voltage, Temperature Difference

>_Output_
>* Heat transfer


