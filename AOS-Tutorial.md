## BNO055 Absolute Orientation Sensor 

![BNO055 Image](https://cdn-learn.adafruit.com/assets/assets/000/024/585/medium800/sensors_2472_top_ORIG.jpg?1429638074)

## Arduino Pro Micro 

![Arduino Pro Micro Image](https://cdn.bodanius.com/media/1/103103425_Arduino-pro-micro-5V-16MHz_x.png)

## Wiring 
Currently, the team is retrieving data from the BNO055 through an Arduino Pro Micro. Connections are as followed:

- The Vin pin on the BNO055 should be connected to the VCC pin on the Arduino Pro Micro.  
- The GND (Ground) pin on the BNO055 should be connected to the GND pin on the Arduino Pro Micro.  
- The SCL pin on the BNO055 should connect to the 3 pin on the Arduino Pro Micro.  
- The SDA pin should on the BNO055. connect to the 2 pin on the Arduino Pro Micro.  

## Arduino Tutorial

[Arduino AOS]()

All of the measurements from the AOS are pulled using vectors. The available vectors are:

Vector Options:
VECTOR_MAGNETOMETER
VECTOR_GYROSCOPE
VECTOR_EULER
VECTOR_ACCELEROMETER
VECTOR_LINEARACCEL
VECTOR_GRAVITY

Calling vectors within Arduino should follow this format:

imu::Vector<3> VARIABLE_NAME = bno.getVector(Adafruit_BNO055::VECTOR_NAME);

[Example:](https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/arduino-code)
```
  // Possible vector values can be:
  // - VECTOR_ACCELEROMETER - m/s^2
  // - VECTOR_MAGNETOMETER  - uT
  // - VECTOR_GYROSCOPE     - rad/s
  // - VECTOR_EULER         - degrees
  // - VECTOR_LINEARACCEL   - m/s^2
  // - VECTOR_GRAVITY       - m/s^2
  imu::Vector<3> euler = bno.getVector(Adafruit_BNO055::VECTOR_EULER);
  
  /* Display the floating point data */
  Serial.print("X: ");
  Serial.print(euler.x());
  Serial.print(" Y: ");
  Serial.print(euler.y());
  Serial.print(" Z: ");
  Serial.print(euler.z());
  Serial.println("");
```

The data is printed to the serial port in the following format:

Vectors:
"VARIABLE_KEY_NAME,X_VALUE,Y_VALUE,Z_VALUE"

Individual Variables:
"VARIABLE_KEY_NAME,VALUE"

So

## Node Tutorial

[Node AOS]()

For each line sent to the serial monitor, the node grabs it using arduino.readline().

## List of Measurements
