#UINode
##Description
Class represents a node in [[GameScene's|class-GameScene]] scene graph and contains all ingame ui components. It's shown above level entities, but below messageboxes and pause menu (see more detailed scheme of game scene graph).

##Destination
**UINode** contains and controls:
- joystick (as player movement controller)
- abilities button
- flow bar
- hp bar (if needed, undecided yet)

##Initialization
**UINode** needs a reference to [[Player|class-Player]] object to be created. On initialization it creates all described controls as nodes inside itself and starts to listen tap events (to process them itself or redirect them into children nodes). Reference to Player is needed to control it with joystick movings.

*__TODO: Undecided:__ how to use abilities from within UINode?*

##Class Members

    UINode(Player* player);
