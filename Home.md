Welcome to the SparkTunes wiki!

#SparkTunes
The last project by the 2015-16 Spark Team! :(

## Pin Mappings
* Row transistors: [14 - 21], [8-13] & [A8] (15 transistors)
* Column transistors: [22, 24, ... ,36], [38, 40, ... 52], [21, 23, ... ,35], [37, 39, ... , 53]
* Bypass transistor: A15,
* LED strips (connected in series): 6
* Button: 7,
* 1M Pot: A0  

## Diagnostics
Your go to guide for doing hardware or software diagnostics...

### Hardware
* Switch brightness are dim and progressively get brighter as more switches in that row are turned on- make sure bypass transistor is connected to the Arduino (i.e it isn't floating)
* Power resistors are hot- that's normal.
* Signals from Arduino fluctuate- poor connection and/or NMOS transistor is busted
* Row should not be on- PMOS transistor is bustedf 

### Software
* Pygame starts to distort noise played- likely hood that you used all your channels beforehand and pygame decided to do it's own thing. Look for an error 
* Serial port not found- check that the port path (as a string) is correct. *Note: the path names vary depending on OS

## Hours
Countless of hours (and weekends) were spent at 256 McCaul and the SF Atrium. I estimate +48 hours. #achievementunlocked