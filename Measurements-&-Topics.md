# Current Measurements #

The purpose of this page is to show everything that is measured by the FASDAQ subsystem. This page does not show everything that can be measured by one of the utilized sensors but rather only the things that FASDAQ has chosen to acquire. Additionally, this page should serve as a topic reference.

## Topics ##

As is covered in other sections of the wiki, FASDAQ publishes acquired data to a ros topic. This both organizes the measurements within the software/hardware and allows them to be referenced in other places. To better illustrate their function within the FASDAQ subsystem, here is an example: The team wants to calculate the lateral velocity in live time. Lateral velocity requires measurements like the vehicle velocity, from the GPS, and the heading angle, from the Absolute Orientation Sensor, to name a few. For each sensor, one node is responsible for moving all of the sensor measurements to individual topics. So the Absolute Orientation node publishes the heading angle to the "/Heading" topic, and the GPS node publishes the vehicle velocity to the "Velocity" topic. Another node is designated to subscribe, or receive, the data published to these two topics and any other relevant ones, calculate the lateral velocity, and then publish it to a new topic called something like "/Lateral_Velocity". This avoids having to have all measurements in being sorted in the same node file.

Probably most importantly, the team may want to see a certain measurement plotted in live time. By launching the rqt_gui, any topic can be graphed in live time. 

This page has been split into two types of measurements: Raw & Derived. Raw measurements come directly from the sensor. Derived measurements are measurements derived from measurements from multiple sensors, rather than a single sensor. For example, lateral velocity requires measurements from the Absolute Orientation Sensor and GPS Sensor in order to be calculated.

[ROS Topic Documentation](http://wiki.ros.org/Topics)

## Raw Measurements ##

### GPS ###
**Format:  
* <NAME_OF_MEASUREMENT: $NMEA_SENTENCE INDEX>**

* Velocity: $GPRMC 7

* Course: $GPRMC 8

### IMU ###
**Format:** 
* <NAME_OF_MEASUREMENT> `<CODE_SNIPPET>`
  * Topic: <TOPIC_NAME>

* Longitudinal Acceleration `Acc.x()`
  * Topic: /Acc_X  

* Lateral Acceleration `Acc.y()`
  * Topic: /Acc_Y

* Roll Velocity `gyro.x()`
  * Topic: /Gyro_X

* Pitch Velocity `gyro.y()`
  * Topic: /Gyro_Y

* Yaw Velocity `gyro.z()`
  * Topic: /Gyro_Z

* Roll Angle `euler.x()`
  * Topic: /Euler_X

* Pitch Angle `euler.y()`
  * Topic: /Euler_Y

* Yaw Angle `euler.z()`
  * Topic: /Euler_Z

* Heading `-event.orientation.x`
  * Topic: /Heading

### String Pots ###
* Steering-Wheel Angle

## Derived Measurements ##

Longitudinal Velocity
1. Velocity: GPS `$GPRMC` 7
2. Course: GPS `$GPRMC` 8
3. Heading: IMU `-event.orientation.x`

Lateral Velocity
1. Velocity: GPS `$GPRMC` 7
2. Course: GPS `$GPRMC` 8
3. Heading: IMU `-event.orientation.x`

## SORT ##
Rear Steer Angle
Front Steer Angle
Time of Brake Pedal Actuation
Brake Pedal actuation Force
Longitudinal Distance
