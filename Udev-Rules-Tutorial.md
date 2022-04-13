# Udev Rules Tutorial #
FASDAQ will acquire data from multiple sensors of the same type. For example, one string pot sensor is used to measure the steering wheel position, and another string pot sensor is used to measure the position of a single wheel on the vehicle. FASDAQ needs a way to determine what sensor is performing what measurements. This tutorial will show you how to assign a unique name to each sensor.

This is done using Udev rules. 

Udev rules are located in two places:
- /usr/lib/udev/rules.d
- /etc/udev/rules.d

The /user/lib/udev/rules.d directory is used for system-installed rules. The /etc/udev/rules.d directory is for custom-made rules. Therefore, our Udev rules will be created within /etc/udev/rules.d.

First, navigate to the customs rules directory:
```
$ cd /etc/udev/rules.d
```
Check what rules are already within the directory:
```
$ ls
```
If not available, create a rules file named: 99-local.rules
```

```
Open the rules file:
```
$ sudo nano /etc/udev/rules.d/99-local.rules
```

LIDAR: 
```
$ udevadm info --attribute-walk --path=/sys/bus/usb-serial/devices/ttyUSB0
```
Output:

```
$ sudo nano /etc/udev/rules.d/99-local.rules
```
Arduino (IMU): 
```
$ udevadm info --attribute-walk --path=/sys/bus/usb-serial/devices/ttyACM0
```
Output:

```
$ sudo nano /etc/udev/rules.d/99-local.rules
```
Additional Documentation:
- Professor Brown
  - https://github.com/Alexanderallenbrown/MotionBase/wiki/Scratch-Page
- http://www.joakimlinde.se/microcontrollers/arduino/avr/udev.php
