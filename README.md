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
| Walk | WASD / arrows | Left-side joystick |
| Run / gallop | Hold Shift | Run (toggle) |
| Use item / attack | Space, J or click | Big button |
| 3-hit combo | Tap attack again | Tap again |
| Charged spin | Hold attack (sword) | Hold |
| Dodge roll (mounted: charge) | K or right-click | Roll |
| Block (tap just before a hit to parry) | Q or F (hold) | Block |
| Menu (settings, map, photo mode) | Esc | Menu |
| Mount / dismount, rest at a campfire at night | E | Ride / Rest |
| Hotbar | 1–7 | Tap slot |
| Craft · zoom · mute | C · Z · M | Buttons |

**Controller:** left stick walk · click left stick to toggle run / gallop · A / RT attack (hold to charge) · B roll · LT block · X ride / rest · Y whistle · LB / RB items · Back craft · Start menu. On-screen touch buttons hide while a controller is in use. Rumble on supported pads.

## Features

- Low-res render target with a texel-snapped orthographic camera and sub-pixel smoothing
- Toon lighting, depth/normal outlines, locked colour palette with world-anchored dithering
- Water with refraction, planar reflections, caustics, ripples and beach swash
- Wind-swept grass and trees, falling leaves, toppling trees
- Weather: rain, storms with lightning, gales and sandstorms, morning fog
- Wildlife: birds, fish, crabs, butterflies, moths
- Spring-driven cape, plume, mane and tail; horse walk/trot/gallop, rearing and skids; foot IK on slopes
- Combat: two randomized sword combo strings (slashes, diagonal, rising cut, thrust, overhead slam), charged spin, dodge roll, stamina, mounted charge, hit-stop
- Tool-specific swings: side chop for the axe, vertical mining strike for the pickaxe
- Walk / run / idle cycles with pelvis twist, knee lift and ankle roll; swimming in deep water
- Synthesized sound (Web Audio, no audio files)
- Block, timed parry and riposte; lock-on marker; enemy health pips; enemies that surround, circle, take turns and retreat
- Horse that follows you, nuzzles, spooks from enemies, shakes itself dry and jumps small obstacles
- Character reactions: shivering, shielding from sand, warming hands, panting; axe sticks in trunks, pickaxe recoils
- Survival: torches and campfires burn out, exposure in storms, sleep at a campfire until morning
- Night sky and moon reflected in water, puddles, trampled grass trails, wakes, ambient occlusion
- Pause menu with volume, graphics quality (lighter default on phones), calm mode, movable touch buttons, an explorable map and photo mode
- Generative music that follows time of day, weather and combat; reverb that changes with surroundings
- Autosave to the browser's local storage


### Combat moves
- Sword combos are four hits long.
- Sidestep: press Roll while blocking or locked on and moving sideways.
- Heavy hits can knock you down; you get up after a moment.


### Exploration
- 9 landmarks to discover, each with a journal entry (Menu → Map).
- Treasure chests at landmarks; some hold relics with lasting perks.
- Quests: *Mend the Sails* at Sevenfold Mill and *Clear the Road* at the Toll of Seven.
- Upgrades: Chitin blade → Sunforged blade (needs the Ember Core), and Scarab-plate armour.

### Enemies
- Slimes and scarabs, plus bone archers (keep their distance and shoot; block to deflect arrows), mossback brutes (slow ground slams) and night wraiths (afraid of torchlight).
- Boss: the Drowned Warden at the Drowned Chapel guards the chapel's sealed chest.

### A world that reacts
- Greenhollow villagers (Hedda at the mill, Old Bram at the toll gate, Wren the traveller, young Pip) walk the road, shelter from rain and enemies, go home at night and greet you.
- Rabbits and deer graze and bolt when you charge through.
- Camp upgrades crafted at camp: Bedroll (well rested), Stable (faster horse whistle), Cookpot (a salve each rest).

### Talking to villagers
Walk up to a villager and press Talk (E, X on a controller, or the Talk button on a phone), then pick what to say.
- Hedda gives *Mend the Sails*; Old Bram gives *Clear the Road* and tells the gate's story; Wren trades supplies and shares rumours; Pip wants to meet your horse.
- A gold marker floats over anyone with a quest to give or hand in.
- Pixel portraits blink, talk and change expression; each villager has their own voice; text pauses, shakes or whispers; the camera frames you both and villagers gesture as they speak.

### Satchel and menus
- Satchel (I / Tab, D-pad up, Bag button, or tap your health panel on a phone): gear, materials, relics and camp upgrades.
- Controller works in every menu: stick or D-pad to move, A select, B back, LB / RB tabs, left / right on sliders.

### Phone settings
- Vibration, aim assist, left-handed layout, interface size and button size (Menu → Settings).

### Interface
Hand-drawn pixel-art interface in weathered iron, dark leather, antique gold and parchment, all generated in code (no image files): knight's-shield HUD emblem that beats at low health, crimson health and sage stamina bars with a damage trail, leather-and-bronze hotbar, illustrated touch medallions, manuscript map and journal, framed dialogue portraits, the Drowned Warden's trident-crested boss bar, engraved discovery titles, a live pixel campfire and custom logo on the title screen, and a HUD that fades back while you explore calmly.

### The horse
A destrier with real anatomy (deep chest, sloping shoulders, withers, croup, forearm and gaskin, knees and backward-bending hocks, fetlocks, feathering and white socks), a steel chanfron, crimson caparison with the knight's cross, bridle with brass studs, war saddle, saddlebags and bedroll. Stirrups sit under the knight's boots and the reins run to his hand. Walk, trot, three-beat canter and gallop; ears that flick, prick at your whistle and pin back near danger; breathing that deepens after a hard ride, misty breath on cold nights; rests a hind leg, paws, grazes and drinks at water; rears at nearby thunder; looks toward enemies and braces into your swings; leather creaks as you ride; a soaked coat darkens and drips.

### Magic
Four spells, each with its own casting pose and effect. Cast with R, RT or the spell button; switch with G, D-pad down, or the rune beside the spell button. Aim the fireball with the mouse, the right stick, or by dragging from the spell button.
- **Fireball** (fire): hold to grow it (up to about three times the size and damage), aim where it lands, release to throw it in an arc. It bursts in flame, sets foes alight, scorches the ground, burns the grass away for a while and leaves small fires burning.
- **Tidal Surge** (water): a rolling wave that shoves enemies back, knocks arrows aside, heals you a little, puts out fires and leaves the ground wet. Works while swimming.
- **Stonebreak** (earth): slam the ground and a line of stone spikes erupts ahead, flinging foes into the air and leaving cracked ground and rubble.
- **Gale** (wind): a whirlwind that throws enemies outward, turns arrows back, flattens the grass, blows out small fires and carries you forward.

### First Light (guided opening)
New journeys begin with a short guide that teaches each thing when you first need it: walking, chopping and mining, whistling for the horse and riding to Greenhollow, talking to Hedda, a slime fight, then the Ember Shrine (where you learn Fireball), burning through a ring of brambles, and the rune stone inside that teaches Tidal Surge, Stonebreak and Gale. New journeys start with no magic; older saves keep every spell. Afterwards Hedda tells you about the waking waystones and sends you west to light the Saltwake stone, which opens your first mystery, The drowned log. It shows controls for touch, controller or keyboard, the compass points to each goal, and you can hide it at any time. Replay it from the Menu.

### Living ripples
The water near you runs a real wave simulation. Swimming, wading, the horse, splashes, rain, fireballs, Tidal Surge and Gale all push the surface; the rings spread, cross each other, bounce off the shore and fade in the shallows. Devices without float render targets fall back to the older drawn ripples.

### Living plants
Canopies have ragged leaf clusters and clumpy light and shade. Trees bend from the base like real trunks, with the crown lagging behind in the wind. Each tree is a spring: axe blows, the horse and shock rings from fireballs and Gale make it sway and shed leaves. Bushes, ferns, flowers and desert shrubs sway and part around you and the horse, and bushes rustle when you push through.

### Clarity
Characters stand out from the world: the knight, horse, enemies, villagers and wildlife get a clean 1-pixel outline and a slight colour lift, chests and shrines you can use glow with a warm pulsing edge, and the ground's speckle is softened. Settings → Pixel size: Chunky, Balanced (default, sharper on phones) or Fine.

### Inventory
A Minecraft-style inventory: equipment slots (head, chest, hands, feet, sword, shield, axe) on either side of a live, turnable preview of your knight, your health, blade power and relic count beneath him, a nine-wide satchel grid with stack counts, the hotbar row, and a tooltip box. Tap an empty equipment slot to choose gear for it. Every outfit piece has its own icon.

### Credits
- Music: *Atmospheric Adventures* by Rosentwig.
- Sound effects: *Free Medieval Weapon Sounds* (moneywithjjcom) and *Nature & Weather SFX Lite* by VD Sounds. Royalty-free; included in the game only, not for redistribution on their own.
