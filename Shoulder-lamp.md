The shoulder lamp is the light on your marine's shoulder. AvPx draws it as a real light: it lights the walls, the floor and the things it meets, it throws shadows, and a painted spot and beam show where it lands.

### Before you start

- **Rendering:** the lamp is a real light only with a **Per-pixel** or **Relief map** choice of **Rendering** (**Rendering options** > **Rendering**). In Gouraud, the classic look, you get the painted lamp only.
- **Shadows:** with **Shadows** on, the lamp throws shadows. With Shadows off it is the same light, only without its shadow.
- **Where you type:** the console, the key under **Esc** (left of **1**). Commands are typed in capitals.
- **How long a setting lasts:** for the game you are playing, until you quit. Single player only: in a network game these commands do nothing.
- **To see a setting:** type the command on its own (for example `LAMPRANGE`) and it says what it is now.
- **Others' lamps:** the other marines' lamps follow your strength, half distance, reach and cone.

### The quick way: one knob

`LAMPAUTOBYRANGE <metres>`, from 5 to 40, works like a torch's focus ring:

- **short** (for example `LAMPAUTOBYRANGE 8`): a wide, soft, dimmer flood;
- **long** (for example `LAMPAUTOBYRANGE 35`): a small, sharp spot that throws far;
- `LAMPAUTOBYRANGE 20`: the lamp as built;
- `LAMPAUTOBYRANGE 0`: the knob is off, and each setting below is your own again.

It sets the reach, the cone, the strength, the spot's brightness, the half distance and the spill together.

### Every setting

| Command | What it changes | Values | As built |
|---|---|---|---|
| `LAMPRANGE` | How far the lamp reaches, in millimetres. The light fades out only over the last quarter of its reach. Further means more shadow to work out each frame. | 5000 to 40000 | 20000 (20 m) |
| `LAMPHALFDISTANCE` | How far away the light has fallen to half, in millimetres. | 1000 to 20000 | 5000 (5 m) |
| `LAMPSTRENGTH` | How strong the lamp is as a real light. | 0.1 to 4 | 2.2 |
| `LAMPCONE` | How wide the light is: two numbers, inside then outside, as cosines. Smaller is wider, and the outside has to be at least 0.01 below the inside. The painted spot and the beams follow it. | for example `LAMPCONE 0.90 0.86` | 0.98 0.94 |
| `LAMPSPILL` | The faint glow around the beam. 0 is no spill. The painted spot has it too. | 0 to 0.5 | 0.05 |
| `LAMPINTENSITY` | How bright the painted spot is. | 0.25 to 2 | 1 |
| `LAMPSPOTSIZE` | How big the painted spot is, as a scale on the cone. | 0.25 to 2 | 1 |
| `LAMPSPOTHALFDISTANCE` | How far away the painted spot's light has fallen to half, in millimetres. 0 means it doesn't fall away. | 0, or 1000 to 20000 | 0 |
| `LAMPFOLLOW` | How many seconds the lamp takes to catch up when you turn. 0 sticks it to the view. | 0 to 5 | 0.5 |
| `LAMPSHOULDER` | Where the painted lamp's cone starts on the screen: across, then down. | each -0.5 to 1.5 | 1 -0.1 |
| `LAMPLOOK` | How the lamp is drawn: **0** the real light only, **1** the real light and the painted spot, **2** the painted lamp only, **3** the real light and the painted lamp at full. | 0 to 3 | 1 |

### Things to try

- In a dark room, try `LAMPAUTOBYRANGE 8`, then `LAMPAUTOBYRANGE 35`, then `LAMPAUTOBYRANGE 20`.
- Walk the lamp over a glass pane: it lights the glass (the Direct3D 9 game only; the OpenGL games don't light glass yet).
- `LAMPLOOK 0` and `LAMPLOOK 2` show the real light and the painted lamp on their own, so you can see what each one adds.
- A long `LAMPRANGE` on a big level shows how far the lamp throws; if the game slows down, bring it back nearer.
