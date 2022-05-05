This system has been adapted from the 2021 balloon flight and this repository contains the code required for payload operation. The system runs all of the software/code on a Single Board Computer (Ts7800v2-DWMI3) with Linux/Debian9-Stretch in a controlled & regulated environment. The SBC controls and saves data returned from 4 major sources

### 1.  IRCSP  (_USB x2_)
`/dev/ttyACM0` - _camera1_

`/dev/ttyACM1` - _camera2_

The IRCSP is designed to be commanded and controlled over two USB ports in master-slave mode. The IRCSP takes thermal images and outputs the luminosity read by the FLIR Boson camera and the temperature of the FLIR Boson camera. The output bitstream by the IRCSP is then reduced to a lower resolution and then the image & temperature data is stored into an HDF5 file along with metadata. This control is executed by calling the `image_capture.py` script. 

### 2. FLIR Boson 640  (_USB x1_)
`/dev/ttyACM2` - _camera3_

A third non-polarimetric boson camera was added to have record of the brightness temperatures of the targets. This will reduce uncertainty in the type of cloud cover the IRCSP is observing. This control is executed by calling the `image_capture.py` script, which was updated from 2021 flight to include the third camera capture.

### 2.  BME_280  (_USB x3_)
`/dev/ttyACM3` - _Arduino/BME_280_
`/dev/ttyACM4` - _Arduino/BME_280_
`/dev/ttyACM5` - _Arduino/BME_280_

The SBC serial interfaces with an Arduino running three [Adafruit BME280](https://www.adafruit.com/product/2652) Temperature Humidity Pressure Sensors. The sensors will be placed in ambient, in the IRCSP enclosure, and in the computer enclosure. The sensor outputs pressure (hPa), relative humidity (%), and temperature (C). The three sensors will be connected in series and operating on a master-slave mode, with he master sensor connected to the Arduino.  

### 3.  ADC Thermistor  (_i2c_)
`/dev/i2c-0` - _ADC channel 0_

The TS-7800-V2 provides an analog to digital capture function through the on-board SiLabs microcontroller. The microcontroller has five 10 bit 0-5V analog inputs. This microcontroller is connected over I2C to the ARM CPU and provides approximately 7sps. The analog input channels are brought out to the A/D header (see A/D Header below for pin-outs). A voltage divider is used on each input to divide the input voltage by two; therefore, the maximum input voltage at the header should not exceed 6.6V. The ADC thermistor will be placed on the lens to monitor temperature and control the lens heater. This is to prevent condensation on the lens.

