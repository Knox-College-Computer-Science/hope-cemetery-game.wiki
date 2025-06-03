Here we will provide an overview of each scene created by the UI team. This will include: Main Menu, Achievements, Backpack, Character Setup, Inventory, Inventory Gui, Item, Journal Gui, and Pause Menu 

# Main Menu
The main menu’s buttons open up to a canvas layer. Created buttons within the main menu node: new game, continue, stats, settings, credits, quit. 

* The new game button is linked to the character setup scene. 
* The Continue button is currently unlinked and must be linked to the current level once we have more than one level. 
* The stats button opens into a pop-up with separate sections: Progress, achievements, time spent (in hrs), and in-game days. These are basically to track progress and keep count of Easter eggs/achievements unlocked. 
* The time spent button is functional and has a script attached to it, which measures the amount of time the player has spent playing the game, however, it needs more work since it doesn’t really carry forward over multiple levels. Also, it would be easier to do it once we figure out a way to save progress (with a save button in the pause menu). 
* The settings button gives the player the option to mess with the volume for the music and SFX. 
  * Currently, only the music button is functional since we have audio to link to the main menu, but we do not yet have SFX for clicking on buttons. 
  * The settings pop-up also has controls (WASD or arrow keys). However, they aren’t functional/haven’t been operationalized. 
* The credits button roughly displays the names of everyone in class who has contributed to this project so far (updated as of Spring’25). 
* The quit button ends the game and closes the window. 

***


# Character Setup
The character setup scene is meant to let the player pick a name (which transfers over to all levels) and their major. Used buttons and labels for this scene mainly. 
* The name is typed into an input button from where it is then stored as a dialogic variables; this name is then used throughout the game every time NPCs refer to the player’s character. 
* The major dropdown is meant for the players to pick their major. Once a major is picked, it is categorized into either Science, Arts, or Business. This is used in subsequent levels, especially for Easter eggs, where the players get bonus clues depending on their major choice. 
* The script saves the name and the major choice, and carries it over to the next dorm room scene.

***

# Journal
The journal scene is opened when the book button is clicked from the back pack. It has three main buttons: Quests, People, and Credits. 
* The buttons and their windows all function on a canvas layer on a png of a book 
* The credits are not implemented and do not have information as of yet 
* The quest pulls up a menu that displays main and side quests if they are active or not based on the glob_quest.gd
  * This gd script holds global variables to keep track of which quests are active or completed
  * There are 4 types of quests (active main/side and completed main/side)
  * There are 3 states of quests:
    * Not active and not complete = it has not been accepted and will not show up
    * Active and not complete = it has been accepted but not completed and will show up in the active section of the quest log
    * Not active and complete = it will show up in the complete log and disappear from the active log
  * The quest control node houses the quest visibility script
    * This script will set the correct canvas layer visible based on which button was hit
    * Send the signal to play the opening book animation
    * Handles closing all canvas layers when any button is pressed
  * The quest_gui has a script of the panelcontainer which handles updating the the quest visibility
    * It holds one function that is called whenever the quest button is pressed
    * This function will update the visibility of each scroll containers based on the global quests
    * As of now it handles with numerous if statements and can be switched to better automate for more quests
* The people gui is easier with only one canvas layer and a scroll container to show all of the people
  * Each person is a texture button with a popup window with their description
  * It when the people button is pressed to check glob_people.gd
    * Also if statements can be implemented better into more of automating loop through an array of them

***
# Backpack_ui.tscn
The back pack scene houses most of the ui features. Itself is a canvas layer holding the backpack and buttons to link to any other feature. The included features are the quest log and pause button. The inventory is created but not yet linked to the backpack completely. It leaves space for putting a help menu and a complete map. All features inside this backpack is part of a canvas layer, so they will follow the camera as the player moves. 
* Backpack_ui.gd
  * This gd links up all of the buttons and pathings for everything within the backpack
  * All of the backpack buttons will open/close the correct canvas layers
  * There is checks to stop any other buttons while it is paused 

***
# Achievments.tscn
This was a small addition of possibilities. Many games have an achievements section in their main menu, so this was the start of a canvas layer similar to the people_gui. It is not linked to anything and nowhere near finished.

***

#Pause Menu 
It provides a clean and responsive interface for managing game state while paused, including navigation options, saving, and settings access. Many of the buttons are not fully implemented. The only buttons that are implemented are resume and quit, but there is another feature if you click off the panel it will close the pause menu. The pause menu itself is a control node that has a canvas layer child.
* The colorrect causes the blur effect
* The buttons are: resume, save, restart, settings, main menu, and quit
* All button commands are in the pause_menu.gd
* Clickoff.gd host the code for catching clicks that are not on the canvas layer to unpause the game

***


# Inventory System
Most update code for inventory is in pause_menu Branch. This module provides a visual inventory system using Godot's `Control` nodes. The system features:
* An inventory panel with multiple item slots
* Adding and removing runctions
## Branch.tscn
* A `Control` node representing a single inventory item (Tree Branch).
* Contains a `TextureRect` showing the item's icon.
* Emits a signal when clicked.
## inventory.tscn
* A `Control` node holding the full inventory UI.
* Contains an `InventoryPanel` and a grid of 20 slots.
* Includes an `AddButton` to insert a new item into the first available slot.

* Add Items: Clicking the "Add" button spawns a new item (`branch.tscn`) into the inventory.
* Remove Items: Clicking on an item removes it from the inventory.
* Slot Management: Items are automatically placed in the first empty slot from 1 to 20.
* Signals for Interaction: Each item emits a custom signal when clicked to trigger removal or other actions.

