# THE HOLLOW KINGDOM
## I — The Obsidian Threshold

A mobile-first, browser-based 3D exploration prototype. The Obsidian City has been rebuilt around a more deliberate Gothic architectural composition: a monumental cathedral, layered urban canyon, funerary square, black-water canal, and a distant skyline swallowed by fog.

## Open the world

https://nixnesty.github.io/the-hollow-kingdo/

The page loads Three.js from jsDelivr, so an internet connection is required.

## Controls

### iPhone / touch
- Left virtual stick: move.
- Drag the right side of the scene: look around.
- EXAMINE: interact with a nearby relic or Morrow.
- FIELD NOTES: review discoveries and encounter records.
- CAMERA: toggle first-person and third-person views.
- PRESERVE: save progress in this browser.

### Keyboard
- WASD or arrow keys: move.
- Drag: look around.
- E: interact.
- J: field notes.
- V: change camera.

## Implemented in this milestone

- Rebuilt Obsidian City composition with a monumental cathedral, pointed lancet windows, buttresses, roof spires, layered facades, parapets, funerary markers, iron lamps, a causeway, and a dark reflective canal.
- Procedurally generated weathered stone texture, fog, cinematic tone mapping, directional lighting, point lights, vignette, and restrained grain overlay.
- Five inspectable relics with written environmental narratives.
- Morrow, a named inhabitant with a fixed patrol route and conditional dialogue.
- First-person and third-person camera modes.
- Touch movement, touch-look, keyboard controls, responsive resizing, journal, and local browser persistence.

## Important limits

This is still a deliberately bounded first-region prototype, not a finished AAA open world. The architecture is assembled from procedural Three.js geometry rather than bespoke scanned or authored 3D asset packs. Morrow follows a deterministic route; he is not an autonomous AI agent. There are no finished interiors, additional regions, streaming world, advanced collision/pathfinding, dynamic weather, spatial audio, multiplayer, cloud saves, or external AI services.

The source has received static structural checks. A successful GitHub Pages deployment does not establish that every iPhone Safari version renders it correctly or that performance has been measured on the user's device. Those runtime checks remain outstanding.

## Cost and privacy

The prototype uses no paid API or subscription. Discoveries and Morrow encounter counts are stored in local browser storage on the device/browser in use; they are not uploaded to a game server. Three.js is loaded from a public CDN.
