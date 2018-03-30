# autoGarden

## The Program
This program is used as a timing mechanism for a and hydroponic/aeroponic system controlling lighting and irrigation.
Lighting default is 13hrs ON in a 24hr cycle.
The water pump is ON for 1 minute every five minutes.

###There are three different buttons.
 - Button 1: Turns on/off the system.
 - Button 2: Changes time that motor is on. 3 different times: 30 secs, 60 secs, or 90 secs ON, in a 5 minute cycle.
 - Button 3: Changes time that LED is on. 6 different times: 11hrs, 12hrs, 13hrs, 14hrs, 15hrs ON, in a 24hr cycle.

###Future Improvements:
- To add a temperature and humidity sensor for better monitoring
- To create software over a network for remote access to the system changing motor timing and light timing
  as well as send information on humidity and temperature.

##Hardware System
The electrical system is adaptable to many different situations and types of hydroponic/aeroponic systems. The picture below shows a breadboard circuit with the connections. However, lighting and the motor are not properly represented in the picture as they were 
The materials used:
- 2x TIP120 Power Darlington transistors 60V 8A
- 1x Schottky Rectifer Diode 
- 1x Capacitor 100nf
- 1x [12V DC water motor pump](https://www.amazon.com/Docooler-Ultra-quiet-DC12V-Brushless-Submersible/dp/B00JWJIC0K/ref=sr_1_3?ie=UTF8&qid=1484272174&sr=8-3&keywords=12v+water+pump)
- [1 meter of 12V LED grow light strips](https://www.amazon.com/gp/product/B00WJZ0LNA/ref=oh_aui_detailpage_o00_s01?ie=UTF8&psc=1)
- 1x DC 12V power supply 

![](https://github.com/emper911/autoGarden/blob/master/TheCircuit.png)

##The Physical System

For my garden I decided to have two separate containers, one acting as a water reservoir and the other to hold the plants.
![](https://github.com/emper911/autoGarden/blob/master/theSystem.jpg)

I used a sprinkler irrigation system capable of watering 4 different plants. 
![](https://github.com/emper911/autoGarden/blob/master/water.jpg)
![](https://github.com/emper911/autoGarden/blob/master/waterNotSpraying.jpg)
![](https://github.com/emper911/autoGarden/blob/master/waterSpraying.jpg)

 


