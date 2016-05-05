#Table of Contents

Here is the list of topics covered in this page:    
1. [Project Proposal](#Project-Proposal)    
2. [Game Setup](#Game-Setup)   
3. [Added Value](#Added-Value)

# <a name="Project-Proposal"></a>ECE 387 Final Individual Project Proposal

To reiterate, this project is built upon my midterm project, wherein I used a haptic motor driver to create different effects on a vibration motor based on the input from a flex sensor.

![](https://github.com/DhariniParthasarathy/Final-Project/blob/master/Pictures/Picture%2016%20Project%20Image.png)    

For my Final Individual project, I will be using the motor driver to create a memory game called 'BUZZER.'

In my midterm, I demonstrated that I could program the motor driver to create different effects on the vibration motor. I utilized that knowledge to create three different effects--a click, a steady buzz, and a burst of buzzes--that I could output through the vibration motor.

Here, I randomly create a sequence of outputs, where each output can be one of the three effects. This game asks you to remember the order in which the effects are outputted and then enter that order correctly. To do this, the user will hold the vibration motor in one hand, and input their order using push buttons.

There will be 7 levels in the game. In the first level, the output will be a sequence of 4. The output for the second level will be a sequence of 5, and so on until the tenth level where the output will be a sequence of 10. In order to pass a level, the user must correctly input the outputted sequence five times in a row. **The game is won when the user can get through all 7 levels without making a mistake.** 

If, at any point, the user inputs the sequence incorrectly, the game will end with a red LED lighting up and a buzzer sounding for 2 seconds.

# <a name="Game-Setup"></a>Game Setup

Here is what happens when a user plays the game. 

An LCD is used to provide instructions to the user. This tells them that the outputs have started, or asks them to input the sequence they remember, and gives them information on which level they are in.

The vibration motor will be held in the hand of the user. This is how the user will feel the outputted effects.

There are three push buttons, corresponding to each effect. The user will have to press the push buttons in the correct order to pass that set in the game.

There are two LEDs. A green LED that tells the user it is time to remember the sequence and input it, and a red LED that lights up when the user has lost the game.

Finally, there is a buzzer that sounds if the user loses the game.

#<a name="Added-Value"></a>Added Value

For the final project, the value I added was in creating and programming the game. I connected all the different electronic components together and then programmed the microcontroller to effectively use them. While I did reference a lot of code samples to learn how to connect and use the different components, I wrote the final code for this project from scratch.

[NEXT: MATERIALS AND DESCRIPTION](https://github.com/DhariniParthasarathy/Final-Project/wiki/B.-Materials-and-Description)    
[PREVIOUS: HOME](https://github.com/DhariniParthasarathy/Final-Project/wiki)