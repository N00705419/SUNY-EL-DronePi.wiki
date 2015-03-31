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
* GPS Connection using UART.The way I implement it was using the UART instead of a USB to TTL adapter cable because I had already used both of my USB ports.
* Wiring
    + connect Vin on GPS module to 3.3V or (5V) on the PI header. Connect both GND
    + connect TX on the GPS to the RDX on Pi header.
    + connect RX on the GPS to the TXD on PI header.
* Configuration
    + sudo nano /boot/cmdline.txt
        + replace the file with:
            + dwc_otg.lpm_enable=0 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline rootwait
    + sudo nano /etc/inittab
        + At the bottom of this file comment the following line with the number sign(#):
            + T0:23:respawn:/sbin/getty -L ttyAMA0 115200 vt100
    + reboot your pi
    + Restart the gpsd and make it use the UART instead of the USB with the following code:
        + sudo killall gpsd
        + sudo gpsd /dev/ttyAMA0 -F /var/run/gpsd.sock
    + To test the GPS module, write the following code
        + cgps -s

* The GPS module could not find a signal. This may due to the fact that the module was indoor.  

####Ref:
* https://learn.adafruit.com/adafruit-ultimate-gps-on-the-raspberry-pi/using-uart-instead-of-usb

## 3. Camera Program [Frederico]

* file https://github.com/N00705419/SUNY-EL-DronePi/blob/master/code/camera.py

* When instantiated, the class creates an img/ directory, if it deos not exist.
* Method takePicture receives a string with all the camera options available at http://www.raspberrypi.org/documentation/raspbian/applications/camera.md , takes a picture and logs to the log.txt file

####Ref:
* http://www.raspberrypi.org/documentation/raspbian/applications/camera.md

## 4. GPS Program [Chris,Eric,Nateena]

####Ref:
* http://www.danmandle.com/blog/getting-gpsd-to-work-with-python/

## 5. Main Program [Frederico, Chris]

* file https://github.com/N00705419/SUNY-EL-DronePi/blob/master/code/main.py

* Methods:
    - triggerCamera: receives a dictionary with gps data with format
        gpsData {
            'latitude',
            'longitude',
            'altitude'
        }
        and add that information to the set of options to be sended to the cameraa program.
    - formatGpsData: Receives the latitude, longitude and altitude with the original format from gps reading and converts to the camera options required format required format sample: latitude or longitude: '-33/1,66/1,451/100' Altitude: 71.2/10
* this program keeps reading the information from the gps and when it one of the coordinates + a margin of tolerance is reached, it triggers the method triggerCamera.
