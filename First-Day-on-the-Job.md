# First Day on the Job #

Rule Number 1: If something I say doesn't make sense, look it up on the [ROS Wiki](wiki.ros.org). If you still can't figure it out, google it. If you still can't figure it out, go to Professor Brown. 

In this page, I'm going to give an overview of the FASDAQ subsystem and the relevant components of ROS. I'll also explain the purpose of each of the other pages to give you a reference. 

If you're here, you are either a part of the Lafayette Motorsports Club, or you are a part of the relevant Senior Design team. Simply put, your job is to make the best Formula Hybrid vehicle possible. Data acquisition serves as additional documentation in making adjustments to the vehicle. 

Where do we acquire data from? The sensors we acquire data from are: the BNO055/Absolute Orientation Sensor, GPS Sensor, & String Pot Sensors.

#### Step 1 ####
The first thing you should do is install ROS on the Meerkat or any other Linux PC of your choice. Hopefully, the Meerkat or other Linux PC already has ROS on it so you can skip this step.

#### Step 2: Acquire Data ####
Next, let's actually acquire the data from the sensors. 
1. Open Arduino. If not installed, download it from [here](https://www.arduino.cc/en/software).
2. Open one of the Arduino files within the FASDAQ package located within this file path: `~/catkin_ws/src/fasdaq/arduino/`
  * Preferably: arduino_node_GPS or arduino_node_AOS
3. Wire the sensor to the Arduino micro. If you do not know which is the Arduino Micro and which is the sensor, I have attached images below. Wiring guides are given at page 1 and page 2
Arduino Micro Image Link
AOS Sensor Image Link
GPS Sensor Image Link
4. Connect the corresponding sensor to the PC by plugging a USB-Micro cord into the micro port on the Arduino Micro and USB port on the PC. 
5. Click tools. Click board and select the recommended board which will most likely be Arduino Leonardo. Click port and select your sensor. 

#### Step 3: Publish Data to a Topic ####
Now, let's pull the data from the sensor and publish it to a topic using a publisher node. 


#### Step 4: Visualize Data ####
Visualize the data using the rqt GUI. 
1. Open a new terminal window (Ctrl+Alt+T) and type:
```$ roscore```
2. Open a new terminal window (Ctrl+Alt+T) and type:
```$ rosrun rqt_gui rqt_gui ```