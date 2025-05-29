# Stationary NPC
Basic NPC character that doesn't move but can be talked to. Requires an
AnimatedSprite2D or Sprite2D to be added as a child and referenced in the
animation_player export variable. Also, remember to add a collision shape
as a child of this node, or else it won't be able to sense the player!
To move and animate this character in a pre-scripted fashion, 
see choreographed_npc.tscn.

# Choreographed NPC
For an example of how to use this node, see room_scene.tscn

This node is used for moving NPCs in specific ways during dialogue
scenes. Here are the steps you should follow in order to use this node:
- First, add a new stationary NPC object as a child to the world scene you are
  working on. Make sure that you do not add it as a child to this node, as
  that can create problems with y sort. Add a reference to the stationary NPC
  that you want to animate inside the stationary_npc export variable.
Make sure that you add an AnimatedSprite2D object as a child of the stationary NPC
and that this is linked to the stationary NPC through its corresponding export
variable.
- Next, add Path2D objects as children of this node. The NPC will follow one path
at a time as they are signaled to do so. The order that the NPC follows the paths
in is determined by the order that the Path2D children are arranged in.
- Finally, to make the NPC follow the next path in the sequence, call 
move_npc_to_next_path(). You can also hook this function up to specific
Dialogic signals are added by adding signal names to the dialogic_signals_to_progress_to
list.
- To play the appropriate walking animation for the NPC when they are moving, you'll need to provide the names of the animations in the "Animation information" section of the export variables for the object. Simply match the name of the animation in the sprite frames with the corresponding export variable.
