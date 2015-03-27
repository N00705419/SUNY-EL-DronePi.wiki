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



####Ref:
* http://www.raspberrypi.org/documentation/raspbian/applications/camera.md