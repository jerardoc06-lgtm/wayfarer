# Wayfarer

A small open-world browser game: 3D models rendered as crisp pixel art with Three.js.

Ride a black horse as an armored knight across desert dunes, beaches, a sea with a ruined island and a forest camp. Fight slimes and scarabs, chop trees, mine rocks, craft torches and campfires, and survive the day/night cycle and weather.

## Play

Open `index.html` in a modern browser (it loads Three.js r160 from jsDelivr). Or serve the folder locally:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Controls

| Action | Keyboard / mouse | Touch |
| --- | --- | --- |
| Move | WASD / arrows | Left-side joystick |
| Sprint / slow the horse | Shift | Run |
| Use item / attack | Space, J or click | Big button |
| 3-hit combo | Tap attack again | Tap again |
| Charged spin | Hold attack (sword) | Hold |
| Dodge roll (mounted: charge) | K or right-click | Roll |
| Mount / dismount | E | Ride |
| Hotbar | 1–7 | Tap slot |
| Craft · zoom · mute | C · Z · M | Buttons |

## Features

- Low-res render target with a texel-snapped orthographic camera and sub-pixel smoothing
- Toon lighting, depth/normal outlines, locked colour palette with world-anchored dithering
- Water with refraction, planar reflections, caustics, ripples and beach swash
- Wind-swept grass and trees, falling leaves, toppling trees
- Weather: rain, storms with lightning, gales and sandstorms, morning fog
- Wildlife: birds, fish, crabs, butterflies, moths
- Spring-driven cape, plume, mane and tail; horse walk/trot/gallop, rearing and skids; foot IK on slopes
- Combat: combos, charged spin, dodge roll, stamina, mounted charge, hit-stop
- Synthesized sound (Web Audio, no audio files)
- Autosave to the browser's local storage
