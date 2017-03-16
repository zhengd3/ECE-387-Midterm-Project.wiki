![](https://github.com/zhengd3/ECE-387-Midterm-Project/blob/master/Pictures/Project%20picture.png)

[Video Demo](https://youtu.be/7smZgGF9QUw)

# **Introduction**
The flex sensor is a variable resistor like no other. The resistance of the flex sensor increase as the body of the components bends. This type of sensor is commonly used in the Nintendo Power Glove. They can also be used as door sensors, robot whisker sensors, as well as primary components in creating sentient stuffed animals.

# **How the sensor works**
One side of the sensor is printed with a polymer ink that has conductive particles embedded in it. When the sensor is straight, the particles give the ink a resistance of about 10K Ohms. when the sensor is bent away from the ink, the conductive particles move further apart from each other, hence increases the resistances; The bend sensor is generate from 
60K Ohms to 75K Ohms depending on the angle that it's bent.

# **Objective**
My objective for this project is to use the flex sensor to light/fade two LEDs, displaying the resistance amount, as well as displaying the angle.

# **Components**
The Components needed for this project are the following:

* Arduino Uno
* Breadboard 
* Flex Sensor
* LEDs
* Resistors

![](https://github.com/zhengd3/ECE-387-Midterm-Project/blob/master/Pictures/Components.png)

# **Calculating for the maximum voltage output**
To calculate for the maximum voltage output, I used Voltage divider formula: 

![(Vout) = ((Vin) * ((R1) / (R1 + R2)))](https://github.com/zhengd3/ECE-387-Midterm-Project/blob/master/Pictures/Formula.png)

![](https://github.com/zhengd3/ECE-387-Midterm-Project/blob/master/Pictures/Voltage%20Divider.png)

whereas:
* Vin is the 5V input from the Arduino Uno
* R1 is the resistance amount from flex sensor
* R2 is the resistance amount for a constant resistor. 

***

The data table below is what I used to calculate the voltage output:

![](https://github.com/zhengd3/ECE-387-Midterm-Project/blob/master/Pictures/Voltage%20Data%20Table.png)

* The first column is R2. It is incremented by 1000 Ohm.
* The second column is R1 when it's straight (~10K Ohm). I used the formula above to calculate the voltage output.
* The third column is R1 when it's bend (~60K Ohm). Again, I used the formula above to calculate the voltage output.
* The fourth column is the difference between R1 (bend) and R1 (straight).

As highlighted with the red box; the maximum amount of voltage is when R2 is from 24K Ohm to 25K Ohm, which produces a voltage of about 2.1 V.

# **The Circuit**
![](https://github.com/zhengd3/ECE-387-Midterm-Project/blob/master/Pictures/The%20Circuit.png)

The following is the circuit for connecting one LED and flex sensor. (The second LED should be exactly the same)
1. Connect 5V to VCC. 
2. GND to GND.
3. Connect Pin A0 to flex sensor along with a 24400 Ohm resistor.
4. Connect Pin 3 to 1K Ohm resistor that is connected to the red LED.
5. Connect Pin 6 to 1K ohm resistor that is connected to the green LED.

# **The Code**

![](https://github.com/zhengd3/ECE-387-Midterm-Project/blob/master/Pictures/Lighting%20up%20LED.png)

The picture above shows the code on how to light up the led:

**How it works:**

First it reads the analog value from the flex sensor in the line:
* value = analogRead(flexPin);

Then it maps the analog values to PWM values in the following lines:
* int valueR = map(value, 50, 700, 0, 255); //(Red LED)
* int valueG = map(value, 700, 250, 0, 255); //(Green LED)

Lastly, it sends PWM value to LED:
* analogWrite(ledPinR, valueR);          //Send PWM value to Red LED
* analogWrite(ledPinG, valueG);          //Send PWM value to Green LED

***

![](https://github.com/zhengd3/ECE-387-Midterm-Project/blob/master/Pictures/Displaying%20Resistance%20and%20Angle.png)

The picture above is the code for displaying resistance amount and bend angle (Added Value):

**How it works:**

First it reads the analog value:
* value = analogRead(flexPin);

Then it calculates the voltage by using the analog value multiply by VCC and then divided by 1023:
* float Voltage = value * VCC / 1023.0; (Analog value ranges from 0 to 1023) 

Next, to find the resistance amount, divide VCC by the voltage and then subtract 1 from it, then take that number and multiply by the constant resistor (R2):
* float Resistance = R2 * (VCC / Voltage - 1.0);

To find the angle, all it needs to be done is to map the resistance amount calculated in previous step, the resistance amount when it's straight, the resistance amount when it's bend, and the angle from 0 degrees to 180 degrees:
* float angle = map(Resistance, Straight, Bend, 0, 180.0);

Finally to print out the resistance amount and bend angle do the following:
* Serial.println("Resistance: " + String(Resistance) + " ohms");
* Serial.println("Bend Angle: " + String(angle) + " degrees");

You can go to the left side panel in the Arduino Editor and click on Serial Monitor to see the results. It should look something like the following:

![](https://github.com/zhengd3/ECE-387-Midterm-Project/blob/master/Pictures/Result.png)

# **Issues/Challenges**
My original objective for the project it to toggle on and off multiple LEDs depending on what angle it's bend, however do to the fact that the sensor itself have a tolerance of about + or - 30%, it is quite difficult for me to manage this objective, therefore I decided to make one LED fade and the other light up when sensor is straight, and vice versa when it's bend, as well as displaying the resistance amount and bend angle.

Some challenges that I've came across are figuring out the right amount of resistance for the LEDs and flex sensors. when I put too much resistance, the light became too dim, vice versa when I put too little resistance, the light won't turn off all the way. At last, I used the voltage divider formula to figure out the resistor for the sensor, and 1K Ohm resistors for both LEDs.

One other challenge I had is identifying the analog values (ADC) for each LEDs. After trying multiple combination for the values, I finally manage to get it to work properly. 

# **Citation**
* [Source 1](http://www.instructables.com/id/How-to-use-a-Flex-Sensor-Arduino-Tutorial/?ALLSTEPS)
* [Source 2](https://www.youtube.com/watch?v=4RO0KdsH93o)
* [Source 3](https://www.youtube.com/watch?v=WKUfcxjvUI4)
