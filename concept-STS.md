#Screen Transition Scheme
##Overall Scheme

![Fig.1](https://raw.githubusercontent.com/SleepyDevelopersTeam/SuperPuperHardcoreGame/master/ScreenScheme.png)

On the figure, red line is for two-sided transition, black lines are labeled with their direction.

##Screens Description
###Splash Screen
Shows an sdevteam logo for a while an then leads us to **Main Menu Screen**.

###Main Menu Screen
Here we have a background image and a few buttons, each showing a new screen (besides **Exit**). Menu items:
- Play (leads to **Level List Screen**)
- Stats (leads to **Stats Screen**)
- Shop (shows **Shop Screen**)
- Options (leads to **Options Screen**)
- Exit (shows confirmation message and quits the game on success)

*__Warning:__ Main menu seems to be overloaded with items, m.b. should reorganize it*

###Level List Screen
Contains a **list of levels** we can choose one to play from. May show only available levels or all levels, where unavailable are marked as disabled. Also contains **Reset Progress** button, that (after confirmation) wipes all progress made (player's progress is stored in [[Profile|class-Profile]] class).
After selecting a level to play, screen changes to **Loading Screen**.
Don't forget about **Menu** button, that leads us back to **Main Menu Screen**!

###Loading Screen
Contains a loading bar for progress of loading level resources. Redirects player onto **PreGame Screen** as completed.

###PreGame Screen
Shows available loot, abilities, weapons to play the level with. Has buttons **Go!** to start the level with **Game Screen** and **Shop** to show **Shop Screen**, where player can buy needed loot and weapons.

###Game Screen
Main screen, contains all game process: shows us level, player and UI to control it (see [[UINode|class-UINode]], [[Player|class-Player]]).
![Simple gameplay illustration](https://pp.vk.me/c631328/v631328391/1753d/nTR9UsQbeVM.jpg)
Screen can lead us to **Level List Screen** after we've completed the level (or simply throws us into the next level throw **Loading Screen**, not decided yet), to **Stats Screen** (via pause menu) and to **Credits Screen** (if we've completed the last level).

###Options Screen
Contains different tabs (for audio, video, gameplay options). Allows us to change user's nickname and has a button that will bring us to **Credits Screen**.

###Credits Screen
Shows team logo and members with their contributions.

###Stats Screen
Shows overall statistics for the player, e.g.: levels completed, enemies pwned, favorite ability, etc. Player's statistics is stored in [[Profile|class-Profile]].