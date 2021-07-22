### Data Interfaces:
GPS data received by a external DB9 using RS232 protocal with Tx on PIN 3 and GND on PIN 9
The External DB9 PIN 3 will connect to the COM2 Rx on PIN 2 and GND on Pin 5
COM2 will be tested by connecting COM2 PIN3 Tx using a resistor, to COM2 PIN2 Rx and sending example data

![](https://github.com/Polarization-Lab/IRSCP-Payload/blob/master/wiki_images/PIN.png)

The Single Board Computer (SBD) will Command and Control the IRSCP using USB 2.0
The SBC will communicate with the TEC controller’s Tx, Rx and GND using TTL over the SBC’s DIO header using pin 13 & 15 as Tx and Rx, 
Can be tested without the controller by connecting Rx to Tx using a resistor
SJ1 must be bridged to use TTL control 
Female to Female Connectors 
Motor will be controlled by the motor driver, ideally the motor is delivered connected to the driver
If the motor needs to be connected to the driver connect the motor power supply 
From the associated A+, A-, B+, B- ports on the driver to the A+, A-, B+, B- ports on the motor.
Connections depend on the driver and motor, most likely male to male
The motor driver will be connected to both the 12V supply to the TEC and the SBC
The driver has a Dir-,Step-,En- that all need to be connected to GND
Step+, Dir+, En+ will be connected to the to either the PC-104 array or the DIO pins, The schematic uses DIO 1,3,5 pins
Many drivers state that they use 5V logic, while the board outputs 3.3V logic however Transistor-Transistor logic designates a voltage difference of >2V as a 1 and <.8V as a 0. Consequently using Sourcing outputs to control the driver should work in both cases. 
Depending on the drive either Female to Male or Female to Female will be required

### Power Interfaces:
There is no standardized power cord the csbf center requires or recommends
We recommend a keyed locking power cord, to prevent loss of power and reverse-polarity
The power cord will be split to each different power conditioners 
One line to a 5V DC-DC converter that powers the SBC
One line to a 12V DC-DC converter that powers the Motor/Motor Driver and the TEC
One line to a 24V DC-DC converter that powers the Calibration target

### Interface Verification - Safe to Mate

Both the RS232 on the COM2 header and the TTL on the DIO header can be tested independently by connecting the Tx pin to the Rx pin and then sending messages to itself.
To test the Power requirements without the DC-DC converter an adjustable DC power supply can be used to input the rated power for each component.
The TEC controller and Motor controllers can then be tested by sending simple commands to the controllers from the sbc 
DC-DC converters can be verified by measuring the output with a voltmeter and insuring that the output is within specification tolerance 
ADC connection can be verified by measuring the voltage output by the voltage divider using a voltmeter and comparing the voltage to the voltage reported by the SBC




### Comprehensive diagram:
[Enclosure Schematic RevB.pdf](https://drive.google.com/file/d/1r44LqXHszI-xITWZe2i2VIIgIYAmvThm/view)