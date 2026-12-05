# robot1

![robot1: idle, walk (left step), walk (right step), wave + happy](preview.png)

A sleek, egg-shelled hover-bot. The silhouette is inspired by EVE from
WALL-E: a glossy white shell, a floating head and a black glass visor with
glowing eyes. It changes that design in a few ways:

- **Articulated legs.** Each leg has a hip, a knee and an ankle that animate on
  their own, so the bot can walk, where EVE only hovers.
- **An orange accent belt** around the lower shell, matched by orange knee rings
  and an antenna beacon.
- **A hexagonal chest core light** that pulses and takes its colour from the eyes.
- **Side "ear" pods** and a short antenna fin on the head.

It is 2D layered vector art: gradients, feathered glows and nested transform
groups give it depth. It is not a 3D mesh. Any current Rive runtime that supports data binding
(view models) can play it.

## Files

| Path | What it is |
|---|---|
| `robot1.riv` | The built runtime file. Load this one in your app. |
| `preview.png` | Frames from a headless capture: idle, walk (left step), walk (right step), wave with happy eyes. |
| `source/scene.rml` | The editable source. RML is the Rive CLI's text form of a Rive file. |
| `source/rive.yaml` | The Rive CLI project config. `output.dir: ..` makes `--publish` write `robot1.riv` into this folder. |

## Runtime contract

These names are the asset's public API. Renaming any of them breaks apps that use it.

| Thing | Name |
|---|---|
| Artboard (default) | `Robot1` (400 × 520) |
| State machine (default) | `Robot1 SM` |
| View model | `Robot1`, default instance `Default` |

### View model properties

The state machine is driven by **view model data** (Rive data binding), not by
the older, deprecated state machine inputs. Set `autoBind: true` in the web
runtimes and change the properties below.

| Property | Type | Default | Effect |
|---|---|---|---|
| `walking` | boolean | `false` | `true` blends Idle into a walk cycle. `false` blends back to Idle. |
| `happy` | boolean | `false` | `true` turns the eyes into happy arcs (^ ^). |
| `wave` | trigger | — | Fire it to play a one-shot wave of the right fin with a head tilt. |
| `eyeColor` | color (ARGB) | `0xFF5CF2E0` (mint) | Colour of the eyes, their glow and the chest core light. |

### State machine layers

All layers run at the same time.

| Layer | States | Driven by |
|---|---|---|
| Locomotion | `Idle` ⇄ `Walk` (250 ms / 300 ms blends) | `walking` |
| Mood | `Eyes Neutral` ⇄ `Eyes Happy` (180 ms blend) | `happy` |
| Gesture | `Gesture Rest` → `Wave` → back to `Gesture Rest` when it finishes | `wave` trigger |
| Blink | `Blink`, looping every 4 s | always on |
| Core | `Core Pulse`, looping every 2 s | always on |

### Timelines

| Timeline | Length | Loop |
|---|---|---|
| `Idle` | 3 s (180 frames) | loop |
| `Walk` | 1 s (60 frames, two steps) | loop |
| `Wave` | 1.6 s (96 frames) | one-shot |
| `Eyes Neutral`, `Eyes Happy` | single-frame poses | — |
| `Blink` | 4 s | loop |
| `Core Pulse` | 2 s | loop |
| `Gesture Rest` | empty, keys nothing | — |

### Rig (named nodes)

`Rig` (pelvis pivot) → `Head` → `Eyes` (`Eye L`/`Eye R`, `Cheek L`/`Cheek R`),
`Arm L`, `Arm R`, `Torso` → `Core`, and per leg `Hip L` → `Knee L` → `Ankle L`
(the same for `R`). Each node pivots at its joint, so a designer can add new
timelines in the Rive Editor by keying these nodes.

## Editing and rebuilding

You need the [Rive CLI](https://rive.app/docs/cli). Install it with
`curl -fsSL https://releases.rive.app/cli/install.sh | sh`, or on macOS and
Linux with `brew install --cask rive-app/tap/rive-cli`.

From the repository root:

```bash
rive assets/robot1/source --verify
```

That compiles the scene and reports errors without writing a file.

```bash
rive assets/robot1/source
```

That opens a live preview window, which rebuilds each time you save.

```bash
rive assets/robot1/source --screenshot --advance=1
```

That renders one frame headless to `source/build/robot1.png`.

```bash
rive login
```

```bash
rive assets/robot1/source --publish
```

That writes `assets/robot1/robot1.riv`. Publishing needs a signed-in Rive
account. The scene has no scripts, so the build needs no server-side signing
and no web runtime will reject it as unsigned.

To keep editing in the Rive Editor, send the project to your account with
`rive push`, or export it with `--rev=robot1.rev`. Both need `rive login`.

### Notes and limits

- The scene was written by hand in RML, without the visual editor. It was
  checked with `rive --verify`, `rive inspect` (no problems reported) and
  headless captures of each state; `preview.png` comes from those captures.
- Draw order: in RML the first sibling paints on top. Arms sit in front of the
  torso and legs sit behind the pelvis.
- The ground shadow is a soft black ellipse at 33% opacity. It shows on light
  backgrounds and almost disappears on dark ones.
- The artboard background is transparent, so the robot sits on top of whatever
  page or app it is placed in.
