# Code Description
Crime Hunter is a two-dimensional top-down game written in JavaScript using the Phaser framework. The code for this project is split up into multiple JavaScript files, below are a list of these files. Clicking on any one of them will give you a more in depth view of what the code in that file does.

## Setup
Clone the repository locally by executing `git clone https://github.com/LameLemon/CrimeHunter.git`. Any of the files can be edited within any text editor. 

To test the game when coding you can run host the game locally. The recommended way of doing this is through Python, any version will do. Navigate to the top folder in the CrimeHunter directory and run (Python 2) `python -m SimpleHTTPServer` or (Python 3) `python -m http.server`. Now in a browser go to `127.0.0.1:8000` to play the game.

## Overview
In short, `game.js` starts the canvas and adds all the states of the game then calls `boot.js`. In this file the game is launched and `load.js` is called. This file is responsible for loading all the assets required for the game after doing so it calls `title.js`. This file is where the title screen is located, from here the user can start the game, which navigates over to `preLevel.js`. In here the level information is displayed for the user, after five seconds `play.js` is started which begins the game.

# File Descriptions
## Files
* [boot.js](https://github.com/LameLemon/CrimeHunter/wiki/Developer-Documentation#bootjs)
* [game.js](https://github.com/LameLemon/CrimeHunter/wiki/Developer-Documentation#gamejs)
* [load.js](https://github.com/LameLemon/CrimeHunter/wiki/Developer-Documentation#bootjs)
* [play.js](https://github.com/LameLemon/CrimeHunter/wiki/Developer-Documentation#bootjs)
* [preLevel.js](https://github.com/LameLemon/CrimeHunter/wiki/Developer-Documentation#preLeveljs)
* [title.js](https://github.com/LameLemon/CrimeHunter/wiki/Developer-Documentation#titlejs)

## boot.js
The boot file initializes the Arcade Physics engine for our game within the create function. After doing so we proceed onto the next game state, `load.js`.

## game.js
The game starts with this file. The game object is created and linked to the div ID within `index.html`. This instantiated object Also contains the canvas size properties, anything that needs to be added, removed or edited will be done on this instance of the game object.

Within this file we also instantiate all of our game states. After all this is done we call on `boot.js`.

## load.js
The `load.js` file is responsible for loading all the in-game assets. This includes audio, sprites, maps and any other resources the game needs to run. This also displays the loading screen before the actual title screen is made available to the user. From here the program calls to the next game state `title.js`.

## play.js
### Overview
This file contains most of the inner workings of the game and anything you can see on screen during the gameplay.

### Create and Update

#### Create
Within the play state is the create function. This gets called when the game state is first called, therefore this function instantiates and assigns the game objects. 

The draws the appropriate map for the level in which the player is currently in when he launches the game. This is determined through the data saved in the browsers `localStorage`. Based on whether the user wants to start a new game or continue an old one the appropriate map is drawn along with score.

The player is placed on the map and his weapons are also created. Each weapon is created differently and has varying fire rates as set by `fireRate` property. The ammo is set when the weapon is created for example:
```
      this.handgun = game.add.weapon(7, 'bullet');
```
This assigns this adds a weapon to our game object, it assigns the bullet sprite to the one we loaded in `load.js`. The string `'bullet'` correlates to what we named it in that file. The first parameter is the ammo the user can carry before the player has to reload. In this case it is seven.

Within the create the enemies and regular vehicles are also instantiated.

#### Update
This is the main update function, which is the game loop, it checks for collisions, updates movement on the map and listens for user input. By using `game.input.keyboard.isDown()` we which key is down and take the appropriate action, whether it be firing a gun or moving the player. 

In this update, we want the random cars to either stay on the same lane, or switch to other lanes. To do so and to avoid the cars move too frequently, we have used the simple method, which set one variable to keep counting, which is working a timer. Every time the variable that we set (in the code, we used variable named ‘k’ for random cars, and ‘m’ for enemies’ cars) equals to the value that we set, we apply the random movement to all the cars. To explains in another way, since the update function () occur approximately 60 times per second, then for random cars, they move every k == 300 or 300/60==5 seconds, and enemies’ cars m==15 or 15/60 == 0.25seconds.
The next main part of the update is checking for collisions. through the `collide` and `overlap` functions within the Phaser library we can determine which objects on screen are in contact with each other. By using the information from these functions we can take the desired actions, such as increasing score if a bullet collides with the enemy or decreasing health if the player collides with a normal vehicle.

### Player and Enemy objects

A new player object is instantiated with the x and y coordinates as parameters as follow, 
```
      this.player = new Player(playerX, playerY);
```
The object specifies which sprite belongs to the player through the `player.frame` property. The object contains other properties such as score, health, speed and animations. In addition, it also contains functions of its own, this includes `player.update` which updates players movement and the camera. This called from the main update function.

### Other functions
#### move(b)
The move function takes an object and edits the velocity in both the x and y direction based on the objects yDest or xDest property. The `yDest` and `xDest` properties are where the object wants to go before the next update cycle. The move functions adjusts the objects velocity in the x and y keeping in account the objects speed to make to make it move.

#### updateScore(b)
This functions takes the player object and updates the score in `localStorage`. This updates the score so it can be displayed on the leader board. The old score is popped off and the new score is popped on. This is done because the current games score is always on the top of the stack.

#### nextLevel(player, noOfKills, curLevelInt)
This is called when the player reaches the end of map, this is determined by the following if statement
```
      if (this.player.y < 100){
        nextLevel(this.player, this.curLevel[8], this.curLevelInt);
      }
```
This is triggered when the players y co-ordinates are less than 100 and so it calls nextLevel passing in the player object, the number of kills required to win, and the current level as an integer. The function contains and a set of if-statements which determines whether to level-up or to stay on the same level. Accordingly the `condition` variable is assigned an integer. This variable is explained in more depth in [preLevel.js](https://github.com/LameLemon/CrimeHunter/wiki/preLevel.js). After the variable is assigned the `preLevel` state is started.

#### addLanes(listOfLanes)
This functions is to set the number of lanes that we want the random cars to move along the X-Axis. The input of this function is an array of the lanes (X-Axis) that we want to set. If we have not set the lanes yet, it will simply take the array and set those as the valid lanes for the random cars’ movement; otherwise, it will go through the array to check for the lanes that we have not set.

#### addRandomCars(civils, numberOfRandomCars, y)
What this function do is to add the random cars to game. It takes the object that we have created as a group, the number of cars that we want to appear on the street, and the starting Y-Axis of the car. For every car that we create, we assign its lane randomly from the array that we have created using addLane(), and its Y-Axis is deducted 150 for each car to give them some space from one another.

## preLevel.js

The `preLevel.js` file is created to display the level information before the start of a level. This includes how many enemies must be killed, whether the player lost or won and which level is about to start. The preLevel gets this information from the `play.js` file in a global variable declared in `preLevel.js` called `condition`. If the player has died the variable is set to 2, and the level restarts. If the variable is set to 1 it means the player has won and the next level is started. Lastly, if the variable is a 3 it means the player has failed to kill the required amount of enemies and has to restart the level.

The delay for the text objects is set by using `game.time.events.add(Phaser.Timer.SECOND * 5, fadePicture, this);`. Here the delay is set to five seconds and after the time period is over `fadePicture` is called and this starts the play state.

## title.js
The `title.js` file is responsible for displaying the title screen. In it's `create` function the script takes the score and level from the browser data using `localStorage`. If these values are undefined it means the user is playing the game for the first time and therefore starts at level 0. If not it sets the current level to the last level the user stopped at in lines 21 to 25. 

The `titleAction` function deals with what the user clicks on screen. It places the buttons like so, `playBut = game.add.button(200, 100, 'playButton', playAction, this, 2, 1, 0);` where the first two parameters are the x and y co-ordinates, followed by the name given in `load.js` for the image followed by which function it should divert to when clicked. In this case the 'Play' button is placed at (200,100) and calls the playAction function when the button is pressed. This function starts the game.

The `scoreAction` function creates the leader board using the scores retrieved from memory in the first part of the code. The board is designed by [@DeV1doR](https://github.com/DeV1doR/phaser.scoreboard). Firstly, all previous buttons are cleared from the screen,using the `kill()` function. Next the score board is created and the back buttons is added.

If the 'play' button is clicked the next game state is started using `game.state.start('preLevel');`.
