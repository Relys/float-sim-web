# Board part models

The board's parts are drawn from models of real XR parts (and parts that fit one) that
their makers shared openly, found through https://pubparts.xyz. Each was cut down to
fewer triangles, placed on the board and, where noted in sim/tools/parts/parts.json,
stretched or mirrored: changed from the original. Each title is its maker's, less the
board maker's brand name. Thank you to everyone who shares them.

| Model | By | Licence | Where | Drawn as |
|---|---|---|---|---|
| +XR griptape | Luke | CC0 1.0 (public domain) | https://www.printables.com/model/537114 | xr-grip-front, xr-grip-rear, xr-pad-front, xr-pad-rear |
| Superflux Motor Plates for Funwheel | huff_designs | CC0 1.0 (public domain) | https://www.printables.com/model/675082 | hub-finned |
| Rails XR | owShredder1988 | CC0 1.0 (public domain) | https://www.printables.com/model/957776 | xr-rails |
| Bumpers XR | owShredder1988 | CC0 1.0 (public domain) | https://www.printables.com/model/960081 | xr-bumper-front, xr-bumper-rear |
| Battery lid XR | owShredder1988 | CC0 1.0 (public domain) | https://www.printables.com/model/960093 | xr-lids |
| Standard Battery box XR | owShredder1988 | CC0 1.0 (public domain) | https://www.printables.com/model/960336 | xr-boxes |
| Original Fender XR and Plus | owShredder1988 | CC0 1.0 (public domain) | https://www.printables.com/model/960339 | xr-fender |
| Mushies Footpads for XR - VOW systems | owShredder1988 | CC0 1.0 (public domain) | https://www.printables.com/model/967377 | mushies-front, mushies-rear |
| XR Textured Rear Footpad | heyride | CC BY 4.0 | https://www.printables.com/model/999445 | pad-rear-textured |
| (SuperFlux or HyperCore) to XR Rails Clamping Axle Blocks | JaredIsCoding | CC BY 4.0 | https://www.printables.com/model/1120000 | axle-blocks, axle-clamps |
| Fungineers Superflux Motor Model | JaredIsCoding | CC0 1.0 (public domain) | https://www.printables.com/model/1410720 | hub-motor, hub-motor-open |
| Ghetto Wide XR Footpad | Steven Kelso | CC BY 4.0 | https://www.printables.com/model/1415749 | pad-wide |

# Rider models

The riders' models (`riders/<name>.glb`, and `riders/<name>_low.glb` for phones: the crew,
Syler, Mike, Blaize and Sean, and their Wardrobe's pieces in `riders/<name>/`) were built in Blender by `tools/rider_blender/build.sh`
from MakeHuman's CC0 assets, with MPFB (the MakeHuman plugin for Blender). Changed from the
originals: refitted to each rider's body, the clothes split into a top and trousers (and cut into
long shorts for Sean), the textures made neutral (the colour comes from each rider's look), the
prints and the jeans' back label painted out, the phone versions lightened. The beards, glasses,
cap, helmets and beads were made here (`tools/rider_blender/gear.py`). Thank you to the MakeHuman
team.

| Model | By | Licence | Where | Used as |
|---|---|---|---|---|
| MakeHuman base mesh and "game engine" skeleton | MakeHuman (Data Collection AB, Joel Palmius, Jonas Hauquier) | CC0 1.0 (public domain) | https://github.com/makehumancommunity/mpfb2 | the bodies and their bones |
| MakeHuman system assets: male1591, female1605, low-poly eyes, eyebrow001, eyebrow006, eyebrow009, eyebrow010, eyelashes01, short02, short04, long01, male_casualsuit02, male_casualsuit03, male_casualsuit05, male_casualsuit06, male_elegantsuit01, female_sportsuit01, shoes02, young_caucasian_male, young_caucasian_male2, young_caucasian_female, the grey and brownlight eyes | MakeHuman (as above) | CC0 1.0 (public domain) | https://static.makehumancommunity.org/assets/assetpacks/makehuman_system_assets.html | the phone bodies, eyes, brows, lashes, hair, the tops and trousers (tee, raglan, button-up and flannel, jacket; jeans, chinos, leggings), the sneakers and socks, the skin's shading |
| Knitted hat (`mindfront_knitted_hat_01`) | Mindfront | CC BY 4.0 | MakeHuman community asset pack hats03, https://static.makehumancommunity.org/assets/assetpacks/hats03.html | the Wardrobe's beanie (`riders/<name>/hat-beanie.glb`), refitted to each rider, its texture made neutral |
| Scruffy beard (`wdg_scruffy_beard`) | WDG | CC0 1.0 (public domain) | MakeHuman community asset pack bodyparts05, https://static.makehumancommunity.org/assets/assetpacks/bodyparts05.html | Mike's, Blaize's and Sean's beards, refitted closer to each face, the texture lightened |
| Viking moustache (`rehmanpolanski_moustache_viking`) | RehmanPolanski | CC0 1.0 (public domain) | MakeHuman community asset pack bodyparts05, https://static.makehumancommunity.org/assets/assetpacks/bodyparts05.html | Mike's and Blaize's moustaches |
| Glasses frames (`spamrakuen_tbm_glasses_frames_01`) | spamrakuen | CC0 1.0 (public domain) | MakeHuman community asset pack glasses01, https://static.makehumancommunity.org/assets/assetpacks/glasses01.html | Mike's glasses |
| Expression units (`mouth-corner-puller`, `mouth-elevation`, `eye-left-closure`, `eye-right-closure`) | MakeHuman (as above) | CC0 1.0 (public domain) | https://github.com/makehumancommunity/mpfb2 | the riders' smile and blink, as shape keys on the face (`tools/rider_blender/build_rider.py` FACE_SHAPES) |
| Motion capture: trials 143_30 and 141_13 (stretch and yawn) | CMU Graphics Lab Motion Capture Database. The data used here was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217. | Free to use, no restrictions | http://mocap.cs.cmu.edu/ | the riders' stretches, standing still (`idle_moves.json`, made by `tools/idle_moves.py`: the recordings turned into the game's own pose, cut) |
| Motion capture: trials 35_28 (walk), 02_03 (jog), 35_17, 35_22, 09_01 and 09_02 (runs) | CMU Graphics Lab Motion Capture Database. The data used here was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217. | Free to use, no restrictions | http://mocap.cs.cmu.edu/ | the riders' walk and run on foot (`gait_clips.json`, made by `tools/gait_clips.py`: one stride of each, the steady strides averaged, at the game figure's size) |
| Motion capture: trial 90_17 (a slip, the arms flung out) | CMU Graphics Lab Motion Capture Database. The data used here was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217. | Free to use, no restrictions | http://mocap.cs.cmu.edu/ | the riders' arms flailing in a crash and falling on foot (`flail.js`, made by `tools/fall_clips.py`: the arms' directions, frame by frame, cut) |
| Motion capture: trials 140_01 (getting up from lying face down) and 140_09 (getting up from lying on the back) | CMU Graphics Lab Motion Capture Database. The data used here was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217. | Free to use, no restrictions | http://mocap.cs.cmu.edu/ | the riders getting up after being knocked down on foot (`getup.js`, made by `tools/fall_clips.py`: the joints frame by frame at the game figure's size, cut) |

A recipe can also wear items from the MakeHuman community's asset packs (`tools/rider_blender/community.py`). Of those, the knitted hat, the scruffy beard, the viking moustache and the glasses frames above ship. Before another does, credit its author here and in `release/THIRD_PARTY.md` (`community.credits()` gives the line); for a CC-BY item, that's required.

`riders/test_rider.glb` is a mannequin generated by `tools/make_test_rider.py`: made here.
