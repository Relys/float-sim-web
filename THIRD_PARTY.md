# Third-party software

ReWheel: Float Skater is Copyright (C) 2026 Syler Clayton. All rights reserved, except the parts below.

The game (its physics, rider, levels, the page) is not open source. It runs alongside a separate
program, the firmware, which is: `wasm/refloat.wasm` is Refloat, unmodified, on a simulated VESC
(the VESC_IF functions it uses, a scheduler for its threads, the firmware's IMU filter, the motor
controller and the motor it drives). The two are separate modules that talk only through a small
interface shaped like the one between a VESC and the rest of a board (sensor readings in, motor
commands out). The firmware is free software under the GNU General Public License v3 or later,
and it isn't part of this site: the page loads it from the firmware's own site
(https://sylerclayton.com/refloat-sim/b/<commit>/), the version the game is built against, with that
version's complete source beside it (`source.tar.gz`, Refloat included) and its repository at
https://github.com/Relys/refloat-sim.

Rider reactions are original lines rendered offline with stock synthetic voices from
[Kokoro-82M v1.0](https://huggingface.co/hexgrad/Kokoro-82M) (Apache-2.0) via kokoro-js.
Only the finished audio and animation cues ship with the game.

The ride sound library in `models/ride.wav` contains edited excerpts from
BigSoundBank under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
Joseph Sardin recorded these sounds, except for the gravel steps by Pierre.
The game uses trimmed, filtered mono recordings with adjusted levels and playback speed.

- [Step on gravel (0085)](https://bigsoundbank.com/step-on-gravel-s0085.html) by Pierre
- [Outdoor applause, 25–50 people, take 2 (0813)](https://bigsoundbank.com/applause-about-25-50-people-2-s0813.html)
- [Fall of stone (1022)](https://bigsoundbank.com/fall-of-stone-s1022.html)
- [Ball rebounds (1045)](https://bigsoundbank.com/ball-rebounds-s1045.html)
- [Hammer fall on concrete (1108)](https://bigsoundbank.com/hammer-fall-on-concrete-s1108.html)
- [Snapping twigs, take 2 (1300)](https://bigsoundbank.com/brindilles-cassees-2-s1300.html)
- [Small splash, take 3 (1531)](https://bigsoundbank.com/splash-small-3-s1531.html)
- [Three gavel strikes (1590)](https://bigsoundbank.com/gavel-3-blows-s1590.html)
- [Dropped steel bars, take 1 (1776)](https://bigsoundbank.com/fall-2-sheet-steel-bars-1-s1776.html)
- [Jumping on concrete 1 (1835)](https://bigsoundbank.com/jumping-on-concrete-1-s1835.html)
- [Jumping on concrete 2 (1836)](https://bigsoundbank.com/jumping-on-concrete-2-s1836.html)
- [Jumping on dirt road 1 (1837)](https://bigsoundbank.com/jumping-on-dirt-road-1-s1837.html)
- [Jumping on dirt road 2 (1838)](https://bigsoundbank.com/jumping-on-dirt-road-2-s1838.html)
- [Jumping on grass 1 (1839)](https://bigsoundbank.com/jumping-on-grass-1-s1839.html)
- [Jumping on grass 2 (1840)](https://bigsoundbank.com/jumping-on-grass-2-s1840.html)
- [Jumping on wooden pontoon 1 (1841)](https://bigsoundbank.com/jumping-on-wooden-pontoon-1-s1841.html)
- [Jumping on wooden pontoon 2 (1842)](https://bigsoundbank.com/jumping-on-wooden-pontoon-2-s1842.html)

| Component | What the sim uses | License | Source |
|---|---|---|---|
| **The firmware** (`refloat.wasm`, loaded from https://sylerclayton.com/refloat-sim) | Refloat on a simulated VESC, below; the VESC_IF functions, the thread scheduler, the IMU path, the motor controller and motor model around it | GPL-3.0-or-later | its `source.tar.gz` there, https://github.com/Relys/refloat-sim |
| **Refloat** 1.3.1, in the firmware | The balance package, compiled unmodified (at build time: one patch to a 32-bit pointer lookup in `data_recorder.c` and a force-included host header; see the firmware's README, "Upstream deviations") | GPL-3.0-or-later | https://github.com/lukash/refloat (`v1.3.1`) |
| **VESC firmware** (bldc), in the firmware | The AHRS (`imu/ahrs.c`, Mahony / Madgwick) and biquad filters (`util/digital_filter.c`), unmodified; the motor controller's limits, field weakening and filters, ported | GPL-3.0-or-later | https://github.com/vedderb/bldc |
| **GNM Body and Head v4** | Google LLC. Fitted meshes, local rotations, skin weights and expression data adapted for Syler and Sean. | Apache License 2.0, see gnm/google/LICENSE.txt and gnm/google/NOTICE.txt in the versioned build | https://github.com/google/GNM/tree/69a73d4e70c0daacdb2af9e71cc8e52260868781 |
| **Fitted clothing** | Mint garments refitted and weighted to the GNM bodies. Accessories include the refitted beanie credited below. | CC0 1.0 (garments) | [Blue jeans](https://mint.gg/free-3d-models/blue-jeans), [white crew neck](https://mint.gg/free-3d-models/white-crew-neck-t-shirt), [white leather sneaker](https://mint.gg/free-3d-models/white-leather-sneaker) |
| **three.js** 0.160.0 | 3D rendering and add-ons, shipped in `vendor/three-0.160.0/` | MIT, see `LICENSE.txt` in that folder | https://github.com/mrdoob/three.js |
| **meshoptimizer decoder** | Compressed models, included with the Three.js add-ons | MIT, see `vendor/three-0.160.0/MESHOPT-LICENSE.txt` | https://github.com/zeux/meshoptimizer |
| **Rapier** 0.19.3 | Ragdoll physics, `@dimforge/rapier3d-compat` including embedded WebAssembly | Apache-2.0, see `vendor/rapier-0.19.3/LICENSE.txt` | https://github.com/dimforge/rapier.js |
| **Bowlby One** (`fonts/bowlby-one-latin.woff2`) | The menus' display font, by Vernon Adams, its Latin subset as Google Fonts serves it | SIL Open Font License 1.1 (`fonts/OFL.txt`) | https://github.com/google/fonts/tree/main/ofl/bowlbyone |
| **Board part models** | The board's parts, from models of real XR parts their makers shared (found through pubparts.xyz), cut down and placed on the board: each one's maker, licence and link are in `models/CREDITS.md` | CC0, CC BY 4.0 (each its own) | `models/CREDITS.md` |
| **The riders' models** (`models/riders/<name>.glb` and `<name>_low.glb`, and the Wardrobe's pieces in `models/riders/<name>/`: the crew, Syler, Mike, Blaize and Sean) | Rider models built in Blender (`tools/rider_blender/`) from MakeHuman's base mesh, its game-engine skeleton and system assets (body proxies, eyes, eyebrows, eyelashes, the hair `short02`, `short04` and `long01`, the clothes `male_casualsuit03` and `male_casualsuit06`, the shoes `shoes02`, the skins `young_caucasian_male`, `young_caucasian_male2` and `young_caucasian_female`), refitted and retextured: the textures made neutral, the prints and the jeans' label painted out. Their caps, helmets, shades and beads were made here (the beards, moustache and glasses: below) | CC0 1.0 (public domain) | https://static.makehumancommunity.org/assets/assetpacks/makehuman_system_assets.html, made with MPFB 2.0.18 (https://github.com/makehumancommunity/mpfb2; GPL, the tool only: none of its code is in the game) |
| **The Wardrobe's beanie** (`models/riders/<name>/hat-beanie.glb`) | Mindfront's knitted hat (`mindfront_knitted_hat_01`), from the MakeHuman community's asset pack hats03, refitted to each rider in Blender, its texture made neutral | CC BY 4.0 | https://static.makehumancommunity.org/assets/assetpacks/hats03.html |
| **The riders' beards, moustache and glasses** (in `models/riders/<name>.glb` and the body and glasses pieces) | WDG's scruffy beard (`wdg_scruffy_beard`) and RehmanPolanski's viking moustache (`rehmanpolanski_moustache_viking`), from the MakeHuman community's asset pack bodyparts05; spamrakuen's glasses frames (`spamrakuen_tbm_glasses_frames_01`), from glasses01; refitted to each rider in Blender | CC0 1.0 (public domain) | https://static.makehumancommunity.org/assets/assetpacks/bodyparts05.html, https://static.makehumancommunity.org/assets/assetpacks/glasses01.html |
| **The riders' stretches** (`idle_moves.json`) | Motion capture from the CMU Graphics Lab Motion Capture Database (trials 143_30 and 141_13), turned into the game's own pose and cut (`tools/idle_moves.py`). The data used here was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217. | Free to use, no restrictions | http://mocap.cs.cmu.edu/ |
| **The riders' walk and run** (`gait_clips.json`) | Motion capture from the CMU Graphics Lab Motion Capture Database (trials 35_28, 02_03, 35_17, 35_22, 09_01 and 09_02): one stride of each, the steady strides averaged, at the game figure's size (`tools/gait_clips.py`). The data used here was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217. | Free to use, no restrictions | http://mocap.cs.cmu.edu/ |
| **The riders' arms in a fall** (`flail.js`) | Motion capture from the CMU Graphics Lab Motion Capture Database (trial 90_17): the arms' directions frame by frame, cut (`tools/fall_clips.py`). The data used here was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217. | Free to use, no restrictions | http://mocap.cs.cmu.edu/ |
| **The riders getting up** (`getup.js`) | Motion capture from the CMU Graphics Lab Motion Capture Database (trials 140_01 and 140_09): the joints frame by frame at the game figure's size, cut (`tools/fall_clips.py`). The data used here was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217. | Free to use, no restrictions | http://mocap.cs.cmu.edu/ |
| **Sean's logo** (@onewheelwanderer) | His logo, painted as graffiti on a wall in the park (`models/crew/wanderer.webp`) | His own artwork, in the game at the creator's request: not for reuse | https://www.instagram.com/onewheelwanderer/ |

The exact upstream commits are in the firmware's source archive (`UPSTREAM_COMMITS.txt`, and
`third_party/bldc/README.md`),
which also contains the upstream files the build compiles, so it builds without fetching
anything.
