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

			
				Opens the /dev/i2c-0 file and initializes control of the accelerometer
accelerometer_read	function	File descriptor, char ptr, data address, length of read	Data array	Asks the accelerometer for values at the passed address
accelerometer_write	function	File descriptor, char ptr, data register, length of read	void	Sends values to the accelerometer to be entered into the designated register
accelerometer_reset	function	File descriptor	void	Resets the accelerometer
getAcceleration	function	File descriptor	acceleration	Gets the acceleration when the accelerometer is in default mode
accelerometerSetNormalRead	function	File descriptor	void	Sets the accelerometer to normal read mode
getFastAcceration	function	File descriptor	acceleration	Gets the acceleration when the accelerometer is in fast read mode
accelerometerSetFastRead	function	File descriptor	void	Set the accelerometer to fast read mode
accelerometerCheckInterrupt	function	File descriptor	boolean	Checks the accelerometer to see if the acceleration has exceeded a set value
accelerometerSetInterrupt	function	File descriptor,
acceleration	void	Sets accelerometer to set a flag if an acceleration value is reached

