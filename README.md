# THE HOLLOW KINGDOM
## I — The Obsidian Threshold

Mobile-first browser exploration prototype. Designed for iPhone Safari and desktop browsers.

## Live build

https://nixnesty.github.io/the-hollow-kingdo/

## Controls

- Left touch stick: move.
- Drag the right side of the scene: look.
- EXAMINE: inspect a trace or speak to a nearby inhabitant.
- FIELD NOTES: review discoveries.
- CAMERA: switch first- and third-person.
- LOCAL MIND: optionally initialize the on-device language model.
- PRESERVE: save browser-local progress.

Keyboard: WASD/arrows to move, E to interact, J for notes, V for camera.

## World

### Obsidian City
A Gothic urban district with a cathedral threshold, black-water canal, funerary square, environmental traces and three inhabitants:
- Morrow, municipal archivist.
- Sister Vey, keeper of the unlit sanctuary.
- The Ferryman, keeper of the black canal.

### Cathedral of Thorns
Enter through the city cathedral threshold. The connected exterior district loads an original 17.86 MB CC0 Gothic cathedral GLB from Innerscene on demand. It is a full-scale 64 × 114.2 × 74 m exterior model, with the west entrance facing the approach road. The model is not a complete interior; the crypt below is a separate explorable space.

### The Hollow Palace
Descend from the cathedral entrance. The palace room is assembled from the published 3DAssets.dev Vampire Crypt and Gothic Cathedral demo: 67 placements of 24 distinct CC0 GLB models, with the exact published layout and manifest resolved at runtime. The game loads each distinct model once, clones it for each placement, and adds a room shell and localized lighting. Some included model clips are triggered by proximity. Important provenance note: the pack's own manifest identifies all 127 assets as AI-generated using Claude Fable 5.1. It is a hand-painted-style Gothic kit, not a bespoke human-sculpted or photogrammetric asset set, and should not be mistaken for the final no-generic-AI visual standard.

The palace throne is occupied by the Hollow King, an original character inspired by King Stargher's theatrical, authoritarian, psychologically oppressive presence in *The Cell*. The character design is original and does not reproduce the film character.

## AI inhabitants

The optional LOCAL MIND control checks WebGPU and loads Qwen2.5-0.5B-Instruct through WebLLM into the browser. If it initializes successfully:
- Each inhabitant has a separate identity prompt, personality, motives, fear, belief and voice direction.
- Each has a separate persistent conversation history and remembered facts.
- An autonomous decision cycle periodically asks each inhabitant to choose a bounded world goal, record a private thought and mood, and produce a line when another inhabitant is nearby.
- Agent-to-agent exchanges update relationship records and shared world events.
- Player discoveries and world events are included in subsequent decision context.

The language model is shared between inhabitants; they are not separate model instances. The local model does not control every animation, physics interaction or world system. Patrol movement and movement toward selected locations are game simulation, not model-generated locomotion or full pathfinding. If WebGPU or model initialization fails, the UI reports the failure; authored fallback dialogue is not AI-generated.

The model is not loaded automatically. The first use downloads roughly 950 MB of model weights and requires compatible WebGPU hardware/browser plus sufficient GPU memory. Safari supports WebGPU, but support remains partial and the actual iPhone 16 inference path has not been device-tested. No paid API key or cloud inference endpoint is used.

## Persistence

Discoveries, agent conversations, remembered facts, relationship records and world-event notes are stored in local browser storage on this device. There is no cloud save or multiplayer backend.

## Verification and limits

The JavaScript module passes a local syntax check and GitHub Actions publishes the static site. Those checks do not prove successful WebGL rendering, successful CDN model loading, WebGPU inference, or acceptable frame rate on a particular iPhone. Those still require a real-device test.

This is an evolving prototype, not a finished GTA-scale open world. The Obsidian City architecture is still procedurally assembled and does not yet meet the target's bespoke photorealistic asset standard. The Hollow Palace is a more authored, hand-painted asset environment, not photorealistic scans. The project still needs additional authored regions, larger connected world streaming, full collision and navmesh pathfinding, deeper agent-to-agent social systems, reactive city systems, spatial audio, dynamic weather and comprehensive device profiling.

## Asset license

The Cathedral of Thorns exterior model is an original CC0 model from Innerscene. The Vampire Crypt and Gothic Cathedral models are published under CC0 1.0 Universal by 3DAssets.dev; their manifest records AI generation. The project loads the public CDN models and layout at runtime.

## Updated mobile controls and scene work

- Left virtual stick moves relative to the direction the camera faces; pushing up moves toward the cathedral from the starting position.
- Drag on the right half of the scene to turn and look. Vertical drag adjusts pitch.
- INTERACT is a separate, larger lower-right touch target. It examines traces, speaks to inhabitants, and enters or exits thresholds when nearby.
- FIELD NOTES, CAMERA, LOCAL MIND and PRESERVE sit in a separate row above the movement controls. The landscape layout moves this row to the top edge.
- The initial camera now faces into the district rather than away from its main route.
- The cathedral exterior uses its authored Y-up GLB orientation. The previous 90-degree rotation laid the building sideways. Its distance fog has been reduced, and the city paving and stone materials have added surface texture.
- The city cathedral façade now has a rose window with radial tracery, fluted piers, a ceremonial stair and flanking figures.

These are code-level and browser-layout changes. Actual touch feel and frame rate still require testing on the target iPhone.
