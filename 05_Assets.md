- Resources (a folder that has all the resources for the game.)
* highscore.txt (the file that has the high scores list of the game)</br>
* SwinGame.icns
* SwinGame.ico
- Animations
•	splash.txt (the splash and explosion animation.)
•	startup.txt (SwinGame’s splash screen animation.)
-Bundles
•	FileDialog.txt (to load the images for file and folders, font for text in dialog, sound effect played on error and the actual panel.)
•	splash.txt (to load all of the resourced used by the splash screen.)
-Fonts (has various types of font that will be used in the game.)
•	arial.ttf
•	cour.ttf
•	ffaccess.ttf
•	maven_pro_regular.ttf
-Images (folder contains all images that will be used in the game.)
•	deploy.jpg
•	deploy_button_hl.png
•	deploy_dir_button_vert.png
•	deploy_play_button.png
•	deploy_randomize_button.png
•	discover.jpg
•	explosion.png
•	fdFile.png
•	fdFolder.png
•	FileDialog_Active.png
•	FileDialog_Background.png
•	FileDialog_Inactive.png
•	FileDialog_Scroll.png
•	FineDialog_ScrollSmall.png
•	loader_empty.png
•	loader_full.png
•	main_page.jpg
•	ship_deploy_horiz_1.png
•	ship_deploy_horiz_2.png
•	ship_deploy_horiz_3.png
•	ship_deploy_horiz_4.png
•	ship_deploy_horiz_5.png
•	ship_deploy_vert_1.png
•	ship_deploy_vert_2.png
•	ship_deploy_vert_3.png
•	ship_deploy_vert_4.png
•	ship_deploy_vert_5.png
•	splash.png
•	SplashBack.png
•	Swinburne.jpg
•	SwinGameAni.jpg
•	SwinGameAni.png
-Panels
•	FileDialog.txt (to load bitmaps for the panel.)
-Sounds
•	error.wav
•	hit.wav
•	horrordrone.mp3
•	lose.wav
•	sink.wav
•	SwinGameStart.ogg
•	SwinGameStart.wav
•	watershot.wav
•	winner.wav
scr (the collection of the game’s codes)
•	DeploymentController.vb (Use to make the deployment controller controls the player actions during the deployment phase. For example, handles user input for the deployment phase of the game, draws the deployment screen showing the field and the ships that the player can deploy, etc.)
•	DiscoveryController.vb (Use to make the battle is handled by the Discovery Controller. The examples of the function inside could be: handles input during the discovery phase of the game, escape opens the game menu, clicking the mouse will attack a location, attack the location that the mouse if over, draw the game during the attack phase, etc.)
•	EndingGameController.vb (Use to make the ending game controller is responsible for managing the interactions at the end of the game. The function example could be: draw the end of the game screen, show win/lose state.)
•	GameController.vb (Use to make the game controller is responsible for controlling the game, managing user input and displaying the current state of the game. The functions inside could be: Return the current state of the game, indicating which screen is currently being used, stop listening to old game once a new game is started, listens to the game grids for any changes and redraws the screen when the grids change, listen for attacks to completed, get the player to attack the indicated row and column.)
•	GameLogic.vb (Use to opens a new graphic window, loads resources, loops until the window close requested.)
•	GameResources.vb (Use to gets resources for the game. For example, gets a font, an image, a sound loaded in the resources.)
•	GameState.vb (Use to represent the state of the battleship game play. Use to control the actions and view displayed to the player. For example, the player is viewing the main menu, looking for high scores, altering the game settings, attempting to locate each other’s ships, the player has won (showing the victory screen), the player has quitted (show ending credits and terminate the game).)
•	HighScoreController.vb (Use to control displaying and collecting high score data. The functions inside could be loads the scores from high scores text file, save the scores back to the high scores text file, handle the user input during the top score screen.)
•	MenuController.vb (To handle the drawing and user interactions from the menus in the game (including the main menu, game menu, setting menu).)
•	UtilityFunctions.vb (To include a number of utility method for drawing and interacting with the mouse.)
-Model
•	AIHardPlayer.vb (is a type of player. AI that will know directions of ships when it has found w ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the Ai knows it has it multiple ships and will try to destroy all around tiles that have been hit.)
•	AIMediumPlayer.vb (is type of AI player where it will try and destroy a ship if it has found a ship.)
•	AIOption.vb (the different AI levels, could be easy, medium and hard)
•	AIPlayer.vb (a type of player than can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles)
•	AttackResult.vb (gives the result after a shot has been made.)
•	BatttleShipsGame.vb (controls a big part of the game. It will add the two players to the game and make sure that both players’ ships are all deployed before starting. It also allows players to shoot and swap turns between players. It will also check it players are destroyed.)
•	Direction.vb (to make the direction of the ship can be oriented to left/right or up/down.)
•	ISeaGrid.vb (defines the read only interface of a grid. Allows each player to see and attack their opponents grid.)
•	Player.vb (to set that player has its own _PlayerGrid, can see _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A player can also attach.)
•	ResultOfAttack.vb (to define the result of an attack. Could be hit, miss, destroyed, shot already and game over.)
•	SeaGrid.vb (the grid that appears upon which the ships are deployed. Is viewable via ISeaGrid interface as a read only grid. Can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.)
•	SeaGridAdapter.vb (allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.)
•	Ship.vb (defines that a ship has all the details about itself. For example, the ship name, size, number of hits taken and the location. It’s able to add tiles, remove, hits taken and if its deployed and destroyed.)
•	ShipName.vb (defines the names of all of the hips in the game, could be: none, tug, submarine, destroyer, battleship, aircraft carrier, etc.)
•	Tile.vb (defines that tile knows its location on the grid, if it is a ship and if it has been shot before.)
•	TileView.vb (defines the values that are visible for a given tile.)
tmp (currently has no files inside)
•	.gitignore (specifies intentionally untracked files to ignore.)
•	build.sh (to compile the whole program.)
•	clean.sh (to do its best to eradicate traces.)
•	contributors.txt (text fie that includes all the members/contributors’ names.)
•	out.log
•	README.md (file contains information about other files in a directory or achieve of the program.)
•	run.sh (to run the program.)
bin 
Debug (make a copy of the program that will be used for debug’s purpose)
•	battleships.exe
•	battleships.pdb
•	jpeg.dll
•	libfreetype-6.dll
•	libogg-0.dll
•	libpng12-0.dll
•	libpng13.dll
•	libtiff-3.dll
•	libvorbis-0.dll
•	libvorbisfile-3.dll
•	mikmod.dll
•	ogg.dll
•	SDL.dll
•	SDL_gfx.dll
•	SDL_image.dll
•	SDL_mixer.dll
•	SDL_net.dll
•	SDL_ttf.dll
•	SGSDK.dll
•	smpeg.dll
•	SwinGame.dll
•	zlib1.dll
Resources
•	highscore.txt
•	SwinGame.icns
•	SwinGame.ico
- Animations
•	splash.txt
•	startup.txt
-Bundles
•	FileDialog.txt
•	splash.txt
-Fonts
•	arial.ttf
•	cour.ttf
•	ffaccess.ttf
•	maven_pro_regular.ttf
-Images
•	deploy.jpg
•	deploy_button_hl.png
•	deploy_dir_button_vert.png
•	deploy_play_button.png
•	deploy_randomize_button.png
•	discover.jpg
•	explosion.png
•	fdFile.png
•	fdFolder.png
•	FileDialog_Active.png
•	FileDialog_Background.png
•	FileDialog_Inactive.png
•	FileDialog_Scroll.png
•	FineDialog_ScrollSmall.png
•	loader_empty.png
•	loader_full.png
•	main_page.jpg
•	ship_deploy_horiz_1.png
•	ship_deploy_horiz_2.png
•	ship_deploy_horiz_3.png
•	ship_deploy_horiz_4.png
•	ship_deploy_horiz_5.png
•	ship_deploy_vert_1.png
•	ship_deploy_vert_2.png
•	ship_deploy_vert_3.png
•	ship_deploy_vert_4.png
•	ship_deploy_vert_5.png
•	splash.png
•	SplashBack.png
•	Swinburne.jpg
•	SwinGameAni.jpg
•	SwinGameAni.png
-Panels
•	FileDialog.txt
-Sounds
•	error.wav
•	hit.wav
•	horrordrone.mp3
•	lose.wav
•	sink.wav
•	SwinGameStart.ogg
•	SwinGameStart.wav
•	watershot.wav
•	winner.wav


