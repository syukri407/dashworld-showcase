# Dashworld

**Actively in development · approximately 50%**

Dashworld is a 3D mobile endless runner currently approximately 50% through development. Core gameplay systems have been implemented, while map design, environments, visual assets and gameplay refinements remain in active development. All screenshots and gameplay footage represent a work-in-progress build and do not reflect the final product.

**Estimated development milestone: 50%** — an owner estimate, not a measured completion guarantee.

`██████████░░░░░░░░░░ 50%`

**Developer:** Mohamad Syukri bin Mokhtar.

![Gameplay](media/gameplay.webp)

## Implemented systems

- Three-lane running, touch swipes and keyboard review controls.
- Jumping, sliding, collision handling, distance scoring, Game Over and restart.
- Seeded procedural encounters with hazards, elevated routes and route-validation logic.
- Road-relative movement through curved/hilly paths.
- Pooled course geometry, incremental configuration, bounded path caches and world rebasing.
- Character and animation integration through Blender/GLB and Godot resources.
- Current animated gameplay previews and Android debug packaging.

## Technology

Godot · GDScript · Blender · GLB/glTF asset workflow · automated regression scripts.

## Procedural track and encounter design

The game separates route planning, geometry construction, encounter validation and player movement. A four-chunk course pool recycles ahead of the runner. Road frames align lanes, collision geometry and scenery. Elevated paths use entry ramps and rooftop/landing checks. This is a constrained procedural route family, not arbitrary spline/junction support or exhaustive proof of solvability.

## Technical challenges and solutions

| Challenge | Implemented approach |
| --- | --- |
| Repeated endless-world allocation | Reusable course chunks and pooled geometry slots |
| Spread procedural construction cost | Incremental configuration and amortized validation |
| Long-running coordinate precision | World rebasing and a bounded road cache |
| Keep motion aligned on curves and hills | Shared road-relative frames for movement and geometry |
| Integrate presentation with gameplay | Separate character/animation preview adapters and existing controller state |

## Character integration

Existing character and animation resources are integrated into gameplay previews. The character workflow includes externally generated/supplied Meshy/Mixamo inputs; this showcase does not claim every model or animation was created manually from scratch. The studio image below is a Blender render of the existing imported character, not a gameplay screenshot.

![Existing character, studio render](media/character.webp)

## Captured scenes

![Three-lane running](media/three-lane-running.webp)

![Mountain environment — inspection camera](media/mountain-environment.webp)

![Elevated routes — inspection camera](media/elevated-routes.webp)

![Running preview](media/running-angle.webp)

The environment and elevated-route images use inspection camera positions in an isolated copy of the current game. They show actual generated geometry, not normal player camera angles. Gameplay screenshots use the current animated preview. No AI-generated substitute imagery is used.

Work-in-progress footage. Map design and visual environments are subject to change.

## Gameplay demonstration

[Watch the 25-second gameplay demonstration](media/gameplay-demo.mp4)

Work-in-progress footage. Map design and visual environments are subject to change.

Recorded from the isolated current animated gameplay preview with scripted input following the generated route commands. It is an automated demonstration of actual game rendering and physics, not a human-play session. Video is silent and uses the engine's recorded 360×640 viewport at 60 FPS. Recording FPS is not a target-device performance benchmark.

## Verification and current limitations

The source audit identified regression scripts for movement, route choices, curves, jumps, collisions, camera behavior and Android payload checks. Historical test reports were not rerun as a complete suite for this showcase. The current game rendered through Godot Mobile/Vulkan, and the demonstration completed about 25 simulated seconds without a fatal collision.

Device performance, final animation/art/audio polish and release readiness remain work in progress. A configured 60 FPS cap does not establish sustained 60 FPS on Android. Character presentation in previews is distinct from the base main scene. No shipped commercial release or completed optimisation benchmark is claimed.

## Intellectual property

Copyright © 2026 Mohamad Syukri bin Mokhtar. All rights reserved. The original projects, source code and proprietary assets remain confidential. Showcase documentation, screenshots and demonstration media are provided for demonstration purposes only; no licence to the underlying software or assets is granted. Third-party materials remain subject to their respective owners’ rights.
