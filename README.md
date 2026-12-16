# Sandbox

A falling-sand toy that runs in your browser. Pour sand, water, lava, fire and more, and watch simple rules turn into piles that slump, water that finds its level, and fire that spreads. There's no score and no goal. It's a fidget toy.

Everything is in one file, `sandbox.html`. It needs no build step, no libraries and no internet connection.

## Run it

Open `sandbox.html` in any modern browser (Chrome, Edge, Firefox or Safari), on a computer or a phone. It opens with the Volcano scene running.

## Controls

**Mouse or touch**

| Action | What it does |
| --- | --- |
| Click and drag | Pour the selected material. Hold still to pile it up. |
| Right-drag | Erase |
| Click the SANDBOX logo | Replay the logo animation |

**Keyboard**

| Key | What it does |
| --- | --- |
| `Space` | Pause or play |
| `.` or `N` | Step one tick (pauses first if running) |
| `G` | Flip gravity |
| `Z` or `Ctrl+Z` | Undo the last Clear, scene load or erase |
| `[` and `]` | Make the brush smaller or bigger (1 to 12 cells) |
| `E` / `H` / `C` | Eraser, Heat or Cool brush (press again to go back to the material) |
| `M` | Slow motion (quarter speed) |

**Panel buttons**

- **Materials**: pick what to pour. Hover a swatch to see what it does.
- **Brush**: slider for size, plus Eraser, Heat and Cool. Heat melts ice, boils water, lights wood and reheats lava. Cool freezes water, puts out fire and turns lava to stone. Neither one places material.
- **Flip gravity**: everything falls toward the ceiling. Gases rise the other way too.
- **Pause, Step, ¼×, Sound**: Sound is off by default. It's gentle filtered noise for fire, steam and explosions.
- **Scenes**: Hourglass, Volcano, Waterfall, Overgrown and Blank.
- **Clear / Undo**: Clear is instant. Undo brings the scene back (it keeps the last 10 snapshots).

## Materials

| Material | Behaviour |
| --- | --- |
| Sand | Falls and slides off piles at about 45°. Turns to glass after touching fire or lava for a while. |
| Gunpowder | Pours like sand. Explodes near fire or lava, with a small screen shake. Explosions chain. |
| Salt | Pours like sand. Dissolves in water and tints it slightly. |
| Ash | Light powder. Floats on water, then dissolves. Left behind by burnt wood. |
| Water | Falls, spreads sideways and finds its level. Puts out fire. |
| Oil | Lighter than water, so it floats. Burns easily. |
| Lava | Moves every 3rd tick, so it crawls. Lights wood and plants, turns water into steam (and itself into stone), and slowly cools to stone. Can melt stone, very rarely. |
| Acid | Flows like water. Eats almost anything it touches, except wall and glass. |
| Wall | Never moves and can't be destroyed (except by the eraser). |
| Stone | Never moves. Lava can melt it, slowly. |
| Wood | Never moves. Catches fire, burns for a few seconds, then turns to fire or ash. |
| Glass | Never moves. See-through. Acid can't touch it. |
| Ice | Never moves. Melts near heat. Slowly freezes water that touches it. |
| Plant | Drinks water it touches and grows vines that climb along surfaces. Burns. |
| Fire | Rises, flickers, spreads to things that burn, and dies to smoke after about half a second. |
| Smoke | Drifts up and fades. |
| Steam | Rises fast and turns back into water at the ceiling or when it fades. |
| Source | Copies the first non-solid material that touches it, then makes more of it forever. |
| Void | Deletes whatever touches it. |

## Scenes

- **Hourglass**: a glass hourglass with sand already running through the neck.
- **Volcano**: lava spills over a stone cone, burns the trees and huts, and hits the water at the bottom.
- **Waterfall**: a spring feeds a reservoir that pours down two ledges into a basin with oil on top. Overflow drains into a Void. After a couple of minutes the overflow carries most of the oil away.
- **Overgrown**: a stone castle with pools at its base. Vines drink the water and slowly climb the walls.
- **Blank**: an empty tank.

## Tuning

All the feel-related numbers are in the `TUNE` block near the top of the script:

| Setting | Default | What it changes |
| --- | --- | --- |
| `sandSlope` | `1` | How steep powder piles get. 1 ≈ 45°, 2 ≈ 63°, 3 ≈ 72°. |
| `waterSpread` | `4` | How far water looks and moves sideways each tick. Higher means water levels out faster. |
| `waterRest` | `60` | How many sideways moves a liquid cell gets before it settles. Lower stops surface movement sooner. |
| `lavaEvery` | `3` | Lava moves every Nth tick. Higher crawls slower. |
| `sourceRate` | `0.06` | How fast Source cells make material. |
| `ticksPerSecond` | `60` | Simulation speed. |
| `slowmo` | `0.25` | Speed multiplier in slow motion. |
| `maxTicksPerFrame` | `2` | Cap on simulation work per frame, so a slow device doesn't freeze. |

## How it works

- **Grid**: 200 × 130 cells stored in flat `Uint8Array`s, one byte per cell. There are no per-cell objects.
  - `grid` holds the material id.
  - `shade` holds a colour variation picked when the cell is created, so piles look grainy.
  - `life` is a scratch value that means different things per material: lifetime for fire and gases, heat for lava, moisture for plants, burn progress for wood, and a "settled" counter for liquids.
  - `dir` holds each liquid cell's flow direction, so water doesn't jitter in place.
  - `moved` marks cells that already moved this tick.
- **Update order**: each tick sweeps rows against gravity (bottom-up when gravity points down) and alternates left-to-right and right-to-left. The `moved` flag stops a cell from being updated twice in one tick.
- **Liquids**: a liquid cell falls if it can. If not, it scans up to `waterSpread` cells sideways for a lower spot and hops into it. If there's nowhere lower, it runs sideways until its `waterRest` budget runs out, then settles. That's what keeps a still surface still.
- **Rendering**: cells are written into three small `ImageData` buffers (solids and liquids, gases, and glow), each pushed with one `putImageData` per frame, then scaled up onto the screen with crisp pixels. The glow is blurred cheaply by shrinking it twice and stretching it back up with smoothing, then adding it on top. Smoke and steam are drawn smoothed and see-through.
- **Timing**: the simulation runs at a fixed 60 ticks per second, separate from the frame rate. The top-left of the tank shows the frame rate, the number of filled cells, and how many milliseconds the simulation takes per frame.

## Console

The page exposes `window.sandbox` for tinkering in the browser console:

```js
sandbox.loadPreset('volcano');        // load a scene (undoable)
sandbox.setPaused(true);
sandbox.put(100, 20, sandbox.ids.LAVA);   // place one cell at x, y
sandbox.rect(80, 100, 120, 110, sandbox.ids.WOOD);
sandbox.disc(100, 50, 6, sandbox.ids.GUNPOWDER);
sandbox.tick();                       // advance one tick
sandbox.flipGravity();
sandbox.TUNE.sandSlope = 2;           // change a tuning value live
```

## Known limits

- If you pour water into one spot of a very wide tank for a long time, it forms a low, wide hump that takes a few seconds to flatten after you stop.
- Waterfalls and pours look like a spray of drops rather than a solid sheet. That's normal for this kind of grid simulation.
- Sound only starts after you press the speaker button, because browsers block audio until you interact with the page.
