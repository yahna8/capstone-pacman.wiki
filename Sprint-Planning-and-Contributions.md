_Owner: Carlos Alvarado, Prachi Patel, Abigail-Luez Yahn and George Navarre | Last updated: 2026-02-19 | Status: Draft_

# SPRINT 1
### Milestones
* Project Setup
* Minimal Playable Prototype
### Sprint Goal
* Deliver a minimal playable Pac-Man prototype, allowing the player to move through a maze, collect pellets, and win/lose the game. This prototype will have game managers and an overall system manager.
### Tasks
- [ ] Implement VR framework including headset, camera, and controller input 
- [x] Set up System Manager, Game Manager, Game World and Level Manager, User Interface Manager, Scoring Manager, Ghost AI Manager, and Player Manager 
- [x] Create a basic maze environment with simple geometry and walls with collision 
- [x] Add player movement 
- [x] Add ability to collect pellets 
- [x] Add one ghost with basic movement 
- [ ] Add ability to win/lose game with the different game states. Winning the game would involve collecting all pellets, and losing the game would be if the player touches the ghost
### Contributions

Abigail-Luez Yahn

* Implemented a general game state manager
* Triggered event between a player and ghost collision

Prachi Patel

* Created a very simple maze using a geometry prefab
* Created a skeleton system manager script

Carlos Alvarado

* Implemented scoring manager

George Navarre

* VR camera rig in progress


# SPRINT 2
### Milestone
* Refine VR Controls and Expand Gameplay
### Sprint Goal
* Improve the prototype by completing the maze environment, adding VR functionality, implementing all ghosts, and clear UI.
### Tasks
Complete maze 
- [x] Add VR specific movement 
- [x] Implement VR framework including headset, camera, and controller input
- [x] Add camera movement to go along with VR movement 
- [x] Add basic UI that makes sense in VR such as score display, lives remaining display, and win/lose screens 
- [x] Create a maze through a script
- [ ] Add all ghosts with basic functioning AI behavior 
- [ ] Add power pellets and frightened ghost behavior 
- [ ] Add audio
### Contributions

Abigail-Luez Yahn

* Improved ability to detect pellet collection
* Improved game manager. Game state changes are still done with hotkeys

Prachi Patel

* Created a maze blueprint
* Created geometry prefabs for maze
* Added a new maze that is procedurally created through an algorithm using depth-first search and the stack

Carlos Alvarado

* Finished basic HUD that shows score, pellets remaining, number of lives, and the current level
* Implemented a simple UI manager
* Added a pause menu, still needs to be tied to the GameManager so that the pause menu shows up in the pause game state

George Navarre

* Configured OpenXR and Meta Quest Support
* Implemented VR Locomotion and Player Rig


# SPRINT 3
### Milestone
* Add Full Game Play
### Sprint Goal
* Finalize the game for testing by fully implementing the maze and level environment, player movement, ghost AI, UI, scoring, and game states.
### Tasks
- [ ] Finalize ghost AI behavior 
- [ ] Clearly start, play, and end game 
- [ ] Different levels will have increasing difficulty 
- [ ] Add menu to start, pause, and end game 
- [ ] Add multiple levels 
- [ ] Improve frame rate 
- [ ] Use best camera height 
- [ ] Finetune collisions 
- [ ] Create good maze visuals such as lighting and materials 
- [ ] Finalize audio
### Contributions
TBD