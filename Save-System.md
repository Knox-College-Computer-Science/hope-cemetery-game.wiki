There are four scripts that make up the save system:
- ### game_slot_saver.gd
Handles requests to save particular levels and puts collections of saved levels into folders. (Slots)
- ### saved_level.gd
Holds all of the saved nodes' attributes, parenting information, and node references for one level.
- ### save_addon.gd
This script is automatically added to a saved node without a script so that its class can be stored.
- ### save_metadata.gd
Metadata relating to one particular game save.