# The Tester's Mark

When something in the game looks wrong, press **F2**. The game saves a picture of the screen and writes one line in its log
saying where you were, when, and what you had. Send us both, and we can stand exactly where you stood and see what you saw.

You don't need any launch options for it: F2 works in every AvPx game, in single player and online.

## What F2 saves

Each press makes a **mark** with a number: 1, 2, 3 and so on.

1. **A picture**, `mark-<number>.png`, of the game's own screen as it was drawn at that moment. It's only the game's picture: never
   your desktop, and nothing else that was on your screen.
2. **A line in the log** (`avp_log.txt`), for example:

   ```
   MARK 3 at 21:47:05: invasion, a marine at (-19801, -3133, -2296) facing 1024, health 100, weapon 2, picture mark-3.png
   ```

   | Part | What it says |
   |---|---|
   | `MARK 3` | The mark's number, the same as its picture's |
   | `at 21:47:05` | The time of day on your computer |
   | `invasion` | The level |
   | `a marine` | Which species you were playing |
   | `(-19801, -3133, -2296)` | Where you were standing, in the level's own units (millimetres) |
   | `facing 1024` | Which way you were turned: 0 to 4095 for one full turn |
   | `health 100`, `weapon 2` | Your health and the weapon in your hands |
   | `picture mark-3.png` | The picture that goes with this line |

   In an online game the line also lists each connection by number with its round trip, never anyone's address.

The screen shows "Mark 3 saved" (with its number), so you know the mark worked. The picture is taken before those words appear, so they
aren't in it.

## Where the files are

Both are in the game's save folder:

```
Documents\My Games\Aliens versus Predator\
```

- `avp_log.txt` is the log of the game you're playing now, or of the last one you played. Each time the game starts, the logs move
  along by one: `avp_log.txt` becomes `avp_log.1.txt`, and so on up to `avp_log.5.txt`. So if you've started the game again since
  you pressed F2, your marks are in `avp_log.1.txt` (or a higher number).
- `mark-1.png`, `mark-2.png` and so on. The numbers keep counting up across games, so a new game never writes over an old picture.
  The newest 20 pictures are kept and older ones are thrown away, so send them soon.

## How to send them

1. Open a new issue on the project's GitHub page: https://github.com/Melanikus/AvP/issues
2. Say in a sentence or two what looked wrong, and which mark numbers show it ("mark 3: the snow floats over the floor here").
3. **Attach the files as they are**: drag them into the issue's text box.
   - the log that holds your MARK lines (`avp_log.txt`, or `avp_log.1.txt` and so on if you've restarted since);
   - every `mark-<number>.png` you name.

Please don't rename, crop or edit the pictures: the number in each file's name is what ties it to its line in the log. If there are
many files, put them in one `.zip` and attach that.

## What the log leaves out about you

Logs get posted where anyone can read them, so the game never writes anything that says who you are or where your machine is.
Your Windows user name, your computer's and network's names, your folders and every network address are replaced with `<user>`,
`<computer>`, `<save folder>`, `<internet address>` and so on before a line reaches the file. Names typed into the online lobby
stay, because you chose to show those. Even so, have a look at the log before you post it, if you'd like to be sure.

## If a mark isn't saved

- **One mark a second**: a second press within a second of the last one isn't saved, and the screen says so.
- **F2 is one of your controls**: if you've given F2 to a control for the species you're playing, F2 does that instead and makes no
  mark. Move that control to another key to use marks.
- **The picture couldn't be written** (the folder is full or read-only): the log line still appears and says the picture couldn't
  be saved, and the screen shows "Mark 3 saved, without its picture".
