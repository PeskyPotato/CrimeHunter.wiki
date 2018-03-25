This file is responsible for displaying the information to the user right before the level starts. This information can include whether the player lost or won the previous level, what the next level and how many enemies to kill. 

In `play.js` when a level is completed it calls `preLevel.js` again, which displays the information for the next level or the same level if the user lost. When `preLevel.js` is called the `condition` variable is set. If the value set is `1` it means the player has won, so the text reads "You Won", if it is `2` it means the player died and if it is `3` it means the player did not kill all the enemies. This checked through an if statement, the `condition` variable is global and therefore can be accessed and edited from both preLevel and play. 

A five second delay is added through `game.time.events.add(Phaser.Timer.SECOND * 5, fadePicture, this);` after 5 seconds it calls the function `fadePicture` which start the play state and the loop continues.
`