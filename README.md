# Corivo Fluids

Real 3D water for Unreal Engine 5.9: place a spring, press Play, and the water falls, runs over the ground, fills rooms and
caves and spills over, simulated on the graphics card against your level's collision. Version 0.3.0.

**Needs Windows, DirectX 12 and Shader Model 6** (Project Settings > Platforms > Windows > Targeted RHIs). Without it the log
says so and there is no water.

![Realistic water](media/CorivoFluids_Realistic.jpg)
![Painted water](media/CorivoFluids_Stylized.jpg)

## Quick start

1. Turn on **Show Plugin Content** in the Content Browser and open `Corivo Fluids Content/Blueprints`.
2. Drag **BP_WaterSource_Realistic** or **BP_WaterSource_Stylized** into the level. The arrow is where the water comes out.
3. Press Play. No volume, no baking.
4. Optional: drag **BP_FluidDrain** into the room or cave. Its height is the water level.

`Demo/L_CorivoFluids_Demo` shows both looks in two equal halls next to each other, each with one spring. Play starts above
them with a view into both. `Demo/L_CorivoFluids_Drain` shows the drain.

## The spring

| Setting | |
|---|---|
| `Litres Per Second`, `Radius`, `Speed` | how much water, how wide, how fast it comes out |
| `Endless` | on: the spring never runs dry (see below) |
| `Mist` | spray cloud where falling water hits: 0 = none, 1 = normal |
| `Start On`, `Turn On`, `Turn Off`, `Remove Fluid`, `Get Litres` | start and stop it from Blueprint (levers, triggers); water that is there stays |
| `Reach`, `Max Drop` | how far the water is simulated on open ground; closed rooms are simulated whole up to 2.5 x `Reach` |
| `Quality` | Low / Medium / High: about 250 k / 550 k / 1.2 M cells, 200 k / 500 k / 1 M particles |
| `Active Distance` | the water waits while the camera is farther away than this |
| `Material`, `Tear Strength`, `Show Droplets` | the look; make a material instance to change the colours |

## Keep the water at a height: the drain

![The drain at 1 m](media/CorivoFluids_Drain.jpg)

1. Drag **BP_FluidDrain** (`Corivo Fluids Content/Blueprints`) into the pool or cave.
2. Move it up or down: **its height is the water level**. In the editor a round blue grid shows where the surface will be.
3. Press Play. The water rises to the drain and stays there, while the spring runs on.

`Demo/L_CorivoFluids_Drain` shows it: one spring, one drain, and a scale on the wall to read the level.

It does not matter where in the pool the drain stands. The whole pool sinks or stays evenly, there is no whirl and no hole.
Only the water it stands in is held. A waterfall into the pool, a stream above it, and a room that is joined to it only by an
overflow higher than the drain keep their water.

| Setting | |
|---|---|
| `Start On`, `Turn On`, `Turn Off`, `Is On` | open and close it from Blueprint. Closed: the water rises again. Opened again: it sinks back |
| `Max Litres Per Second` | the most it takes. When more comes in, the water rises above the drain. 0 = no limit |
| `Get Litres Per Second` | what it takes right now |

- Moving the drain during play moves the water level: down, the water sinks to it; up, the spring fills the pool to the new height.
- Several drains in one pool: the lowest one counts. Up to 8 drains per simulated space; more get a warning in the log and do nothing.
- In a wall, a slope or a rock it uses the nearest open place at its own height, up to 1.5 m away. When there is none at its height, or
  when it stands in the floor (up to 1 m), the water sinks to the lowest place it can reach there, and the log says so.
- In the air it waits until the water rises to it. When nothing comes for a minute, or when no spring is near, the log says so once.
- Two rooms joined by a doorway are one pool. The room the drain stands in has the right height; while much water runs through a narrow
  door, the other room stands a few centimetres higher or lower.
- What counts is the amount of water. Where it runs in fast, over a slope or right under a big fall in a narrow shaft, it is full of air and
  waves: the surface you see can stand about 5 cm beside the drain's height there, in a narrow shaft about 10 cm. In calm water it fits.
- Very shallow water (less than about three cells deep; the cell size is in the log at the start) is held less exactly: the lowest level it
  can hold is about one and a half cells above the ground. A shelf with 15 cm of water that a strong spring runs over stood 1.5 cm too high with
  `Quality` High, 9 cm with Medium and 14 cm with Low.
- The water has to be enough to reach the drain. The spring makes its cells up to a third larger for that when the level starts. When that
  is still not enough, there is a warning in the log: choose a higher `Quality`, a lower drain or a smaller pool. This looks at drains that
  are there at the start, not at drains made during play.
- Water that stands much too high sinks at about 15 cm per second.

## A spring that never stops: Endless

The computer can keep only a certain amount of water (`Quality`: Low 200,000, Medium 500,000, High 1,000,000 particles). With **Endless** on,
which is the default, the spring runs on with full strength when that amount is used up. It takes the water it needs out of the calm pools,
as much as it lets out, so the levels stay where they are. With **Endless** off, the spring stops at that moment until water leaves.

- As long as there is water left, both settings are the same.
- In a closed room the water rises to the top of the highest endless spring in it and stays there, or up to a drain that stands higher. (With
  Endless off it goes on rising until the amount is used up.)
- In very wide, shallow pools the surface beside the spring can rise slowly by a few centimetres over some minutes (measured: 4 cm in a
  pool of 20 x 20 m, 40 cm deep). A drain just below the level prevents that.
- Water is not taken out of the waterfall or out of thin running water, and pools that nothing runs into keep their water.
- A spring without Endless in the same space stops when the amount is used up; the free water goes to the endless ones.
- A drain and Endless work together. With a drain the amount is usually never used up, because the drain makes room for new water.

## Mist where falling water hits

Spray rises by itself where falling water hits water, floor or rock: a fine veil with **BP_WaterSource_Realistic**, a few round
painted puffs with **BP_WaterSource_Stylized**. More water or a higher fall gives more, a trickle gives none, and it thins out when
the spring is off. It is lit by the level's lights and needs no fog in the level.

`Mist` on the spring sets how much: 0 = none, 1 = normal, 2 = a lot. Springs that share their water use the value of the first one. `Mist Material` and `Painted Mist` (advanced) belong
to the look and are set in the two Blueprints.

### Looks

Make a material instance of `M_Water_Realistic` or `M_Water_Stylized`, change it and set it as the spring's
`Material`. Lengths are in cm, colours are linear.

`M_Water_Realistic`: clear water; falling water starts clear and turns white with the height it has fallen.

| Parameter | |
|---|---|
| `Absorption` | light the water swallows per cm; the colour of deep water is what is left |
| `Scattering`, `BubbleScattering`, `BubbleDepth` | milkiness of clear water and of water full of bubbles, and how deep the bubbles reach |
| `SheetThickness`, `WetDarkening`, `Caustics` | body of falling water, darker ground under water, threads of sunlight on the ground |
| `RippleStrength`, `RippleSize`, `Refraction` | height and length of the waves, how much they shift what lies behind |
| `StrandStrength`, `StrandSize` | relief and width of the strands in fast water |
| `Specular`, `WaterRoughness`, `ReflectionBlur` | reflections; 0.255 is real water. The blur needs temporal anti-aliasing |
| `FoamColour`, `FoamAmount`, `FoamFrom`, `FoamSize` | foam on the water; `FoamFrom` = share of air where it begins |
| `FallFoam`, `FallClear`, `FallCover`, `EdgeFray` | how white falling water gets, over which height (m), how opaque, how frayed its outline |

`M_Water_Stylized`: painted water with four colour steps, foam lace, shore lines and long streaks. Needs **Generate
Mesh Distance Fields** (Project Settings > Rendering) for the shore lines and colour steps; without it they follow
what is seen through the water and falls have no white foot.

Both looks use the distance fields to find closed roofs: in a cave the water takes no sky light. Without them set
`ShadeFill` to 0 and `LightShare` to 1 for stylized water in a cave.

| Parameter | |
|---|---|
| `ShallowColour`, `MidColour`, `BlueColour`, `DeepColour` | the four steps from the shore to deep water |
| `ShallowDepth`, `MidDepth`, `DeepDepth`, `BandSoftness` | where the steps change and how soft; about 28 more than the real depth in open water |
| `ShallowCover`, `DeepCover`, `Brush` | how much the paint hides the ground, brush variation inside a step |
| `FoamColour`, `FoamToneColour`, `FoamShadowColour`, `FoamShade` | foam: light tone, second tone, in the shade, how much gets the second tone |
| `FoamAmount`, `FoamFrom`, `FoamFull`, `LaceFrom`, `SolidFrom`, `Breakup`, `Islands` | how much foam; at which amounts lace and solid foam begin; how patchy; spots of foam |
| `LaceSize`, `LaceWidth`, `LaceDrift`, `LaceTurn` | cells of the lace, width of its lines, how far it drifts, seconds until it is renewed |
| `ShoreWidth`, `SecondLine` | width of the line along walls and rocks, distance of the second one (0 = no line) |
| `WallPull`, `WallReach` | draws the edge of the pool to the wall (0 = off), and from how far |
| `FallColour`, `FallShadeColour`, `FallLightColour`, `FallFrom`, `FallSpeed`, `StreakSize`, `FootHeight` | falling water: colours, falling speed (m/s) where it begins, streaks, height of the white foot |
| `Waves`, `Veins`, `Highlights`, `HighlightSize`, `GlintSize`, `GlintSpacing`, `Specular`, `WaterRough` | calm water: waves, light net, strokes, stars, reflections |
| `LightShare`, `ShadeFill` | how much sun and shadow, and how much sky light, the paint takes |
| `Absorption`, `Scattering` | tint of the ground where it shows through |

How it finds its space: at the start it pours water into a coarse grid, always into the lowest place it can reach, with line
traces against static collision. Springs whose spaces touch share one simulation. The cell size follows from the space and
`Quality`. A spring made during play gets its space then, or joins the water it stands in.

Limits: the level needs static collision and is read once at the start (doors, digging and moving objects do not change the
water yet). No swimming volume or buoyancy yet. On wide open ground a thin film is finer than the cells and only partly drawn.
Falls of 10 m and more tear into hard-edged strands.

## Early version

Version 0.3, in development. Planned next: characters that interact with the water, and other liquids such as slime and blood.

## How the water works

Particles on a pressure grid (FLIP): eight particles per full cell, each the same amount of water, so the volume is the
particle count and cannot drift. `FluidVoxels.usf`, `FFluidSim`, `AFluidVolume` (made by the spring).

- 100 fixed steps per second. Between two steps the water is drawn further along its way, so it moves evenly at any frame
  rate. Down to 25 frames per second it keeps real time, below that it runs slower.
- Only the blocks of 4 x 4 x 4 cells that hold water are simulated and drawn.
- Pressure: 16 red-black sweeps (Low 10), solved together with a push that keeps the particles' density even. Faces are open
  by the share of rock in their cells, so a slope is a slope and not a staircase.
- Every particle carries air: taken up in impacts and in flight, lost over time. Foam travels with the water.
- Drawing: the particles go into a finer density grid; from it a compute shader builds the surface as a mesh every frame.
  Real geometry: lit, shadowed and refracted where it is. The vertices carry flow, tear, air and density for the material.

`Fluid Volume` can also be placed by hand (advanced): its own box, several sources, sphere drains, freezing,
volumes in a row (`FeedFrom`).

Console: `CorivoFluids.Volume.Sources <1|0>`, `CorivoFluids.Volume.Reset`, `CorivoFluids.Volume.Stats`, `CorivoFluids.Volume.Rock`.

### Measured

RTX 4080 SUPER, 1280 x 720, demo hall, Medium, 700 l/s, one spring simulated:

| | 8 s | 20 s | 60 s |
|---|---|---|---|
| Water passes, GPU | 0.6 ms | 0.8 ms | 1.6 ms |
| Whole frame, GPU | 3.8 ms | 4.0 ms | 4.8 ms |

Lost water: 0 litres.

## Basins: water far away

For water that fills and drains out of sight, a cheap balance with a flat surface.

Two layers that always agree on the amount of water:

| Layer | What | Where it runs |
|---|---|---|
| Balance (`FWaterGraph`) | per basin: volume, level (from a level-volume table of the traced ground); per link: flow by hydraulics (weir over an edge, Torricelli through an opening, fixed inflow). Fixed 30 Hz, doubles, deterministic | CPU, every basin, always |
| Grid (`FWaterGridSim`, `WaterPipes.usf`) | shallow water on a height field, virtual pipe model: depth + four outflows per cell; volume moves only between cells, so the grid keeps its water exactly | GPU compute (RDG), only basins near the camera |

The balance is the truth (gameplay, saving). A link's flow is taken out of the source basin's grid at the link actor
and put into the target basin's grid at its inlet, so both layers move the same volume.

Detail per basin (`UWaterBasinSubsystem`, by distance of the camera to the basin's box, with hysteresis and a cap on
grids): **Grid** (full simulation), **Surface** (a still surface at the balance level, redrawn only when the level
moves), **Balance** (nothing drawn). Nothing pauses: a basin out of sight keeps filling and draining in the balance;
its grid restarts as a still surface at the balance's level.

### Use

1. Place `Water Basin` actors; the blue box says where water can be (axis aligned, its bottom at or under the
   lowest ground). `StartLevel` = water above the box bottom at the start, `CellSize` 10-50 cm (max 512 x 512 cells).
2. Place `Water Link` actors: **Overflow** (actor height = crest, `Width`), **Opening** (actor height = bottom of
   the hole, `Area` cm^2), **Inflow** (`LitresPerSecond`; without `From` from outside). `From` / `To` basins (none = outside),
   `Inlet` = where the water arrives in `To` (edit widget).
3. Blueprint: `SetOpen`, `GetFlowLitres` on links; `GetWaterLevel`, `GetVolumeLitres`, `AddWaterLitres`, `GetTier` on basins.

Settings: Project Settings > Plugins > Corivo Fluids (distances, max grids, balance rate, substeps, damping, material).

Console: `CorivoFluids.Stats` (per basin level, volume, grid volume read back from the GPU, and the balance check),
`CorivoFluids.StatsEvery <s>`, `CorivoFluids.Open <link> <1|0>`, `CorivoFluids.ForceTier <-1|0|1|2>`.

## Support

Questions and problems: [Issues](https://github.com/ITemre/CorivoFluids/issues). The plugin itself is sold on Fab, this page is its documentation.
