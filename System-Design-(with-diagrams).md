_Owner: Carlos Alvarado, Prachi Patel, Abigail-Luez Yahn and George Navarre | Last updated: 2026-01-12 | Status: Draft_

# System Design (with diagrams)

## Big picture
### Components
- Client/UI: Unity UI System
- API/service(s): None (local standalone application). All “service-like” behavior is internal C# manager scripts.
- Data store(s): In-memory runtime state held in managers
- External dependencies: 
  - Unity
  - C#
  - XR Interaction toolkit/ Unity Input System
  - Git/Github
  - Target VR headsets (Quest 2/3)

### Data flow
1. Player input -> Player movement
  - Input (keyboard now, XR later) feeds PlayerMovement/Player Manager to move the player through the maze.
2. Collisions -> Event report
  - Player collides with Pellet / PowerPellet / Ghost (trigger colliders).
  - The detecting system (Player Manager or Ghost AI Manager) reports an event to the System Manager.
3. System Manager -> routes event to the correct manager(s)
  - Pellet event -> Score Manager + Level Manager + UI Manager
  - Power pellet -> Score Manager + Game State Manager (enter frightened) + UI updates
  - Ghost collision -> Game State Manager + Player/Ghost Manager freeze/reset + UI + Score updates depending on state
4. Managers update state → UI reflects changes
  - Score changes trigger HUD update.
  - State changes toggle which UI panels are visible (HUD vs Pause vs Game Over vs Main Menu).

## Diagram
<img width="975" height="757" alt="Image showing how the main System manager overlooks all the other managers and interact through it during gameplay" src="https://github.com/user-attachments/assets/3e734f53-87d7-4b3b-911e-c3c3b682da6d" />


## Key assumptions
- Single-player, local-only (no multiplayer, no backend, no online persistence).
- One target VR platform for MVP (team tests consistently on a primary headset platform rather than guaranteeing perfect parity across all headsets).
- Performance target is VR-safe framerate (~72–90 FPS), so AI + logic stays lightweight (minimal physics-heavy/pathfinding-heavy approaches).
- State machine is the “source of truth” for what systems should be active (Playing vs Paused vs Game Over, etc.).
- UI is primarily Canvas-based (Screen Space Overlay now; can be moved to World Space HUD later if readability/VR comfort requires it).
- Collisions use trigger colliders + tags/layers for gameplay interactions (pellets, ghosts, power pellets).
- Managers communicate through direct calls / events, so responsibilities stay clean and debugging is easier.

