# Welcome to the DP1_Battleship wiki!<br>

## <u> List of all files and description:<u><br>

***

**.gitignor:** used it to determine which files and directories to ignore, before making a commit <br>
**README.md:** README.md is used to generate the html summary at the bottom of projects<br>
**build.sh:** Compiling the sources contained in the repository<br>
**clean.sh:** Remove unnecessary files<br>
**contributors.txt:** text file contained the contributor names<br>
**run.sh:** Execute the compiled package<br>

**Resources folder:** contained of animations, bundles, fonts, images, panel, sounds files of the project<br>
**Lib folder:** contained active code and SwinGame templates<br>
**SRC folder:**


GameLogic:
A basic setup of a gameloop which runs until the window is closed. It checks for input and calls the DrawScreen() function.


DeploymentController:
Handles movement(?) and Drawing Deployment, as well as containing a number of private consts, presumably measurements for onscreen buttons..


DiscoveryController:
Handles battle Phase. Selects where a player is to attack based on a point2D (mouse input).


EndingGameController:
Provides a win screen or a lose screen at the end of a game.


GameController:
Responsible for handling the user input and changing game states. Contains a lot of crucial functions like Attack(), etc.


GameResources:
Loads all the required assets such as fonts and images.


GameState:
Represents the game's state.


HighScoreController:
Responsible for collecting and displaying HighScore Data.


MenuController:
Handles menu interaction and the drawing of the menus.


UtilityFunctions:
Contains a variety of functions that help with drawing and some that help with mouse interaction.
