#GameScene
**GameScene** is a class that extends **Scene** (internal cocos class). Most of game logics is concentrated inside this class.

##Initialization
At the point of initialization class gets node with level objects from [[LevelStorage.getLevel(int levelNumber)|class-LevelStorage]] and creates node with UI components (new [[UINode()|class-UINode]]). It composes them into its own scene graph (see fig. below) and performs other needed actions to run the level (creates [[Player|class-Player]], pools for bullets, etc.).

*(here will be an illustration of game scene graph)*

##Destination
GameScene implements main parts of gameplay controlling:
- Collision handlers for all types of collisions
- Victory and loss detection
- Combos and flow control
- Other gameplay features not implemented in cocos

Also, GameScene controls [[cutscenes|concept-Cutscene]], messageboxes (like "Game over", etc.).