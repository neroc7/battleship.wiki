Controllers

DeploymentController - Controls the placement of ships
DiscoveryController - Controls the battle phase of the game
EndingGamecontroller - Controls the interactions at the end of the game
GameController - Controls the game, state of the game and user input
GameLogic - Handles the opening and closing of the overall game resources
GameResources - Handles the loading of each resource used in the game
GameState - Represents the current state of the game, controls actions and views
HighScoreController - Controls the high scores
MenuController - Controls the menus within the game
UtilityFunctions - Utility methods for drawing and interacting with the mouse

Model

AIHardPlayer - AI for the hard option a user plays against
AIMediumPlayer - AI for the medium option a user plays against
AIOption - Enumeration for the different AI options
AIPlayer - Can readonly deploy ships and is able to generate coordiantes and shoot at tiles
AttackResult - Gives the result after a shot has been made
BattleShipsGame - This controls the game, adds two players and makes sure all ships are deployed, allows shooting and swapping turns
Direction - Enumeration for the direction of the ship
ISeaGrid - Defines the readonly grid and allows each player to see and attack opponents grid
Player - the players grid
ResultOfAttack - Enumeration for the result of an attack
SeaGrid - The grid upon which ships are deployed
SeaGridAdapter - Changes the grid into their apporiate views
Ship - Information on the details of a ship
ShipName - Enumeration for the type of ships
Tile - Indivudual tile on a grid, knows its details
TileView - Enumeration for the type of tile

None of the files contain TODO, BUG or FIXME comments