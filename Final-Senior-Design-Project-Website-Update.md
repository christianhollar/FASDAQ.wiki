# Problem Space #

Each year, a new group of senior students join the Lafayette College FSAE team and work to improve the current electric vehicle to ensure maximum performance at the Formula Hybrid competition. Upon evaluation of the 2020 - 2021 electric vehicle, the team identified the data acquisition subsystem SCADA did not operate fast enough to be beneficial for anything more than a debugging tool. In response, the team created a new subsystem named FASDAQ representing fast data acquisition. 

The problems with the SCADA subsystem included: slow operating speed, unnecessarily complex structure, inability to access remotely, and lack of documentation. The FASDAQ sub-team set out to create a new subsystem that would efficiently produce team beneficial data that could be accessed remotely during operation. Most importantly, the subsystem would be created in a manner that future teams could easily learn how to manipulate it to match their specific goals.

Functional Requirements:

Constraints:
- Passenger Vehicle
- Available Sensors: GPS & AOS
- ROS (Robotics Operating System) & Linux
- Languages: Arduino, C, Python
- CPU: Meerkat System - 76
- Current Testing Environment: Public Roads

Applicable Key Measurements (GPS & AOS)
- Longitudinal & Lateral Velocity
- Longitudinal & Lateral Acceleration
- Sideslip Angle
- Yaw & Pitch Angle
- Roll, Pitch, & Yaw Velocity

Future Test Track Required Metrics:
- Smooth, Clean, Dry, and Uniform Paved Road Surface
- Gradient Shall Not Exceed 2% 
- Recommended Gradient (1.5%)
- Wind Velocity Shall Not Exceed 5 m/s

Future Tire Required Metrics:
- Run at least 150 km on test vehicle.
- Tread depth of at least 90% original value.
- Pressure specified by manufacturer.
 
| Acceleration 0 - Top Speed Specifications | Successful Bound |
| ----------------------------------------: | :--------------: |
| Initial Longitudinal Velocity | ± 1 km/h Nominal Value| 
| Lateral Acceleration | ± 3 m/s^2 Mean Value|
| Yaw Velocity | ± 5 \Degree /s Mean Value|
| t<sub>1</sub> to t<sub>ss</sub> | ±1 km/h Mean Value|
| t<sub>ss</sub> to t<sub>2</sub> | ±1 km/h Mean Value|

| Double Lane Change | Successful Bound |
| :----------------: | :--------------: |
| Track Length | 125 m |

| Fishhook Nominal Load (Yes/No) Specifications | 
| :-------------------------------------------: |
| Overall Handwheel Position at 0.3g |
| Two Wheel Lift|
| Rim to Pavement Contact |
| Tire Debeading |

| Steady-State Cornering Specifications | Successful Bound |
| :-----------------------------------: | :--------------: |
| Turn Radius Deviation | ± 2% nominal Value |
| Lateral Acceleration | ± 5% Mean Value |
| Longitudinal Velocity | ± 3% Mean Value |

| Stopping Distance at Straight-Line Braking Specifications | 
| --------------------------------- |
| Vehicle Velocity | ± 2 km/h Nominal Value| 
| Longitudinal Acceleration | ± 3 m/s^2 Mean Value|

- No Major Steering Corrections

# Solution Space #



# Prototyping and Testing #

During the testing period, the FASDAQ subsystem did not have access to the Formula Hybrid vehicle as it was at competition. Because of this, testing was completed with a passenger vehicle. The team decided the only tests that could be performed safely in a passenger vehicle were: Acceleration 0 - Top Speed, Stopping Distance at Straight-Line Braking Test, & Single Lane Change. These tests were performed on various highways surrounding Easton, Pennsylvania. The Acceleration 0 - Top Speed took place on a reasonably straight and level on-ramp. The Stopping Distance at Straight-Line Braking Test took place on a reasonably straight and level off-ramp. The single lane change took place on a straight and level section of the highway. 

The following plots show the collected data from our prototype tests:

Brake Test:
![StopPoster](https://user-images.githubusercontent.com/79064222/168227213-7f0abfa8-2c99-4407-b4f9-40b1cb3416fe.jpg)

Acceleration Test:
![StartPoster](https://user-images.githubusercontent.com/79064222/168227226-a555bc6c-c1d7-488d-9e3f-d8519cc48b90.jpg)

Double Lane Change Test:



No sub-system integration took place for these tests. However, the CARSIM subsystem has generated theoretical data for the previously mentioned tests.

The GPS sensor acquired data at approximately 1 Hz. The Absolute Orientation Sensor acquired data at 106 Hz. ISO Standards set a minimum sampling frequency of 8 Hz.

 The GPS used has the ability to operate between 1-18 Hz when acquiring a single NMEA sentence. The only NMEA sentence required for these tests was $GNRMC. The GPS arduino node is currently programmed to collect all NMEA sentences. In this state, the manufacturer lists the sampling frequency between 1 Hz - 10 Hz with a default of 1 Hz. The arduino code did not specify an update rate. 

As a result, the GPS arduino node needs to specify a greater update rate. If NMEA sentences outside of $GNRMC are found to be valuable for future testing, the GPS needs to be set to Concurrent GNSS (Multiple NMEA Sentences). Otherwise, the GPS should be set to collect a single GNSS ($GNRMC). The sampling frequency should be set to a value above 8 Hz. 

With the AOS sensor operating above the constrained value of 8 Hz, no further improvements are necessary. The AOS ROS node, on the other hand, can be improved. The calculated longitudinal and lateral velocities are not accurate to the vehicle. This can be greatly improved by implementing the [Kalman Filter](https://ieeexplore.ieee.org/document/5529507). 

The literature review allowed us to predict the experimental data would not be beneficial to the team. However, the previous data acquisition design SCADA operated with a sampling frequency well over 1 Hz

The two tests with specifications, Straight-Line Braking and Straight-Line Acceleration, were failures. The single lane change was technically a success as the relevant ISO standard only requires specific measurements and a specific movement of the vehicle. The single lane change movement was completed and all of the required measurements were acquired. 



# Broader Impacts #
Here Matt


# Project and Team Organization #

5.1:
The entirety of the first semester included bringing SCADA to an operational state. Pairing our personal research with our firsthand experience with the SCADA subsystem allowed us to identify what was most important in developing a data acquisition subsystem for the FSAE team. 
5.2:
The FASDAQ subsystem is comprised of three members: Christian Hollar, Matthew Post, and James Kiley. Christian was responsible for writing the software and documentation included in the following processes: 

1. Determining what should be measured by the AOS, GPS, and String Pot sensors.
2. Acquiring the previously mentioned measurements using Arduino. 
3. Live plotting the acquired data against time using Python and ROS (Robot Operating System).
4. Displaying which sensors were active on an LED screen. 

Matthew was responsible for the physical integration of the subsystem within the car:

1.

James was responsible for the development of a new 

1. 
2.

5.3:
Upon assigning goals, the FASDAQ sub-team took into account each of the members previous relevant experiences and what they personally were looking to get out of the year. There were certain goals that were simply too much to accomplish for the amount of time available and experience of the team members. The sub-team came to a unanimously agreed upon set of goals that could be accomplished within the semester:

A single PC utilizing ROS was available to the team. Because of Christian's academic and professional software experiences, he was designated as the member in charge of writing the software that would accomplish the processes previously mentioned. 

Because of Matthew's

Because of James'

It was important 

Additionally, the sub-team consistently looked to what the team as a whole needed throughout the year. As anticipated, there were certain times where other teams needed extra hands in order to accomplish more time restricted tasks. 

5.4:

5.5:

# Recommendations for Future Work #

7.2. Instructions and knowledge transfer
7.2.1. Instructions on programming/hardware specifics
7.2.2. Useful resources
7.2.3. Software/hardware to avoid

#### Instructions on programming/hardware specifics ####

Sensor Tutorials:

Included Information:
1. Sensor & Micro-controller Name, Image
2. Wiring
3. Sensor Capabilities
4. Sensor Measurements
5. Relevant Topics & Perspectives

- [AOS Tutorial](https://github.com/christianhollar/FASDAQ/wiki/IMU-ROS-Tutorial)  
- [GPS Tutorial](https://github.com/christianhollar/FASDAQ/wiki/GPS-ROS-Arduino-Tutorial)  
- [LIDAR Tutorial](https://github.com/christianhollar/FASDAQ/wiki/LIDAR-ROS-Tutorial)
- [String Potentiometer Tutorial](https://github.com/christianhollar/FASDAQ/wiki/String-Pot-ROS-Tutorial)

Measurements & Derivation Key:

- 


ROS Tutorials:

Included Information:
1. Purpose of ROS Specific Structures
2. Implementation Guides
3.
4.
 
- [Launch File Tutorial](https://github.com/christianhollar/FASDAQ/wiki/Launch-File-Tutorial)
- [Custom Messages](https://github.com/christianhollar/FASDAQ/wiki/Custom-Messages-ROS)
- [Topics]()

Linux Tutorials:

Included Information: 

- [Udev Rules Tutorial]()
- [Misc. Linux Commands]()

#### Useful Resources ####
- [First Day on the Job]()
- [Git Tutorial]()
- [Testing Deliverable]()

Software/Hardware to Avoid
