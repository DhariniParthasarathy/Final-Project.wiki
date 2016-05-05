#Table of Contents

Given below is the table of contents for this page:     
1. [DRV2605 Assembly](#DRV2605-Assembly)      
2. [LCD Screen Assembly](#LCD-Screen-Assembly)    
3. [Push Button Assembly](#Push-Button-Assembly)    
4. [LED Assembly](#LED-Assembly)    
5. [Buzzer Assembly](#Buzzer-Assembly)    
6. [DRV2605 Wiring](#DRV2605-Wiring)     
7. [LCD Screen Wiring](#LCD-Screen-Wiring)    
8. [Push Button Wiring](#Push-Button-Wiring)   
9. [LED Wiring](#LED-Wiring)   
10. [Buzzer Wiring](#Buzzer-Wiring)   

#Assembly

### <a name="DRV2605-Assembly"></a>DRV2605 Assembly

To assemble the motor driver, please follow the instruction given [here](https://github.com/DhariniParthasarathy/Haptic-Feedback/wiki/ASSEMBLY-AND-WIRING). 

The final product will look like this:

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%208%20Soldering%20the%20motor.png)

### <a name="LCD-Screen-Assembly"></a>LCD Screen Assembly  

For the LCD Assembly, please look at the Fritzing image and schematic given below. The exact connections for this project will be given under 'Wiring' later on in this page. 

For more details, please visit [here](https://www.arduino.cc/en/Tutorial/HelloWorld). The tutorial takes you through how to properly wire and LCD and program it.

![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%208%20LCD%20Fritzing.png)
    
![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%209%20LCD%20Schematic.png)    

### <a name="Push-Button-Assembly"></a>Push Button Assembly

To connect a push button to the Arduino, we need three wires. 

* The first goes from one leg of the pushbutton through a pull-up 10k ohm resistor to the gnd.    
* The second goes from the corresponding leg of the pushbutton to the 5V supply.    
* The third connects to a digital I/O pin which reads the button's state.

### <a name="LED-Assembly"></a>LED Assembly

* To build the circuit for an LED, connect one end of a 220 ohm resistor to a digital I/O pin.   
* Then, connect the long leg of the LED (the positive leg, called the anode) to the other end of the resistor.   
* Connect the short leg of the LED (the negative leg, called the cathode) to the Arduino GND, as shown in the diagram and the schematic below.

![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%2012%20LED%20Schematic.png)    

### <a name="Buzzer-Assembly"></a>Buzzer Assembly

* To connect the buzzer to the Arduino, connect one end of the buzzer to gnd.   
* Connect the other end to a digital I/O pin. A Fritzing image is shown below.

![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%2013%20Buzzer%20Fritzing.png)

# Wiring

* Connect the 5V pin in the Arduino to one end of the breadboard to create a common 5V source.

* Connect a GND pin in the Arduino next to the 5V to create a common GND.

### <a name="DRV2605-Wiring"></a>DRV2605 Wiring

* Connect Vin in the DRV2605 to 5V.

* Connect GND in the DRV2605 to the common GND.

* Connect the SCL pin in the DRV2605 to Analog pin A5.

* Connect the SDA pin in the DRV2605 to Analog pin A4.

### <a name="LCD-Screen-Wiring"></a>LCD Screen Wiring

* LCD RS pin to digital pin 2   

* LCD Enable pin to digital pin 3   

* LCD D4 pin to digital pin 4   

* LCD D5 pin to digital pin 5   

* LCD D6 pin to digital pin 6   

* LCD D7 pin to digital pin 7   

* Additionally, wire a 10k pot to +5V and GND, with it's wiper (output) to LCD screens VO pin (pin3). A 220 ohm resistor is used to power the backlight of the display, usually on pin 15 and 16 of the LCD connector

### <a name="Push-Button-Wiring"></a>Push Button Wiring

In this project, we are using three push buttons. Let us call them the 'ramp button,' the 'buzz button,' and the 'burst button.' Connect the push button to ground the 5V as per the assembly instruction given above. 

* The digital I/O pin of the ramp button is 8.

* The digital I/O pin of the ramp button is 9.

* The digital I/O pin of the ramp button is 10.

### <a name="LED-Wiring"></a>LED Wiring

In this project, we use two LEDs. Let us call then 'red LED,' and 'green LED.' Connect the LED to ground and a resistor as per the assembly instructions.

* The digital I/O pin of the green LED is 13.

* The digital I/O pin of the red LED is 12.

### <a name="Buzzer-Wiring"></a>Buzzer Wiring

Connect the buzzer to ground as per the assembly instructions. 

* The digital I/O pin of the buzzer is 11.

# Entire Circuit

Here is a fritzing image of the entire circuit!

![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%2014%20Fritizing%20of%20project.png)

[NEXT: CODE AND DOWNLOADS](https://github.com/DhariniParthasarathy/Final-Project/wiki/D.-Code-and-Downloads)    
[PREVIOUS: MATERIALS AND DESCRIPTION](https://github.com/DhariniParthasarathy/Final-Project/wiki/B.-Materials-and-Description)