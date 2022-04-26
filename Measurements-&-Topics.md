# Current Measurements #

## Raw Measurements ##

#### GPS ####
Velocity: GPS $GPRMC 7

Course: GPS $GPRMC 8

#### IMU ####
Longitudinal Acceleration `Acc.x()`
- Topic: /Acc_X  

Lateral Acceleration `Acc.y()`
- Topic: /Acc_Y

Roll Velocity 'gyro.x()'
- Topic: /Gyro_X

Pitch Velocity 'gyro.y()'
- Topic: /Gyro_Y

Yaw Velocity 'gyro.z()'
- Topic: /Gyro_Z

Roll Angle 'euler.x()'
- Topic: /Euler_X

Pitch Angle 'euler.y()'
- Topic: /Euler_Y

Yaw Angle 'euler.z()'
- Topic: /Euler_Z

Heading '-event.orientation.x'
- Topic: /Heading

#### String Pots ####
Steering-Wheel Angle

## Derived Measurements ##

Longitudinal Velocity
Velocity: GPS `$GPRMC` 7
Course: GPS `$GPRMC` 8
Heading: IMU `-event.orientation.x`

Lateral Velocity
Velocity: GPS `$GPRMC` 7
Course: GPS `$GPRMC` 8
Heading: IMU `-event.orientation.x`

## SORT ##
Rear Steer Angle
Front Steer Angle
Time of Brake Pedal Actuation
Brake Pedal actuation Force
Longitudinal Distance
