## How to write a launch file? ##
Launch files allow you to simultaneously "launch" multiple nodes at one time and roscore with a single terminal command. For example, rather than individual launching the IMU, GPS, and String Pot nodes individually, we can use a launch file to run all of them at once.

Launch files are XML files. Everything you write should go between the <launch> and </launch> tags. 

You need to be able to add two types of code: Node or Additional Launch File

Node:
```
<node pkg = "fasdaq" type = "NAME_OF_NODE" name = "REFERENCE_NAME" />
```

node pkg, type, and name are different types of arguments. You only need to change the value, what goes within the quotations, for each new node launch line. 

Currently, the GPS sensor node is located at:
```console
~catkin_ws/src/fasdaq/nodes/node_GPS.py
```

So you would write:
```
<node pkg = "fasdaq" type = "node_GPS.py" name = "GPS">
```

It's important to note that the ```name = "GPS"``` is of the user's choice. 

Launch:
```
include file = "$(find pkg-name)/path/filename.xml"
```

Currently, a launch file under the name ```testLaunch.launch```, is located at:
 ```console
~catkin_ws/src/fasdaq/launch/testLaunch.launch
```

If we wanted to include it in a launch file, we would add:
```
<include file = "$(find fasdaq)/launch/testLaunch.launch" />
```

Then, you would run the launch file with the following line:
```
roslaunch fasdaq testLaunch.launch
```

The fasdaq subsystem also uses a LIDAR package built into ROS. The package name is ```rplidar_ros```, and it includes the launch file ```view_rplidar.launch```. So our launch file includes:
```
<include file = "$(find rplidar_ros)/launch/view_rplidar.launch" /> 
```

You can do much more with this. For right now, however, this is covers what is utilized by FASDAQ.

Additional Documentation:  
roslaunch: https://wiki.ros.org/roslaunch   
XML: https://wiki.ros.org/roslaunch/XML  
Include Launch File: https://wiki.ros.org/roslaunch/XML/include  
