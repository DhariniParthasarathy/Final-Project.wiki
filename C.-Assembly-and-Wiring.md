# DRV2605 Assembly

To assemble the motor driver, please follow the instruction given [here](https://github.com/DhariniParthasarathy/Haptic-Feedback/wiki/ASSEMBLY-AND-WIRING). 

The final product will look like this:

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%208%20Soldering%20the%20motor.png)

# LCD Screen Assembly  

For the LCD Assembly, please look at the Fritzing image and schematic given below. The exact connections for this project will be given under 'Wiring' later on in this page. 

For more details, please visit [here](https://www.arduino.cc/en/Tutorial/HelloWorld). The tutorial takes you through how to properly wire and LCD and program it.

![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%208%20LCD%20Fritzing.png)
    
![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%209%20LCD%20Schematic.png)    

# Push Button Assembly

To connect a push button to the Arduino, we need three wires. 

* The first goes from one leg of the pushbutton through a pull-up resistor to the gnd.    
* The second goes from the corresponding leg of the pushbutton to the 5V supply.    
* The third connects to a digital I/O pin which reads the button's state.

# LED Assembly

* To build the circuit, connect one end of the resistor to a digital I/O pin.   
* Then, connect the long leg of the LED (the positive leg, called the anode) to the other end of the resistor.   
* Connect the short leg of the LED (the negative leg, called the cathode) to the Arduino GND, as shown in the diagram and the schematic below.

![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%2012%20LED%20Schematic.png)    

# Buzzer Assembly

* To connect the buzzer to the Arduino, connect one end of the buzzer to gnd.   
* Connect the other end to a digital I/O pin. A Fritzing image is shown below.

![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%2013%20Buzzer%20Fritzing.png)

# Wiring

* Connect the 5V pin in the Arduino to one end of the breadboard to create a common 5V source.

* Connect a GND pin in the Arduino next to the 5V to create a common GND.

### DRV2605 Wiring

* Connect Vin in the DRV2605 to 5V.

* Connect GND in the DRV2605 to the common GND.

* Connect the SCL pin in the DRV2605 to Analog pin A5.

* Connect the SDA pin in the DRV2605 to Analog pin A4.

### LCD Wiring

* LCD RS pin to digital pin 2   
* LCD Enable pin to digital pin 3   
* LCD D4 pin to digital pin 4   
* LCD D5 pin to digital pin 5   
* LCD D6 pin to digital pin 6   
* LCD D7 pin to digital pin 7   
* Additionally, wire a 10k pot to +5V and GND, with it's wiper (output) to LCD screens VO pin (pin3). A 220 ohm resistor is used to power the backlight of the display, usually on pin 15 and 16 of the LCD connector

### Push Button Wiring
### LED Wiring
### Buzzer Wiring

# Entire Circuit

[NEXT: CODE AND DOWNLOADS](https://github.com/DhariniParthasarathy/Final-Project/wiki/D.-Code-and-Downloads)    
[PREVIOUS: MATERIALS AND DESCRIPTION](https://github.com/DhariniParthasarathy/Final-Project/wiki/B.-Materials-and-Description)