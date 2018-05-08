## Welcome to the Simon-says wiki!

This is a memory game that can be played on the Arduino. the Purpose of the game is to try to memorize each sequence that is played and guess it. Try and see how far you'll get. 
If you want to do this project on your own there are a few things you need.(Must know how to use basic Arduino pins and functions)

1. A Arduino kit. 
2. 4 LEDS
3. 4 10k Ohm Resistors.( or 1K Ohm)
4. 4 330 Ohm Resistors.
5. 4 Push Buttons.

# We'll take things step-by-step.
First you must turn on on 1 LED using a push button. 
choose a pin and connect that pin to the positive side of the LED. Then on the negative side you should have a 330 Ohm resistor connected to ground. To set up the button, one side should be connected to 5 volts and the others side to a pin of your choosing. the side with 5 volts must also have 10K Ohm resistor connected to ground. 
<img width="816" alt="screen shot 2018-04-21 at 6 15 42 pm" src="https://user-images.githubusercontent.com/15113992/39378373-35698d42-4a26-11e8-8ed4-abc06270eab9.png">

The code for this is pretty simple.


<img width="602" alt="screen shot 2018-04-21 at 6 15 55 pm" src="https://user-images.githubusercontent.com/15113992/39378205-ba8784b2-4a25-11e8-9b8b-c83df6a447dc.png">

The code should be something like this. 