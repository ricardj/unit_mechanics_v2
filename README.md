# unit_mechanics_v2

A university coursework prototype (2019) built in Unity (`unity_mechanics_v2.sln`) implementing stealth and AI unit mechanics, including guard patrol/hunt state behaviors, field-of-view detection, restricted zones, and player/prisoner controllers.

## Key Components

- **Guard AI & State Behaviors** (`Assets/Scripts/Guard/`, `Assets/`):
  - `GuardBehaviour.cs`, `Patrol.cs`, and `Hunt.cs` for patrolling and pursuing targets.
  - Reusable state and action scripts: `BaseState.cs`, `Wait.cs`, `WaitBehaviour.cs`, and `FightBehaviour.cs`.
- **Field of View Detection** (`Assets/Scripts/FieldOfView/`): Vision cone and line-of-sight detection (`FieldOfView.cs`) with a custom Unity Editor visualizer (`FieldOfViewEditor.cs`).
- **Prohibited Zones** (`Assets/`): Restricted area detection and management via `ProhibitedAreaBehaviour.cs` and `ProhibitedZoneManager.cs`.
- **Player & Prisoner Entities** (`Assets/Scripts/Player/`, `Assets/Scripts/Prisioner/`): Player controls (`PlayerController.cs`, `Controller.cs`) and prisoner AI/behavior (`PrisionerBehaviour.cs`).

## Project Structure

```text
Assets/
├── Scenes/
│   └── developing_stick_tares.unity
├── Scripts/
│   ├── FieldOfView/      # FieldOfView.cs, FieldOfViewEditor.cs
│   ├── Guard/            # GuardBehaviour.cs, Patrol.cs, Hunt.cs
│   ├── Player/           # PlayerController.cs, Controller.cs
│   └── Prisioner/        # PrisionerBehaviour.cs
├── BaseState.cs
├── FightBehaviour.cs
├── ProhibitedAreaBehaviour.cs
├── ProhibitedZoneManager.cs
├── Wait.cs
└── WaitBehaviour.cs
Packages/
ProjectSettings/
unity_mechanics_v2.sln
```

## Requirements & Tech Stack

- **Unity**: `2018.3.5f1`
- **Language**: C#
- **Packages**: TextMeshPro `1.3.0`, Unity Analytics `3.2.2`, Unity Ads `2.0.8`

## Getting Started

1. Clone this repository and add the folder in **Unity Hub**.
2. Open the project using **Unity `2018.3.5f1`**.
3. Open `Assets/Scenes/developing_stick_tares.unity` and press **Play**.
