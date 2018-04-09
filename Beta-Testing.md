
# Use Cases
## Check Score
As a gamer I will start the game by going to [crime-hunter.herokuapp.com](http://crime-hunter.herokuapp.com/) and pressing the “New Game” button on the title screen, this will be the first in a list of four buttons. Level 0 will begin and I can move using the forward, backward, left and right arrow keys. When I move the [police car (player)](https://i.imgur.com/ciFnPdO.png), I need to be careful not to collide with other vehicles, otherwise my health will be deducted due to the crash. Additionally, I can press the spacebar to shoot a bullet, and if it hits the [enemy (red car)](https://i.imgur.com/zO2AINx.png), my score will increase by 5; however, if it hits [NPC cars (blue cars)](https://i.imgur.com/q2Ifmuu.png) my score will be deducted by 5. The score can be viewed in the top left hand side of the game <a name="canvas">canvas</a>.
## Losing a level
As a gamer I will start the game by going to [crime-hunter.herokuapp.com](http://crime-hunter.herokuapp.com/) and pressing the “New Game” button on the title screen, this will be the first in a list of four buttons. Level 0 will begin and if I do not shoot the [enemies](https://i.imgur.com/zO2AINx.png) and use the forward, backward, left and right arrow keys to get to the end of the map, the point where the [police car (player)](https://i.imgur.com/ciFnPdO.png), the black and white vehicle with blue and red lights, cannot move forward anymore, I will lose and level 0 restarts. The level will be indicated by the black screen with the white text that says “Level 0” in the first line. The same rule applies when I move to higher levels where it will restart the level that I lose.

## Resume Game
As a gamer I will start the game by going to [crime-hunter.herokuapp.com](http://crime-hunter.herokuapp.com/) and pressing the “New Game” button on the title screen, this will be the first in a list of four buttons. Level 0 will begin and if I shoot the [enemy (red car)](https://i.imgur.com/zO2AINx.png) by pressing the spacebar, and move by driving behind it using the forward, backward, left, and right arrows keys. Once I get to the end of the map, where I cannot move any further up the road, I will get to level 1. Once I am placed on the road for level 1 with green trees on both sides of the road, if I refresh the web page using my browser and click the “Play” button, the second in the list of four buttons, I can resume the game from level 1. This is as indicated by the black screen with the white text that will say “Level 1” in the first line before the [police car (player)](https://i.imgur.com/ciFnPdO.png) is placed on the road. The same rule applies when I go to the higher level.

## Instructions
As a gamer I will view the instructions by going to [crime-hunter.herokuapp.com](http://crime-hunter.herokuapp.com/) and pressing the “Help” button, which will be the third in a list of four buttons. Then I will see a page describing what the game controls are to move my vehicle and shoot. The instructions will also tell me what to shoot at to get points and proceed to the next level. Once I am done reading the instructions, I will be able to click the rectangular “Back” button at the bottom of the instructions to get me to the previous page with the four buttons and the title “Crime Hunter!”.

# Test Cases

## Check Score
* Target
    * The target is to check if the score increases by five when the bullet comes in contact with the the [enemy (red car)](https://i.imgur.com/zO2AINx.png).

* Testing Procedure
    * On [crime-hunter.herokuapp.com](http://crime-hunter.herokuapp.com/) locate the light turquoise “New Game” button with black text right under the title “Crime Hunter!” and click it. A black screen with white text will appear indicating you are starting “Level 0”. Once the map appears the [police car (player)](https://i.imgur.com/ciFnPdO.png) will be placed on the road between the two dirt paths. You can use the forward, backward, left and right arrow keys to move towards the [enemy (red car)](https://i.imgur.com/zO2AINx.png), when you are behind the [red car](https://i.imgur.com/zO2AINx.png), press the spacebar to shoot a bullet.

* Expected Outcome
    * When you see the black bullet leave the [police car (player)](https://i.imgur.com/ciFnPdO.png) and come in contact with the [enemy (red car)](https://i.imgur.com/zO2AINx.png)  the [enemy (red car)](https://i.imgur.com/zO2AINx.png) will disappear and your score will increase by five. The score can be viewed on the top left hand side of the game canvas.

## Resume Game
* Target
    * The target is to test the process of resuming an unfinished game by refreshing the game and see if the player is in the same level as right before refreshing it.

* Testing Procedure
    * Similarly to the “Check Score’ test, on [crime-hunter.herokuapp.com](http://crime-hunter.herokuapp.com/) locate the light turquoise “New Game” button with black text right under the title “Crime Hunter!” and click it. A black screen with white text will appear indicating you are starting “Level 0”. Once the map appears the [police car (player)](https://i.imgur.com/ciFnPdO.png) will be placed on the road between the two dirt paths. You can use the forward, backward, left and right arrow keys to move towards the [enemy (red car)](https://i.imgur.com/zO2AINx.png), when you are behind the [enemy (red car)](https://i.imgur.com/zO2AINx.png), press the spacebar to shoot a bullet. After you shoot the [enemy (red car)](https://i.imgur.com/zO2AINx.png), keep going forward avoiding the [blue vehicles](https://i.imgur.com/q2Ifmuu.png) and moving around it using the left and right arrow keys. Once you cannot drive forward anymore you have reached the end of the map and a black screen appears indicating you are about to begin “Level 1”. Once you are placed on the map, refresh the page and click the second light turquoise “Play” button.

* Expected Outcome
    * After pressing the “Play” button a black screen appears stating you are in “Level 1” and the [police car (player)](https://i.imgur.com/ciFnPdO.png) will be placed at the start of the map on the road between the green sides.

# Footnotes

* <sup>[1](#canvas) Game Canvas </sup>
