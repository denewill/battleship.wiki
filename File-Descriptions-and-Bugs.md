**File Descriptions:**

battleships main folder:

build.sh -> _used to build the repository on git bash_

run.sh -> _used to run the repository on git bash_

contributors.text -> contains the names of the people who build the initial battleships program


src folder :     -> contains the .vb files used in the program

DeploymentController.vb -> Handles user input for the Deployment phase of the game, involves selecting the ships, deploying ships, changing the direction of the ships to add, randomizing deployment, and then ending deployment

DiscoveryController.vb -> Handles the battle phase

EndingGameController.vb -> Manages interactions at the end of the game

GameController.vb -> Responsible for controlling the game, managing user input, and displaying the current state of the game

GameLogic.vb -> Main program file, opens a new graphics window, loads resources, plays music, and keeps the game in a loop as long as the player does not quit. If player quits, it stops the music, frees the resources used, and ends the game.

GameResources.vb -> Loads resources, fonts, images, sound effects, background music, loading and ending screens, intro sequences, and messages

GameState.vb -> represent the state of the Battleships game play. This is used to control the actions and view displayed to the player

HighScoreController.vb -> Controls displaying, collecting, and saving high score data into a file

MenuController.vb -> The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu

UtilityFunctions.vb -> This includes a number of utility methods for drawing and interacting with the mouse






**Bugs found:**
1. Cursor was not accurate in the ship placement page but is accurate on the randomize button, and the position change button can only be changed via buttons (solution idea: check UtilityFunctions file)
2. High scores are not updated after the game ends (solution idea: check HighScoreController file)


**Missing files:**