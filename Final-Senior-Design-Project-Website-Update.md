# Problem Space #

Each year, a new group of senior students join the Lafayette College FSAE team and work to improve the current electric vehicle to ensure maximum performance at the Formula Hybrid competition. Upon evaluation of the 2020 - 2021 electric vehicle, the team identified the data acquisition subsystem SCADA did not operate fast enough to be beneficial for anything more than a debugging tool. In response, the team created a new subsystem named FASDAQ representing fast data acquisition. 

The problems with the SCADA subsystem included: slow operating speed, unnecessarily complex structure, inability to access remotely, and lack of documentation. The FASDAQ sub-team set out to create a new subsystem that would efficiently produce team beneficial data that could be accessed remotely during operation. Most importantly, the subsystem would be created in a manner that future teams could easily learn how to manipulate it to match their specific goals.

Functional Requirements:

| Steady-State Cornering Specifications | Successful Bound |
| :-----------------------------------: | :--------------: |
| Turn Radius Deviation | ± 2% or 2 m |
| Lateral Acceleration | ± 5% |
| Longitudinal Velocity | ± 3% |

| Measurements & Maximum "Overall" Error | Successful Bound |
| :------------------------------------: | :--------------: |
| Longitudinal Velocity |
| Lateral Acceleration |
| Steering-Wheel Angle |
| Yaw Velocity |
| Lateral Velocity |
| Longitudinal Acceleration |
| Vehicle Roll Angle |
| Front Steer Angle |
| Rear Steer Angle |


| Fishhook Specifications | 
| --------------------------------- |
|

| Acceleration 0 - Top Speed Specifications | 
| --------------------------------- |
|

| Stopping Distance at Straight-Line Braking Specifications | 
| --------------------------------- |
|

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


# Final Budget Update #

Here Matt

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
