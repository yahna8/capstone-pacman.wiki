_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# Team Standards for Development

- A concise summary of the most important working rules for your team, especially as they apply to development. Should cover:
  - Team Communication Standards – Concise summary of 461 policy. Update if necessary.
  - Coding Standards – language/style guides, linting, formatting, comments, etc.
  - Testing Plan & How to Run Tests – What you test (unit, integration, manual checks), test data, and how to run everything.
  - Branching & Release – git flow, versioning, tagging, release checklist.
  - Coding Review – when and how is code reviewed, using pull-requests, formal review sessions, pair-programming, etc.
  - CI/CD – policy and pipeline overview, who builds what and when, what runs where.

## Team Communication Standards (461 policy summary)
- Primary channel: Discord
- Response expectations: Within 24 hours
- Meeting cadence: 1x per week
- Decision capture: [Decision Log (short design notes)](<Decision Log (short design notes)>)

## Coding Standards
- Languages & style guides: 
  - C# and following Microsoft C# Coding Conventions and Unity scripting best practices. Class names use PascalCase, methods and variables use camelCase, and constants use ALL_CAPS or PascalCase depending on scope. Scripts are organized by responsibility (e.g., GameState, UI, AI).
- Formatting: 
  - Consistent indentation (4 spaces), one class per file, clear separation of fields, Unity lifecycle methods (Awake, Start, Update) grouped together.
- Linting: 
  - Unity Editor errors are treated as blockers. Use of IDE analyzers (Visual Studio, VS Code C# extensions) to catch unused variables, null references, and style issues.
- Commenting & documentation: 
  - Public classes and methods include XML-style summary comments. Complex logic (e.g., state transitions, scoring rules) is documented inline. Scripts include brief header comments describing purpose and dependencies.
- Static analysis: Unity’s built in compiler diagnostics and IDE static analysis tools are used to identify potential runtime errors. Warnings and errors are addressed before merging changes.

## Testing Plan & How to Run Tests
### What we test
- Unit tests: 
  - Core logic such as scoring calculations, state transitions, and timer behavior are tested using Unity Test Framework (Edit Mode tests). These tests validate logic without requiring full scene execution.
- Integration tests: 
  - Play Mode tests verify interactions between systems (e.g., player collects pellet -> score updates -> HUD refreshes -> state remains consistent).
- Manual checks / smoke tests: 
  - Each build is manually tested in the Unity Editor and VR runtime to confirm player movement, ghost behavior, UI visibility, and state transitions (Pause, Game Over, Frightened Mode).

### Test data
- Seed data strategy: 
  - Test scenes include predefined layouts with fixed pellet and ghost placements to ensure repeatable test conditions.
- Fixtures strategy: 
  - Lightweight test prefabs are used for players, ghosts, and UI elements to isolate behavior during testing. Mock components may replace full AI logic when validating UI or state systems.
- Sensitive data policy: 
  - No sensitive or personal data is used or stored. All test data is made up and included directly in the project repository.

### How to run tests
```bash
# unit
1. Open the project in Unity.

2. Navigate to Window -> General -> Test Runner.

3. Select Edit Mode tests.

4. Click Run All or select individual unit tests to execute.

5. Review results in the Test Runner window for pass/fail status and error messages.

# integration
1. Open the project in Unity.

2. Navigate to Window -> General  Test Runner.

3. Select Play Mode tests.

4. Click Run All to execute integration tests.

5. Observe test behavior in the Game view and review results in the Test Runner.

# full suite
Manually launch the game in Play Mode and perform a smoke test to confirm:

* Player movement

* Ghost behavior

* Score updates

* UI visibility

* Game state transitions
```

## Branching & Release
*IMPORTANT note regarding Unity Scene changes:*
- Only 1 person can work on the scene at a time as resolving merge conflicts in the unity scene is very complex a task. If it comes to it, there is a 3rd party tool called Unityyamlmerge that helps resolve merge conflicts within a scene, however this should only be used as a last resort. From now on, we will focus on creating prefabs where ever possible with our assigned tasks, working on smaller tasks that we have since broken down into smaller workable chunks in order to avoid possible scene changes getting merged into main and having to resolve them. If necessary, you can create an additive scene that you work on and we will merge those changes into the main scene at an opportune time when we can all agree so as to not affect our current work that we have already started. Please also inform the team if you plan to make any changes in the main Scene so that we can prepare our branches/work accordingly.
- Branch model 
  - Trunk-based development with a protected main branch. All feature work is completed on short-lived personal branches and merged into main after review and receiving at least 1 approval.
- Branch naming: 
  - feature/<-short-description->
  - bugfix/<-short-description->
  - ui/<-short-description->
  - Example: feature/ghost-fsm, ui/score-hud
- Versioning/tagging: 
  - Semantic versioning using Git tags (e.g., v0.1.0, v0.2.0). Tags are applied to main for milestone submissions or playable builds.
- Release checklist:
  - [ ] Build
  - [ ] Lint/format
  - [ ] Test suite
  - [ ] Demo script updated
  - [ ] Release notes updated

## Coding Review
- PR required: 
  - Yes. All changes must be submitted via a pull request before merging into main.
- Required approvals: 
  - At least one team member approval is required for non-trivial changes. For more substantial changes, at least 2 approvals will be required.
- Review checklist: correctness, tests, security, maintainability
- When pair-programming is used: When developers might have features that overlap with each other or for more complex tasks.

## CI/CD
- Pipeline triggers: CI runs on pull requests and merges to the main branch.
- Stages: build → lint → test → package → deploy
- Environments: dev
- Ownership: Shared team responsibility

