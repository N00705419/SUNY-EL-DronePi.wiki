# Raspberry Pi Documentation
## 1. Camera setup [Frederico]

* Camera connection
* Configuration 
  + `sudo raspi-config`
  + Otpion 5 - Camera enable
* The test camera command: `raspistill -o image.jpg` worked with no issues

#### Ref:
* http://www.raspberrypi.org/documentation/usage/camera/raspicam/raspistill.md

## 2. GPS setup [Nateena]
* Camera Connection
* Configuration
    + connect Vin on GPS module to 3.3V or (5V) on the PI header. Connect both GND
    + connect TX on the GPS to the RDX on Pi header.
    + connect RX on the GPS to the TXD on PI header.

####Ref:
*https://learn.adafruit.com/adafruit-ultimate-gps-on-the-raspberry-pi/using-uart-instead-of-usb
