# Materials

Here is a list of all the components I used for this project:

1. [Arduino Uno](#Arduino-Uno)    
2. [DRV2605 Haptic Motor Driver](#DRV2605-Haptic-Motor-Driver)    
3. [Vibration Motor](#Vibration-Motor)    
4. [LCD Screen](#LCD-Screen)    
5. [Push Buttons](#Push-Button)    
6. [LEDs](#LEDs)    
7. [Buzzer](#Buzzer)  
8. Resistors  
9. Breadboard    
10. Wires    

# Description

And, here is a description of the materials:

## <a name="Arduino-Uno"></a>Arduino Uno

The Uno is a microcontroller board based on the ATmega328P. It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz quartz crystal, a USB connection, a power jack, an ICSP header and a reset button. It contains everything needed to support the microcontroller; simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started.

![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%205%20Arduino%20Uno.png)

## <a name="DRV2605-Haptic-Motor-Driver"></a>DRV2605 Haptic Motor Driver

The DRV2605L is a motor driver specifically designed to control haptic motors, such as vibration motors. This driver has the ability to have various effects when driving a vibrator motor. For example, ramping the vibration level up and down, 'click' effects, different buzzer levels, or even having the vibration follow a musical/audio input.  

This chip is controlled over I2C - after initialization, a 'string' of multiple effects can be strung together in the chips memory and then triggered to actuate in a row. The built in effects are much much nicer than just 'on' and 'off' and will make your haptic project way nicer feeling. There are a total of **117 effects** you can pick from, and you can 'string' up to **7** of them in a row!

![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%201%20DRV2605%201.png) | ![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%202%20DRV2605%202.png)
|---|---|
 
**Power Pins**

The motor driver/controller on the breakout requires 3-5V power. You can use either, whichever logic level you use on your embedded processor.

Vin - To power the board, give it the same power as the logic level of your microcontroller - e.g. for a 5V micro like Arduino, use 5V  

GND - common ground for power and logic

**I2C Pins**  

SCL - I2C clock pin, connect to your microcontrollers I2C clock line. This pin can be used with 3V or 5V logic, and there's a 10K pullup on this pin.  

SDA - I2C data pin, connect to your microcontrollers I2C data line. This pin can be used with 3V or 5V logic, and there's a 10K pullup on this pin.  

**Other!** 
 
IN/TRIG - This is a general purpose pin that can be used for a couple different uses. One use is to read analog audio in to control the audio-to-haptic code. Another use is to 'trigger' the effects to go rather than sending a I2C command.

## <a name="Vibration-Motor"></a>Vibration Motor

This tiny motor is perfect for near-silent, but most importantly, haptic indicators. With a 2-3.6V operating range, these units shake crazily at 3V. Once anchored to a PCB or within a pocket, the unit vibrates softly but noticeably. This high quality unit comes with a 3M adhesive backing and reinforced connection wires. This unit is perfect for our purposes with the gloves. The feedback is not too sudden, loud, or excessive. It vibrates softly, but noticeably, and can give appropriate feedback from our mouse.

![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%204%20Vibration%20Motor.png)


## <a name="LCD-Screen"></a>LCD Screen

In this project, I use the Liquid Crystal Display to give instructions to the user. 

![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%207%20LCD%20Screen.png)

The LCDs have a parallel interface, meaning that the microcontroller has to manipulate several interface pins at once to control the display. The interface consists of the following pins:

A **register select (RS)** pin that controls where in the LCD's memory you're writing data to. You can select either the data register, which holds what goes on the screen, or an instruction register, which is where the LCD's controller looks for instructions on what to do next.

A **Read/Write (R/W)** pin that selects reading mode or writing mode

An **Enable pin** that enables writing to the registers

**8 data pins (D0 -D7)**. The states of these pins (high or low) are the bits that you're writing to a register when you write, or the values you're reading when you read.

There's also a **display contrast pin (Vo)**, **power supply pins (+5V and Gnd)** and **LED Backlight (Bklt+ and BKlt-)** pins that you can use to power the LCD, control the display contrast, and turn on and off the LED backlight, respectively.

The process of controlling the display involves putting the data that form the image of what you want to display into the data registers, then putting instructions in the instruction register. The LiquidCrystal Library simplifies this for you so you don't need to know the low-level instructions.

## <a name="Push-Button"></a>Push Button

The push button is a component that connects two points in a circuit when you connect it. 

Depending on how the push button is connected, we can create conditions that perform a specific action. In this project, when the push button is unpressed, we read it as LOW, and when the push button is pressed, we read it as HIGH.

![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%2010%20Push%20Button.png)

## <a name="LEDs"></a>LED

In this project, I use LEDs to show the user when they have to input the sequence (using a green LED) and when they have lost the game (using a red LED).

![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%2011%20LED.png)

## <a name="Buzzer"></a>Buzzer

In this project, I used the buzzer to emit a sound when the user lost the game. This sounds plays for 2 seconds before the game ends.

[NEXT: ASSEMBLY AND WIRING](https://github.com/DhariniParthasarathy/Final-Project/wiki/C.-Assembly-and-Wiring)     
[PREVIOUS: PROJECT PROPOSAL and ADDED VALUE](https://github.com/DhariniParthasarathy/Final-Project/wiki/A.-Project-Proposal-and-Added-Value)

# References    
* [Arduino Uno](https://www.arduino.cc/en/Main/ArduinoBoardUno)     
* [DRV2605 Breakout Motor Driver](https://learn.adafruit.com/adafruit-drv2605-haptic-controller-breakout/overview)     
* [Vibration Motor](https://www.sparkfun.com/products/8449)     
* [Arduino Push Button](https://www.arduino.cc/en/tutorial/pushbutton)       
* [Arduino LCD](https://www.arduino.cc/en/Tutorial/HelloWorld)      
* [Arduino LED](https://www.arduino.cc/en/tutorial/blink)