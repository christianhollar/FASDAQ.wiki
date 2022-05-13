# Problem Space 

Each year, a new group of senior students join the Lafayette College FSAE team and work to improve the current electric vehicle to ensure maximum performance at the Formula Hybrid competition. Upon evaluation of the 2020 - 2021 electric vehicle, the team identified the data acquisition subsystem SCADA did not operate fast enough to be beneficial for anything more than a debugging tool. In response, the team created a new subsystem named FASDAQ representing fast data acquisition. 

The problems with the SCADA subsystem included: slow operating speed, unnecessarily complex structure, inability to access remotely, and lack of documentation. The FASDAQ sub-team set out to create a new subsystem that would efficiently produce team beneficial data that could be accessed remotely during operation. Most importantly, the subsystem would be created in a manner that future teams could easily learn how to manipulate it to match their specific goals.

A testing plan for the vehicle is also included within this subsystem which introduced new metrics, objectives, and constraints. 

Functional Requirements:

Metric Measurements (GPS & AOS):  
_ISO 15037-1 Road Vehicles - Vehicle Dynamics Test Methods - Part 1: General Conditions for Passenger Cars_
_Target metrics vary by test. Testing protocol given in next section._
- Longitudinal & Lateral Velocity
- Longitudinal & Lateral Acceleration
- Sideslip Angle
- Yaw & Pitch Angle
- Roll, Pitch, & Yaw Velocity

Subsystem Metrics & Objectives:  
- Sampling Rate: 8 Hz
  - _ISO 15037-1 Road Vehicles - Vehicle Dynamics Test Methods - Part 1: General Conditions for Passenger Cars_
- Simultaneous Data Intake
  - AOS (4 x 3 Axis Vector), GPS (6 $GNSS NMEA Sentence), LIDAR, 4 x String Pots (Single Stream)
  - Total Streams 23 Streams Across 7 ROS Nodes
- GPS Sampling Rate: 10 - 18 Hz
  - Single Sentence Max Rate: [BN-220 Datasheet](https://files.banggood.com/2016/11/BN-220%20GPS+Antenna%20datasheet.pdf)
  - Concurrent Sentence Max Rate: [BN-220 Datasheet](https://files.banggood.com/2016/11/BN-220%20GPS+Antenna%20datasheet.pdf)
- AOS Sampling Rate: 100 Hz
  - Maximum Rate: [AOS Datasheet](https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/downloads)

Future Test Track Required Metrics & Objectives:  
_ISO 15037-1 Road Vehicles - Vehicle Dynamics Test Methods - Part 1: General Conditions for Passenger Cars_
- Smooth, Clean, Dry, and Uniform Paved Road Surface (Yes/No)
- Gradient Shall Not Exceed 2% 
- Recommended Gradient (1.5%)
- Wind Velocity Shall Not Exceed 5 m/s

Future Tire Required Metrics & Objectives:  
_ISO 15037-1 Road Vehicles - Vehicle Dynamics Test Methods - Part 1: General Conditions for Passenger Cars_
- Run at least 150 km on test vehicle.
- Tread depth of at least 90% original value.
- Pressure specified by manufacturer.

Constraints:
- Passenger Vehicle
- GPS: BN-220 Dual GPS Glonass Module Navigation TTL Level 9600bps and GPS Passive Antenna for Arduino Raspberry Pi Pixhawk F3 CC3D Betaflight F4 Flight Control Geekstory
- AOS: Adafruit Absolute Orientation Sensor
- Microcontroller: Teyleten Robot Pro Micro Atmega32U4 5V 16MHz Module Board Micro USB Pro Micro Development Board Microcontroller
- ROS (Robotics Operating System) & Linux
- Languages: Arduino, C, Python
- CPU: Meerkat System - 76
- Store Sensor Data
- Current Testing Environment: Public Roads

Initially, FASDAQ began with the AOS sensor and a list of recommended measurements from [Analysis Techniques for Racecar Data Acquisition](https://www.amazon.com/Analysis-Techniques-Racecar-Data-Acquisition/dp/076801655X). A GPS sensor was purchased to help with this list of measurements. String Potentiometers began development in order to acquire some of the remaining measurements. Another subsystem needed the LIDAR sensor in order to validate their individual prototype subsystem design. The budget limited additional sensors. However, the majority of the recommended measurements from our literature review were covered. The remaining measurements required relatively expensive sensors that typically only introduced a single new data stream of value.

ISO 15037-1 supported the listed measurements and introduced the metrics: minimum sampling frequency of the system, sampling frequency of each data stream, required data streams, tire metrics and objectives, and track metrics and objectives. 

# Solution Space 

The testing solutions have been designed in response to the three different dynamic events the vehicle will undergo included within The Formula Hybrid Competition. They are the Acceleration Event, Autocross Event, and Endurance Event. The Acceleration Event evaluates vehicle performance on their accelerating abilities from a standing start in a straight line. The Autocross Event evaluates vehicle performance on their maneuverability and handling qualities by testing the acceleration, braking, and cornering features into a single event. The Endurance Event assesses vehicle acceleration, speed, handling, and dynamics over a distance of approximately 44 kilometers. 

The initial testing solution included five separate industry standard passenger vehicle dynamics tests including Steady-State Cornering, Fishhook, Double Lane Change, Acceleration From Zero to Set Speed, and Stopping Distance at Straight-Line Braking. The dynamic tests have been developed in accordance with the International Organization for Standardization (ISO) Passenger Vehicle Standards, specifically 4138, 3888-1, & 21994, and the National Highway Traffic Safety Administration (NHTSA) Standard “Laboratory Test Procedure for Dynamic Rollover: The Fishhook Maneuver Test Procedure.” They are linked under the references section. Each of these experiments evaluate vehicle dynamics directly related to the dynamic events previously mentioned. 

The final solution only includes the Double Lane Change, Acceleration From Zero to Set Speed, and Stopping Distance at Straight-Line Braking tests. During the testing period, FASDAQ did not have access to the Formula Hybrid vehicle so the testing was completed using a passenger vehicle. In order to ensure the safety of FASDAQ team members, the Steady-State Cornering and Fishhook tests were removed from the testing solution.

Additionally, the only specifications that will be enforced are those that do not required equipment FASDAQ does not have. Any variables that could not be measured using the AOS or GPS were removed. The entire testing solution is still included below:

Testing Specifications:

- Acceleration 0-Top Speed Test Design:
  - The Acceleration event is essentially the same as the Acceleration 0 - Top Speed Test. As a result, future Formula Hybrid vehicles will want to conduct this test to evaluate performance. 
 
| Acceleration 0 - Top Speed Specifications | Successful Bound |
| ----------------------------------------: | :--------------: |
| Initial Longitudinal Velocity | ± 1 km/h Nominal Value| 
| Lateral Acceleration | ± 3 m/s^2 Mean Value|
| Yaw Velocity | ± 5 \Degree /s Mean Value|
| t<sub>1</sub> to t<sub>ss</sub> | ±1 km/h Mean Value|
| t<sub>ss</sub> to t<sub>2</sub> | ±1 km/h Mean Value|
- No Major Steering Corrections

- Double Lane Change Test Design:
  - The Endurance event requires similar movements to the Double Lane Change Test. The 2013 proposed endurance course is available to students. The FASDAQ subteam felt the double lane change is a similar maneuver to previous course propositions with one shown under the fishook design. The test has been designed in accordance with ISO 3888-

| Double Lane Change | Successful Bound |
| :----------------: | :--------------: |
| Track Length | 125 m |

<img width="540" alt="image2" src="https://user-images.githubusercontent.com/79064222/168356134-39b2c630-acd6-493e-9d34-534b982f4199.png">

<img width="655" alt="Screen Shot 2022-05-13 at 2 55 42 PM" src="https://user-images.githubusercontent.com/79064222/168357178-a477f612-5455-4a51-991e-2bc9ef76b02f.png">

- Fishhook Test Design:
  - The Fishhook Test acts as a vehicle handling evaluation which is directly assessed by the Endurance event. There are numerous industry tests utilized when evaluating vehicle handling, and the team feels the Fishhook maneuver requires more handling than the events. Theoretically, the vehicle should be prepared for any handling test if it can perform the fishhook. 

| Fishhook Nominal Load (Yes/No) Specifications | 
| :-------------------------------------------: |
| Overall Handwheel Position at 0.3g |
| Two Wheel Lift|
| Rim to Pavement Contact |
| Tire Debeading |

- Steady-State Cornering Test Design:
  - The Autocross event specifically evaluates vehicle cornering performance. The industry standard test for cornering, according to ISO 4138, is the Steady-State Cornering test in which the vehicle moves in a circle at a constant speed. This test will be critical in improving the cornering ability of future Formula Hybrid vehicles. However, this specific test demonstrates the ability for FASDAQ to acquire valuable data to help improve the cornering performance of the vehicle under inspection. 

| Steady-State Cornering Specifications | Successful Bound |
| :-----------------------------------: | :--------------: |
| Turn Radius Deviation | ± 2% nominal Value |
| Lateral Acceleration | ± 5% Mean Value |
| Longitudinal Velocity | ± 3% Mean Value |

- Stopping Distance at Straight-Line Braking with ABS Test Design:
  - The autocross event references braking as a factor under evaluation. The industry standard braking evaluation examination, according to ISO 21994, is this specific test.

| Stopping Distance at Straight-Line Braking Specifications | Successful Bound |
| :-------------------------------------------------------: | :--------------: |
| Vehicle Velocity | ± 2 km/h Nominal Value| 
| Longitudinal Acceleration | ± 3 m/s^2 Mean Value|

- No Major Steering Corrections

Strengths of Subsystem:
- Improved Sampling Rate & Complexity(SCADA)
- Straightforward Sensor Integration
- Live Plotting
- Remote Accessibility

Strengths of Test Plan:
- ISO Standards & NHTSA Referenced
- Proof of Operational Data Acquisition System 
  - Including Functional Requirements, Objectives, Metrics, & Constraints
- Proof of Value for Motorsports Team & Similarity to Actual Competition
- Automatic Data Post Processing Included
- Safe Operation

Weaknesses of Subsystem:
- Missing String Potentiometers
- Missing Data Streams (Non-Scoped Sensors)
  - Steering-Wheel Angle
  - Steering-Wheel Torque
  - Brake Line Pressure
  - Brake Disc Temperature
  - Suspension Movement
- Incomplete PCB 

Weaknesses of Test Plan:
- Passenger Vehicle
- Missing Steady State Cornering/Fishhook Test
- AOS Accuracy
- Completed With ThinkPad Laptop
  - Meerkat is not operational until Wifi is setup. Monitor is not accessible on vehicle. Remote laptop will need to launch designated launch file which requires simultaneous/mutual Wifi connection. 

# Prototyping and Testing #

During the testing period, the FASDAQ subsystem did not have access to the Formula Hybrid vehicle as it was at competition. Because of this, testing was completed with a passenger vehicle. The team decided the only tests that could be performed safely in a passenger vehicle were: Acceleration 0 - Top Speed, Stopping Distance at Straight-Line Braking Test, & Single Lane Change. These tests were performed on various highways surrounding Easton, Pennsylvania. The Acceleration 0 - Top Speed took place on a reasonably straight and level on-ramp. The Stopping Distance at Straight-Line Braking Test took place on a reasonably straight and level off-ramp. The single lane change took place on a straight and level section of the highway. 

The AOS was taped at the center of gravity of the vehicle. The GPS was taped on the dashboard where it could interact and retrieve data through satellite connection. 

The following plots show the collected data from our prototype tests:

Brake Test:
![StopPoster](https://user-images.githubusercontent.com/79064222/168227213-7f0abfa8-2c99-4407-b4f9-40b1cb3416fe.jpg)

Acceleration Test:
![StartPoster](https://user-images.githubusercontent.com/79064222/168227226-a555bc6c-c1d7-488d-9e3f-d8519cc48b90.jpg)

Double Lane Change Test:
![rightlanechange](https://user-images.githubusercontent.com/79064222/168364383-ea0b62ed-8a39-4508-9e26-d504659ccd1d.jpg)

No sub-system integration took place for these tests. However, the CARSIM subsystem has generated theoretical data for the previously mentioned tests.

The GPS sensor acquired data at approximately 1 Hz. The Absolute Orientation Sensor acquired data at 106 Hz. ISO Standards set a minimum sampling frequency of 8 Hz.

The GPS used has the ability to operate between 1-18 Hz when acquiring a single NMEA sentence. The only NMEA sentence required for these tests was $GNRMC. The GPS arduino node is currently programmed to collect all NMEA sentences. In this state, the manufacturer lists the sampling frequency between 1 Hz - 10 Hz with a default of 1 Hz. The arduino code did not specify an update rate. 

As a result, the GPS arduino node needs to specify a greater update rate. If NMEA sentences outside of $GNRMC are found to be valuable for future testing, the GPS needs to be set to Concurrent GNSS (Multiple NMEA Sentences). Otherwise, the GPS should be set to collect a single GNSS ($GNRMC). The sampling frequency should be set to a value above 8 Hz. 

With the AOS sensor operating above the constrained value of 8 Hz, no further improvements are necessary. The AOS ROS node, on the other hand, can be improved. The calculated longitudinal and lateral velocities are not accurate to the vehicle. This can be greatly improved by implementing the [Kalman Filter](https://ieeexplore.ieee.org/document/5529507). 

The literature review allowed us to predict the experimental data would not be beneficial to the team. However, the previous data acquisition design SCADA operated with a sampling frequency well under 0.005 Hz.

The two tests with specifications, Straight-Line Braking and Straight-Line Acceleration, were failures. During both tests, the car failed to stay within the nominal value bounds for longitudinal acceleration and lateral velocity. The single lane change was technically a success as the relevant ISO standard only requires specific measurements and a specific movement of the vehicle. 

Additionally, the track and weather required metrics were not enforced. This would also have deemed all three tests failures.

# Broader Impacts #
When considering the eight major broader impacts as outlined throughout the year in ME 497 & ME 498 we have concluded that FASDAQ has the following relevant impact in the types of impact listed below.
### Health
Not Applicable.
### Safety
In the context of safety impacts, FASDAQ allows for the gathering of data to probe the vehicles performance to ensure that driving the vehicle does not produce any anomalous data that exceeds recommended ISO parameters that would put the driver at risk. Specifically, FASDAQ has the capability to be configured to identify the vehicle would reach any dangerous scenarios such as potentially high roll over angles or exceeding the recommended speed for a given turn on a track. 
### Welfare
In the context of welfare impacts, FASDAQ is completely open source as such newer teams would be able to replicate the system allowing for the development of data acquisition systems for beginning teams. This improves the welfare of Formula Hybrid style racing as it allows for younger teams to develop validation tools such that those teams would be able to follow a disciplined engineering process more closely. 
### Global
Not Applicable.
### Cultural:
In the context of cultural impacts, FASDAQ furthers a thematic shift in the Lafayette motorsports endeavor in which the endeavor is moving towards following a disciplined engineering process rather than throwing together a car and “hoping it works.” FASDAQ is crucial to this thematic shift in that as a data acquisition system, the system will act as a validation tool for engineering designs in order to determine if the system reaches pre-identified design metrics and constraints. Specifically in the context of Lafayette motorsports, this impact will be most influential in ensuring that the vehicle is fully functional prior to competition which will better prepare team members for technical inspections and racing challenges. 
### Social:
In the context of social impacts, FASDAQ is a unique subsystem in that it expands the definition of what it means to be a part of a racing organization. FASDAQ expands the opportunities for members of varying experience and backgrounds to get involved with the Lafayette motorsports endeavor. Where in previous years, the Lafayette Formula Hybrid program has had the perception of only being accessible to those who enjoy mechanical design and assembly, the development of FASDAQ as a data acquisition software allows potential members interested in software design, data analysis, and system modeling to find a subsystem to call home. As such, the development of FASDAQ is impactful in the potential to increase the potential diversity and accessibility of potential new members. 
### Environmental:
In the context of environmental impacts, FASDAQ has the capability to add additional sensors to record information on metrics that negatively impact the environment. Due to the configurable modular nature of FASDAQ, specific data streams and math channels can be easily added in order to measure metrics that may be harming the environment allowing future teams to refine designs to be more environmentally friendly.
### Economic:
In the context of economic impacts, FASDAQ facilitates the ability to perform more streamlined testing procedures saving the organization money and time. In developing testing procedures that follow ISO standards, FASDAQ has streamlined such that the organization will have to spend less time in testing trying to identify what to properly test. This will result in saving money by not having to perform testing on multiple days if conditions allow in turn saving additional cost by not having to rent multiple trucks to transport the vehicle. Additionally, in constructing a data acquisition system as a validation tool the organization will save additional costs associated with identifying major issues prior close to competition date that require pricey redesigns and rush orders of parts from vendors. 
	
# Project and Team Organization #

The entirety of the first semester included bringing SCADA to an operational state. Pairing our personal research with our firsthand experience with the SCADA subsystem allowed us to identify what was most important in developing a data acquisition subsystem for the FSAE team. Obviously, this lead us to concluding the data acquisition subsystem should be remade. This allowed us to include all of the ideas that were identified after using SCADA. However, building a system from scratch is a bigger time commitment with more effort going to the subsystem as a whole rather than expanding individual sections.


The FASDAQ subsystem is comprised of three members: Christian Hollar, Matthew Post, and James Kiley. Christian was responsible for writing the software and documentation included in the following processes: 

1. Determining what should be measured by the AOS, GPS, and String Pot sensors.
2. Acquiring the previously mentioned measurements using Arduino. 
3. Live plotting the acquired data against time using Python and ROS (Robot Operating System).
4. Displaying which sensors were active on an LED screen. 

In addition, he was responsible for writing the testing plan and developing background knowledge through the literature review and ISO Standards. 

Individual Impact
Matthew was responsible for the development of the physical enclosure for FASDAQ as well as the development of the initial integrated printed circuit board. Matthew accomplished the following:
1. Modeled in Inventor multiple iterations of the physical enclosure of FASDAQ
2. Produced necessary drawings for the custom manufactured standoffs that serve to separate the layers of FASDAQ
3. Designed and purchased the first version of an integrated PCB that is currently configured to include the following sensors: AOS, GPS, four suspension string potentiometers, and a steering angle string potentiometer. The PCB also currently has the ability to be connected to a programmable liquid crystal display that can respond to user input to determine if the GPS and AOS have achieved their necessary data locks.
4. Assembled the initial enclosure and routed necessary wiring to allow for initial testing and demos during the spring poster demonstration session.


James was responsible for the development of a new 

1. 
2.

Upon assigning goals, the FASDAQ sub-team took into account each of the members previous relevant experiences and what they personally were looking to get out of the year. There were certain goals that were simply too much to accomplish for the amount of time available and experience of the team members. The sub-team came to a unanimously agreed upon set of goals that could be accomplished within the semester:

A single PC utilizing ROS was available to the team. Because of Christian's academic and professional software experiences, he was designated as the member in charge of writing the software that would accomplish the processes previously mentioned. 

Because of Matthew’s work, the team was able to demonstrate the full FASDAQ system off of the meerkat mini pc out of its enclosure, as well as developing relatively straightforward next steps to facilitate the testing of FASDAQ on the formula vehicle. 

Because of James'


Additionally, the sub-team consistently looked to what the team as a whole needed throughout the year. As anticipated, there were certain times where other teams needed extra hands in order to accomplish more time restricted tasks. 

The team as a whole moved from tech readiness levels as outlined at NASA to a Gantt Chart. The team communicated over slack through organization leaders: Max Faulkner & Matthew Post. The individual timeline was left to individual subsystems. Github Projects was utilized for long term tasking outlining, but each of the members typically worked at their own pace. The individual goals were not entirely co-dependent. Meeting by meeting updates were given where most decisions were made. 

I think the team would operate much more efficiently through GitHub. Unlike WordPress, GitHub has the capability to handle a team of the Motorsports team size. GitHub Project Management is worth exploring. Everything can be done on a single platform and can be accessed by multiple team members at a time. 

FASDAQ emphasize the importance of documentation. In order to save time through team iterations, documentation must become the primary objective. The Motorsports subsystem spent over a full semester on last year's vehicle design. This time could be significantly cut down with the implementation of strong documentation. 

# Recommendations for Future Work #
As mentioned previously, the main places where the subsystem can improve:

- Customization of GPS Sampling Frequency to meet 8 Hz Threshold
- Enable Wifi
- Implementation of Kalman Filter to Increase Measurement Accuracy
- Additional Sensors to Provide Remaining Measurements:
  - Steering-Wheel Angle
  - Steering-Wheel Torque
  - Brake Line Pressure
  - Brake Disc Temperature
  - Tire Temperature
  - Suspension Movement
- Further testing with Formula Hybrid vehicle and remaining tests: Steady-State Cornering & Fishhook.

### Physical Enclosure Recommendations:
After completing the first iteration of the physical enclosure of FASDAQ there have been a handful of issues with the design that have been identified and are recommended be fixed in future iterations.

- Identified Issue:  Acrylic plates that support each level of the enclosure are not stiff enough to support the weight of the power source or the meerkat mini pc without significant deflection occurring while stationary. 
- Recommendation: 
Change the type of acrylic to a stiffer model or to redesign the plates such that levels supporting heavy components (battery and meerkat) are made out of aluminum or another material with higher stiffness. 
- Identified Issue: The current design of the enclosure did not account for the length or bulk of the necessary cables to power the meerkat from the battery. 
- Recommendation:
As such, it is recommended that enclosure dimensions are increased to be able to manage the current cables more aptly or decrease the overall length of the power transfer cables. 
- Identified Issue: Current mounting for meerkat is industrial strength velcro
- Recommendation:
It is recommended that future iterations of FASDAQ redesign the mounting of the meerkat in order to better protect against possible movement of the mini pc during testing. While industrial strength velcro is acceptable for stationary demos, while in motion the meerkat should be better secured as to ensure no unplanned release of the meerkat during movement.
- Identified Issue: Battery is currently held in place via contact resistance with 3D printed parts
- Recommendation:
It is recommended that an alternative mounting solution for the power source for FASDAQ is identified/designed to prevent potential movement of the battery (similar issue identified with meerkat mounting.
- Identified Issue: No identified mounting points on the formula hybrid vehicle
- Recommendation:
It is recommended that mounting points for the current vehicle are identified and that conversations occur with the technical director of future vehicles in order to include mounting points in the initial design of following vehicles. 

### PCB Recommendations:
After completing the first iteration of the PCB the following issues were identified in which the current design fails to achieve all desired objectives.
- Identified Issue: Current PCB is only configured to allow for sensors to be connected to cables.
- Recommendation:
It is recommended that future designs of the PCB redo the connecting pinout locations for the AOS and GPS such that those sensors can sit on the board without any connecting cables. 
- Identified Issue: Current pin layouts are unlabeled on the board.
- Recommendation:
It is recommended that future designs of the PCB annotate the top layer of the board such that pins for connecting sensors are labeled in order to more easily connect necessary sensors and troubleshoot assembly issues. 
- Identified Issue: Lack of potentiometer for amplifying the magnitude of string potentiometers.
- Recommendation:
It is recommended that future designs of the PCB include a potentiometer and an op amp in order to increase the magnitude of the output signals of the string potentiometers in order to properly show the dynamics of the angular displacement of the potentiometer. This recommendation is necessary because the string potentiometers are at a significant resistance and in turn will have limited signal magnitude for smaller changes in potentiometer position.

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

- [AOS Tutorial](https://github.com/christianhollar/FASDAQ/wiki/AOS-Tutorial)  
- [GPS Tutorial](https://github.com/christianhollar/FASDAQ/wiki/GPS-Tutorial)  
- [LIDAR Tutorial](https://github.com/christianhollar/FASDAQ/wiki/LIDAR-Tutorial)
- [String Potentiometer Tutorial](https://github.com/christianhollar/FASDAQ/wiki/String-Potentiometer-Tutorial)

Measurements & Derivation Key:
- [Measurements & Derivations](https://github.com/christianhollar/FASDAQ/wiki/Measurements-&-Topics#current-measurements)


ROS Tutorials:

Included Information:
1. Purpose of ROS Specific Structures
2. FASDAQ Solutions
3. Implementation Guides
 
- [Launch File Tutorial](https://github.com/christianhollar/FASDAQ/wiki/Launch-File-Tutorial)
- [Custom Messages](https://github.com/christianhollar/FASDAQ/wiki/Custom-Messages-ROS)
- [Topics](https://github.com/christianhollar/FASDAQ/wiki/Measurements-&-Topics#topics)

Linux Tutorials:

Included Information: 

- [Udev Rules Tutorial](https://github.com/christianhollar/FASDAQ/wiki/Udev-Rules-Tutorial)
- [Misc. Linux Commands](https://github.com/christianhollar/FASDAQ/wiki/Misc.-Linux-Commands)

#### Useful Resources ####
- [First Day on the Job](https://github.com/christianhollar/FASDAQ/wiki/First-Day-on-the-Job)
- [Git Tutorial](https://github.com/christianhollar/FASDAQ/wiki/Git-Tutorial)
- [Testing Deliverable](https://github.com/christianhollar/FASDAQ/wiki/Testing-Deliverable-(Under-Construction))

Software/Hardware to Avoid
- If it all possible, maintain the current structure. With the Motorsports Club being composed of mainly mechanical engineers, it is most likely the students working on this will not have in depth coding experience. Therefore, Python should be prioritized over C++ due to the shear simplicity of the language. Arduino is mandatory for sensor integration so there isn't any flexibility there. 
- When using ROS, avoid interfacing multiple sensors in the same publisher node. The sampling frequency will be limited to the slower sensor. One Sensor = One Arduino = One Publisher Node. 
- If at all possible, only run ROS/Linux/FASDAQ on a ThinkPad or Meerkat. The team attempted to run both Linux and ROS on personal laptops through use of virtual machines, and it was difficult to work effectively as it was generally a choppy experience. 
