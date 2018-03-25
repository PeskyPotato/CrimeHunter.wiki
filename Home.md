# Code Description
Crime Hunter is a two-dimensional top-down game written in JavaScript using the Phaser framework. The code for this project is split up into multiple JavaScript files, below are a list of these files. Clicking on any one of them will give you a more in depth view of what the code in that file does.

## Overview
In short, `game.js` starts the canvas and adds all the states of the game then calls `boot.js`. In this file the game is launched and `load.js` is called. This file is responsible for loading all the assets required for the game after doing so it calls `title.js`. This file is where the title screen is located, from here the user can start the game, which navigates over to `preLevel.js`. In here the level information is displayed for the user, after five seconds `play.js` is started which begins the game.

## Files
* [boot.js](https://github.com/LameLemon/CrimeHunter/wiki/boot.js)
* [game.js](https://github.com/LameLemon/CrimeHunter/wiki/game.js)
* [load.js](https://github.com/LameLemon/CrimeHunter/wiki/load.js)
* [play.js](https://github.com/LameLemon/CrimeHunter/wiki/play.js)
* [preLevel.js](https://github.com/LameLemon/CrimeHunter/wiki/preLevel.js)
* [title.js](https://github.com/LameLemon/CrimeHunter/wiki/title.js)

[Team roles](https://github.com/LameLemon/CodeFarmer/wiki/Team-Roles)