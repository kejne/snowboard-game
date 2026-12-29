# Snowboard Game

A 3D snowboarding game built with Three.js. Pick a slope difficulty and carve down a groomed piste through the forest.

## Play

Open `index.html` in your browser, or serve it with any static file server:

```bash
# Python
python -m http.server 8000

# Node
npx serve .
```

Then navigate to `http://localhost:8000`.

## Slopes

Each round starts with a slope selection (keys 1–4 or click):

| Slope | Feel |
|-------|------|
| Green (1) | Gentle cruiser, high friction |
| Blue (2) | Cruising |
| Red (3) | Steep |
| Black (4) | Expert ice, low friction |

Steepness varies along every run — expect steep pitches and flat rests.

## Controls

| Key | Action |
|-----|--------|
| A / D | Carve left / right |
| S | Snowplow brake (board flat, lean back; holds A/D to choose direction) |
| Space | Jump (clears small rocks) |
| R | Back to slope select |
| 1–4 | Start a round on that slope |

Hit a tree, rock, or gate post and you wipe out — tumble, bounce, restart.

Snow berms line the piste edges: ride over them slowly, or hit them fast
to launch into the air. Beyond the berms is dense forest; terrain banks
and a hard limit keep you within about two slope-widths of the piste.

## Costumes

Press **C** (or the button in the slope menu) to switch between
**CaptainMan** (blue suit, cowl mask, utility belt, CM chest badge) and
**Kid Danger** (green suit, mask, yellow belt, KD chest badge).

## Tech

- [Three.js](https://threejs.org/) (r128, via CDN)
- Vanilla JavaScript, no build step required
- InstancedMesh forest, vertex-colored piste, single height function shared by mesh and physics
