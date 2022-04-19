# FASDAQ: #
## Introduction ##

### Objectives and Purpose: ###

The FASDAQ subsystem is responsible for the high speed data acquisition necessary in improving the performance of the Lafayette College Formula Hybrid Vehicle. The purpose of this experiment is to demonstrate the value of this subsystem by simultaneously performing data acquisition alongside standardized vehicle dynamics evaluations.  

Currently, FASDAQ is compatible with IMU, GPS, Lidar, and String potentiometer (String Pot) sensors. Data will be acquired from these specific sensors during the evaluations. IMU sensors allow for the collection of acceleration data in a three dimensional coordinate system. GPS allows for the collection of additional acceleration data as well as longitude and latitude coordinates as the car moves around the track. Lidar is a sensor that allows for the measurement of ranges through a combination of laser and optical technology. String potentiometers are sensors that make use of potentiometers on a turning bearing with string tensioned on the bearing. As the string is pulled, the potentiometer records a voltage and can be converted into relevant units based on a calibration function. 

The evaluations have been designed in response to the three different dynamic events the vehicle will undergo included within The Formula Hybrid Competition. They are the Acceleration Event, Autocross Event, and Endurance Event. The Acceleration Event evaluates vehicle performance on their accelerating abilities from a standing start in a straight line. The Autocross Event evaluates vehicle performance on their maneuverability and handling qualities by testing the acceleration, braking, and cornering features into a single event. The Endurance Event assesses vehicle acceleration, speed, handling, and dynamics over a distance of approximately 44 kilometers. 

The experiment will include five separate industry standard passenger vehicle dynamics tests including Steady-State Cornering, Fishhook, Double Lane Change, Acceleration From Zero to Set Speed, and Stopping Distance at Straight-Line Braking with ABS. The dynamic tests have been developed in accordance with the International Organization for Standardization (ISO) Passenger Vehicle Standards, specifically 4138, 3888-1, & 21994, and the National Highway Traffic Safety Administration (NHTSA) Standard “Laboratory Test Procedure for Dynamic Rollover: The Fishhook Maneuver Test Procedure.” They are linked under the references section. Each of these experiments evaluate vehicle dynamics directly related to the dynamic events previously mentioned. Their individual values are further discussed in the experimental design section. 

The data collected will be compared to theoretical data generated from CarSim, a vehicle performance simulator software program. MATLAB also provides simulations specific to the chosen tests. 

### Equipment Required: ###

- GPS: BN-220 Dual GPS Glonass Module Navigation TTL Level 9600bps and GPS Passive Antenna for Arduino Raspberry Pi Pixhawk F3 CC3D Betaflight F4 Flight Control Geekstory
- Microcontroller: Teyleten Robot Pro Micro Atmega32U4 5V 16MHz Module Board Micro USB Pro Micro Development Board Microcontroller
- IMU: BNO-055
- Meerkat Mini PC
- Car

## Experimental Design(s): ##

### Formula Hybrid Events: ###

Formula Hybrid Events

For maximum speed tests, a speed of 76 miles per hour was chosen. According to the team straight line acceleration simulation, this is the maximum speed at which the current vehicle can operate.

Steady-State Cornering Test Design:
The Autocross event specifically evaluates vehicle cornering performance. The industry standard test for cornering, according to ISO 4138, is the Steady-State Cornering test in which the vehicle moves in a circle at a constant speed. This test will be critical in improving the cornering ability of future Formula Hybrid vehicles. However, this specific test demonstrates the ability for FASDAQ to acquire valuable data to help improve the cornering performance of the vehicle under inspection. 

Fishhook Test Design:
The Fishhook Test acts as a vehicle handling evaluation which is directly assessed by the Endurance event. There are numerous industry tests utilized when evaluating vehicle handling, and the team feels the Fishhook maneuver requires more handling than the events. Theoretically, the vehicle should be prepared for any handling test if it can perform the fishhook. 











Double Lane Change Test Design:









Section Values (m)
1
2
3
4
5
6
7
8
15
30
25
25
10
10
7.4
3.7


Again, the Endurance event requires similar movements to the Double Lane Change Test. The 2013 proposed endurance course is available to students. The FASDAQ subteam felt the double lane change is a similar maneuver to previous course propositions with one shown under the fishook design. The test has been designed in accordance with ISO 3888-1.
Acceleration 0-Top Speed Test Design:
The Acceleration event is essentially the same as the Acceleration 0 - Top Speed Test. As a result, future Formula Hybrid vehicles will want to conduct this test to evaluate performance. 
Stopping Distance at Straight-Line Braking with ABS Test Design:
The autocross event references braking as a factor under evaluation. The industry standard braking evaluation examination, according to ISO 21994, is this specific test.

## Procedure (Steps): ##

FASDAQ Assembly Procedure:
Video Demonstration Provided
Connect GPS and Accelerometer sensors with Arduino microcontrollers. 
Connect the microcontrollers with the Meerkat Mini PC through a USB port of choice.
Connect keyboard and mouse required for setup. 
Open terminal. 
roslaunch fasdaq NAME_OF_LAUNCH_FILE
Disconnect the keyboard and mouse.
Construct the FASDAQ enclosure and secure the meerkat mini PC within the enclosure according to the FASDAQ Enclosure Assembly Manual
Post the GPS and Accelerometers at the center of gravity of the vehicle being tested. 
Setup string pots to measure steering angle. 

Steady-State Cornering Test Procedure (Constant-Radius):
Car moving at 20 miles around a 40m radius circle. 
Begin data collection. 
Follow the desired circular path which has a radius of 40 m at the lowest possible speed.
Increase the level of the lateral acceleration until it is no longer possible to maintain the steady state conditions outlined in the anticipated results section. 
End data collection. 

Fishhook Test Procedure:
A minimum of two spotters should be watching the car for wheel lift.
Begin data collection.
Drive the vehicle in a straight line slightly greater than the desired entrance speed. 
Release throttle.
Initiate handwheel commands listed below when the vehicle is at the designated speed:

Given completion of the countersteer, maintain handwheel position for three seconds.
Hand wheel returned to zero position. 
End data collection. 
Repeat steps 1 - 8 with increasing start speeds of 5 mph increments. The NHTSA also has pre-specified increments. The NHTSA increments are of more value. The test is completed when the maximum speed has been reached or the driver or a spotter no longer believes the maneuver can be performed safely.

Double Lane Change Test Procedure:
Begin data collection. 
Section 1: Drive forward for a target final speed of 10 miles per hour within 15 meters. Maintain centered lane location. 
Section 2: Complete double lane change within section length of 30 meters at steady state speed of 10 miles per hour. 
Section 3: Drive forward maintaining speed of 10 miles per hour for 25 meters within opposite lane boundaries. 
Section 4: Complete double lane change in opposite direction within section length of 25 meters at steady speed of 10 miles per hour.
Section 5: Continue speed of 10 miles per hour for an additional 15 meters. Maintain centered lane location. 
End data collection. 
Repeat steps 1-7 with increasing speed of 5 miles per hour. 
If the team can no longer complete the test safely for the designated speed or reaches the maximum speed of 75 miles per hour, end the test. 

Acceleration 0-Top Speed Test Procedure:
Begin data collection. 
Accelerate in a straight line until the desired speed of 5 miles per hour is reached without any major steering corrections.
End data collection. 
Repeat steps 1-3 with increasing speed of 5 miles per hour. 
If the team can no longer complete the test safely for the designated speed or reaches the maximum speed of 75 miles per hour, end the test. 

Stopping Distance at Straight-Line Braking with ABS Test Procedure:
Perform 5 ABS controlled braking from 100 km/h to a stop without the brake disc temperature exceeding 120 ℃.
Begin by driving in a straight line maintaining a constant speed of 25 mph with an error allowance of 2 km/h for 5 seconds.
Begin data collection. 
Brake until the car comes to a complete stop without any major steering corrections.
End data collection. 
Repeat steps 2-4 with increasing speed of 5 mph until surpassing 100 km/h. If at any point the spotter notices aberrant behavior (significant tire decay or wheel lifting off of the track) immediately stop testing.
If the team can no longer complete the test safely for the designated speed or reaches the maximum speed of 100 km/h, end the test. 

Safety Precautions:

General Safety Requirements: 

A test track will be outlined with cones for each of the mentioned tests. No team member, with the exception of the driver, should come within 25 meters of the cone outline during a test. Additionally, there should be at least a 100 meter radius around the track where no outside person or vehicle should be within. This distance allows the driver sufficient stopping distance regardless of the vehicle direction. 

Test Conditions [1]:
Test Track:
Smooth, Clean, Dry, and Uniform Paved Surface
Gradient of of Paved Test Surface < 2% (Any distance interval between vehicle track and 25 m)
Wind Velocity < 5 m/s
Tires:
If testing with rain tires, tread depth of 90 % of the original value across the whole breath of the tread and circumference of the tire.
Racing Tires, “slicks,” used in dry conditions do not have threads-- as such this does not apply to racing tire testing
Tires cannot be manufactured more than one year before the test.
Tires inflated to specified pressure by the vehicle manufacturer.

A warm-up must be performed prior to each test. Option 1 or 2. [1]
Distance: 10 km 
Distance 500 m at lateral acceleration of > 3 m/s2

Test
Safety Score
Likelihood
Impact Score
Hazard 
Mitigation
Steady State Cornering
3
1
10
If the speed of the vehicle is too high for the steering angle, the two wheel force could overcome the vehicle. This test can be performed in the formula car OR a passenger vehicle
Trials will start at a safety speed and build up until the team no longer believes the test can be performed safely. Additionally, there will be a spotter watching for tire decay and wheel lift. If the wheels at any point lift off of the ground or if tires decay, all testing will be halted immediately.
Fish Hook Turn
3
1
10
The vehicle once again risks losing control if the movement is performed with too much speed for the steering angle. This test cannot be conducted with the passenger vehicle. 
The maneuver will be performed at increasing speed increments as outlined in the procedure. Additionally, there will be a spotter watching for tire decay and wheel lift. If the wheels at any point lift off of the ground or if tires decay, all testing will be halted immediately. 
Double Lane Change
3
1
10
The test requires vehicle movement at a high speed. If the vehicle speed is too high for the selected movement, the driver can risk losing control of the vehicle. 
The movement is the same for all tests regardless of the speed. The test will start at a safminimal speed and repeatedly increase until the team feels the test can no longer be performed safely. Additionally, there will be a spotter watching for tire decay and wheel lift. If the wheels at any point lift off of the ground or if tires decay, all testing will be halted immediately.
0-75 Acceleration test
2
1
10
This is a test that requires rapid acceleration in a straight line and the rapid acceleration may result in loss of driver control.
The acceleration test will be performed at a minimal speed and then repeatedly be increased. Additionally, there will be a spotter watching for tire decay and wheel lift. If the wheels at any point lift off of the ground or if tires decay, all testing will be halted immediately.The driver has the ability at any time to stop acceleration. This should be done once the vehicle driver feels that the test can not be performed safely or the maximum speed has been surpassed.
Stopping Distance at Straight-Line Braking with ABS Test Procedure (75-0)
2
1
10
For the set starting speed, the braking could potentially be performed too fast and hard which risks damaging the vehicle and the driver losing control. 
The braking test will  be performed at a minimal speed and then repeatedly be increased until the team no longer feels the test can be performed safely. Additionally, there will be a spotter watching for tire decay and wheel lift. If the wheels at any point lift off of the ground or if tires decay, all testing will be halted immediately.


Anticipated Results:

Steady-State Cornering Test Anticipated Results:

A successful test will be conducted which entails:

Vehicle is within ±0,5 m of the desired circular path for the entirety of the test.
The maximum rate of increase of lateral acceleration is within ± 0,1 m/s2/s.

The FASDAQ subsystem will need to successfully collect specific data during each session. The primary measurements relevant to the Steady-State Cornering Test are:

Longitudinal Velocity
Lateral Acceleration
Steering-Wheel Angle

Additionally, the following variables may also be of value. 
Yaw Velocity 
Lateral Velocity 
Longitudinal Acceleration 
Vehicle Roll Angle
Front Steer Angle
Rear Steer Angle*

Each of the previous measurements and guidelines are outlined in ISO 4138. 

* This is unlikely due to the number of available string pots. 

Fishhook Test Anticipated Results:

    A successful test will be conducted which entails:

    The maneuver entrance speed (MES) order is 35, 40, 45, 47.5, and 50 mph. 
    The actual MES must be within 1 mph of the target mph. 
    
Termination Conditions:
    One-wheel lift observed.
    Rim-to-pavement contact or tire debeading. 

The FASDAQ subsystem will need to successfully collect specific data during each session. The primary measurements relevant to the Fishhook Test Procedure are:

Longitudinal Acceleration
Lateral Acceleration
Vertical Acceleration
Roll
Yaw
Pitch Rate

Each of the previous measurements and guidelines are outlined in National Highway Traffic Safety Administration (NHTSA) Standards “Laboratory Test Procedure for Dynamic Rollover: The Fishhook Maneuver Test Procedure.”

Double Lane Change Anticipated Results:

The FASDAQ subsystem will need to successfully collect specific data during each session. The measurements relevant to the Double Lane Change Test are:

Longitudinal Speed
Velocity ± 1 km/h
Acceleration 0,15 m/s2
Lateral Reference Displacement 
Steer Angle
± 1 ° if < 50
± 2 ° if  50 ≤ 𝜃 ≥ 180
± 3 ° if < 180
Pitch Velocity
± 0,3° if < 20°/s
± 1° if > 20°/s
Yaw Velocity
± 0,3° if < 20°/s
± 1° if > 20°/s
Roll Velocity
± 0,3° if < 20°/s
± 1° if > 20°/s
Pitch Angle 
± 0,15 °
Roll Angle 
± 0,15 °
Vehicle Acceleration

    Each of the previous measurements and guidelines are outlined in ISO 15037. 

Acceleration 0-Top Speed Anticipated Results:

A successful test will be conducted which entails:

Longitudinal Velocity ± 1 km/h from nominal value
Standard Deviation of lateral acceleration ± 0,3 m/s2 from nominal value
Yaw Rate ± 0,5 °/s from nominal value

The FASDAQ subsystem will need to successfully collect specific data during each session. The measurements relevant to the Acceleration 0-Top Speed Test are;

Longitudinal Speed
Velocity ± 1 km/h
Acceleration 0,15 m/s2
Lateral Speed
Velocity ± 0,2 m/s
Acceleration ± 0,15 m/s2
Steer Angle
± 1 ° if < 50
± 2 ° if  50 ≤ 𝜃 ≥ 180
± 3 ° if < 180
Pitch Velocity
± 0,3° if < 20°/s
± 1° if > 20°/s
Yaw Velocity
± 0,3° if < 20°/s
± 1° if > 20°/s
Roll Velocity
± 0,3° if < 20°/s
± 1° if > 20°/s
Pitch Angle 
± 0,15 °
Roll Angle 
± 0,15 °

Additionally (Optional):
Steering-Wheel Torque
± 0,1 Nm for MH < 10 Nm
± 0,3 Nm for MH > 10 Nm
Sideslip Angle
± 0,3°

    Each of the previous measurements and guidelines are outlined in ISO 15037. 

Stopping Distance at Straight-Line Braking with ABS Test Anticipated Results:*:

A successful test will be conducted which entails:

The initial longitudinal velocity is within 98 - 102 km/h (± 0,5 km/h).
The longitudinal velocity is within 5 - 93 km/h  (± 0,5 km/h).
The longitudinal distance traveled is 100 m (± 1 % (u 50 m),  ± 0,50 m (> 50 m)).
The brake force trigger is ≤ 10 N (± 5 N).
The brake pedal actuation force is within 0 to 1,000 N (± 2%). 

The FASDAQ subsystem will need to successfully collect specific data during each session. The primary measurements relevant to the Stopping Distance at Straight-Line Braking with ABS Test are:

Longitudinal Velocity
Time of Brake Pedal Actuation
Longitudinal Distance
Brake Pedal Actuation Force

Each of the previous measurements and guidelines are outlined in ISO 21994. 
* The only Straight-Line Braking tests available include ABS. The Formula Hybrid vehicle does not utilize ABS. As a result, this test has been manipulated to ignore the use of ABS.
