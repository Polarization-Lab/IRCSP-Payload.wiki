## System and Software Overview
The system runs all of the software/code on a PC laptop. Both python functions are executed in the `P3_main.py` script every 30 seconds. The FLIR boson camera data is saved into h5 file and the sensor data is saved as a list which is appended to a csv file in the same folder. The FPA temperatures, a timestamp, and a measurement number is also appended to this list

### 1.  IRCSP  (_USB x2_)
`COM5` - _camera1_

`COM6` - _camera2_

The IRCSP is designed to be commanded and controlled over two USB ports, connected directly to a laptop computer. The IRCSP reads out 10 frames per camera and 2 temperatures of the FLIR Boson camera FPA. This control is executed by calling the `P3_image_capture.py` function.
***

### 2.  BME_280 x2
`COM18` - _Arduino_ (_USB) 

The laptop computer also interfaces with an Arduino via USB running two [Adafruit BME280](https://www.adafruit.com/product/2652) Temperature Humidity Pressure Sensors. One sensor will be placed in ambient and one in the IRCSP enclosure. The sensor outputs pressure (mbar), relative humidity (%), and temperature (C). This control can be executed by calling `P3_readsensors.py` function.