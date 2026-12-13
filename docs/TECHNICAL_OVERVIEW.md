# Technical Overview

This is where I'll keep track of the tech we're considering and how the game could be put together. Nothing marked as proposed is final until it's been tested.

## Platforms

### Standalone VR

Standalone headsets have much less hardware to work with than a gaming PC, so we need to be careful with:

- CPU and GPU usage.
- Memory and storage.
- Lighting, materials, and draw calls.
- How much of the city is loaded at once.
- Physics, animations, and AI running in the background.

### PCVR

PCVR should use the same core gameplay systems, but it can have higher graphics settings, better-looking assets, more detailed lighting, and extra effects when the user's PC can handle them.

## Tech we're considering

| Area | Current idea | Status |
|---|---|---|
| Engine | Unity | Not decided yet |
| Rendering | Universal Render Pipeline | Proposed |
| VR support | OpenXR | Proposed |
| Interactions | XR Interaction Toolkit or custom system | Need to test |
| Programming | C# if we go with Unity | Depends on engine |
| 3D modeling | Blender | Proposed |
| Version control | Git + GitHub | Using |

I don't want to lock in an engine just because it sounds good. It needs to work for the platforms we're targeting.

## How I'd like the project structured

- **Player:** VR rig, hands, movement, and player settings.
- **Interaction:** Picking things up, buttons, objects, and interaction feedback.
- **Traversal:** Climbing, grappling-style movement, and gliding.
- **Gadgets:** Equipment, gadget selection, and individual tools.
- **Combat:** Combat interactions and enemy responses.
- **Investigation:** Scanning, evidence, and objectives.
- **AI:** Enemy behavior, awareness, and navigation.
- **World:** City districts, loading, weather, and ambient activity.
- **Vehicles:** Getting into, interacting with, and driving vehicles.
- **Missions:** Objectives, progression, and save data.
- **Platform:** Headset input, hardware differences, and graphics settings.

These are just the main areas. The actual structure can change once development starts and we know what works.

## A few technical rules

1. **Don't make two separate games.** Standalone and PCVR should share the same main gameplay systems wherever possible.
2. **Keep input flexible.** Don't make every system depend on one specific controller.
3. **Give players movement options.** Smooth turning, snap turning, different locomotion options, and seated/standing support should be considered.
4. **Keep things configurable.** Gadgets, missions, interactions, and gameplay values shouldn't need code changes for every little adjustment.
5. **Test on actual headsets.** Running well in the editor doesn't mean it'll run well on a headset.
6. **Load the city in sections.** We can't keep an entire open world running at once, especially on standalone.
7. **Keep systems separate.** It should be possible to work on traversal without breaking the mission system, for example.

## Performance

We need to pick the minimum hardware before setting actual performance targets. Once that's decided, we'll track:

- Frame timing and dropped frames.
- CPU and GPU usage.
- Memory usage.
- Draw calls and visible geometry.
- Physics and active AI.
- Loading times and streaming problems.

## First prototype

The first playable build should be a small test area, not Gotham. It needs to prove that the headset starts correctly, controllers work, movement feels good, objects can be interacted with, comfort settings work, and performance is acceptable on both target platforms.