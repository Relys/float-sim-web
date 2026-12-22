# The riders' rig

A rider can be a rigged model made in Blender: a `.glb` in this folder that the game poses
just as it poses its own generated body (`web/human.js`). This page is the spec the model has
to meet. `web/rig_spec.js` is the same spec in code, and `web/gltf_rider.js` loads and poses the
model.

The game doesn't play animations. Each frame, `world3d.js` poses an invisible stick figure: IK
for riding and running, and a ragdoll for crashes. The model's bones follow that figure. So the
model needs a skeleton and skin weights, and no actions.

If a model doesn't fit the rig or can't be loaded, the browser console says why (there's no
stand-in body: the rider isn't drawn).

## Axes, units, rest pose

- **Metres**, **+Y up**, facing **+Z**, with the model's **left at +X**. This is glTF's own
  convention, and Blender's exporter produces it from Blender's usual setup: the character faces
  **-Y** (it looks at you in the Front view, numpad 1), stands on the ground (z = 0), and its `.L`
  bones are at +X. Apply all transforms (Ctrl+A ▸ All Transforms) on the armature and on the
  meshes before exporting.
- **Standing on y = 0**: the soles of the feet are on the ground, under the hips.
- **Rest pose**: T-pose, A-pose or arms down all work. Keep the legs straight, the feet flat and
  the toes forward. The game measures each bone's rest direction itself, so what counts is that
  the rest pose stands straight.
- **Scale**: the model is scaled to stand with its hips at the pose's `HIP_Y` (0.94 m). A model
  in centimetres still works, but the check flags it.

## The lengths the poses use

These are the stick figure's measurements (`human.js`, and `world3d.js`'s poses and IK). A model
built to them fits without stretching. A model of other proportions still works: it's scaled to
the hip height, then each bone is placed at the pose's joint, which stretches the mesh a little
between joints.

| | metres |
|---|---|
| hips (between the thighs' tops) above the ground, `HIP_Y` | 0.94 |
| hip joints either side of the middle | 0.10 |
| thigh (hip to knee) | 0.47 |
| shin (knee to the sole under the ankle) | 0.47, so the shin *bone* runs knee to ankle joint, about 0.39 |
| torso (hips to the base of the neck) | 0.55 |
| base of the neck above the ground, `NECK_Y` | 1.49 |
| shoulder joints: either side, and above the ground | 0.17, 1.45 |
| upper arm (shoulder to elbow) | 0.30 |
| forearm (elbow to wrist) | 0.30 |
| centre of the head above the base of the neck | 0.19 |

The game draws its own shoes on the feet, with the sole at the pose's "ankle". A model's foot
bone starts at the ankle joint, about 8 cm up, and the foot should fit inside a sneaker. A model
that wears its own shoes names their material `shoe` (see Materials), and the game's shoes
aren't drawn over them.

## Bones

| Bone | Parent | Needed | Head (start) of the bone |
|---|---|---|---|
| `pelvis` | (the root) | yes | the middle of the hips, between the thighs' tops |
| `spine` | `pelvis` | | the lower back |
| `chest` | `spine` | | the ribs |
| `neck` | `chest` | | the base of the neck |
| `head` | `neck` | yes | the top of the neck |
| `shoulder.L` / `.R` | `chest` | | the collarbone, near the middle |
| `upper_arm.L` / `.R` | `shoulder` | yes | the shoulder joint |
| `forearm.L` / `.R` | `upper_arm` | yes | the elbow |
| `hand.L` / `.R` | `forearm` | | the wrist |
| `thigh.L` / `.R` | `pelvis` | yes | the hip joint |
| `shin.L` / `.R` | `thigh` | yes | the knee |
| `foot.L` / `.R` | `shin` | yes | the ankle joint |
| `toe.L` / `.R` | `foot` | | the ball of the foot |

The tree:

```
pelvis
├── spine ── chest ──┬── neck ── head
│                    ├── shoulder.L ── upper_arm.L ── forearm.L ── hand.L ── (fingers)
│                    └── shoulder.R ── upper_arm.R ── forearm.R ── hand.R ── (fingers)
├── thigh.L ── shin.L ── foot.L ── toe.L
└── thigh.R ── shin.R ── foot.R ── toe.R
```

- **Other names work too.** Each bone is also found under the usual rigs' names: Mixamo (`Hips`,
  `LeftUpLeg`, `LeftLeg`, `LeftArm`, `LeftForeArm`), Unreal and MakeHuman's *game engine*
  skeleton (`pelvis`, `thigh_l`, `calf_l`, `upperarm_l`, `lowerarm_l`, `clavicle_l`, `ball_l`,
  `neck_01`), VRM (`hips`, `leftUpperLeg`). Rigify's deform bones work as well (`DEF-thigh.L`).
  The side can be `.L`, `_l`, `Left...` or `left...`. `rig_spec.js` (`ALIASES`) has the full
  list.
- **The spine can be any number of bones.** It's whatever lies between `pelvis` and `neck` (or
  `head`, if there's no neck). Its names don't matter. The waist twists through it, from the
  hips' line to the shoulders' line, as the generated body's does.
- **Any other bone follows its parent**: fingers, extra toes, twist bones, a jaw, a ponytail. The
  game doesn't pose fingers. Rest them in a relaxed curl.
- **A mesh parented to a bone without weights** (a cap, glasses) is carried by that bone.

## How the pose drives it

Each frame the stick figure gives the body's frames (`human.js` `bodyFrames`, shared with the
generated body):

- the pelvis, turned by the hips' line;
- the chest, turned by the shoulders' line (the spine bones blend between the two);
- the head;
- each limb's three joints and the hinge its knee or elbow bends about (both bones of a limb turn
  about it, with no twist between them);
- each foot, square to its shoe.

Each needed bone keeps its rest-pose orientation relative to its frame, and is put at the pose's
joint. The neck takes half the head's turn.

## Materials

A material named for a part of the rider's look takes that part's colour from `riders.js`, or
from the outfit they're wearing. Blender's `.001` suffix is ignored, as is any case.

| Material | Colour |
|---|---|
| `skin` | `skin` |
| `hair` | `hair` (a beard can share it) |
| `lips`, `iris` | `lips`, `iris` |
| `shirt` | `shirt` |
| `pants` | `pants` |
| `beard` | `beard` when it's a colour, else `hair` |
| `hat` | `hatColor` (gear.py's hats, or a MakeHuman community hat a recipe wears) |
| `trim`, `patch` | `hatTrim` (a helmet's edge and stripes), `capPatch` |
| `glasses` | `glasses` (the frames' colour) |
| `shoe`, `sole` | the rider's `gear.shoe` / `gear.sole` (and the game's shoes are hidden). The Blender riders all wear modelled shoes (`tools/rider_blender/README.md`); a shoe's `sock` keeps its own colours |

The colour multiplies the material's base colour texture. A tinted material's texture should be
light and neutral, carrying detail (weave, freckles, shading) rather than colour. Name every
other material something else (`face_detail`, `logo`) to keep its own colours. A rider with
`glbTint: false` keeps every material as the file has it.

## Keeping it light (phones)

- **Triangles**: under 40 000 for the model (the generated body is about 29 000 on High). Under
  15 000 for a `glbLow`, which is used on the Low preset (the phones') when there is one.
- **One skinned mesh** if possible, and few materials: each material is a draw call, plus another
  for each shadow pass.
- **At most 4 bone influences** per vertex (the exporter's default).
- **Textures**: 1024 px at most (512 for `glbLow`), JPEG or WebP.
- **Meshopt compression, not Draco**: the game loads three.js's meshopt decoder, not a Draco one.
  `tools/glb_pack/pack.mjs` packs a model (meshopt geometry, WebP textures; positions and bone
  matrices kept exact, since the game reads its rest pose from them). Export plain, then pack.
- **The High model comes after the first ride starts** on the High and Medium presets: the
  `glbLow` is worn until then, so keep one for every rider.

## Exporting from Blender

File ▸ Export ▸ glTF 2.0, with:

- **Format**: glTF Binary (`.glb`).
- **Include ▸ Limit to**: Selected Objects (select the armature and its meshes). Leave out cameras
  and lights.
- **Transform**: +Y Up (on: the default).
- **Data ▸ Mesh**: Apply Modifiers on, UVs and Normals on, Tangents off.
- **Data ▸ Material**: Export. **Images**: Automatic, or JPEG / WebP to make the file smaller.
- **Data ▸ Shape Keys**: on (Shape Key Normals off), if the face has its shapes: a shape key
  named `blink` closes both lids, `raise` and `knit` move the brows, and `smile`, `jaw` and
  `press` lift the mouth corners, open the jaw and tighten the lips. For speech,
  `seal` brings the lips together, `round` purses them, `spread` widens the mouth
  and `bite` tucks the lower lip under the upper lip. Give lashes, brows
  and facial hair the matching shapes. On the eye mesh use `lookLeft`, `lookRight`,
  `lookUp` and `lookDown` for paired eye rotations from the rider's perspective.
  All weights run from 0 to 1. Missing shapes stay still. The Blender recipe generates
  both detail levels. Keep the same shapes on wardrobe bodies and complete riders.

  The four crew models share a mouth interior generated by `web/mouth.js`.
  The upper lip's centre vertex in the `seal` and `round` shapes locates the
  insert for each model. Keep that landmark when replacing a body. The
  upper teeth stay fixed to the head. The lower arch uses the same `jaw`
  weight as the skin. `tipUp`, `tongueFront` and `tongueBack` shape the
  tongue from the current speech cue, including on a seek or rewind.
- **Data ▸ Armature**: Use Rest Position on, Export Deformation Bones Only on (this leaves out
  control bones, such as Rigify's), Flatten Bone Hierarchy off.
- **Data ▸ Skinning**: on, Include All Bone Influences off.
- **Data ▸ Compression**: off.
- **Animation**: off. The game poses the model; it doesn't play actions.

## Bringing a Blender rider in

1. Build or import the body, rig it to the bones above, weight paint it, and name its materials.
   The rest pose should stand on the ground, facing -Y in Blender.
2. Export as above into this folder: `sim/web/models/riders/<name>.glb`. Add `<name>_low.glb` too
   if you have a lighter version.
3. Check it: `node tools/rig_check.mjs web/models/riders/<name>.glb` (from `sim/`). It reports
   what's missing or wrong (a bone not found, a bone in the wrong place in the tree, a model
   facing the wrong way, standing off the ground, or in centimetres), the triangle count and
   which materials take the look's colours. `make test-web` checks every model in this folder.
   Then pack it: `node tools/glb_pack/pack.mjs web/models/riders/<name>.glb` (and the `_low`).
4. Try it in the game: open the page with
   `?rider_glb=models/riders/<name>.glb` (e.g. `?wasm&nopatreon&notitle&rider_glb=...`). Every
   rider is then drawn in that model. The console reports the rig check.
5. Give it to a rider in `web/riders.js`, in their `look`:
   `glb: "models/riders/<name>.glb", glbLow: "models/riders/<name>_low.glb"`. Paths are relative
   to `web/`. The rest of the look still applies wherever the model has materials for it. What
   the Wardrobe changes besides colours (the hat, the hair, the top...) comes from the rider's
   pieces (`parts: "models/riders/<name>/"`, `tools/rider_blender/parts.py`).
6. Credit anything you didn't make yourself in `models/CREDITS.md` and
   `release/THIRD_PARTY.md`. Only use CC0 or similarly free sources: no GPL or AGPL meshes (such
   as MB-Lab's base meshes), nothing non-free, and no real brand names on clothes or shoes.

### The crew's models (MakeHuman, built in Blender)

`syler.glb`, `mike.glb`, `blaize.glb` and `sean.glb` (each about 30 000 to 37 000 triangles), with
`<name>_low.glb` for phones (under 15 000), are the crew as they ride.

- **How they're built:** Blender builds them headless (`tools/rider_blender/build.sh`, with
  MakeHuman's MPFB add-on and its CC0 assets) from each rider's recipe
  (`tools/rider_blender/recipes/<name>.json`), to this spec.
- **Skeleton:** MakeHuman's "game engine" skeleton.
- **Materials:** `skin`, `hair`, `shirt`, `pants`, the hat and the shoes carry only neutral
  detail, so each rider's look colours them.
- **The phone versions:** a lighter body, lighter hair, and the clothes decimated.
- **The Wardrobe's pieces:** `<name>/`, the rider's body and everything the Wardrobe can put on
  them, each on the same skeleton (`tools/rider_blender/parts.py`). An outfit that changes what
  they wear is put together from these.

**More riders:** the character editor, `rider_editor.html` on the local server, makes new
recipes, builds them and previews them in the game's poses. `tools/rider_blender/README.md` says
how, and what the build needs. To give a model to a rider:

    look: { ..., glb: "models/riders/<name>.glb", glbLow: "models/riders/<name>_low.glb", parts: "models/riders/<name>/" }

or try one on every rider with `?rider_glb=models/riders/<name>.glb`.

MakeHuman's exported models and its system assets are CC0. Its Blender add-on, MPFB, is GPL,
but that covers the add-on's code, not what it makes. Check the licence of any community asset
you add (the system assets pack is all CC0).

`test_rider.glb` here is a mannequin generated by `tools/make_test_rider.py` (no Blender
needed: `python3 tools/make_test_rider.py`). It is built to this spec, in an A-pose with
Blender's bone axes, for testing the loader.

## Testing recorded speech

Open Settings › Debug › Rider voices to test audio and mouth movement.
Normal play leaves speech off. The placeholder lines use synthetic voices.

Put short, isolated recordings outside the web folder. For example, use
`build/takes/syler/ride-1.wav` for a first test. Each rider folder
(`syler`, `mike`, `blaize`, `sean`) accepts numbered `ride-1`, `land-1`,
`save-1` and `fall-1` takes in WAV, FLAC, MP3, M4A or OGG format.
Use a quiet room and leave a little silence at each end.

For better recognition, put the words in a matching UTF-8 text file
such as `ride-1.txt`. The text is optional and stays on your machine.
Use Node 22, FFmpeg and [Rhubarb Lip Sync 1.14.0](https://github.com/DanielSWolf/rhubarb-lip-sync/releases/tag/v1.14.0).
Keep Rhubarb's resource directory beside its executable. From `sim/`, run

    node tools/rider_voices.mjs build/takes
    node tools/voice_check.mjs

Set `FFMPEG` and `RHUBARB` to the executable paths if needed. The first command replaces
the entire voice track for each rider with recordings in the folder.
Keep all takes you want for that rider together. Missing reactions stay
silent. Riders without any recordings keep their current tracks.
The build writes `voice.mp3` beside each rider's model and updates
`web/voicebank.js`. Keep these changes together. Reload the game to test.
A ride line plays after about 2.4 seconds of steady riding above 8 km/h.

The build recognizes speech locally and stores one mouth shape and one
loudness value per 1/30 second. It uses English recognition first and
retries with the phonetic recognizer if no sounds were found. Inspect
short exclamations in particular. The recognizer can miss a consonant.
The game blends adjacent shapes and uses the audio level to vary jaw
opening. Replays and rewind sample the same cues by line and playback
time. The game does not need Rhubarb or the original recordings.

To regenerate **all** synthetic placeholders, use
`node tools/rider_voices.mjs --samples` with `kokoro-js@1.2.1` installed.
This overwrites any imported tracks.
