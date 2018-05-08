## First things first

First in my code  I. created a function called void play_seq(int j). This function is void because it isn't supposed to return anything. In the function I used Arduino's random number generator (rand) to generate a random number between 1 and 5. Then I also assigned a different number to each LED using an if statement, LED 1 had the number 1, LED 2 had the number 2 and so on. if the random number generator generated a 4, The forth LED would come on. this function play_seq had perimeters of int j this would implement the amount of random lights that will turn on in the sequence. This is Also related to the level a person in on in the game.

<img width="502" alt="screen shot 2018-04-29 at 7 45 03 pm" src="https://user-images.githubusercontent.com/15113992/39412163-e3af0a42-4be5-11e8-9151-61091103361e.png">

## Next step

After that, I created another function called int guess_seq(). The basic functionalities of this function was to take the users input and also play a tone base on the button pressed. In this function I also assigned all the LEDS to a number. these numbers we exactly the same as in the first function (LED 1 With BUTTON 1 had the number 1 assigned to it) If button 1 was pressed LED 1 would be turned on and a tone would also play. After the button is pressed the number corresponding to it would be return from the guess_seq.

<img width="499" alt="screen shot 2018-04-29 at 7 57 39 pm" src="https://user-images.githubusercontent.com/15113992/39412271-d9985052-4be7-11e8-8081-32cb04441a3c.png">

## Finally...

In the void loop function I put everything together. First I wrote a for loop for the levels form 4 to 20. So the maximum number of random flashes in a sequence is 20. After that I called my play_seq function that took the parameters of the for loop. Then I made while loop with nothing written inside to stall the loop so the user can enter their guess for the sequence. every time the user enters a button input, the while loop will exit and the button input is compared to the original created sequence.  There is a for loop that also takes in the same parameters of the first for loop so the user can guess the whole sequence. If the user is able to guess the sequence correctly, the level is increase and the number of random flashes are increase. If the use makes even a single mistake, the game is exited and all the lights flash on to indicate a lose. 

<img width="503" alt="screen shot 2018-04-29 at 8 18 31 pm" src="https://user-images.githubusercontent.com/15113992/39412468-bc61b264-4bea-11e8-979f-e7b8e3ecd9e2.png">

Since the Arduino processing  speed is so fast, I needed to make another function to slow things down. The function void check() stalls the program until the led is turned off. if this function was not inplemented the user would fail every-time. for the one second the user presses the button the function would have ran for like 4  times. If the player fails the void lose function is implemented which flashes all the lights and plays a long tone. if the player guesses the sequence right, the Void win function is implemented which  blinks all the lights and they go the the next level where they get and extra led blink added to the sequence each time. After every 2 levels the time between each led blink increases making it more challenging as the player progresses. 


Here is a rough schematic diagram of the circuit

<img width="868" alt="screen shot 2018-05-02 at 2 17 12 pm" src="https://user-images.githubusercontent.com/15113992/39541793-bc974056-4e14-11e8-885b-62d575f17812.png">