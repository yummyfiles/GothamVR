# Technical Overview

This document records the current technical direction. Choices marked **proposed** are not final until tested on target hardware.

## Target platforms

### Standalone VR

Primary constraints:

- Tight CPU and GPU frame budgets.
- Limited memory and storage bandwidth.
- Efficient materials, lighting, and draw calls.
- World streaming and level-of-detail systems.
- Conservative physics, animation, and AI budgets.

### PCVR

PCVR should share core gameplay systems while supporting scalable rendering quality, higher-resolution assets, richer lighting, and optional visual effects.

## Proposed technology

| Area | Proposed choice | Status |
|---|---|---|
| Engine | Unity | Not confirmed |
| Rendering | Universal Render Pipeline | Proposed |
| XR runtime | OpenXR | Proposed |
| Interaction | XR Interaction Toolkit or a custom layer | To evaluate |
| Language | C# if Unity is selected | Conditional |
| 3D creation | Blender | Proposed |
| Version control | Git + GitHub | Selected |

The final stack must be validated against current headset support and the project's performance requirements before implementation.

## Architecture principles

1. **Shared gameplay, separate quality profiles.** Avoid maintaining two unrelated games for standalone and PCVR.
2. **Input abstraction.** Gameplay systems should not depend directly on one controller model.
3. **Comfort is configurable.** Support smooth and snap turning, adjustable locomotion, seated/standing play, and comfort aids.
4. **Data-driven content.** Keep gadgets, interactions, missions, and tuning values configurable where practical.
5. **Profile early.** Test performance on actual target hardware; editor performance is not a reliable substitute.
6. **Stream the world.** Load city areas and interiors as needed rather than keeping the entire world active.
7. **Keep systems modular.** Traversal, interaction, combat, AI, missions, audio, and world streaming should have clear boundaries.

## Suggested high-level modules

- Player: rig, body representation, locomotion, settings.
- Interaction: hands, objects, interfaces, interaction feedback.
- Traversal: climbing, grappling-inspired movement, gliding.
- Gadgets: equipment inventory and individual tools.
- Combat: encounters, defensive interactions, enemy responses.
- Investigation: scanning, evidence, objectives.
- AI: perception, navigation, behavior.
- World: districts, streaming, weather, ambient activity.
- Vehicles: vehicle interaction and driving.
- Missions: objectives, progression, save state.
- Platform: XR input, platform capabilities, quality profiles.

## Performance approach

Do not set hard frame-rate promises until the minimum standalone and PCVR hardware are selected and profiled. Establish per-platform budgets for:

- Frame time and dropped frames.
- CPU and GPU utilization.
- Memory use.
- Draw calls and visible geometry.
- Physics and active AI.
- Loading time and streaming stalls.

## First prototype

The first playable prototype should be a small test environment, not an open-world city. It should validate headset startup, controller input, locomotion, object interaction, comfort settings, and performance on both target platform classes.
