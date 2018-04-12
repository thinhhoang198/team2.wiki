# List functional issues identified by each member

- Occupying ships: Real coordinate is offset by 3 squares  
- No "Back" button, have to press Esc to exit.  
- When typing name for high score, it only allows user to type 3 characters
- The code doesn't really apply the difficulty. No matter which option of difficulty mode the user chooses, it's still based on one kind of difficulty.
- The shots board will keep increasing when the user hits the spot that has already been attacked.

## Converted code:
- Compiler issues: System.AccessViolationException : ‘Attempted to read or write protected memory. This is often indication that other memory is corrupt.
   - Due to freeing resource [Audio.FreeSiundEffecr(_StartSound);]
   - App crashes due to this bug 
   - Can run by commenting out the code on line 235 in GameResource.cs
- High score is not saved on score board after game is exited and re run
- When the AI wins the program crashes and returns to the main screen **-1**
- When choosing ship coordinates the mouse click is offset by 3 squares
> 1. Make it an extension to display a "you lose" screen to notify user that they have lost and is not a crash
