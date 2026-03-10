_Owner: Carlos Alvarado, Prachi Patel, Abigail-Luez Yahn and George Navarre | Last updated: 2026-01-12 | Status: Draft_

# Release Plan & Notes (milestones/demos)

> For each milestone: what’s new, how to try it, and known issues. Helps you plan demos, communicate change, and track progress over the term.

## Milestones
### Milestone 1 — Core gameplay prototype (Target: 2026-02-01)
**What’s new**
- Basic playable VR Pac-Man environment
- Player movement implemented using VR input
- Static maze layout with walls and boundaries
- Pellet objects placed in the maze
- Score system updates when pellets are collected
- HUD displays current score in real time

**How to try it**
1. Open the project in Unity Hub and load the main gameplay scene.

2. Press Play in the Unity Editor (or deploy to a VR headset).

3. Move the player character through the maze using VR controls.

4. Collect pellets and observe the score increasing on the HUD.

**Known issues**
- Ghosts may be static or use placeholder movement logic.
- Maze layout may not exactly match classic Pac-Man proportions.
- VR locomotion comfort settings may need tuning.
- No game-over or win condition yet.

### Milestone 2 — Ghost AI & Game State Integration (Target: 2026-02-23)
**What’s new**
- Ghost characters added with distinct visual materials
- Ghost movement implemented using waypoint-based navigation
- Multiple ghost behavior states (e.g., Chase, Scatter, Frightened)
- Game state manager controlling ghost states and transitions
- Player-ghost collision detection
- Temporary frightened mode triggered by power pellets

**How to try it**
1. Open the main gameplay scene in Unity.
2. Press Play or deploy to a VR headset.
3. Observe ghost movement patterns as they navigate the maze.
4. Collect a power pellet to trigger frightened mode.
5. Interact with ghosts and observe state-dependent behavior.

**Known issues**
- Ghost AI logic may be simplified compared to original Pac-Man.
- State transitions may be triggered via debug keys rather than final game events.
- Ghost pathfinding may occasionally behave unpredictably at intersections.
- No final scoring multipliers or life system implemented yet.

## Demo readiness checklist (per milestone)
- [ ] Tests passing
- [ ] Demo script updated: [Demo Scripts](<Demo Scripts>)
- [ ] Release notes updated: [Release Notes / Changelog](<Release Notes - Changelog>)

