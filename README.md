# Frogger

A Frogger clone written in Java on top of JOGL, rendering through the OpenGL 2
fixed-function pipeline. Built as a computer-graphics study project: everything
on screen is drawn with immediate-mode OpenGL calls — no game engine, no
scene graph, no physics library.

- **Rendering.** JOGL 2 (`GLWindow` + `FPSAnimator`) at 60 FPS, orthographic
  projection over a fixed `-1..1` space, textured `GL_QUADS`, alpha blending
  for sprites.
- **Board.** 13 rows generated from `2.0f / 13`: one start row, six road lanes,
  one safe median, four water rows, one goal row.
- **Traffic.** Cars get a random width (0.1–0.3) and a random speed
  (0.01–0.03, scaled by 0.7); lanes 1–3 move right, lanes 4–6 move left. A car
  that leaves the screen is replaced by a new one on the same row.
- **Collision.** Axis-aligned bounding boxes against cars; on the water rows,
  the frog drowns unless its position overlaps a log.
- **Audio.** `javax.sound.sampled` clips for hopping, road death and drowning.
- **Size.** 12 classes, ~1,100 lines of Java, no third-party code beyond JOGL.

<!-- Add docs/screenshot.png and docs/demo.gif, then uncomment:
![The frog crossing the road lanes](docs/screenshot.png)
![Thirty seconds of play](docs/demo.gif)
-->

## Requirements

- **JDK 23** for the NetBeans/Ant build (`nbproject/project.properties` sets
  `javac.source=23` and `javac.target=23`). The command-line build below works
  on JDK 21 or newer, since the code uses no post-21 language features.
- **JOGL 2.x** — `jogl-all.jar` and `gluegen-rt.jar`, plus the
  `*-natives-*.jar` for your platform. Download `jogamp-all-platforms.7z` from
  <https://jogamp.org/deployment/>.
- **A GPU and driver exposing OpenGL 2.x.** The code requests
  `GLProfile.GL2`, so it will not start on a GL3+-core-only context.

JOGL is **not** vendored in this repository and is not resolved by a package
manager. You have to put it on the classpath yourself — see below.

## Run it

### From the command line

The native jars must sit in the same directory as `jogl-all.jar` and
`gluegen-rt.jar`; GlueGen loads them from there.

```sh
# 1. Point this at the jar/ directory of your JOGL download
export JOGL=~/jogamp-all-platforms/jar

# 2. Compile every source file into out/
mkdir -p out
javac -cp "$JOGL/jogl-all.jar:$JOGL/gluegen-rt.jar" -d out \
  $(find src -name '*.java')

# 3. Copy the images and sounds next to the classes
cp -r src/resources out/

# 4. Run
java -cp "out:$JOGL/jogl-all.jar:$JOGL/gluegen-rt.jar" frogger.Frogger
```

On Windows, replace `:` with `;` in both classpaths.

Step 3 is required, not optional: resources are read as `java.io.File`
instances resolved from the classpath, so they have to exist as real files
beside the compiled classes.

### From NetBeans

The Ant build reads `${libs.JOGL.classpath}`, which is an IDE-level library
definition and therefore does not travel with the repository. Create it once:

1. **Tools → Libraries → New Library**, named exactly `JOGL`.
2. **Add JAR/Folder**, then pick `jogl-all.jar` and `gluegen-rt.jar` from your
   JOGL download, leaving the `*-natives-*.jar` files in that same folder.
3. Open this project and run it (`F6`), or run `ant run` from the project root.

Use `ant run`, not `ant jar` followed by `java -jar`. The jar builds fine but
cannot load its own resources — see Known limitations.

## Controls

| Key | Context | Action |
| --- | --- | --- |
| `Enter` | Title screen | Start a run |
| `↑` `↓` `←` `→` | In a run | Hop one row / one fifth of the board sideways |
| `R` | After drowning or being hit | Start a new run |
| `X` | After drowning or being hit | Quit |

The frog sprite rotates to face the direction of travel. Each hop plays a sound.

## How it works

`Frogger` owns a single `GLWindow` and swaps the active `GLEventListener` to
change screens, so the screens are the state machine:

```
HomeScreen --Enter--> Game --reaches top row--> WinScreen
                       |
                       +--hit by car / falls in water--> LoseScreen --R--> Game
```

`KeyBoard` holds the current state as a string (`"homeGame"`, `"runGame"`,
`"loseGame"`) and routes key events accordingly. `Game.display()` is the whole
loop: clear, paint the 13 rows as coloured quads, update and draw the logs,
test whether the frog is riding one, update and draw the cars, test collisions,
draw the frog.

Board layout, bottom to top:

| Rows | Colour | Contents |
| --- | --- | --- |
| 0 | yellow | Start, safe |
| 1–6 | black | Road. One car per lane, respawned when it exits |
| 7 | yellow | Median, safe |
| 8–11 | blue | Water. One log per row, each 0.5 wide |
| 12 | green | Goal |

Riding a log works by adding the log's speed to the frog's X each frame while
the frog's bounding box is inside it.

## Project layout

```
src/frogger/           Window, game loop, entities, input
  Frogger.java         Entry point; owns the GLWindow and screen swapping
  Game.java            The loop: board, spawning, collisions, win/lose
  Player.java          Frog position, grid-snapped movement, sprite drawing
  Obstacle.java        A car: position, width, speed, AABB accessors
  Platform.java        A log: position, width, bouncing movement
  KeyBoard.java        NEWT key listener and the game state machine
src/Screen/            Title, win and lose screens (each a GLEventListener)
src/resourceLoader/    Texture and audio loading
src/resources/         BMP sprites and WAV clips
nbproject/             NetBeans Ant build configuration
```

## Design notes

**Immediate mode on purpose.** `glBegin`/`glEnd` and `glOrtho` were the point
of the exercise: the course was about the fixed-function pipeline, so the code
deliberately does not use VBOs or shaders. That choice is why it needs a GL2
profile, and why it would have to be rewritten rather than adapted to target
modern core OpenGL.

**No tile map.** Every row is computed from `2.0f / 13` at draw time instead of
being stored. It keeps the board code to a handful of lines, and it is the
reason row indices are repeated as magic numbers across `Game` — the trade-off
is visible in `generateObstacleForRow`, which has to re-derive which rows are
road before it can respawn a car.

**Normalised coordinates everywhere.** Entities store positions in the `-1..1`
GL space rather than pixels, so nothing has to be rescaled when the projection
is set up. The cost is that the window's 3:2 aspect ratio stretches every
sprite, since the projection stays square.

## Known limitations

These are real and verified in the code, not a wishlist.

- **Textures are reloaded every frame.** `Player.draw()` constructs a new
  `ImageLoader`, which uploads all seven textures. At 60 FPS that is 420
  texture uploads per second. The fix is to pass in the `ImageLoader` that
  `Game.init()` already owns.
- **Audio lines leak.** `SoundLoader.playSound` opens a new `Clip` on every
  call and never closes it. A long run will exhaust the available lines.
- **The jar does not work.** Resources are resolved with
  `getResource(...).getFile()` into a `java.io.File`, which has no meaning
  inside an archive. `ant jar` produces `dist/frogger.jar`, and it starts
  without textures or sound. Switching to `getResourceAsStream` would fix it.
- **The build is not self-contained.** The Ant classpath points at a NetBeans
  library named `JOGL` that exists only on the machine that created it, so a
  fresh clone does not compile until you recreate it.
- **`nbproject/private/` is committed** and contains absolute paths from the
  original development machine.
- **No tests and no CI.** `nbproject/project.xml` declares a `test.src.dir`
  test root, but that directory does not exist in the repository.
- **Winning does not stop input.** The win path swaps in `WinScreen` without
  changing the keyboard state, so arrow keys keep moving the now-invisible
  frog, and the win screen has no exit key — closing the window is the only
  way out.
- **Dead code and unused assets.** `src/frogger/Map.java` is an empty class.
  `truck.bmp` is loaded but never drawn; `shoot.wav`, `songCar.wav` and
  `songGameOver.wav` are loaded but never played; `songRespawn.wav` is not
  referenced at all. Two identifiers are misspelled: `Obstacle.widht` and
  `Game.generatePlatorms`.
- **The logs bounce.** They reverse direction at the screen edges instead of
  scrolling off and wrapping, which is not how the original game behaves.

## License and assets

The code is released under the MIT License — see [LICENSE](LICENSE).

The images and sounds under `src/resources` are not original work and their
provenance is not recorded here. They were used for a non-commercial study
project. Do not reuse them.
