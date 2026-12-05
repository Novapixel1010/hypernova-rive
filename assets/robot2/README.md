# robot2

![robot2: WatchingTablet (with tablet), Idle (no tablet), Happy (wave), Surprised](preview.png)

A cute white-and-blue cartoon robot with a big round helmet, a dark visor
with glowing blue eyes, blue ear pods and an antenna. It works **with or
without** its separate tablet prop. It was redrawn as clean vectors from a
reference image, with the background left out.

Frames in `preview.png`, left to right: `WatchingTablet` with the tablet,
`Idle` without it, `Happy` (waving) and `Surprised`. They come from the Rive
CLI's headless renderer, which in this environment does not draw `Feather`
blur. The eye glows, the screen glow and the soft shadow therefore do not show
in the preview. Real runtimes draw them.

## Files

| Path | What it is |
|---|---|
| `robot2.riv` | The built runtime file. Build it with `rive login`, then `rive assets/robot2/source --publish`; see [Building the `.riv`](#4-exporting-the-riv). |
| `svg/robot2.svg` | Clean, layered vector source. Every group and shape has an `id`, and groups sit at their pivots. |
| `source/scene.rml` | The rigged Rive scene: art plus state machine, timelines and view model. |
| `source/rive.yaml` | Rive CLI project. `output.dir: ..` writes `robot2.riv` into this folder. |
| `preview.png` | Headless captures of the four modes. |

## Runtime contract

| Thing | Name |
|---|---|
| Artboard | `Robot2` (500 × 600, transparent background) |
| State machine | `Robot2 SM` |
| View model | `Robot2`, default instance `Default` |

| Property | Type | Default | Values / effect |
|---|---|---|---|
| `hasTablet` | boolean | `true` | `true` plays `Tablet_Enter`, then holds the tablet. `false` plays `Tablet_Exit`, then hides it. |
| `mode` | enum `RobotMode` | `WatchingTablet` | `Idle`, `WatchingTablet`, `Happy`, `Surprised` |

The defaults reproduce the reference image.

```js
// web runtime (@rive-app/canvas), with autoBind: true
const vmi = r.viewModelInstance;
vmi.boolean("hasTablet").value = false;  // put the tablet away
vmi.enum("mode").value = "Happy";        // "Idle" | "WatchingTablet" | "Happy" | "Surprised"
```

Each enum key matches its label exactly, so the string you set never depends on
how a runtime reads enum values.

---

## 1. Modular character architecture

"Left"/"Right" means **the viewer's** left/right. Every group sits at its pivot,
so rotating it swings the part about the correct joint.

```
Robot_Root                 ground centre (250, 572) - move/scale the whole character here
├── Shadow                 stays on the ground (outside Body_Bob)
└── Body_Bob               whole-body bob / bounce / hop
    ├── Left_Leg           pivot: hip       └── Left_Boot
    ├── Right_Leg          pivot: hip       └── Right_Boot
    ├── Torso_Group        pivot: waist     (Torso_Shell, Waist_Band, Chest_Panel, Neck_Collar)
    ├── Head_Group         pivot: neck
    │   ├── Antenna        pivot: antenna base (Stalk, Base, Ball)
    │   ├── Helmet
    │   ├── Ear_Pods       (Ear_L, Ear_R)
    │   ├── Visor_Screen   also the clip mask for lids and cheeks
    │   ├── Eyes_Group     pivot: between the eyes (blink squashes this)
    │   │   ├── Eye_L / Eye_R + Eye_L_Glow / Eye_R_Glow
    │   │   ├── Lid_L / Lid_R      visor-coloured masks; their bottom edge is the glowing lid line
    │   │   └── Cheek_L / Cheek_R  visor-coloured masks; slide up for ^ ^ eyes
    │   ├── Mouth          (Mouth_Smile, Mouth_O)
    │   └── Visor_Gloss
    ├── Tablet_Prop        SEPARATE PROP - pivot: tablet centre
    │   ├── Screen_Glow    light cone onto the face
    │   └── Tablet_Body, Tablet_Back_Panel, Tablet_Logo
    ├── Left_Arm_Group     pivot: shoulder  └── Left_Forearm  (pivot: elbow)  └── Left_Hand
    └── Right_Arm_Group    pivot: shoulder  └── Right_Forearm (pivot: elbow)  └── Right_Hand
```

### What stays attached and what gets toggled

| Part | Behaviour |
|---|---|
| Legs, torso, head, helmet, ear pods, visor, antenna, arms | **Always attached.** This is the reusable robot. Never hide them; animate their transforms. |
| `Eyes_Group`, `Lid_*`, `Cheek_*`, `Mouth_*` | **Always attached, swapped by pose.** Expressions come from moving the lid and cheek masks and fading between `Mouth_Smile` and `Mouth_O`. Nothing is hidden. |
| `Tablet_Prop` (with `Screen_Glow`) | **Toggled.** Only the Tablet layer animates it: opacity, scale and y. At opacity 0 it draws nothing. To reuse the robot with no tablet at all, set `hasTablet = false`, or delete `Tablet_Prop` in the editor. The robot does not depend on it. |
| Arm pose | **Owned by whoever has priority.** While the tablet is held, the Tablet layer sets the "hold" pose. Otherwise the Base and Mode layers drive the arms (rest, wave, flinch). |
| `Shadow` | Lives outside `Body_Bob`, so it stays on the ground while the body hops. Only its `scaleX` breathes. |

Rest and hold poses, in radians:

| Node | Rest | Holding tablet |
|---|---|---|
| `Left_Arm_Group` | 0.14 | 0.799 |
| `Left_Forearm` | -0.12 | -1.71 |
| `Right_Arm_Group` | -0.14 | -0.799 |
| `Right_Forearm` | 0.12 | 1.71 |

---

## 2. Vector geometry

`svg/robot2.svg` is the clean source, with no background:

- **Thick dark outlines:** `#1B2233`. Strokes are 6 px on the big shapes, 4–5 px
  on joints and hands, and 3 px on details.
- **Colours:** white shell with a soft cool shade (`Shell_Gradient`, `Helmet_Gradient`),
  blue accents (`Blue_Gradient` `#8DB8F4` to `#5A86D6`), visor `#14203B`, eye glow
  `#86DDFF` / `#5CC8FF`, tablet greys `#7C8089` / `#6E727B`.
- **Simple primitives wherever possible:** `rect`, `ellipse` and `circle` become
  editable parametric Rectangle and Ellipse shapes in Rive. Only the smile, the
  lid lines, the visor gloss and the glow cone are paths.
- **Layer names are the ids.** Converters and the Rive Editor's SVG import keep
  them as layer names.
- Glows are plain semi-transparent shapes (`*_Glow`). The SVG adds a blur filter
  so it looks right in browsers. Rive ignores SVG filters, so the rig adds a
  `Feather` to those shapes instead.

---

## 3. Rive setup, animations and state machine

`source/scene.rml` already contains everything below, so building it gives a
working file. These steps describe how the rig is set up, and how to rebuild or
extend it in the Rive Editor.

### a. Bring the art in

- **Rive CLI (recommended):** `rive svg svg/robot2.svg --fragment` converts the
  SVG to editable Rive shapes. Every `<g>` becomes a group at its transform, so
  the pivots come across intact. That is how `scene.rml` began. It was converted
  once and then rigged by hand, so don't re-run the conversion over it.
- **Rive Editor:** drag `robot2.svg` onto the stage. The layer names come across
  from the ids. Alternatively run `rive push` from `source/` to send the
  already-rigged scene to your Rive account, then open it in the editor.

### b. Hierarchy and pivots

Match the tree in section 1. In the editor, if a group's origin isn't at its
joint, turn on **Freeze**. It is a toolbar toggle, and the shortcut is
usually `Y`. Move the group onto the joint, then turn Freeze off. That moves
the pivot without moving the art.

Put the pivots here: hips at the top of the legs, the waist at the bottom of
the torso, the neck at the bottom of the helmet, the antenna at its base, the
shoulders at the shoulder balls, the elbows at the elbow balls, and
`Tablet_Prop` at the tablet's centre.

### c. Bones and constraints (optional)

The rig uses plain group rotations, which are lighter and fully adequate for this
style. If you want IK for walk cycles later:

1. Add a two-bone chain per leg (hip, knee) and per arm (shoulder, elbow).
2. Bind each group to its bone by parenting it, or skin the shells to the bones.
3. Add an **IK constraint** to the forearm bone, targeting a `Hand_Target` node.
   For the tablet, parent both hand targets to `Tablet_Prop`, so the hands follow
   the tablet automatically.
4. Optionally, put a **Rotation constraint** on `Antenna` that targets
   `Head_Group`, with a **copy factor** of about -0.3. The antenna then lags
   slightly against every head tilt, which gives free follow-through.

### d. Clipping

`Lid_*` and `Cheek_*` are clipped to `Visor_Screen`, so they can never paint
over the white helmet. In the editor, select the shape, choose **Add clipping**,
and pick `Visor_Screen`.

### e. Timelines

| Timeline | Length | Loop | Does |
|---|---|---|---|
| `Idle_Breathe` | 2.5 s | loop | Body bob, head float, antenna sway, arm sway, shadow breathe. **Keys every property the other timelines touch, at its rest value**, so leaving any state blends cleanly back to rest. |
| `Mode_Idle` | — | — | Empty, so the Base layer shows through. |
| `Watch_Tablet` | 2 s | loop | Head tilts and dips, eyes look down, lids lower to the content half-closed look, screen glow pulses. |
| `Happy_Wave` | 1.2 s | loop | ^ ^ eyes (cheeks up, lids raised as brows), bigger smile, double bounce, right arm waves. |
| `Surprised` | 0.67 s | one-shot | Hop, eyes pop to about 120%, smile becomes an "O", antenna boings, arms flinch. Holds its last frame. |
| `Tablet_Hidden` | — | — | Tablet at opacity 0, scale 0.7. **Never keys the arms.** |
| `Tablet_Enter` | 0.5 s | one-shot | Arms swing forward as the tablet scales and fades in with a small overshoot. |
| `Tablet_Hold` | — | — | The reference pose: tablet visible, both hands gripping it. |
| `Tablet_Exit` | 0.4 s | one-shot | Tablet shrinks and fades away, arms drop to rest. |
| `Blink` | 3.5 s | loop | Squashes `Eyes_Group` for a quick blink. Works on top of every expression. |

### f. State machine `Robot2 SM`

Layers run at the same time. When two layers key the same property, the
**later layer wins**.

| # | Layer | States and transitions |
|---|---|---|
| 1 | **Base** | `Idle_Breathe`, always on |
| 2 | **Mode** | `Mode_Idle`, `Watch_Tablet`, `Happy_Wave` and `Surprised`. Each state has a transition to each of the other three on `mode == <target>`: 250 ms blends, or 80 ms into Surprised for snap. |
| 3 | **Tablet** | Entry goes to `Tablet_Hold` if `hasTablet` is true, otherwise to `Tablet_Hidden`, so there is no intro on load. `Hidden` goes to `Enter` when the flag turns true. `Enter` goes to `Hold` at 100% exit time. `Hold` goes to `Exit` when it turns false. `Exit` goes to `Hidden` at 100%. `Enter` and `Exit` can reverse midway. |
| 4 | **Blink** | `Blink`, always on |

Why this works with or without the tablet:

- The Tablet layer comes **after** Mode, so while the robot holds the tablet,
  the hold pose wins on the arms. `Happy` then shows only the face and the
  bounce, and `Surprised` keeps the hands on the tablet.
- `Tablet_Hidden` keys only the prop, never the arms. With the tablet put away,
  the arms come from Base or Mode: rest sway, the wave, the flinch.
- `WatchingTablet` with no tablet simply reads as looking down thoughtfully.

The modes use view model data rather than legacy state machine inputs. Older
Rive tutorials use a `Number` or `Boolean` input on the state machine instead.
The view model `enum` replaces that, and you can bind the same property to
other things later, such as a text label.

---

## 4. Exporting the `.riv`

### With the Rive CLI

Run from the repository root.

```bash
rive assets/robot2/source --verify
```

That compiles the scene and reports problems.

```bash
rive assets/robot2/source
```

That opens a live preview window, which reloads on save.

```bash
rive login
```

```bash
rive assets/robot2/source --publish
```

That writes `assets/robot2/robot2.riv`. A Free workspace adds the Rive splash
watermark to the build.

### From the Rive Editor

Use **Export ▸ Download** (Runtime `.riv`). Push first from `source/` with
`rive push` to open the rigged scene in the editor.

### Keeping it lean and smooth

- **Draw calls:** each fill or stroke is roughly one draw.
  - Flat fills and parametric shapes are cheapest.
  - Feathered paints and clipping cost more. This rig uses 4 feathers (2 eye
    glows, the screen glow, the shadow) and 4 clipped masks. Remove the feathers
    if you need the leanest file.
  - Gradients are shared visually but not deduplicated, so keep their count low.
- **Hide by opacity on a parent, not on each child.** `Tablet_Prop` fades as one
  group.
- **Smooth loops:** make the first and last keyframe of every loop identical, as
  all of these do, and ease with cubic curves.
- **Blend-friendly states:** the base layer keys every animated property at
  rest, so transitions never snap.
- **Scale with the runtime, not the art.** Use `Fit.Contain` with the artboard's
  bottom-centre alignment so the feet stay planted at any size.
- **Watermark-free builds** need a paid Rive plan. The art and the rig are
  unaffected either way.
