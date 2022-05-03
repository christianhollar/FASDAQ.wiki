
Current GPS Sensor:  

[Geekstory BN-220 Dual GPS Glonass Module Navigation TTL Level 9600bps + GPS Passive Antenna for Arduino Raspberry Pi Pixhawk F3 CC3D Betaflight F4 Flight Control ](https://www.amazon.com/dp/B07PRDY6DS/ref=pe_386300_440135490_TE_item) 

![image](https://user-images.githubusercontent.com/79064222/165119599-afc0c43a-4cb3-4ca4-87f4-654b9887ddcd.png)

The String output comes in NMEA sentences.
## Arduino Tutorial ##



## Node Tutorial ##

For each line sent to the serial monitor, the node grabs it using arduino.readline(). The NMEA sentence String delivered will be in a format like this:

`$GPRMC,220516,A,5133.82,N,00042.24,W,173.8,231.8,130694,004.2,W*70`

The first thing the node does is see what type of NMEA sentence it has received using a series of if statements. If the nodes is only looking for "GPGGA" and "GNRMC" sentences, then the following if statements will be included:

`if "GPGGA" in data:`
`if "GNRMC" in data:`

where data is the current line under evaluation. Then the data variable is split into a list using `data.split(,)' which would give the following list:

`NAME_OF_LIST = ['GPRMC','220516','A','5133.82','N','00042.24','W','173.8','231.8','130694','004.2','W*70']`

Using the NMEA sentence key that was linked earlier, we know that the seventh element, 173.8, is the speed in knots. This velocity is useful in evaluating the vehicle dynamics, more to follow later. We can create an individual topic to store the velocity data. This is the current way of uploading 

First, check if we actually received data by confirming the grabbed String is not empty:
`if(NAME_OF_LIST != ''):`

Next, set up the publisher:
`pub = rospy.Publisher('/NAME_OF_TOPIC, Float32, queue_size = 1)'

Declare the ROS message that will be sent to the topic:
'msg = Float32()'

Give the message the data term, in this case it's the velocity data:
'msg.data = float(NAME_OF_LIST[7])'
float() is called casting which essentially converts the velocity String data into a float. 

Lastly, publish the message to the topic:
'pub.publish(msg)'

Altogether:
```
# For this example, the list name is currentSentence.
# For this example, the topic is /Vehicle_Velocity
arduino = serial.Serial('ARDUINO_LOCATION',9600)
ROSPY.INIT_NODE('ARDUINO_NOD

if "GPRMC" in 
    if(currentSentence[7] != null):
        pub = rospy.Publisher('/Vehicle_Velocity',Float32,queue_size = 1)
        msg = Float32()
        msg.data = float(currentSentence[7])
        pub.publish(msg)

```
## List of Measurements ##
- Speed in Knots: This is the seventh term of the $GPRMC sentence. In order to calculate the longitudinal and latitudinal velocity, the vehicle velocity must be known. 

