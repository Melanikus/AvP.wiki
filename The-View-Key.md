# The view keys (J and H)

AvPx has test views that show what the renderer is doing: the shadows, the snow and the water. Two keys step through them:
**J** for the picture, the snow and the water, and **H** for the shadows. Hold **Shift** with either key to step back one view
(Shift also walks). Each press shows the view's name at the top of the screen and writes it in the log (`VIEW: ...`).

## When they work

- The game must be started with **`-dev`**.
- In **single player**, or in a **skirmish with nobody else in it**. In any game another person can be in, the test views are off:
  some of them show things through walls.
- J and H are the defaults. You can choose other keys on the rendering page of the options.
- The shadow views need a screen mode with stencil bits. Without them, the log says
  `toy-shadows: the depth buffer has no stencil bits`.

Without `-dev`, H is the ordinary shadows key for everyone: it switches the shadows on and off, as it always has.

## J: the picture, the snow and the water

| Press | View | What it shows |
|---|---|---|
| 1 | FINAL | The normal AvPx picture: lighting and shadows as the L and H keys set them |
| 2 | NORMALS | Which way each pixel faces |
| 3 | NORMAL LINES | Each surface's normal stood up in the level as a line, so you can walk up to a dark patch and see what the lights were told |
| 4 | WATER/SNOW PASSES | The normal picture with every layer of snow and water in its own colour (below) |
| 5 | WATER/SNOW ALPHA TEST | The colour test view: flat colours you can measure (below) |
| 6 | WATER MOTION | Only with water: the colour test view with the water coloured by how it flows (below) |
| 7 | WATER MOTION CHEVRONS | Only with water: the same, with chevrons on the water showing which way it runs (below) |
| 8 | WATER MOTION ON THE PICTURE | Only with water: the normal picture, with the motion colours and the chevrons laid over the real water, where and as high as it is drawn |
| 9 | WATER/SNOW CUT | The snow or water cover worked out by the cut, to compare with the map at the same spot |
| 10 | OFF | The shadow pass off: no AvPx shadows |

J then starts the round again. FINAL is passed over when the lighting and the shadows are both off, and the three WATER MOTION
views when there is no water. In WATER/SNOW ALPHA TEST, WATER MOTION and WATER MOTION CHEVRONS the name shows for 3 seconds after
the press. After that the test view covers the whole screen, with no HUD, so it can be measured. WATER MOTION ON THE PICTURE keeps
the normal picture and its HUD: the motion colours lie over the water at six tenths, so the water and the floor still show through.

## H: the shadows

With `-dev`, H steps through the shadow views:

| Press | View | What it shows |
|---|---|---|
| 1 | SHADOWS ON | The shadows drawn as normal |
| 2 | SHADOWS OFF | No shadows |
| 3 | EDGES | Each light's shadow volumes as lines, in that light's colour |
| 4 | POLYGONS | Each light's shadowed pixels filled in that light's colour, blended so overlaps show |
| 5 | RED VOLUMES | Every shadowed pixel in red, with every shadow volume drawn over it as red lines |
| 6 | MASK | What the shadows multiply the picture by: white is untouched, black is full shadow |

H then starts the round again, so the first press still switches the shadows off, as it always has. Only one test view is on at a
time: pressing H from a J view leaves that J view, and pressing J from a shadow view starts J's round from the beginning.

## Console commands

Open the console and type the command on its own to switch it, or with a word to set it. Each one says in the console what it
switched to. They work under the same conditions as the test views; otherwise the console says the command needs `-dev` and a game
nobody else is in.

| Command | What it switches | Launch option for the same |
|---|---|---|
| `SNOWBALLS` `ON` / `OFF` | The snow balls on or off | `-rendersnowballs` |
| `HEIGHTFOG` `ON` / `OFF` | The height fog on or off | `-renderfog=height` |
| `WALLPATTERN` `WORLD` / `OLD` | The side snow's wall pattern | `-rendersnowwallpattern=world` or `=old` |

## WATER/SNOW PASSES colours

| Colour | What it is |
|---|---|
| Blue | The ground's snow (orange on a steep floor, yellow in a footprint) |
| Red | Cornices |
| Green | Side snow on walls |
| Cyan | The flood |

## WATER/SNOW ALPHA TEST colours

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

In WATER MOTION CHEVRONS, a chevron lies flat on the water in every square metre where it runs, pointing the way it runs. Each
chevron is drawn in the colour the water under it doesn't have (green water gets a red and blue chevron), so it always stands out.
Still water has none.
