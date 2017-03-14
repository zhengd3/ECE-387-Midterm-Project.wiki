**Introduction**

The flex sensor is a variable resistor like no other. The resistance of the flex sensor increase as the body of the components bends. This type of sensor is commonly used in the Nintendo Power Glove. They can also be used as door sensors, robot whisker sensors, as well as primary components in creating sentient stuffed animals.

**How the sensor works**

One side of the sensor is printed with a polymer ink that has conductive particles embedded in it. When the sensor is straight, the particles give the ink a resistance of about 10K Ohms. when the sensor is bent away from the ink, the conductive particles move further apart from each other, hence increases the resistances; The bend sensor is generate from 
60K Ohms to 75K Ohms depending on the angle that it's bent.

**Objective**

My objective for this project is to use the flex sensor to light/fade two LEDs, displaying the resistance amount, as well as displaying the angle.

**Components**

The Components needed for this project are the following:

* Arduino Uno
* Breadboard
* Flex Sensor
* LEDs
* Resistors

**Calculating for the maximum voltage output**

To calculate for the maximum voltage output, I used Voltage divider formula: 

(Vout) = ((Vin) * ((R1) / (R1 + R2)))

whereas Vin is the 5V input from the Arduino Uno, R1 is the resistance amount from flex sensor, and R2 is the resistance amount for a constant resistor. 

**The Circuit**

The following is the circuit for this project. 
1. Connect 5V to VCC. 
2. GND to GND.
3. Connect Pin A0 to flex sensor.
4. Connect Pin 3 to red LED.
5. Connect Pin 6 to green LED.


**Issues**
