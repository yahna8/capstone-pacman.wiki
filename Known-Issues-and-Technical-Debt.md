# Known Issues and Technical Debt

## Purpose
This page tracks current engineering risks, known gameplay issues, and technical debt for the VRPacMan project.

## Scope Snapshot
- Core player movement, pellet consumption, and game state flow are implemented.
- Ghost state machine exists with Spawn, Chase, Scatter, Frightened, and Eaten/ReturnHome.
- Classic ghost identities are configured (Blinky, Pinky, Inky, Clyde).
- Ghost chase logic is implemented in a simplified form (not full arcade-accurate behavior/pathing yet).

## Known Issues

| Area | Severity | Issue | Current Impact | Suggested Fix |
|---|---|---|---|---|
| Ghost Spawn | High | Ghost roster relies on runtime bootstrap and at least one existing ghost template in scene. | If no template exists, roster may not initialize. | Replace bootstrap dependency with explicit `GhostRosterManager` prefab + serialized ghost prefab reference. |
| Ghost Navigation | High | Ghosts use direct movement (`MoveToward`) instead of tile/path graph navigation. | Ghosts can behave poorly in maze corridors and do not emulate classic pathfinding. | Implement grid-based movement/path decisions at intersections. |
| Classic Accuracy | Medium | Pinky/Inky/Clyde logic is approximate, not full arcade-accurate edge-case behavior. | Behaviors are close but not fully authentic. | Add tile-based target calculations and original rule quirks as optional mode. |
| Scene Setup | Medium | Several important references depend on runtime auto-discovery/fallbacks. | Behavior can vary by scene order and object naming. | Move to explicit serialized references validated at startup. |
| Collision Logic | Medium | Collision handling mixes trigger path and controller-hit path. | Harder to reason about edge cases and future changes. | Centralize collision dispatch in one interaction service. |
| Pellets | Medium | Pellet interaction depends on tags/collider trigger settings. | Misconfigured prefabs silently break gameplay. | Add startup validation + prefab/unit checks. |
| Testing | High | No automated tests for ghost state transitions, scoring, or collision outcomes. | Regressions likely when iterating AI/gameplay. | Add PlayMode tests for core state transitions and scoring rules. |
| Build Warnings | Low | Repeated CS0649 warnings from inspector-assigned serialized fields. | Noise hides real warnings. | Add warning policy, nullable annotations, or assembly-level suppression strategy for known inspector fields. |
| Debug Controls | Low | Debug hotkeys are active in gameplay scripts. | Potential accidental state changes during manual testing. | Gate hotkeys behind `#if UNITY_EDITOR` or debug flag. |
| Data Ownership | Medium | Ghost tuning values are spread across components. | Difficult balancing and consistency across ghosts/scenes. | Move tunables to ScriptableObjects per ghost archetype. |

## Technical Debt

| Debt Type | Description | Risk | Paydown Strategy |
|---|---|---|---|
| Architecture | Ghost roster bootstrap + runtime object creation is a temporary integration path. | Fragile initialization and hidden dependencies. | Introduce explicit scene prefab graph and deterministic initialization order. |
| AI Model | Chase/scatter/frightened currently movement-target based, not maze-decision based. | Non-classic behavior and navigation bugs. | Implement tile graph, intersection logic, and per-ghost decision rules. |
| Scene/Data | Hardcoded assumptions on object names and waypoint presence. | Scene-specific breakage. | Add config assets + inspector validators + fail-fast error logs. |
| Code Hygiene | Legacy systems and compatibility layers still present. | Confusion, duplicate logic paths. | Remove dead/legacy components after migration checklist. |
| Observability | Limited runtime diagnostics for state/target debugging. | Slower debugging and QA. | Add optional in-game debug panel and gizmos for state/targets. |

## Recommended Priority Order

1. Stabilize ghost spawning/initialization with explicit roster manager prefab.
2. Implement grid/intersection movement and pathing.
3. Add PlayMode regression tests for ghost states, collision outcomes, and scoring.
4. Move ghost tuning into ScriptableObjects and remove runtime discovery fallbacks.
5. Reduce debug/build noise and remove legacy compatibility paths.

## Definition of “Debt Paid” (for this phase)

- Ghost initialization is deterministic and scene-agnostic.
- Ghost behavior is path-based and test-covered.
- No hidden runtime reference fallbacks for core gameplay systems.
- Core gameplay test suite passes in CI.
- Build output has no unmanaged warning noise.