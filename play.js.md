# Overview
This file contains most of the inner workings of the game and anything you can see on screen during the gameplay.

# Create and Update

## Create
Within the play state is the create function. This gets called when the game state is first called, therefore this function instantiates and assigns the game objects. 

The draws the appropriate map for the level in which the player is currently in when he launches the game. This is determined through the data saved in the browsers `localStorage`. Based on whether the user wants to start a new game or continue an old one the appropriate map is drawn along with score.

The player is placed on the map and his weapons are also created. Each weapon is created differently and has varying fire rates as set by `fireRate` property. The ammo is set when the weapon is created for example:
```
      this.handgun = game.add.weapon(7, 'bullet');
```
This assigns this adds a weapon to our game object, it assigns the bullet sprite to the one we loaded in `load.js`. The string `'bullet'` correlates to what we named it in that file. The first parameter is the ammo the user can carry before the player has to reload. In this case it is seven.

Within the create the enemies and regular vehicles are also instantiated.

## Update
This is the main update function, which is the game loop, it checks for collisions, updates movement on the map and listens for user input. By using `game.input.keyboard.isDown()` we which key is down and take the appropriate action, whether it be firing a gun or moving the player. 

In this update, we want the random cars to either stay on the same lane, or switch to other lanes. To do so and to avoid the cars move too frequently, we have used the simple method, which set one variable to keep counting, which is working a timer. Every time the variable that we set (in the code, we used variable named ‘k’ for random cars, and ‘m’ for enemies’ cars) equals to the value that we set, we apply the random movement to all the cars. To explains in another way, since the update function () occur approximately 60 times per second, then for random cars, they move every k == 300 or 300/60==5 seconds, and enemies’ cars m==15 or 15/60 == 0.25seconds.
The next main part of the update is checking for collisions. through the `collide` and `overlap` functions within the Phaser library we can determine which objects on screen are in contact with each other. By using the information from these functions we can take the desired actions, such as increasing score if a bullet collides with the enemy or decreasing health if the player collides with a normal vehicle.

# Player and Enemy objects

A new player object is instantiated with the x and y coordinates as parameters as follow, 
```
      this.player = new Player(playerX, playerY);
```
The object specifies which sprite belongs to the player through the `player.frame` property. The object contains other properties such as score, health, speed and animations. In addition, it also contains functions of its own, this includes `player.update` which updates players movement and the camera. This called from the main update function.

# Other functions
## move(b)
The move function takes an object and edits the velocity in both the x and y direction based on the objects yDest or xDest property. The `yDest` and `xDest` properties are where the object wants to go before the next update cycle. The move functions adjusts the objects velocity in the x and y keeping in account the objects speed to make to make it move.

## updateScore(b)
This functions takes the player object and updates the score in `localStorage`. This updates the score so it can be displayed on the leader board. The old score is popped off and the new score is popped on. This is done because the current games score is always on the top of the stack.

## nextLevel(player, noOfKills, curLevelInt)
This is called when the player reaches the end of map, this is determined by the following if statement
```
      if (this.player.y < 100){
        nextLevel(this.player, this.curLevel[8], this.curLevelInt);
      }
```
This is triggered when the players y co-ordinates are less than 100 and so it calls nextLevel passing in the player object, the number of kills required to win, and the current level as an integer. The function contains and a set of if-statements which determines whether to level-up or to stay on the same level. Accordingly the `condition` variable is assigned an integer. This variable is explained in more depth in [preLevel.js](https://github.com/LameLemon/CrimeHunter/wiki/preLevel.js). After the variable is assigned the `preLevel` state is started.

## addLanes(listOfLanes)
This functions is to set the number of lanes that we want the random cars to move along the X-Axis. The input of this function is an array of the lanes (X-Axis) that we want to set. If we have not set the lanes yet, it will simply take the array and set those as the valid lanes for the random cars’ movement; otherwise, it will go through the array to check for the lanes that we have not set.

## addRandomCars(civils, numberOfRandomCars, y)
What this function do is to add the random cars to game. It takes the object that we have created as a group, the number of cars that we want to appear on the street, and the starting Y-Axis of the car. For every car that we create, we assign its lane randomly from the array that we have created using addLane(), and its Y-Axis is deducted 150 for each car to give them some space from one another.  
