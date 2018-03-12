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

[F]

# Player

# Enemies

# NPC


