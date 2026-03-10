_Owner: Carlos Alvarado, Prachi Patel, Abigail-Luez Yahn and George Navarre | Last updated: 2026-01-12 | Status: Draft_

# Developer Setup & Project Conventions

## Quick start (step-by-step)
1. Clone the repo
2. Install prerequisites
3. Configure environment
4. Run locally
5. Run tests

## Prerequisites
- Runtime(s): Unity Editor Version 6000.2.9f1
- Package manager(s): Unity Package Manager
- Database(s): N/A (Data stored in memory)
- Tooling: 
  - Unity Hub
  - Visual Studio Code
  - Git/Github
  - Meta Quest 2/3

## Clone and setup
```bash
git clone https://github.com/patel-prachi-0576/VRPacMan.git
cd VRPacMan

- Open Unity Hub
- Click Open Project
- Select the VRPacMan folder
- Allow unity to import assets and packages
```

## Environment variables
N/A for now

## Run locally
```bash
# start in Unity
- Open Unity Hub
- Load VRPacMan project
- Open SampleScene or MainScene
- Press Play in the Unity Editor

# run app in headset
- Connect headset
- Ensure XR Plugin Management is enabled
- Switch Build Target if necessary (e.g., Android for Quest)
```

## Repo layout (conventions)
- /Assets
  - Core Unity project assets (scripts, prefabs, scenes, materials, models)

- /Assets/Scripts
  - All C# gameplay scripts (movement, AI, scoring, game state, UI)

- /Assets/Scenes
  - Unity scenes (e.g., MainMenu, Gameplay, TestScenes)

- /Assets/Prefabs
  - Reusable GameObjects (Player, Ghosts, Pellets, UI elements)

- /Assets/Materials
  - Materials and shaders for game objects

- /ProjectSettings
  - Unity-generated configuration (do not modify manually unless required)

- /Packages
  - Unity package dependencies (managed by Unity)

## Wiki editing workflow (optional but recommended)
- Edits will happen through the Github wiki UI.
