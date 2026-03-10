_Owners: Carlos Alvarado, Prachi Patel, Abigail-Luez Yahn and George Navarre| Last updated: 2026-01-12 | Status: Draft_

# Requirements & Scope

## Condensed requirements
### Functional requirements
1. Core Gameplay Loop
  - The system shall allow a player to start a VR Pac-Man session, navigate a maze, consume pellets and power pellets, avoid or eat ghosts, and complete a level when all pellets are collected
2. Scoring and State Changes
  - The system shall update the player’s score based on in-game events (pellets, power pellets, ghost consumption) and transition between game states such as Playing, Frightened Mode, and Game Over
3. Game Completion and Restart
  - The system shall detect when the player has lost all lives or completed a level, display the appropriate UI (Game Over or Level Complete), and allow the player to restart or proceed to the next level

### Non-functional requirements (metrics)
- Responsiveness: The game shall respond to player input within 0.5 seconds to ensure intuitive and comfortable gameplay
- Reliability: The game shall maintain stable operation without crashes during normal gameplay and correctly preserve score and state transitions across sessions
- Scale / projected users: The system is designed for single-player VR gameplay, targeting individual users on Meta Quest and SteamVR platforms rather than large concurrent user bases
- Security baseline: No personal or sensitive user data is stored. All data (scores, lives, state) exists locally.

## Key user stories
- As a player, I want to view my current score and remaining lives at all times, so that I can track my performance and make informed gameplay decisions.
- As a player, I want the game to clearly indicate when ghosts are vulnerable or dangerous, so that I can react appropriately and avoid losing lives.

## Scope
### In-scope (this term)
- Core Pac-Man gameplay loop implemented in VR
- Scoring system with pellet, power pellet, and ghost point values
- Game state management (Playing, Frightened Mode, Game Over)
- In-world HUD displaying score, lives, and level information
- Single-player VR support using Unity XR Toolkit

### Out-of-scope
- Multiplayer gameplay
- Advanced AI behaviors beyond basic chase/scatter logic
- Online leaderboards or cloud-based score storage
- Full-body haptic suit integration
- Commercial storefront deployment (stretch goal only)

## Project risks (high-level)
- Risk: Motion sickness due to continuous movement in VR 
  - Mitigation: Use teleport locomotion by default, with smooth movement as an optional setting and maintain ≥60 FPS performance 
- Risk: VR performance degradation on lower-end hardware
  - Mitigation: Optimize rendering by limiting draw calls, using lightweight shaders, and maintaining a target frame rate of at least 60 FPS. Performance testing will be conducted on representative VR hardware early in development.
- Risk: Limited VR testing availability
  - Mitigation: At least 2 team members currently have access to VR headsets full time, while the other 2 members can get temporary access to some.
- See [Risk Register & Mitigations](<Risk Register & Mitigations>)

