## How to write a launch file? ##
Launch files allow you to simultaneously "launch" multiple nodes at one time and roscore with a single terminal command. For example, rather than individual launching the IMU, GPS, and String Pot nodes individually, we can use a launch file to run all of them at once.

This is an XML file. Everything you write should go between the <launch> and </launch> tags. 

You need to be able to add two types of code. 