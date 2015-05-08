#Mario
In the original Mario game you have to go from the start of the game field to the end game field, and in the end free the princess. While doing so you collect coins and have to avoid getting killed by mushrooms, turtles and carnivorous flowers and other enemies.

In our Mario game you have to go to the mystery star to win, but at the same time you have to avoid being killed by the enemies the Goombas who are walking around. You are not able to kill the Goombasa by jumping on them like in the original Mario game, so you have to jump over them.
You control Mario either with the AD buttons or with the left and right arrow buttons and use the space button to jump.  

## Structure
First we will explain what is inside a folder there can either be more folders, classes or images. We will start by going into the classes and then one folder at a time. If there are more than one class in a folder, then all of the classes will be explained before going on, or back to the other folders. E.g. does the game folder have 1 class and 3 folders in it. So the class will be explained, then one of the folders E.g. Element and since it has 3 classes in it, then all of those will be explained and then we go back and explain all that is in e.g. physics.

Inside the game folder there is 1 class and 3 other folders: elements, Physics and State.

The class was SimpleSlickGane
We use the SimpleSlick2D library in eclipse. Our main class lies in the game folder which contains the SimpleSlickGame class where we set the window width, height, name, amount of levels and the frames per seconds before starting the game.

In State folder there are only one class file called LevelState.

LevelState

In LavelState class imports from a lot of the other classes, so that it is able to draw the player, the enemies, the objective at their start positions. We also draw the background image and the tiles which is the ground our player walks around on. It is also in LevelSate the Game Over image and Win image are drawn if their boolean becomes true, which it does every time you go into an Goomba - Game Over, or a Objective - Win image. 

elements folder containes 3 java classes: Element, Enemy and Player

Element

Element inherited from LevelPbject. The Element class declared sprites, moveAnimation, facing, so all objects will to be right by default, moving =false, sccelerationSpeed=1, decelerationSpeed=1 and maxSpeed =1.
In setMovingAnimation it makes the animations for the moving objects e.g. enemy and player
and is making the image flipped when the objects go to the left. It is also in the element class the objects movements are declared before stopping, so they dont stop as hard as they could have. the players jump function are also declared and sat here by minus the y axis. In the bottom off the class is there the render function which draws the animations and are putting offsets on the y and x axis, meaning it is making the screen scroll along the map with the player in the center.

Player

the Player class inherited from Element class. in the player it fist sets a sprite as default image for the player, after that 3 other images are put into a loop which activates when the keyboard is activated. Variables as maximumSpeed, maximunFallSpeen, accelerationSpeed, decelerationSpeed are declared in element. Bounding XX
are implemented


Enemy

the enemy class also inherited from from element class. it is a lot like the player class, exept the enemy in the game never stands still, so there is no default image, only the animation with 3 images. Variables as maximumSpeed, maximunFallSpeen, accelerationSpeed, decelerationSpeed are also declared in element.
Bounding XX 

That was the last class in the element folder, so we go back and go into the Physics folder which has 3 classes, a BoundingShape class, a Physics class and a AABoundingRect class.

Physics

Here we make the collision which we put on the different objects in our game. We also make a boolean for when player collide with either star or with enemy, depending on which it is, a different image will spawn on the screen either game over screen or win screen.


### Made by:
Dina Madsen Smed,  Patrick Lehmann Hald and Theis Berthelsen