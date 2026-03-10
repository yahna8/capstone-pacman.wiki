# VRPacMan: Known Issues & Technical Debt (Project-Wide)

## Known Issues
- Scene setup is fragile: missing inspector references/tags/layers can break gameplay without clear errors.
- Procedural pellet interaction can fail if prefab collider/trigger/tag settings are inconsistent.
- Ghost spawn/discovery in play mode still depends on debug helpers and manual validation.
- Collision handling still has edge cases where interactions can trigger more than once.
- Ghost mode timing (Scatter/Chase/Frightened) can desync during reset/pause/lifecycle transitions.

## Technical Debt
- Ghost state machine is functional but still tightly coupled to manager logic.
- Speeds, timers, points, and distances are partly hard-coded instead of fully data-driven.
- Automated test coverage is limited for pellets, collisions, mode switching, and round reset.
- Runtime bootstrap/spawn logic is concentrated and should be split into smaller components.
- Documentation of gameplay rules and event flow is incomplete and can drift from code.

## Recommended Next Focus
1. Add playmode tests for pellet collection, collisions, ghost mode transitions, and respawn/reset.
2. Move gameplay tuning to centralized config assets (ScriptableObject).
3. Reduce state-machine coupling with clearer interfaces/events.
4. Add scene validation checks to catch missing references before play.
