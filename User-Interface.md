Here we will provide an overview of each scene created by the UI team. This will include: Main Menu, Achievements, Backpack, Character Setup, Inventory, Inventory Gui, Item, Journal Gui, and Pause Menu 

# Main Menu
The main menu’s buttons open up to a canvas layer. Created buttons within the main menu node: new game, continue, stats, settings, credits, quit. 

* The new game button is linked to the character setup scene. 
* The Continue button is currently unlinked and must be linked to the current level once we have more than one level. 
* The stats button opens into a pop-up with separate sections: Progress, achievements, time spent (in hrs), and in-game days. These are basically to track progress and keep count of Easter eggs/achievements unlocked. 
* The time spent button is functional and has a script attached to it, which measures the amount of time the player has spent playing the game, however, it needs more work since it doesn’t really carry forward over multiple levels. Also, it would be easier to do it once we figure out a way to save progress (with a save button in the pause menu). 
* The settings button gives the player the option to mess with the volume for the music and SFX. 
 * * Currently, only the music button is functional since we have audio to link to the main menu, but we do not yet have SFX for clicking on buttons. 
 * * The settings pop-up also has controls (WASD or arrow keys). However, they aren’t functional/haven’t been operationalized. 
* The credits button roughly displays the names of everyone in class who has contributed to this project so far (updated as of Spring’25). 
* The quit button ends the game and closes the window. 

