**File Descriptions:**

**battleships main folder:**

build.sh -> _used to build the repository on git bash_

run.sh -> _used to run the repository on git bash_

contributors.text -> contains the names of the people who build the initial battleships program

--------------------------------------------------------------------------------------------------------------------------

**src folder :     -> contains the .cs files converted from .vb files used in the program**

DeploymentController.cs -> Handles user input for the Deployment phase of the game, involves selecting the ships, deploying ships, changing the direction of the ships to add, randomizing deployment, and then ending deployment

DiscoveryController.cs -> Handles the battle phase

EndingGameController.cs -> Manages interactions at the end of the game

GameController.cs -> Responsible for controlling the game, managing user input, and displaying the current state of the game

GameLogic.cs -> Main program file, opens a new graphics window, loads resources, plays music, and keeps the game in a loop as long as the player does not quit. If player quits, it stops the music, frees the resources used, and ends the game.

GameResources.cs -> Loads resources, fonts, images, sound effects, background music, loading and ending screens, intro sequences, and messages

GameState.cs -> represent the state of the Battleships game play. This is used to control the actions and view displayed to the player

HighScoreController.cs -> Controls displaying, collecting, and saving high score data into a file

MenuController.cs -> The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu

UtilityFunctions.cs -> This includes a number of utility methods for drawing and interacting with the mouse

--------------------------------------------------------------------------------------------------------------------------
**Model folder: -> contains the .cs files converted from .vb files used in the game's logic**

AIHardPlayer.cs -> class vb file for AIHardPlayer, which inherits from AIPlayer class. This AI will know directions of  when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed, it will shoot the other way. If ship is still not destroyed, then the AI knows that it has hit multiple ships. Then will try to destroy all around tiles that have been hit.

AIMediumPlayer.cs -> class vb file for AIMediumPlayer, which inherits from AIPlayer class. The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship

AIOption.cs -> enumerator for different AI levels

AIPlayer.cs -> class vb file for AIPlayer, which inherits from Player class. It can randomly deploy ships. It also has the functionality to generate coordinates and shoot at tiles

AttackResult.cs -> class vb file for AttackResult, which gives the result after a shot has been made

BattleShipsGame.cs -> class vb file for BattleShipsGame, which controls a large part of the game. It will add the two players to the game and make sure that both players' ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if player ships are destroyed

Direction.cs -> enumerator for the directions a ship can be oriented

ISeaGrid.cs -> interface vb file for ISeaGrid, which is a read only interface of a Grid. This allows each player to see and attack their opponents grid

Player.cs -> class vb file for Player. Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attack

ResultOfAttack.cs -> enumerators for the result of an attack

SeaGrid.cs -> class vb file for SeaGrid, which is the grid upon which the ships are deployed. The grid is viewable via the ISeaGrid interface as a read only grid. This can be used in conjuncture with the SeaGridAdapter to  mask the position of the ships

SeaGridAdapter.cs -> class vb file for SeaGridAdapter which allows for the change in a sea grid view. Whenever a ship is presented, it changes the view into a sea tile instead of a ship tile

Ship.cs -> class vb file for ships. Ship has all the details about itself. For example the ship name, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed

ShipName.cs -> enumerator for names of all the ships in the game

Tile.cs -> class vb file for tiles. Tile knows its location on the grid, if it is a ship and if it has been shot before

TileView.cs -> enumerator for visible values for a given tile

--------------------------------------------------------------------------------------------------------------------------

**Resources folder: -> contains all the fonts, images, sounds, and animations used in the game**

highscores.txt -> contains all the highscores saved from previous games

--------------------------------------------------------------------------------------------------------------------------

**bin and Debug folder: -> output directory after the game has been compiled and built**

--------------------------------------------------------------------------------------------------------------------------

**Bugs found:**
1. Cursor was not accurate in the ship placement page but is accurate on the randomize button, and the position change button can only be changed via buttons (solution idea: check DeploymentController file, added - FIELD_TOP to DoDeployClick function)
2. High scores are not updated after the game ends (solution idea: check HighScoreController file, added SaveScores function at the end of the file)

--------------------------------------------------------------------------------------------------------------------------

**How much code has been documented:**

There have 26 page code have been converted form VB code to c# code, within the "battleships/src/" file and "battleships/src/Model/" file. Those code are work properly when it is VB code in windows system. Therefore, it should be work when the VB code converted to the C# code. In our group we have using the online tool to help us to convert the code. There have no problem between the conversation. For now, all the code are work properly as the C# code. By the way, the C# language is much harder than VB.net. That is because VB distinguishes program blocks in text mode, that is much more easy to read the code. The C# language need some more coding skill for reading the code.

--------------------------------------------------------------------------------------------------------------------------

**Missing files:**

1. siren.wav file is missing (solution idea: downloaded a siren.wav file, added it into the resources folder, and added it into the project resources)