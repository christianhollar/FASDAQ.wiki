
Current GPS Sensor:  

[Geekstory BN-220 Dual GPS Glonass Module Navigation TTL Level 9600bps + GPS Passive Antenna for Arduino Raspberry Pi Pixhawk F3 CC3D Betaflight F4 Flight Control ](https://www.amazon.com/dp/B07PRDY6DS/ref=pe_386300_440135490_TE_item) 

![image](https://user-images.githubusercontent.com/79064222/165119599-afc0c43a-4cb3-4ca4-87f4-654b9887ddcd.png)

The String output comes in NMEA sentences.

## Node Tutorial ##

For each line sent to the serial monitor, the node grabs it using arduino.readline(). The NMEA sentence String delivered will be in a format like this:

$GPRMC,220516,A,5133.82,N,00042.24,W,173.8,231.8,130694,004.2,W*70

The first thing the node does is see what type of NMEA sentence it has received using a series of if statements. If the nodes is only looking for "GPGGA" and "GNRMC" sentences, then the following if statements will be included:
`if "GPGGA" in data:`
`if "GNRMC" in data:`
where data is the current line under evaluation. 