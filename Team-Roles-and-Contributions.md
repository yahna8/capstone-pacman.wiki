# Alpha Sprint
## Carlos Alvarado
Focused on the UI system including the main menu, settings screen, HUD (score, lives, pellets remaining, level), and all screen transition logic. Built the score manager which increments points by 10 per pellet and 50 per power pellet. Collaborated with Abigail to integrate the UI with the game state manager.
## Prachi Patel
Designed and built the maze through three iterations. The first used physical game objects, the second was procedurally generated but looked too much like a corn maze. The final version uses a hard-coded grid-based map where wall, pellet, power pellet, and floor prefabs are placed using a numerical tile system.
## Abigail Yahn
Implemented the game manager and game state system (playing, paused, game over, level complete). Built the collision trigger script that handles interactions between the player, pellets, and ghosts. Began work on the ghost manager and ghost state machine for future implementation.
## George Navarre
Improved VR and player movement using OpenXR, with left controller handling continuous movement and right controller handling snap turning at 15 degrees. Added a desktop testing toggle for demos without VR hardware. Built teleporters on each side of the maze to replicate Pac-Man's classic wrap-around movement. Created a mini map feature toggled with M that provides a top-down camera view of the maze.