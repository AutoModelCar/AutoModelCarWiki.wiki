# How to stable the model car version 2: just change the wire!

We need to change the wires on the model car. Because the current which flows through the wire is high (around 4 Ampere or some high picks for the servo motor). The wire which is used in the model car now is so thin and have high resistant. It makes the voltage from regulator to Odroid to be dropped from 5.2 volt to 4.6 volt, which cause to turn the camera , or other devices off.

So let's change the wires. Please be careful, we are changing the power cables and wrong connection which may cause to burn the devices on the car. **It takes around 3 hours, so be patient and do not do it in hurry.**

Fist buy wires which is **0,5 mm**. I tested with the wire from link below, you could find the same in your country.

https://www.conrad.de/de/mikrofonkabel-7-x-050-mm-schwarz-lappkabel-49900200-meterware-608510.html

**The smaller wire may have high resistance and bigger one may not be soldered and connected well to the connectors.**

## So follow the structure below to solder the wires:

### You see two regulators on the car. Remove the plastic shell of them. We will isolate them later again. 
![Figure 1: two regulators](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/Patch%20ModelcarV2/2.JPG)

### Find the output pins of the regulators.Disconnect the wires from output pins.  
![Figure 2:](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/Patch%20ModelcarV2/3.JPG)

### Disconnect the wires from BLDC-control board.
![Figure 3: ](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/Patch%20ModelcarV2/5-1.JPG)

### Put the regulators near the Odroid.

### Connect the new wires to the output pins. First find which pin is +5 and which pin GND. As you can see in the picture below the pink wire is connected +5 pin and gray wire is connected to GND.
![Figure 4: ](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/Patch%20ModelcarV2/7.JPG)
### Isolated the regulator again.
![Figure 5: ](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/Patch%20ModelcarV2/8.JPG)
### Make two long wires from Odroid to BLDC-control board, one for 5 volt and one for GND(0 volt). 
![Figure 5: ](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/Patch%20ModelcarV2/9.JPG)
### Cut the wire of the connector near the connection (this wire should be as short as possible.) It has high resistant. 
### Solder the the power wire to gather and Ground wire together. 
![Figure 5: ](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/Patch%20ModelcarV2/10.JPG)
### Connect the VCC(5 volt) and GND(0 volt) to the pin 2 and 1 in the BLDC-control board. 
![Figure 5: ](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/Patch%20ModelcarV2/13.JPG)
### Fix the regulators on the board. 
![Figure 5: ](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/Patch%20ModelcarV2/12.JPG)
### The white wire is for motor power which is above 12 volt and comes directly from Battery. Cut it near the push button, and solder a new 0,5 mm2 wire. 
![Figure 5: ](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/Patch%20ModelcarV2/6.JPG)
### Connect it again to the third pin of BLDC-control board. 
![Figure 5: ](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/Patch%20ModelcarV2/14.JPG)
### Check twice whole the connection. Now you can test the car and see how it works.
_________________________________________
# Put a 10 ohm resistor along the power wire of Servo motor.
![Figure : ](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/Patch%20ModelcarV2/servo1.JPG)
![Figure : ](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/Patch%20ModelcarV2/servo2.JPG)
![Figure : ](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/Patch%20ModelcarV2/servo3.JPG)
![Figure : ](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/Patch%20ModelcarV2/servo4.JPG)