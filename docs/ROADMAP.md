# Development Roadmap

**Current phase: Pre-production**

The destination is a large open-world VR game, but development should proceed through small, testable milestones. The full city is the long-term goal—not the first milestone.

## Phase 0 — Project foundation

- [x] Create the GitHub repository.
- [x] Establish the project vision and initial documentation.
- [ ] Decide whether the final setting uses licensed Batman/DC IP or becomes an original superhero world.
- [ ] Confirm engine and minimum target hardware.
- [ ] Define comfort, accessibility, and performance requirements.
- [ ] Create a first technical prototype when suitable development hardware is available.

## Phase 1 — VR interaction prototype

- [ ] Configure the chosen engine and OpenXR.
- [ ] Verify headset input and tracked controllers.
- [ ] Implement comfortable locomotion and turning options.
- [ ] Prototype hand interactions and object handling.
- [ ] Build a small test room.
- [ ] Test on standalone VR and PCVR hardware.

**Exit criteria:** A stable, comfortable VR test scene that runs on both target classes.

## Phase 2 — Player and core interaction

- [ ] First-person body and hand representation.
- [ ] Gadget selection and interaction framework.
- [ ] Basic climbing and ledge interaction experiments.
- [ ] Interaction feedback: sound, haptics, animation, and visual cues.
- [ ] Accessibility and comfort settings.

## Phase 3 — Traversal prototype

- [ ] Grapple-inspired traversal prototype.
- [ ] Gliding prototype with configurable comfort options.
- [ ] Rooftop navigation and landing.
- [ ] Fall recovery and safe boundary handling.

## Phase 4 — Gameplay systems

- [ ] Investigation and evidence interaction.
- [ ] Stealth and enemy awareness.
- [ ] VR-friendly combat prototype.
- [ ] Gadget and tool framework.
- [ ] Mission and objective systems.

## Phase 5 — City technology

- [ ] World streaming and district boundaries.
- [ ] Modular environment kit.
- [ ] Lighting and weather systems.
- [ ] Pedestrian and traffic simulation budgets.
- [ ] Interior loading and persistence strategy.

## Phase 6 — Vertical slice

Build one polished, compact district containing:

- A rooftop starting point.
- A short traversal route.
- One investigation.
- One stealth encounter.
- A small interior.
- A complete objective loop.

The vertical slice must meet agreed performance targets on both standalone and PCVR hardware before city production expands.

## Phase 7 — Full production

- Expand districts and interiors.
- Add story missions and side activities.
- Add vehicles if the design and performance budgets support them.
- Add progression, customization, and collectibles.
- Expand audio, animation, and environmental storytelling.

## Phase 8 — Optimization and release preparation

- Profile CPU, GPU, memory, and frame timing.
- Optimize separately for standalone and PCVR.
- Complete accessibility and comfort testing.
- Add settings, save handling, and input remapping.
- Run closed testing before any public release.

## Scope rule

Do not build a huge city before traversal, interaction, and streaming have been proven. A small polished district is more useful than a large unfinished map.
