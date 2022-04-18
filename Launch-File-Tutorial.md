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
<node pkg = "fasdaq" type = "node_GPS.py" name = "GPS">

Launch:


You can do much more with this. For right now, however, this is as 