- **Resources (a folder that has all the resources for the game.)**<br>
** highscore.txt (the file that has the high scores list of the game)<br>
** SwinGame.icns <br>
** SwinGame.ico

- Animations<br>
** splash.txt (the splash and explosion animation.)<br>
** startup.txt (SwinGame’s splash screen animation.)<br>

- Bundles<br>
** FileDialog.txt (to load the images for file and folders, font for text in dialog, sound effect played on error and the actual panel.)<br>
** splash.txt (to load all of the resourced used by the splash screen.)

- Fonts (has various types of font that will be used in the game.) <br>
** arial.ttf <br>
** cour.ttf <br>
** ffaccess.ttf<br>
** maven_pro_regular.ttf

- Images (folder contains all images that will be used in the game.)<br>
** deploy.jpg <br>
** deploy_button_hl.png<br>
** deploy_dir_button_vert.png<br>
** deploy_play_button.png<br>
** deploy_randomize_button.png<br>
** discover.jpg<br>
** explosion.png<br>
** fdFile.png<br>
** fdFolder.png<br>
** FileDialog_Active.png<br>
** FileDialog_Background.png<br>
** FileDialog_Inactive.png<br>
** FileDialog_Scroll.png<br>
** FineDialog_ScrollSmall.png<br>
** loader_empty.png<br>
** loader_full.png<br>
** main_page.jpg<br>
** ship_deploy_horiz_1.png<br>
** ship_deploy_horiz_2.png<br>
** ship_deploy_horiz_3.png<br>
** ship_deploy_horiz_4.png<br>
** ship_deploy_horiz_5.png<br>
** ship_deploy_vert_1.png<br>
** ship_deploy_vert_2.png<br>
** ship_deploy_vert_3.png<br>
** ship_deploy_vert_4.png<br>
** ship_deploy_vert_5.png<br>
** splash.png<br>
** SplashBack.png<br>
** Swinburne.jpg<br> 
** SwinGameAni.jpg<br>
** SwinGameAni.png<br>

- Panels<br>
** FileDialog.txt (to load bitmaps for the panel.)

- Sounds
** error.wav<br>
** hit.wav<br>
** horrordrone.mp3<br>
** lose.wav<br>
** sink.wav<br>
** SwinGameStart.ogg<br>
** SwinGameStart.wav<br>
** watershot.wav<br>
** winner.wav<br>

- **scr** (the collection of the game’s codes)<br>
** DeploymentController.vb (Use to make the deployment controller controls the player actions during the deployment phase. For example, handles user input for the deployment phase of the game, draws the deployment screen showing the field and the ships that the player can deploy, etc.)<br>
** DiscoveryController.vb (Use to make the battle is handled by the Discovery Controller. The examples of the function inside could be: handles input during the discovery phase of the game, escape opens the game menu, clicking the mouse will attack a location, attack the location that the mouse if over, draw the game during the attack phase, etc.)<br>
** EndingGameController.vb (Use to make the ending game controller is responsible for managing the interactions at the end of the game. The function example could be: draw the end of the game screen, show win/lose state.)<br>
** GameController.vb (Use to make the game controller is responsible for controlling the game, managing user input and displaying the current state of the game. The functions inside could be: Return the current state of the game, indicating which screen is currently being used, stop listening to old game once a new game is started, listens to the game grids for any changes and redraws the screen when the grids change, listen for attacks to completed, get the player to attack the indicated row and column.)<br>
** GameLogic.vb (Use to opens a new graphic window, loads resources, loops until the window close requested.)<br>
** GameResources.vb (Use to gets resources for the game. For example, gets a font, an image, a sound loaded in the resources.)<br>
** GameState.vb (Use to represent the state of the battleship game play. Use to control the actions and view displayed to the player. For example, the player is viewing the main menu, looking for high scores, altering the game settings, attempting to locate each other’s ships, the player has won (showing the victory screen), the player has quitted (show ending credits and terminate the game).)<br>
** HighScoreController.vb (Use to control displaying and collecting high score data. The functions inside could be loads the scores from high scores text file, save the scores back to the high scores text file, handle the user input during the top score screen.)<br>
** MenuController.vb (To handle the drawing and user interactions from the menus in the game (including the main menu, game menu, setting menu).)<br>
** UtilityFunctions.vb (To include a number of utility method for drawing and interacting with the mouse.)<br>

- Model<br>
** AIHardPlayer.vb (is a type of player. AI that will know directions of ships when it has found w ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the Ai knows it has it multiple ships and will try to destroy all around tiles that have been hit.)<br>
** AIMediumPlayer.vb (is type of AI player where it will try and destroy a ship if it has found a ship.)
** AIOption.vb (the different AI levels, could be easy, medium and hard)<br>
** AIPlayer.vb (a type of player than can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles)<br>
** AttackResult.vb (gives the result after a shot has been made.)<br>
** BatttleShipsGame.vb (controls a big part of the game. It will add the two players to the game and make sure that both players’ ships are all deployed before starting. It also allows players to shoot and swap turns between players. It will also check it players are destroyed.)<br>
** Direction.vb (to make the direction of the ship can be oriented to left/right or up/down.)<br>
** ISeaGrid.vb (defines the read only interface of a grid. Allows each player to see and attack their opponents grid.)<br>
** Player.vb (to set that player has its own _PlayerGrid, can see _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A player can also attach.)<br>
** ResultOfAttack.vb (to define the result of an attack. Could be hit, miss, destroyed, shot already and game over.)<br>
** SeaGrid.vb (the grid that appears upon which the ships are deployed. Is viewable via ISeaGrid interface as a read only grid. Can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.)<br>
** SeaGridAdapter.vb (allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.)<br>
** Ship.vb (defines that a ship has all the details about itself. For example, the ship name, size, number of hits taken and the location. It’s able to add tiles, remove, hits taken and if its deployed and destroyed.)<br>
** ShipName.vb (defines the names of all of the hips in the game, could be: none, tug, submarine, destroyer, battleship, aircraft carrier, etc.)<br>
** Tile.vb (defines that tile knows its location on the grid, if it is a ship and if it has been shot before.)
** TileView.vb (defines the values that are visible for a given tile.)<br>

- **tmp** (currently has no files inside)

- .gitignore (specifies intentionally untracked files to ignore.)<br>
- build.sh (to compile the whole program.)<br>
- clean.sh (to do its best to eradicate traces.)<br>
- contributors.txt (text fie that includes all the members/contributors’ names.)<br>
- out.log<br>
- README.md (file contains information about other files in a directory or achieve of the program.)<br>
- run.sh (to run the program.)<br>

- **bin**

- Debug (make a copy of the program that will be used for debug’s purpose)<br>
** battleships.exe<br>
** battleships.pdb<br>
** jpeg.dll<br>
** libfreetype-6.dll<br>
** libogg-0.dll<br>
** libpng12-0.dll<br>
** libpng13.dll<br>
** libtiff-3.dll<br>
** libvorbis-0.dll<br>
** libvorbisfile-3.dll<br>
** mikmod.dll<br>
** ogg.dll<br>
** SDL.dll<br>
** SDL_gfx.dll<br>
** SDL_image.dll<br>
** SDL_mixer.dll<br>
** SDL_net.dll<br>
** SDL_ttf.dll<br>
** SGSDK.dll<br>
** smpeg.dll<br>
** SwinGame.dll<br>
** zlib1.dll<br>

- Resources (a folder that has all the resources for the game.)<br>
** highscore.txt (the file that has the high scores list of the game)<br>
** SwinGame.icns <br>
** SwinGame.ico

- Animations<br>
** splash.txt (the splash and explosion animation.)<br>
** startup.txt (SwinGame’s splash screen animation.)<br>

- Bundles<br>
** FileDialog.txt (to load the images for file and folders, font for text in dialog, sound effect played on error and the actual panel.)<br>
** splash.txt (to load all of the resourced used by the splash screen.)

- Fonts (has various types of font that will be used in the game.) <br>
** arial.ttf <br>
** cour.ttf <br>
** ffaccess.ttf<br>
** maven_pro_regular.ttf

- Images (folder contains all images that will be used in the game.)<br>
** deploy.jpg <br>
** deploy_button_hl.png<br>
** deploy_dir_button_vert.png<br>
** deploy_play_button.png<br>
** deploy_randomize_button.png<br>
** discover.jpg<br>
** explosion.png<br>
** fdFile.png<br>
** fdFolder.png<br>
** FileDialog_Active.png<br>
** FileDialog_Background.png<br>
** FileDialog_Inactive.png<br>
** FileDialog_Scroll.png<br>
** FineDialog_ScrollSmall.png<br>
** loader_empty.png<br>
** loader_full.png<br>
** main_page.jpg<br>
** ship_deploy_horiz_1.png<br>
** ship_deploy_horiz_2.png<br>
** ship_deploy_horiz_3.png<br>
** ship_deploy_horiz_4.png<br>
** ship_deploy_horiz_5.png<br>
** ship_deploy_vert_1.png<br>
** ship_deploy_vert_2.png<br>
** ship_deploy_vert_3.png<br>
** ship_deploy_vert_4.png<br>
** ship_deploy_vert_5.png<br>
** splash.png<br>
** SplashBack.png<br>
** Swinburne.jpg<br> 
** SwinGameAni.jpg<br>
** SwinGameAni.png<br>

- Panels<br>
** FileDialog.txt (to load bitmaps for the panel.)

- Sounds
** error.wav<br>
** hit.wav<br>
** horrordrone.mp3<br>
** lose.wav<br>
** sink.wav<br>
** SwinGameStart.ogg<br>
** SwinGameStart.wav<br>
** watershot.wav<br>
** winner.wav<br>