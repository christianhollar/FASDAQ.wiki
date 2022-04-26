# Current Measurements #

## Raw Measurements ##

### GPS ###
**Format:  
<NAME_OF_MEASUREMENT: $NMEA_SENTENCE INDEX>**

Velocity: $GPRMC 7

Course: $GPRMC 8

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
