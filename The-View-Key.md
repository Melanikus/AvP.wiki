# The view key (J)

AvPx has test views that show what the renderer is doing: the shadows, the snow and the water. Press **J** to step to the next
view. Each press shows the view's name at the top of the screen and writes it in the log (`VIEW: ...`).

## When J works

- The game must be started with **`-dev`**.
- In **single player**, or in a **skirmish with nobody else in it**. In any game another person can be in, the view key is off:
  some of these views show things through walls.
- J is the default. You can choose another key on the rendering page of the options.
- The shadow views need a screen mode with stencil bits. Without them, J does nothing, and the log says
  `toy-shadows: the depth buffer has no stencil bits`.

## The round

Start from the normal picture (OFF) and press J. After the last view, J goes back to OFF and puts every setting back the way the
game started.

| Press | View | What it shows |
|---|---|---|
| 1 | FINAL | The normal picture, with shadows |
| 2 | EDGES | Each light's shadow volumes as lines, in that light's colour |
| 3 | POLYGONS | Each light's shadowed pixels filled in that light's colour, blended so overlaps show |
| 4 | RED VOLUMES | Every shadowed pixel in red, with every shadow volume drawn over it as red lines |
| 5 | MASK | What the shadows multiply the picture by: white is untouched, black is full shadow |
| 6 | NORMALS | Which way each pixel faces |
| 7 | NORMAL LINES | Each surface's normal stood up in the level as a line, so you can walk up to a dark patch and see what the lights were told |
| 8 | SNOW PASSES | The normal picture with every layer of snow and water in its own colour (below) |
| 9 | SNOW ALPHA TEST | The colour test view: flat colours you can measure (below) |
| 10 | WATER MOTION | Only with water: the colour test view with the water coloured by how it flows (below) |
| 11 | SNOW CUT | The snow cover worked out by the cut, to compare with the map at the same spot |
| 12 | SNOW NO BALLS (or SNOW BALLS ON) | The snow balls switched the other way from how the game started |
| 13 | FOG | The height fog switched on |
| 14 | SNOW WALL PATTERN | The side snow's wall pattern switched the other way (WORLD or OLD) |
| 15 | OFF | Back to the normal picture |

In SNOW ALPHA TEST and WATER MOTION the name shows for 3 seconds after the press. After that the test view covers the whole
screen, with no HUD, so it can be measured.

## SNOW PASSES colours

| Colour | What it is |
|---|---|
| Blue | The ground's snow (orange on a steep floor, yellow in a footprint) |
| Red | Cornices |
| Green | Side snow on walls |
| Cyan | The flood |

## SNOW ALPHA TEST colours

Everything is a flat colour, so a picture of this view can be counted pixel by pixel.

| Colour | What it is |
|---|---|
| Red | The level, bright close up and darker with distance, down to 30% at 5 m and beyond |
| Blue | The front of the snow, shaded by distance the same way |
| Green | The back of the snow, where you see it from behind |
| Magenta | Snow that is see-through |
| Pure yellow (255, 255, 0) | The falling snow stream |
| Red 255 with green 96 | Still water |
| Red 255 with green 224 | Moving water |
| Red 255 with green 160 | Water the game holds but doesn't draw there |

For water, blue is the depth: `64 + 191 x log2(1 + mm) / log2(10001)`, so 64 is no water and 255 is 10 m.

## WATER MOTION colours

The water's real flow, read on the graphics card at each pixel.

| Colour | What it is |
|---|---|
| Grey (128, 128, 128) | Still water: slower than 10 mm a second, or not flowing |
| Red | Running toward +x |
| Yellow-green | Running toward +z (a quarter turn on from red) |
| Cyan | Running toward -x |
| Violet | Running toward -z |

The brighter the colour, the faster the water: the brightest channel is `64 + 191 x log2(1 + mm/s) / log2(10001)`.
