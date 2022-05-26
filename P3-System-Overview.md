## System and Software Overview
The system runs all of the software/code on a PC laptop

### 1.  IRCSP  (_USB x2_)
`COM15` - _camera1_

`COM16` - _camera2_

The IRCSP is designed to be commanded and controlled over two USB ports, connected directly to a laptop computer. The IRCSP reads and saves 10 frames per camera and 2 temperatures of the FLIR Boson camera FPA into an h5 file. This control is executed by calling the `P3_image_capture.py` script, which is executed in the `P3_main.py` every 30 seconds.
***

### 2.  BME_280  (_USB) x2 
`COM18` - _Arduino_

The laptop computer also interfaces with an Arduino via USB running two [Adafruit BME280](https://www.adafruit.com/product/2652) Temperature Humidity Pressure Sensors. One sensor will be placed in ambient and one in the IRCSP enclosure. The sensor outputs pressure (mbar), relative humidity (%), and temperature (C). This control can be executed by calling `P3_readsensors.py`, which is executed in `P3_main.py`.