# Changelog

## Unreleased

## v0.1.183 (2027-01-02)

- On touch devices using Low graphics, the game can skip a single 3D draw when the graphics queue stays busy and frames run late. Controls, physics and animation keep running.
- Updated how Ride Lens clears its temporary image at reduced resolutions.
- Added **Test render queue** under Debug. It compares frame pacing, Ride Lens and render buffer sizes in Rainforest, then saves a performance report.

## v0.1.182 (2027-01-02)

- On supported touch devices, the GPU now animates the rider’s shoes. Low graphics also simplify distant rider details while keeping close-ups sharp.
- Reduced drawing work for terrain and plants outside the camera view.
- Added **Test Rainforest** under Debug. It compares rider rendering, scenery and physics in a separate tab and saves a performance report.

## v0.1.181 (2027-01-02)

- Reduced physics work on Rainforest trails and on Timber Ridge, especially near Dry Wash. The board keeps the same tire, balance and fall response.
- A loose board reuses its orientation between contact steps while the motor and sensors continue to update.

## v0.1.180 (2027-01-02)

- Reduced first-use hitches when the balance meter, landing guide and crash effects appear.
- On touch screens, adaptive resolution keeps fall and recovery timings separate from riding. An unfinished comparison can resume after a fall.
- Saved performance reports now include timings for bone breaks, the crash photo and the injury report appearing and disappearing.

## v0.1.179 (2027-01-01)

- On touch screens, adaptive resolution gives earlier frames time to finish before deciding whether a lower resolution helped. The comparison still takes 1.5 seconds.
- Settings → Debug → Test under load now shows when performance starts to drop during warm-up. Saved performance reports include more detail about long gaps between frames.

## v0.1.178 (2027-01-01)

- On touch screens, adaptive resolution restarts an unfinished comparison when you get on or off the board. It also measures intermittent frame drops over a longer interval.
- On Low, Ride Lens can reuse a smaller scene buffer at 70% resolution or below on devices with enough reported memory. The smaller buffer keeps the same color depth and antialiasing.
- Settings → Debug → Test under load now compares both scene buffers at the same resolution on supported devices. The test can take up to five minutes.

## v0.1.177 (2027-01-01)

- On touch screens, Ride Lens on Low can adjust the resolution of the 3D view without rebuilding its render buffers. Adaptive resolution now responds to repeated missed refreshes and restores detail if a smaller view doesn't help.
- Added Test under load in Settings → Debug. It warms up Park, then compares Ride Lens, fixed resolutions, buffer sizes and automatic scaling in the same session. The report includes draw completion checks for phones without GPU timers.

## v0.1.176 (2027-01-01)

- On touch screens, adaptive resolution can try a second smaller size when frames keep missing refreshes. It restores detail if there is no gain and waits longer before repeating a failed increase.
- Ride Lens reuses focus data from the motion blur pass. The game also avoids asking the graphics driver for the GPU name after a minute of riding.
- Added Test resolution under Settings → Debug to compare automatic scaling with four fixed scene sizes on Park Low. Performance reports now separate frame pacing, GPU polling, recorder setup and the FPS display.

## v0.1.175 (2027-01-01)

- Board physics, fitted rider contacts and rewind now run together in a worker by default. If the worker cannot start, the game falls back automatically. Use `?simpage` to compare the original mode.
- Mobile rendering can switch between up to three sets of rider buffers when earlier draws are still in flight. The benchmark records buffer use and supports `?singlebuffer` for comparison.
- Reduced repeated fall pose messages and checks on distant sleeping props. Wildlife and decorative animations can now run alongside rider skinning.

## v0.1.174 (2027-01-01)

- Added an optional physics worker at `?simworker`. The board, rider collisions and rewind history run together while the main thread draws the game.
- The benchmark keeps your physics mode and records whether the worker started. The usual game link keeps the original mode.
- Improved how background threads prepare shading for the rider's face and body.

## v0.1.173 (2027-01-01)

- Rewind saves take less time and use less memory by sharing empty blocks of data. Rewind length and precision stay the same.

## v0.1.172 (2027-01-01)

- Rewind and replay reuse memory as older frames expire. Saved clips keep their original poses and camera movement.
- Saving a fall for rewind takes fewer steps. The game keeps the same collision rate and rewind history.

## v0.1.171 (2027-01-01)

- When a frame needs a partially animated garment, the game can finish the remaining vertices and reuse the work already done. Performance reports count the reused vertices.
- The rider's face shadow and folding signs use fewer drawing calls with the same geometry.
- The game prepares foot and shin collisions with ledges before the first fall. Muscle forces reuse temporary storage during falls.

## v0.1.170 (2027-01-01)

- Adaptive resolution on touch devices can retry sooner if frame times keep getting worse after an unsuccessful adjustment. The game still restores the previous resolution when a change fails to help.
- Settings → Debug → Test slowdown compares full and reduced resolution after six Park rides. The 3D view holds for eight seconds during one comparison while the rider and simulation keep moving. The test saves a report on your device.

## v0.1.169 (2027-01-01)

- Performance reports now show how much time each frame spends capturing poses, recording replays, marking rewind points and saving the scene.
- Depth of field skips color samples that have no effect on the picture, keeping the same focus and blur radius.

## v0.1.168 (2027-01-01)

- Paused restarts prepare rewind data before play resumes. Pausing also prepares board and shoe collision shapes for the next fall.
- Low and Medium graphics skip terrain shading calculations that have no effect on the final color.
- Settings → Debug → Compare scene layers runs an 80-second Park test. It hides the ground, rider or backdrop in turn and saves a performance report on your device.

## v0.1.167 (2026-12-31)

- Park and Timber Ridge skip more distant scenery outside the camera view. Rider hair keeps the same detail with fewer calculations.
- The game prepares more of the first fall during loading to reduce the pause on impact.
- Settings → Debug → Test steady camera runs an 80-second Park benchmark at a fixed resolution. It saves a report on your device.

## v0.1.166 (2026-12-31)

- The renderer reuses lighting data and simplifies motion blur for scenery on mobile and Low graphics. Falls reuse animation poses while keeping the same contact timing.
- Settings → Debug → Compare Ride Lens runs the same Park route with Ride Lens on and off at a fixed resolution. On supported phones, the report also shows whether graphics work was still pending when a delayed frame arrived.

## v0.1.165 (2026-12-31)

- On supported phones, rider animation workers have more time to finish clothing and shading before each frame.
- Adaptive resolution responds sooner to sustained slowdowns. The game also skips more offscreen terrain and scenery when drawing the world and its shadows.
- After a fall, the game spreads the first burst of catch-up physics over more frames while keeping the same contact timing.

## v0.1.164 (2026-12-31)

- Falls reuse physics data to reduce processing and temporary memory use.
- Settings → Debug now offers a two-minute Park test that compares braking and falling at a fixed resolution.
- Performance reports show when the game waited between tasks and whether graphics work was still pending two frames later.

## v0.1.163 (2026-12-31)

- Board shadows and shared lighting use fewer graphics calls. Wildlife, ski tracks and physics messages generate less temporary data.
- Rider animation workers can start sooner on supported browsers. On slower displays, the game can handle one more riding tick between draws.
- Falls skip unnecessary board checks and reuse limb measurements. A returning board can still wake a resting rider.

## v0.1.162 (2026-12-31)

- Turning off Ride Lens or the last active screen effect keeps the game moving while the graphics finish switching.
- Rider clothing and shadows take less work to draw. Close-up detail stays intact.
- Falls on ordinary ground skip detailed collision checks for distant rocks and logs. Nearby obstacles still use the full terrain detail.

## v0.1.161 (2026-12-31)

- Supported browsers can start rider animation workers on the first visit. The page may reload once before the game starts.
- Adaptive resolution now compares recent gameplay with the reduced-size trial after the resize settles. Falls can catch up by one physics tick between draws.
- Debug performance reports include more detail on slow frames, including controls, HUD and sound, and browser timing where available.

## v0.1.160 (2026-12-31)

- The game skips offscreen bolt and halo draws while keeping visible shadows. Falls do less repeated work and keep the same contact rate.
- After a slowdown, the game spreads expensive physics updates across frames to leave more time for drawing.
- In Debug, Pier 7 prepares the first mission's crew and gates while the map loads. Opening the map can take longer, but starting the mission is smoother on Low and Medium.

## v0.1.159 (2026-12-31)

- Rewind starts recording particles with less work. Falls keep the same contact rate while sending fewer collision notifications.
- Distant eyebrows and eyelashes use fewer triangles. Close-ups retain full detail. Snowboarders draw only their current pose and collected bolts stop drawing once the pickup finishes.

## v0.1.158 (2026-12-31)

- Settings → Debug → Run benchmark opens four repeatable Park runs in a separate tab and saves a performance report on your device. Your progress stays in the original tab.
- The game prepares the crew and gate shaders before drawing them. Quick mission retries reuse the crew models for up to 15 seconds. A first start can still pause.

## v0.1.157 (2026-12-31)

- Low and Medium skip terrain shading work for materials that are absent from a patch of ground.
- The rider prepares an empty physics world ahead of a fall and reuses buffers for collision checks. Each fall still uses the rider's current pose.

## v0.1.156 (2026-12-30)

- Park skips empty ground when checking for trees and props. Hard landings spread catch-up work across frames while preserving the physics rate.
- The renderer skips offscreen aircraft and ski lift riders. Fitted riders reuse hair shading calculations and finished shirt positions.
- Rewind reuses the restored frame when you resume. Debug performance reports now separate simulation, rendering and clothing work over five-second intervals.

## v0.1.155 (2026-12-30)

- Reduced the cost of checking walls and grind edges in Park, Pier 7, Ridge and Harbour. Pier 7 also checks nearby blocks for ground height.
- Distant props skip unnecessary rider checks. Rolling objects still collide, and stationary props reuse their transforms and graphics buffers.
- Fitted riders reuse clothing normals that finish on a worker during the current pose. Debug performance reports count these results.

## v0.1.154 (2026-12-30)

- Reduced timer activity during play and deferred extra physics work after a slow impact so the game can show the fall sooner. Physics still runs at the same fixed rate.
- Debug performance reports now separate the initial fall update from later physics updates before the next frame.

## v0.1.153 (2026-12-30)

- Reduced the cost of riding around Park, especially near ramps. The board and scenery also reuse matching vertices across all maps.
- On phones and the Low preset, the pause menu skips background updates between draws. Fitted riders reuse clothing work completed by background threads.
- Debug performance reports identify breaks in play and sample pending graphics work on phones without GPU timers.

## v0.1.152 (2026-12-30)

- Ride Lens on Low and supported touch settings uses fewer full-screen draws. Slow motion also skips a graphics pass, and the game prepares the lens shaders during loading to reduce hitches on impact.
- Reduced redundant physics work when a rider falls off the board.
- Debug performance reports now show fall setup time, simulation batches and gaps between game callbacks.

## v0.1.151 (2026-12-30)

- On touchscreens, adaptive resolution can now reuse the drawing buffer with Ride Lens and other graphics effects enabled. This reduces the need to resize the canvas mid-ride.
- Debug performance reports now separate canvas resizing, post-processing resizing and scene rendering times.

## v0.1.150 (2026-12-30)

- Reduced the cost of board collision checks on Park’s slopes and trails by skipping ground checks where the board has enough clearance.
- Settings › Debug now shows whether rider workers have returned results and when reloading the tab may enable them. Performance reports include worker status.

## v0.1.149 (2026-12-30)

- On supported browsers, return visits can use extra CPU threads for rider clothing, skin and fall collisions. The game keeps running if those threads are unavailable.
- Reduced repeated terrain checks and the work needed to send each physics update to the game.
- Spread out shader preparation when changing graphics settings. Switching effects can still cause a pause.
- Added more detail to Debug performance reports so you can see where time goes during riding and falls.

## v0.1.148 (2026-12-30)

- Fixed striped ground shadows and patchy shadows on the rider by keeping full depth precision through mobile graphics effects.
- Reduced the cost of rewind snapshots on browsers with WebAssembly SIMD support. The rewind window and saved state are unchanged.
- Reused fitted limb reach calculations and body masses during movement and falls.

## v0.1.147 (2026-12-30)

- Reduced duplicate calculations for rider weight transfer, crouching and jumping.
- Reduced hitches during adaptive resolution changes on touch devices when post-processing is off. Film and crash captures follow the visible frame.

## v0.1.146 (2026-12-30)

- Added Record performance and Export Performance Report in Settings › Debug. The file includes frame times, in-game positions, graphics settings and GPU timings where supported. It stays on your device until you share it.
- Fixed The rider's bones in Debug for fitted riders, including when walking, riding and falling.

## v0.1.145 (2026-12-30)

- Fixed the Debug tab ignoring taps after a reload and sliding out of reach on narrow screens.
- Reduced blocks and stripes with experimental screen-space bounce, especially where the board and rider cross a distant surface.
- Kept hillside roofs clear of the terrain in Seaside Village and Timber Ridge. The camera and falling riders now follow the same roof shape.

## v0.1.144 (2026-12-30)

- Aligned Seaside Village’s rail posts with board collisions. Falling riders can now hit the uprights, and the Park jump bar still has room for a loose board underneath.
- Shared ramp outlines and slopes across the maps and lot editor so the ground markings, visible ramps and rider collisions follow the same geometry.

## v0.1.143 (2026-12-30)

- Reduced frame drops near Cliff creek in Seaside Village and Tech creek on Timber Ridge. Both maps and the Park now use a shared lookup for nearby trail sections.
- Reduced the work per frame when drawing lighting, shadows and minimap labels across all maps.

## v0.1.142 (2026-12-30)

- Changing resolution, view distance and several lighting options no longer triggers a full shader warm-up. Switching adaptive resolution clears any pending trial at the old scale.
- Reduced draw calls on High by skipping distant geometry in the ambient occlusion pass and combining it with temporal sharpening. Low can process motion blur directly from the scene.
- Reused lens and surface calculations, skipped hidden minimap updates and reduced work when drawing the sky and shadows.

## v0.1.141 (2026-12-30)

- Fixed a delay in adaptive resolution after leaving a 30 FPS menu. The frame meter now shows the full duration of stalls longer than 100 ms.
- Reduced hitches when the balance indicator, sparks and crash effects first appear. On touchscreens, slow motion now softens the edges of the scene during the existing graphics pass.
- Reduced work when drawing grass and checking the ground around roots, rocks, streams and Park's paved areas.

## v0.1.140 (2026-12-30)

- Reduced the CPU work to send rider poses and the amount of body geometry uploaded each frame for Syler and Sean.
- Rewind uses less memory to track changes in the world while keeping the full 15 seconds of history.

## v0.1.139 (2026-12-30)

- Reduced the work needed to check terrain under the board, especially around roots, trees and streams in Mosswater Grove.
- High graphics skips two full-screen copies and draws less hidden foliage. On touchscreens, adaptive resolution now scales the lighting and camera effects along with the scene.

## v0.1.138 (2026-12-29)

- Moved Throw beside Grind so it no longer covers Nose in portrait. Kept speed and frame rate clear of the controls on narrow screens.
- Fixed repeated canvas resets at certain screen sizes. Low now spends less time drawing background blur and adapts resolution sooner when frames run slowly.

## v0.1.137 (2026-12-29)

- Boats, buildings and the shoreline now reflect in the water at Harbour and Pier 7 on High.
- Added fine surface detail to tires, grip tape, fins, bumpers and fenders. Improved dust and spray.
- Refined sky lighting, skin shading, shadows and color. Motion blur keeps the rider and board sharper in replays.

## v0.1.136 (2026-12-28)

- Syler and Sean now ride with fitted GNM bodies. Watch their hands balance through turns, their feet adjust on the pads and their knees bend on impact.
- Improved walking, climbing and recovery after missing the board. Let go near the top of a ladder to settle into a grip.
- Improved board contact with rails, posts, fins and fenders. Corrected XR bumper orientation and race markings.
- Smoother frame pacing and clearer rider playback.

## v0.1.135 (2026-12-22)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.134 (2026-12-21)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.133 (2026-12-21)

- Grind the steel edges of all three steps in the Park's south lot, including from the upper platform.
- The rear boom camera swings around smoothly when you reverse. Board cameras stay on the board through hippy jumps.
- Riders keep their hips higher and lean less during sideways falls while leaving you time to steer back into balance.

## v0.1.132 (2026-12-21)

- Grind both sides of wooden bridges and follow the bends on raised walkways. Seaside's gangway rails and pontoon edges now support grinds too.
- Catch planter edges, shipping containers and kicker lips across the maps.
- Timberline's creek flows beneath the raised crossings again, and wooden planks are visible from below.
- Each map's menu photo now appears behind the loading bar.

## v0.1.131 (2026-12-21)

- Link the three rails at Pier 7, pivot out of stalls and finish a line with a manual or revert. Both freight ramps are now visible.
- Rider footwork responds to pressure, grip and fin engagement. Rewinding into a crouch lets you retry the flick straight away.
- Try the over-shoulder, side rail and rear boom cameras. Adjust follow distance, height and field of view in Settings.
- The game now serves its 3D and physics libraries from the same site as the rest of the build.

## v0.1.130 (2026-12-20)

- Choose camera angles and move cuts on the Instant replay timeline. Fine-tune the sound of each clip in Audio mix.
- Pier 7 now has three secrets to find. Earlier discoveries still count for the secrets that remain.
- Career is marked Coming soon. Free ride starts without the practice crew or spoken rider reactions.

## v0.1.129 (2026-12-19)

- Riding through water throws spray from both sides of the tire. Speed, depth, lean and wheelspin shape the spray, and the droplets rewind with your ride.
- Preview all five maps with in-game photos in the level menu.
- Cinematic gameplay is on by default for Low, Medium and High. You can turn it off in Graphics.
- Fixed a grid pattern on the rider and board when upscaling with contact shadows.
- Fixed a pose that could twist the rider's knees inward on a steep lean.

## v0.1.128 (2026-12-19)

- Foot fins mount directly to the fender and have their own paint colour. Shoes tuck in for ollies and slide out for hippy jumps and bails.
- Rolling back down a steep ramp while leaning back into balance is less likely to trigger a false fall warning.
- Try a hippy jump over a low creek bridge, grind a timber walkway or brush through pond plants. Loose finds now react to contact and rewind with the ride.
- Explore an updated Seaside Village, new scenery at the edges of the maps and more challenges, secrets and gold bolts. We spaced out crowded bolts and improved camera and rider collision around buildings.
- Riders have more expressive faces. Voice reactions are available in Debug only.
- Turn on Cinematic gameplay in Graphics for gentle background focus and motion blur. It starts off.

## v0.1.127 (2026-12-18)

- Fixed a pose flip that could twist the rider's legs, shirt and hair during a nosedive or a catch. Knees now bend around ledges while the feet stay on the pads.
- When a curb stops the board, the catch starts earlier. Pull back promptly to recover, especially if the board is tipping sideways.

## v0.1.126 (2026-12-18)

- Ride the new half-pipe in The Park. Roll back down either wall, or approach the coping at an angle for a grind.
- The rider braces for falls, reaches for nearby edges and shifts weight while getting back up. Hands, shoes, hair and clothing follow the recorded movement during rewind.
- Bonk blocks, rocks and sticks react to tire spin and footsteps. Rewind brings loose objects back along their paths.
- Look for updated trails, trees, ground textures, buildings and wildlife. Medium and High now share reflected sunlight and shade across the rider, board and ground cover.
- Set up optional terrain or motion tilt under Settings > Gameplay. Tilt starts off.
- The tutorial covers bonks, falls, slow motion and rewind. Mosswater Grove joins the preview maps marked Coming soon.

## v0.1.125 (2026-12-15)

- After a crash your board stays where it ended up. It used to appear beside you as you stood up if it was more than 2 m off. Press X (E on a keyboard, "board" on a phone) to bring it to you, or walk over to it.

- Jump on foot and press X (E, "board") in the air, and your board comes in under you: you land on it and ride away, from a standing jump to a full sprint. If there's no room for it where you're coming down, or it's too late in the jump, it's set down beside you as you land.

- A board left or set down with its wheel right on the edge of something tall could be flung off the map and stop the game. It stays put now.

## v0.1.124 (2026-12-15)

- The use button on a controller is now RB (R1), not B. On foot, RB uses what's in reach; riding, it is still the arms out wide.

## v0.1.123 (2026-12-13)

- Seaside Village (coming soon) is livelier and rides better. Gulls wheel over the harbour and lift off the walls as you come at them, a fishing boat goes out past the lighthouse and back, there is bunting over Fore Street, washing over the lanes, smoke from the chimneys, a church clock that tells the game's time, and a cat on Front Street's wall. Net Lane now runs through a boathouse and down the slipway into the water, the pontoon has a gangway at each end, the Cliff Path ends on the warehouse's loading dock, and the yard's containers are a ramp, a gap and a step down. The Chapel Steps hubbas and rails are lower and a grind pop reaches them from the stairs or the ramp. The boathouse's roof can be ridden: a ladder goes up its west wall, and the drop off its low edge lands on the slipway. The East Road runs straight out down a ramp onto the beach, the Cliff Path's rollers no longer throw the board at speed, the fish market's ladder reaches its roof, and the church clock has a face you can read from the street.

- Seaside Village also brings a use button for when you're off the board. Stand by something that can be used and a prompt shows: press B on a controller, F on a keyboard, or tap the prompt on a phone. You can ring the harbour bell and the church bell, sound the lighthouse's foghorn, raise the flag, light the fire on the beach, pet the cat, and shut or open the boathouse doors (shut, they're solid). It all rewinds and shows in clips.

- Grind pops on a hill: popping onto a rail or ledge that runs downhill or uphill now allows for the slope, so the board reaches it as it does on the flat.

- Blinking lights in the distance (lighthouses, beacons) now stop with a pause and go back with a rewind, like everything else.

- Timber Ridge (coming soon), for when it opens: two new lines, the Glade Run through the old trees on the west side and the Lift Line straight down under the chairs. Kickers beside the fire road, the Flow Line and the Glade Run. Logs and rock slabs slide. Rollers you can pump at speed, and stones in the rock gardens that jolt you without stopping you dead. The lift takes you back up: stand on the mat by its foot. The hill is alive: flocks that go up as you pass, deer that bolt, a hawk overhead, a woodpecker by day and an owl by night, a creek with moving water and mist along it at dawn and dusk, chimney smoke, falling needles. The mountain sounds like one: the creek, wind in the pines, no town hum.

- Timber Ridge's things work with the use button too, off the board: ring the summit's bell, light the fire by the lodge, read the trail signs and the trail maps, shake a pine's low bough, open the hermit's door, knock on the outhouse, or ride the lift back up from its mat. A sign's or a map's words come up on a card. In an instant replay the bell, the fire, the door and the bough move as they did.

- Rewind: leaves, tire dirt and grind sparks thrown just before the moment you rewind to are there again when you get back.

- Instant replay clips: the world's own sounds are in them now, from where they were: a splash, thunder, the park's loose things as they're knocked about. Sounds made while the game is paused stay out of the clip.

- Rewind: tire spray, dust and sparks that had only just started flying no longer go missing when you rewind over them.

- Falling leaves take the level's colours when you change level (Timber Ridge's needles were the park's bright green).

## v0.1.122 (2026-12-11)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.121 (2026-12-11)

- Controls on phones and controllers: on a phone, a controller now takes over and the on-screen buttons step aside (touch the screen to bring them back). A PlayStation pad's prompts say ✕ ○ □ △, L1, L2 and Options. Arms out wide now works without a controller too: hold Y on a keyboard, or the new arms button on a phone while riding. Settings › Controls on a phone explains the on-screen buttons. The marker message told controller players to press View (the clip button): it says D-pad ↑ now.

## v0.1.120 (2026-12-10)

- New look for the menus and the on-screen buttons: cream sticker cards with thick black outlines, one bold display font, orange, pink and teal, and drawn icons in place of emoji. Shorter text on the main menu. On narrow phones the menus no longer run into the footer.

## v0.1.119 (2026-12-09)

- Fixed: at Pier 7 you could jump over the yard's wall, since the fence on top of it didn't stop you. The wall now blocks up to the top of its fence and barbed wire.

## v0.1.118 (2026-12-09)

- A rail stall is now a hold, like sitting on a ledge: stall on the bar and it stays there hands off. Lean forward (stick up) to go on over the bar, or lean back (stick down) to roll back off the way you came; a pop takes you on over it. It used to hop you off after a second and a half, turning the board to land along the bar. The meter for a stall now runs up and down, to match.

## v0.1.117 (2026-12-09)

- Back to how v0.1.115 rode: curbs, ledges, hooks and rail stalls work as they did before v0.1.116, which made them far too hard. The sidewalk curb is 12 cm again and the Curb nudge is the old one: nose on the lip, lean and wiggle.

- Kept from v0.1.116: the gap is 1.8 m across, so you can clear it from 18 km/h, and clearing it is the Gap trick (Gap 180 with a spin), with the gap challenges "Clear the gap" and "Clear the gap both ways". Come up short and the nose hooks low on the far face and you bail.

## v0.1.116 (2026-12-09)

- Curbs, ledges, hooks and rail stalls are now fully simulated: the board, the wheel, the edge or rail and Refloat's motor, with the rider's hips, knees and arms as a real body that can only shift its weight so far. Nothing is scripted any more, so some moves come out differently, below.

- New rail stall: hop slowly onto a rail and come down with it under your front foot. A rider can't balance a board on a round bar for long, so it tips on over the rail and you roll down the far side. It catches landings up to 45° off square, not just head-on. In the air your hips slide the board under you, so the rail lands under a foot rather than out by the bumper.

- At a curb taller than about three quarters of the wheel (12 cm and up), the wheel stops at the face. Pressing the nose holds you there, but the motor can't drive the wheel up it, so pop up instead. Fixed: riding into one at 6 to 9 km/h threw you over the nose.

- The park's sidewalk curb is now 8 cm, so you can Curb nudge up it: roll at it at a jog and press the nose (RT) as the wheel meets it, and the tire climbs. The Curb nudge is named when you get up, not for holding the nose on the lip.

- Lower curbs ride like a real tire now. The tire squashes and wraps over a curb's edge instead of meeting it like a hard hoop, so a 6 cm curb rolls up from a walk (3 km/h) and an 8 cm one from about 7 km/h. 10 cm and taller stop the wheel at the face: pop for those. Pressing the nose into a low curb at a walk still tips you over it, as on a real board.

- Hop short at a ledge and the nose bumper hooks over the top. At Pier 7's 40 cm ledge you swing back down.

- The gap is 1.8 m across now, so you can actually clear it: hit the kicker at 18 km/h or more. Clearing it is a new trick, Gap (Gap 180 with a spin), and the gap challenges are now "Clear the gap" and "Clear the gap both ways". Come up short and the nose hooks the far lip: at that speed the board stops dead and it's a slam.

- Rolling off a block's edge at an angle no longer sinks the wheel's side into its face.

- Rolling slowly off a 40 cm ledge no longer stops you on the lip (that was a set hold, v0.1.113 and v0.1.114). The wheel goes over the edge with you above it, and the board goes down the face nose first.

## v0.1.115 (2026-12-08)

- Hop at a ledge and come up short, and the nose bumper can now hook over the top of a 40 cm ledge too, not just the tall ones: come in square at a walk, lean in, and the wheel climbs up onto it.

## v0.1.114 (2026-12-08)

- Hanging off a ledge's lip is a hold now, not a balance: you no longer tip over or turn 90° off the edge on your own. Pull back to climb the wheel back up onto the top, or push forward to roll straight off the front and ride on. The meter on the lip runs forward and back.

## v0.1.113 (2026-12-08)

- Rolling slowly off the side of a ledge or a block no longer just drops you. The deck behind the wheel now catches on the edge and you balance there, like a stall. Lean back to climb the wheel back up onto the top, or wait it out and hop down. If the edge slopes, like the side of a ramp, you grind down it instead.

## v0.1.112 (2026-12-08)

- Settings > Debug has a camera log: switch on The camera to see which rule is aiming the camera and every time it swings round, with why, then copy the last 30 seconds to send in. It's there to track down the camera turning round when it shouldn't.

## v0.1.111 (2026-12-08)

- Grinding feels more solid. Hop onto a rail, a ledge or a bench square on, with nothing carrying you along it, and the board now stalls there, balanced on the deck, instead of bouncing straight off. Hold it for up to a second and a half, pop out of it (the grind pop or the jump), or lean too far and tip off. The trick reads Rail stall or Ledge stall. A slide that runs out of speed still hops you off as before.

- Fixed: the deck could go through a rail or a beam when you came down on it nose or tail first, out past the tire. Coming down at least 30 degrees across a bar, the deck now catches it and you're on it. Nearly along it, the deck glances off to the side.

- Fixed: the nose of the board went into ledges, boxes, benches and planters. Ridden into one, the nose sank up to 9 cm into its side before it stopped, and coming in at an angle a corner of the deck went up to 13 cm in. The deck's ends and corners now stop at the face. Hit it square on at speed and the board bounces back off it and you go over the front; slow, you stop against it, ready to pop up onto it. Come in at an angle and the corner glances off and the board carries on along it. Slide into one and the slide turns along it.

- Landing on a rail or ledge keeps your speed across it. The deck stops on the bar but your weight carries on over it, so hopping on square at speed tips you toward the nose: lean back to hold the stall, or ride over the front.

- Fixed: on a rail or ledge the board's wheel acted as if it were still on the ground. Now it hangs free past the bar and the motor spins it, as on a real board, and hopping off a stall rides away faster.

- Fixed: popping up beside a ledge or bench, a corner of the deck could sink 6 to 8 cm into its side in the air. The deck's ends now meet a block's side in the air too, and the board slides along it.

- Fixed: grinding a kerb to its end, the board stopped dead where the kerb ran out. It now comes off the end still sliding, turns out of it and rides on.

- Fixed: on Pier 7, the yellow beam and the pipe rail looked much thicker than the bars you actually grind, so the deck seemed to go through them. They're drawn at their real size now.

- Grinds sound like grinds now: a clack as the deck locks on, a metal ring on rails, a duller scrape on ledges and kerbs, louder as you lose your balance.

## v0.1.110 (2026-12-07)

- Your board's tire is yours to set up now, and the board rides differently for it. Pressure: a new Tire pressure slider in the board editor, 12 to 28 PSI (20 is how it comes). A softer tire takes more of a landing off your knees and grips more, but it's slower from edge to edge, doesn't lean over quite as far, and uses more battery. A firmer one is quick into a turn and rolls further on a charge, but lands harder and grips less. Tread and rubber are tires in the Float Shop. The treaded tire grips about a quarter more than the stock slick on grass, dirt and gravel and loses much less to rain and snow; the slick still grips best on dry paving. The soft compound grips more and bites back sooner out of a slide, the hard compound slides longer and rolls further. The treaded tire shows on the wheel. The stock tire at 20 PSI rides exactly as it did before.

## v0.1.109 (2026-12-07)

- A new level on the way, Timber Ridge: a forested mountainside to ride from the summit down to the lodge, 32 m below. Five lines down it: the Flow Line (berms, rollers and tabletops), the Tech Line (rock slabs, roots and drops, each with a way round it), the fire road and its hairpins, the North Shore (a log ride, a bridge, a wall ride, a drop, a boardwalk and a big log back over the creek) and a line through the woods that nobody signed. Each line is a timed run, top to bottom; there are 17 challenges, 32 gold bolts and three secrets to find, a chairlift overhead, a lake and a village down in the valley and peaks all round. It's in the level select as coming soon for now.

- Banks hold a turn the way a bank should, on every level. Going round a berm, a bowl's wall or a pump track's corner, the bank carries part of the turn, so it holds faster than the same bend on the flat: the bowl's wall holds laps at 30 km/h now (it ran you wide at 26 and out of the bowl at 30), and the pump track's corners take a faster lap. Off camber it's the other way round: turning up a slope, or carving on the way down one, has less grip than the flat, less the steeper it is. Flat ground rides exactly as it did.

## v0.1.108 (2026-12-07)

- Fixed: getting up from lying on your back, long hair could swing round and hang down the rider's front, over the chest. As they sat up leaning over their knees, the body turned round on itself for a moment (the shirt and the hair down the back with it) while the head stayed put. The body keeps facing the way the head does now. Lying more on a side, the rider also now picks the get-up for the way their chest faces, not just roughly.

- Fixed: climbing up onto something, the left leg looked wrong: as its foot went onto the wall, the knee went into the wall and the leg folded up tight under the hips. Then, stepping over the edge, the leg seemed to jump: the foot shot up to the top in a few frames and the knee swung back behind the hip and forward again. The foot now goes onto the wall lower and pushes as the rider rises, then walks up the wall and over the edge steadily, the knee rising out to the side, clear of the wall, and then forward over the top.

## v0.1.107 (2026-12-07)

- Fixed: getting up after falling off the board, the rider sometimes got up the wrong way round: the get-up for lying on your back when you'd landed face down, and the other way round, the body turning over through itself. It now goes by the way the body is lying.

- Fixed: long hair going through the rider's back, shoulder or chest as they got up. As the get-up began, their head was turned to face a different way from the one it lay in, often on its side or round on the neck, and the hair went with it. It now gets up with the head as it lay. The head also settles straight on the neck as they fall, instead of staying the way they were looking when they came off.

## v0.1.106 (2026-12-07)

- The Training Lot is called Pier 7 now, after the yard it's in. Same level, same tutorial, and your progress there is kept.

- Pier 7: the signs on the buildings round the yard no longer cover their windows. The hall's, the terminal's, the roastery's, the fish bar's and the hotel's signs sit where a real sign would go, by day and lit at night, and the hall's upstairs windows sit above its doorways.

- Fixed: a few warehouse walls on Pier 7 were painted over the corner hotel's front, so its name was missing and its windows were a jumble.

- Pier 7 is laid out and dressed as a working yard. Everything you ride is the yard's own kit now, at the same sizes: the manual pad is a weighbridge, the curb a walkway kerb, the tabletop a steel yard ramp, the drop a loading dock, the ledge a row of barrier blocks, the flat bar a yellow beam, the long rail a pipe, the tower the old ferry ramp up to its deck, and the shed a site cabin. Three bollards stand in a row to bonk, pallets are stacked in three steps by the east wall (ollie up them, or grind their edges), the bench sits on the barrier blocks' line, and a shipping container stands in the south-east corner, with a car parked by it as the way up. The planters and the second car are gone. The lessons, the tutorial's lane and the challenges are where they were; the corner's gold bolt is on top of the container now.

- Pier 7's light (how the sky and the sun bounce off the buildings round it and the yard's kit) is worked out again for the new buildings and the new layout.

## v0.1.105 (2026-12-06)

- Add `?nocount` to the address and that visit isn't counted in the drop-off count (handy when testing, in private windows too).

## v0.1.104 (2026-12-06)

- The new harbour town level is called Seaside Village now, and it's coming soon: it's in the level select, but you can't pick it yet. It went out a little early in v0.1.103, as The Harbour.

- The Training Lot comes first in the level select, above the park.

- Training Lot: the containers no longer go into each other, the lighthouse stands on its breakwater, and the far shore has a waterfront under the city.

## v0.1.103 (2026-12-06)

- The Training Lot is a yard on Pier 7 now, down by the harbour, instead of four bare walls in an empty field. Over the wall: a street of old brick warehouses (a fish bar, a roastery, a freight hotel), the market hall, the quay with its stacks of containers, three big cranes and a ship at the berth, tugs and fishing boats, a lighthouse on the breakwater, gulls, and the city across the bay with hills behind it. The yard's wall is painted, with the yard's rules, signs and a gate, a fence and floodlights on top, and the lot has its lines, parking bays, arrows and puddles painted on. After dark the floodlights light the yard, the shop signs and windows glow, the cranes and towers blink red and the lighthouse beam turns; rain and snow land on all of it. The lessons, bolts and challenges are all where they were.

- A new level, The Harbour: a fishing town on a bay, as big as the park. Start on the quay and ride up Fore Street to the church on the Green, then bomb back down it. Slide the hubbas and the rail down Chapel Steps, grind the quay's edge past the fish market, take the gangway down to the pontoon, ride out along the pier, or along the breakwater to the lighthouse and slide its wall. Slide the promenade's bar and ride down onto the beach, climb the East Road, or take the Cliff Path's hairpins down through the woods to the container yard and ollie the gap between the containers. It has 15 challenges, 29 gold bolts, 3 secrets and timed runs down Fore Street, Chapel Steps, the Cliff Path and the East Road. The sea goes out to the horizon, with hills and woods along the coast, boats in the harbour and sailing boats out in the bay. At night the windows light up, the street lamps come on and the lighthouse's beam turns. You can't ride or walk into the sea: it puts you back where you were. Pick it in the level menu.

## v0.1.102 (2026-12-06)

- Washing out next to a ledge, a curb or a rail now turns into a grind. Slide out off the side of a ramp or a ledge and the board catches the edge and slides along it; wash out into a curb and you're on a curb grind. Before, the board usually came down past the edge and you went down with it, or it caught the grind and you fell off anyway. Washing out in the open, into the side of a tall ledge, or into a rail from the ground still needs saving.
- Fixed: sliding along a ledge's edge, the end of the board over the top could sink into it a little, most where a ramp's sloped side meets the flat top. It rests on the top now.
- Fixed: saved clips showed nothing flying. The instant replay had no sparks off a grind, no dirt, gravel, grass or snow thrown up by the tire, no dust or tire smoke, no splash or spray through a puddle, and no leaves off a bush you rode through. Whatever was in the air when you saved froze there for the whole replay. It all flies in the clip now, as you rode it, slowed down too where the clip plays in slow motion.

## v0.1.101 (2026-12-06)

- Fixed: in a hippy jump your head always faced the board's nose. Riding tail first you looked backwards the whole jump, and in a hippy varial your head turned round with you and snapped back as you landed. Now you look the way you're going, and in a varial your head and shoulders lead the turn round to where you'll land. With RB held, your arms out wide come round with them, instead of ending up facing backwards and swinging back round on landing.
- Fixed: jumping off the board with RB held, your arms swapped sides through your chest as you left it. They stay out wide now.

## v0.1.100 (2026-12-05)

- After a crash off the board, A (R on a keyboard) now gets you up from where you're lying, the way a real person does, with the same motion capture as getting up after a knock-down on foot, instead of standing you beside the board at once. If the board ended up more than 2 m away, it's set down beside you as you stand, so A puts you straight back on. Space on a keyboard still gets you straight back on the board.
- Fixed: running up to a board stopped under the hippy bar and hopping on, it was pulled out from under the bar, but your run carried you straight back into it, and off again. You land standing on it now.
- Fixed: a foot planted riding on a deck of the parking garage was drawn down on the ground below it. It stands on the floor you ride on now, a roof too.
- Fixed: riding tail first with RB held, a hippy jump turned your upper body half way round as you went up, and back as you landed. Your chest stays facing the way you're going now.
- Walking and running on foot are smooth now. The figure moved on in the sim's own steps, unevenly from one frame to the next, so it juddered, and the way it leans as you speed up and slow down shook with it. And walking, once a step the foot behind you jumped 10 cm forward while it was still on the ground. Now it slides a little as your leg reaches its full stretch.

## v0.1.99 (2026-12-05)

- Fixed: holding RB, your arms dropped to your sides for a hippy jump and when you hopped off the board, then snapped back out. Now they stay out wide as long as you hold RB, on foot too: walking, running, standing and jumping. Let go and they come back down.
- Walking and running on foot are new: motion capture of real people walking, jogging and running, played at the speed you go. Your feet stay where they land instead of sliding along the ground, a walk speeds up into a jog and then a run, and you step properly as you start, stop and turn on the spot. Stop dead from a sprint and you take a last quick step and plant both feet, instead of skidding.
- Going from one move to the next on foot, like landing a jump, hopping off the board or getting on a ladder, now blends smoothly instead of snapping from one pose to the other.
- Ladders end at the roof's edge now. Climb to the top and you climb up over the edge onto the roof. Your hands and feet are on the rungs all the way up. On the roof, press Y at the top of a ladder to turn round and climb down over the edge onto it.
- Climbing up onto a ledge is a real pull-up: hands on the edge, a foot on the wall, your chest over the top, a knee onto it, then you stand up. Vaulting a low wall, you put a hand on it and tuck your knees over.
- In the parking garage you can't climb up into the deck above you any more, or climb onto a parapet with a drop behind it to stand on top of a thin wall. The undersides of the ramps are drawn solid now, where they used to be an invisible wall.
- Your arms flail when you crash now, from motion capture of a real fall: flung out to the sides and up as you go over, then reaching for the ground just before you land, so your hands take the fall first, as they would. On average a crash hurts the same as before.
- Fall a long way on foot, stepping off a roof, and your arms go out and up on the way down and reach forward for the landing.
- Knocked down on foot, sprinting into a bar or landing too hard off a roof, you now get up the way a real person does, from motion capture: lying face down you push up onto your hands and knees and stand, on your back you sit up, turn onto a knee and stand. You get up where you came to rest, not back where you started falling, and clear of the bar you went over. Being knocked down lasts a little longer for it, about three seconds in all.
- Fixed: in a crash a hand, a foot or a knee could sink into the ground and stay in it. And a leg caught between the board and the ground could go on jerking about long after the crash, so you never came to rest.
- In a crash the loose board is now shaped like the real one, a tire with the deck across it, instead of a box down to the ground, so a foot can end up under the end of the deck. And the board no longer throws an arm or a leg about when it turns up, or jumps, right on top of you.
- Fixed: in a crash a foot could be driven 10 to 20 cm into the ground for a moment, landing a drop of 3 m or more on a straight leg, or landing knee first with the shin swinging down round the knee. The ground is a touch firmer for it, so a crash hurts a few percent more on average.
- Fixed: with a leg caught under the loose board's deck after a crash, you could squirm there for several seconds before coming to rest. Now you slide out from under the board.

## v0.1.98 (2026-12-05)

- Fixed: riding backward (fakie) up the half pipe's wall to the lip threw you off the instant you got there, and the board landed upside down. It now takes off from the lip just as it does riding forward.
- Riding with the stick forward no longer throws away a fall over the nose: when a save starts, wherever your stick is counts as its middle. Keep holding it and you get the same time to react as hands off; ease it back or just let go and you start pulling yourself back (the further back, the faster); push further forward and you go over sooner. Leaning into a turn when you start falling to the side works the same way.

## v0.1.97 (2026-12-05)

- Falling saves on the trail work: met at speed, a roller's face brakes the board hard nose-up and throws you over the nose, and the save used to be lost before you could react (0.16 s). Now a save always opens with time to catch it, even laid back off one roller and down on the next, or hopping off a roller while you're fighting it.
- Hold RB with your arms out and every fall you're fighting goes over about three times as slowly, at speed too, and pulling back catches it harder. At 30 km/h you have more time with your arms out than at a walk without them. Hands off, you still fall.
- In a foot plant on a controller the left stick ← / → swings the board round, not the right: your right thumb is on Y the whole time. While the foot is down the left stick doesn't carve too; holding Y with no foot down (too fast, or just after one) it still carves.

## v0.1.96 (2026-12-05)

- Hold RB on a controller to put your arms out wide, like a tightrope walker. While they're out, a grind's needle, a nose or tail drag's balance and a fall to the side tip over more slowly by themselves, and your lean corrects as strongly as ever, so a grind or a drag you balance with your arms out is a lot easier to hold. They don't help a fall over the nose. Riding, your waist turns a quarter so you face the way you're going and your arms reach out across the board. On a rail or a curb you already face along it, so they go out along the board. In the air, arms out slows a spin, and while you hold them out you're in charge of it, so let go to spot the landing. LB still does slow motion and the rewind.
- A is the jump again on a controller, as it was: a hippy jump riding, A again up in it to hop off, a jump on foot, and getting up after a crash. Pushing the right stick up no longer jumps. In a hippy jump, either stick turns you round for the hippy varial again.

## v0.1.95 (2026-12-05)

- On a controller A does nothing now: push the right stick straight up to do what it did (a hippy jump, again up in it to hop off, a jump on foot, getting up after a crash). The hippy varial is the right stick ← / → only, so the left stick just balances you in the air. On a phone the on-screen A button still jumps.

## v0.1.94 (2026-12-05)

- Hold the right stick in (R3) to look around: while it's held, the right stick moves only the camera, left and right round you and up and down, at any speed, in the air or on foot, and the view stays where you leave it. Let go and the camera swings back behind you. Clicking the right stick no longer turns you round to ride the other way (H still does on a keyboard), and the right stick on its own no longer looks round when you're stopped.

## v0.1.93 (2026-12-05)

- Riding into a wall at an angle no longer pins you against it and then fires you back off at full speed. The deck's corner caught on a pillar beside the garage's low wall and held the board still while the motor's speed piled up (20 km/h on the dial and climbing), then let it go at all of it. Now a wall your hand can reach is pushed off from (or hit, too fast), and anything lower turns the board along it.
- A caught fall isn't rated any more and scores nothing: the balance circle just says CAUGHT as you come back up. It was rated as a landing is, perfect, great or good, for up to 300 points, and every hard carve that washed out a little came up PERFECT CATCH.
- Stopped on the board (under 3 km/h), the controller's right stick ← / → looks round the rider for as long as you hold it, and the camera swings back behind you when you let go. It used to turn the board on the spot. The D-pad's ← / → don't look round any more.
- Push the right stick straight up from the middle to do what A does: a hippy jump riding (again, up in it, to hop off), a jump on foot, getting up after a crash. Pulled down first it's still the pop. A works as it did. In a hippy jump either stick ← / → is the varial, so whether you jumped with the stick or with A, a thumb's already on one.
- The heel lift, to step off, is the left stick held in (L3) instead of B, so B and X do nothing while you ride.
- Up against a curb, RT presses the nose down onto it and helps you nudge up, and the hint on the lip says so. A trigger pressed while the board drifts back (bumped off a curb, or rolling back on a slope at a stop) isn't a brake any more: it drives you that way, so RT takes you back to the curb. It used to stop the drift and then do nothing for as long as you held it. A trigger is still a brake when you've been riding the other way (faster than about 2 km/h), and held as you stop it still does nothing more.
- Rolling into a curb at walking pace at an angle, the board stops against it, ready to nudge up, instead of being swung round along it. Met 20 to 30 degrees off square at 4 or 5 km/h, it turned 50 to 60 degrees in a fraction of a second and never got onto the lip. Now it only turns along a curb you meet nearly side-on (or faster, as before).

## v0.1.92 (2026-12-04)

- Refloat's Remote Tilt works, with your phone or a controller as the remote. On a board it takes the throttle of an e-skate remote wired to the VESC; here set Remote Type to UART in Settings › Refloat › All settings, on its Remote tab, and turn the remote on in the Tilt remote box under it: Use phone tilt on a phone, or Connect a controller… in Chrome or Edge on a computer, for a DualShock 4, DualSense or Switch Pro Controller by cable or Bluetooth (an Xbox controller has no motion sensor, and other browsers can't read one). Tilt it forward and the nose goes down, back and it comes up, as far as the Tiltback Angle Limit (10 degrees unless you change it; Invert Throttle swaps them). Level is how you hold it when you step on, or press Level it here. The box shows the throttle live, and you set how far a tilt is full throttle (25 degrees to start). Remote Throttle works too: give it a Maximum Move Speed (on the same tab) and, once you've stepped off, tilting rolls the board along on its motor, forward or back, and it stops when you hold the remote level; a board you've stepped off used to sit dead still whatever its motor did. Next visit it's back on by itself (a controller once it's plugged in; on an iPhone at your first tap, since it has to ask).

## v0.1.91 (2026-12-04)

- The Debug tab is easy to get to: switch it on in Settings › Gameplay › Debug tab, or press ` (the key left of 1) while riding or in the main or pause menu, and the settings open on it. It used to show only after tapping the version seven times in Settings › Account, with nothing anywhere saying so. Hide it again from its own Hide it button or the same switch.
- Three views in the Debug tab, to see what the game is doing. Wireframe: the rider and the board in lines, or the whole park. The rider's bones: the model's skeleton over the body, bone to bone, riding, on foot or thrown in a crash. The physics: the wheel and where it meets the ground (green on it, grey in the air, orange sliding), the deck's ends turning red as they touch with the force pushing up from them, the centre of mass over the tire, the planted foot, you on foot, the ragdoll's bodies in a crash, and a few lines of the sim's numbers bottom left. They last the visit, and switched off they cost nothing: none of it is made or drawn.
- The 2D side view is gone, and N with it: it was there for browsers that can't draw in 3D. On one of those the title's loading bar now says ReWheel needs WebGL, and stays.
- A picture of a controller in Settings › Controls, with a line from each button to what it does, and three small tabs above it: Riding, On foot and In the air, since several buttons change job (A is a hippy jump riding and a jump on foot; X brings your board on foot and does nothing riding). It's our own plain drawing, with the buttons that do something in that tab lit. On a phone-sized screen the words are a list under the picture instead of lines. Its words come from the table of every control under it, so the two always agree, and that table gained the rows it was missing: running, turning the camera and climbing, on foot.
- One controller layout: the core on the right stick, the triggers your feet, LB slow motion and the rewind. The Classic layout (spins on the triggers, drags on the bumpers) and Lean (go and brake on the triggers) are gone, and a controller set to either is on this one now. A phone's on-screen pad keeps its own buttons.
- The Assist riding style is gone: the stick is always your lean, as on the real board (Assist set a target speed and leant the rider for you, and pulled against the feet on the triggers and the balance meter). Tab and holding View no longer switch it, which was easy to do by accident; the corner of the controls display shows just the ride mode now.

## v0.1.90 (2026-12-04)

- The camera and the triggers no longer turn round mid-jump: a wheel spinning backwards in the air, or slipping on the ground, used to look like riding the other way. They wait until the tire's had the ground for a moment again. And in the rewind the deck pitch, motor current and duty cycle charts go back with the ride.

## v0.1.89 (2026-12-04)

- Falling off, you can't lean out nearly as far before you're gone: the save is lost 10 degrees past where it opens, 53 degrees off upright over the nose or the tail (56 on Arcade), where you used to hang out to 67 (79 on Arcade) and still pull it back; in the air you're not laid back any further than that either. Hands off you go over in about a second, at that pace whatever the board does under you (it used to fall in half a second at speed, or on Arcade hang out there for seconds); lean back, or steer under a sideways fall, and you're back up in about a third of one. A catch is rated as a big landing is: while you're going the balance circle shows a green disc with a paler ring round it, and caught with the dot still in the green is a perfect catch (300 points), in the paler ring a great one (200), further out a good one (150, as every catch was); the rating shows on the circle as you come back up. Digging the nose into the next bump on the trails at speed no longer stretches the rider out: the hips come round over the feet and the feet stay on the pads, so a crash from there starts the tumble from where you stood, not from legs pulled long with the feet in the air beside the board.

## v0.1.88 (2026-12-04)

- Set off backwards on LT and the camera stays where it is for 5 seconds of rolling that way before it turns round to follow you (it swung round a third of a second in, before the tail was even down); until then the triggers work as a car's pedals in reverse, LT driving you on back and RT braking. Hold LT through the turn and it keeps the tail, and you going, and as you let go a message says the tail's on RT now. Stopped with the camera turned round, LT still sets you off backwards and RT forwards (they did it the other way about).

## v0.1.87 (2026-12-04)

- The street lamps light you and the board now, as they light the ground: under a lamp at night you were lit by the moon alone over the bright paving, flat and pale.
- The lamps' streaks in the wet paving: only from lamps you can see. A lamp far off in the rain's haze or the fog left a bright streak with nothing over it, moving about as you turned; now each streak fades with the haze along its light's way and past three or four times the lamp's reach.

## v0.1.86 (2026-12-04)

- A tail drag holds steady: squeeze the last third of LT at speed and the tail goes down once and stays down until you've stopped. From 15 km/h and up it used to bounce off the ground and slam back down, up to six times in a stop, the board and rider wobbling, more with the stick held forward (however far into the last third you squeezed). Your leg now holds a dragged end down as hard as it stamped it there, and the stamp lands instead of slamming, so a nose drag is steadier too: RT held from a standstill on a Stock board drags the nose along steadily, where it used to bounce it 20 times while the board raced off to 25 km/h and a nosedive. With the stick left alone, a tail drag now rides out the balance meter from 25 km/h as well (it threw you off the back from about 20). And LT from a standstill sets you off backwards, tail first, as RT sets you off forwards: a little drives you back, harder the further you squeeze, and the last third drags the tail as you go. It used to do nothing from a stop, or squeezed all the way kick the nose up. Rolling at walking pace, LT all the way is still the kick that lifts the nose onto a curb, and a tail drag held right to a stop still stays stopped: each trigger keeps the end it pressed until you let it go.
- The foot plant (hold Y, C on a keyboard): your foot grips the ground where it goes down. Ride on past it and it stays put until your leg is at full stretch, the feet 85 cm apart, then it's dragged along behind you, sliding; as the board swings round it takes quick little steps after it, the way you scoot round on a planted foot. However fast or often you press it, the legs are never longer than they are (they used to stretch out after a foot left behind). Planted again and again at a walking pace it no longer topples you: while the foot is down you stand up over it, where your lean used to run on and on until it threw you off. Pressing it again while the foot is being ripped back from under you (planted too fast) no longer throws you a second time. Back on the board, it's half a second before the foot can go down again (press it sooner and hold it, and it goes down when the half second is up): planted and lifted in quick rhythms at 8 to 12 km/h, each plant used to wind the motor up and let it go as you stepped back on, a couple of km/h faster every time, until a plant threw you. A quick 180 pressed while the deck is still swinging from nose to tail under you (stepping back on from a plant 180, say) goes as soon as it settles, or not at all: flicked round mid-swing, the board turned Refloat's push one way and then the other into speed, 12 to 26 km/h in a second or so with the plant and the 180 mashed together, and the next plant threw you.
- The nose and tail grabs are gone; crouching in the air is just a tuck. The park's "Grab the board" challenge has gone with them, and the days the daily challenge would have asked for a grab it asks for a quick 180 or a hippy varial.
- The aero tuck comes by itself: hold the stick well forward over about 30 km/h, rolling straight, and the rider eases down into it over half a second (35 % less drag), and back up as you carve, crouch, leave the ground or ease off the stick. Keyboard and phone riders get it too. Clicking the left stick while riding does nothing now (pushing the stick hard forward, it was the easiest press to make by accident); on foot it's still a sprint. Pressed with the stick held still, the old tuck often never reached the sim at all.
- Hop off with a double press: A starts a hippy jump as before, and A again while you're up in it puts you on the ground beside the board, at any speed, with nothing to hold (B twice on a keyboard; on a phone the A button says "off" while you're up). A again used to be the hippy varial, which is the core in a hippy jump, as it already was too. X does nothing while you ride (it was hop off, a tap slow and a hold fast); on foot it still brings your board to you, and so does E on a keyboard. On a phone the board button only shows on foot.
- One forward for the stick and the camera. Back up holding the stick back and nothing turns round, a car reversing (the camera eases back a little to show where you're going); let go of the stick while you're rolling backwards and the stick and the camera turn round together, "⇄" says so, and you ride on the way you're rolling. Stopped, nothing turns back by itself. Clicking the right stick (H on a keyboard) turns both round when you're stopped or slow, to set off the other way; on foot it still turns the camera. The camera used to turn round whenever you rolled backwards while the stick snapped back once you stopped, so the two kept disagreeing. The first few times you back up holding the stick, a hint says to let go. Braking hard to a stop and drifting back a touch doesn't turn you round.
- The seesaw's plank is yellow from end to end, its red ends clean: the yellow no longer shows through them at the edges.
- No sky shows through between the park's fence and the hills at their foot any more, from the ski lift's foot or anywhere round the park.
- The two annexes on the parking garage's east side are turned round, their doors on the street to the north (the docks and the gap behind them, to the south). Down the backs of the buildings in town, the drainpipes run between the windows instead of down over them.
- The tower's balconies are solid: stand on them, ride along them, come down onto one from the roof, and their rails stop you (you used to pass straight through, and so did the camera and a crashing body). There's none over the door any more, where the shop's sign stands.
- The gazebo is open between its posts (its low rail wasn't solid: you rode through it), and the posts are solid now.
- The fountain no longer glows at night: its water, foam and spray are lit as the stone round them is, by the sky and the lamps, as the basketball hoop's net is.
- The banner the plane tows is lit at night, so you can read it in the dark.

## v0.1.85 (2026-12-04)

- Photo mode on a controller: the left stick moves the camera, the right stick turns it round, LT and RT zoom, LB and RB take it down and up, the D-pad picks a slider and moves it, A takes the photo, B is done, Y hides the controls and X puts the camera back where it started.
- Grinding a ledge, a bench, a table's seat or a curb leaves a dark scuff along its edge, as on any park's ledges; it fades after a few minutes. (Not on the round rails.)
- A nose or tail dragged fast on the paving throws a thin pale dust of the bumper's plastic behind it (on dry ground). No sparks: the bumpers are plastic; the sparks are the grind plates'.
- Wet streets at night: each lamp shines in the wet paving, a long streak of its light down the ground toward you, as on any wet street; far lamps too. With Reflections on (High), what's lit is traced in the wet paving as well as in the puddles, drawn out down the street the same way.
- Lightning in heavy rain: every so often the sky lights up from inside the clouds, a flicker or two, the park lit for a moment and the hills black against it; the thunder comes after it, a second for every 340 m it was away, a crack then a long low roll when it's close, a far rumble when it isn't.
- Rainbows: when rain's coming or going with the sun out and low behind you, a rainbow stands in the sky opposite it (and a fainter second one outside it, its colours the other way round).
- At night a street lamp near you throws a short soft shadow of the rider and the board away from it, on the High and Ultra settings (with contact shadows on).
- Photo mode leaves a ghost's run out of the picture (it's see-through, so it looked like a washed-out rider); a Ghost in the picture switch puts it back.
- Photo mode has more sliders: Look (warm, cool, black and white, faded film, vivid), Frame (a pale matte round the picture, the date in its corner, and the game's name if you want it), Bokeh (the shape of the lights out of focus: round, six blades or a star) and Focus (on the point the camera turns round, or autofocus on whatever's in the middle of the picture). The photo's saved as you see it.
- Softer sun shadows, on in the High preset (a switch in the graphics settings): a shadow's edge is sharp where the thing that casts it meets the ground and softer the farther it falls from it, as the sun's a disc and not a point.
- The rider select on a controller or the arrow keys: up and down choose the rider as before, right goes over to the card's buttons (Ride as, Wardrobe, Back), left comes back to the list. There was no way to the Wardrobe from there without a mouse.
- Settings, Graphics: Show the frame rate puts the frames a second in the bottom corner, with the slowest frame of the last half second in milliseconds (orange when it took over two frames' time).

## v0.1.84 (2026-12-04)

- Photo mode, in the pause menu: the ride stops where it is and you get a camera of your own. Drag to turn round the rider (or the point you're looking at), the wheel or a pinch to come closer, WASD and Q/E to move it, a right drag to slide it; sliders for the lens, a focus blur (the rider in focus), the exposure and the time of day. Take photo saves a PNG at twice your screen's size (up to 3840 pixels wide, 2560 on a phone), its edges smoothed over 48 frames. H hides the controls, Esc or Done takes you back to the ride as you left it, the time of day too.
- Volumetric clouds and fog, on in the High preset (a switch in the graphics settings): the clouds have depth now, lit through by the sun, gold at dusk, by the moonlight at night, and they're where their shadows on the ground are; the sun, the moon and the stars go behind them. At night the lamps glow in the air round them, more in fog; with the sun ahead of you low in the haze, shafts of it come through the trees.
- Upscaling, in the graphics settings with TAA on (off in every preset): the park drawn at 75% or 60% of the screen's resolution and built back up to full by TAA from the frames before it, sharper than the Resolution setting's 75%, for a faster frame on a big screen.
- The bounce light (the light off the ground and the walls into the shade) follows the sun through the early morning and the evening too: it was worked out for 8 am, noon and 4 pm, and anything before 8 or after 4 had the light off the ground as it was at 8 or 4. Now it's worked out at sunrise and sunset too, so the shade warms as the sun goes down.
- An experiment in the graphics settings, off in every preset: Screen-space bounce. Light off what's on screen colours what's near it, as far as a few metres: a ledge's shaded side lit by the sunny paving in front of it, the lamps' pools onto what stands in them. It can only see what's on screen and in front, so it comes and goes at the edges.

## v0.1.83 (2026-12-04)

- Your feet press the ends of the board down, as hard as you squeeze, while your weight stays where the stick has it. The front foot, RT on the Stick controller layout: squeeze a little and Refloat drives you on, even leant back, harder the further you squeeze (up to about two thirds of what a full lean of the stick does); squeeze the last third and the nose goes down and drags, at any speed and on any board, a steady slowing, the harder you squeeze the harder; keep your balance back with the stick to ride the balance meter (left alone, it tips you over the nose). Let go and the nose comes back up and you ride on. A nose press used to throw your whole body out over the nose, 20 to 28 degrees forward whatever the stick said, and on a Stock board drag-race off until the nose hit. RB, T on a keyboard and the nose button on a phone press it all the way; so does a double tap of the left stick forward, which keeps it there until you pull the stick all the way back.
- The back foot the same, LT: a little brakes, smoothly, down to a stop without rolling back; the last third, at speed, drives the tail to the ground and Refloat brakes flat out, the hardest stop there is (20 km/h to a stop in about a second) with the tail scraping; keep your balance forward with the stick to ride the balance meter (up to 20 km/h or so it no longer throws you off the back if you leave the stick alone). At walking pace it's still the kick that lifts the nose up onto a curb. A tail press used to throw your hips out back over the tail, nearly 40 degrees. LB, F and the tail button press it all the way; a double tap of the left stick back now keeps the tail down until you push the stick all the way forward (you used to hold it back, leaning you back over the tail).
- The rider is drawn leaning as far as they really are: the figure's hips went half as far again over the front or back foot, and the chest further, than the body the sim balances, so an ordinary lean looked extreme.
- With the stick held forward, the rider eases off as the board's pushback builds near its top speed, as riders do, and the speed levels off (about 55 km/h on the flat, Stock) instead of climbing on into a nosedive. You can still lean harder into it, up a hill say.
- Holding the tail down through a tail drag right to a stop no longer bucks the board or sets it rolling off backwards: it stays stopped while you hold it.

## v0.1.82 (2026-12-04)

- The parking garage is taller, built for people: its levels are 3 m apart now, 2.7 m clear under each deck (it was under 2 m, and a rider's head went up into the deck), and its roof is 6 m up; the ramps between the levels are steeper with it. Off the roof's east gap the step-downs go a storey higher too, a two-storey annex, a one-storey one and the loading dock, four 1.5 m drops to the ground; the gap's south end drops 4.5 m onto a new low dock, the same big drop as before, and off its end; a piece of the parapet stands between the two, in front of the annex's door. The pillar beside the top ramp holds the roof's edge up now, where there was a gap over it, and the walls along the ramps' openings stand on the decks' edge.
- Buildings in town: a building against a taller one no longer cuts into the taller one's windows; the wall behind it is plain, and its graffiti stays off that stretch too. The ladders up the corner shop, the tower and the west building run up a plain strip of wall now, not across a column of windows. The roofs end flush with the walls, so a foot or a wheel at the edge no longer stands out on an overhang over thin air, and a low roof's lip no longer sticks into the wall of the building beside it.
- Slow motion and the rewind share one button: tap LB (the Stick controller layout) or M on a keyboard and slow motion stays on, half speed, until you tap it again (½× shows at the top while it's on); hold it and the ride goes back as before, and when you let go slow motion is as it was, so you can try the trick again at half speed. RB and Y are free. The daily challenge, a demo or an instant replay switch slow motion off. On a phone, ⏪ and ½× are as they were, and ½× lights up however slow motion was switched on. M no longer starts the feature demo while you ride (M on the main menu still does).

## v0.1.81 (2026-12-04)

- The main menu fits on a phone in Firefox, which makes the whole page bigger by the phone's font size and keeps clear of the phone's own bars, so there was less room and Play, the Daily challenge and the Garage were hidden below the music. When there isn't room for the whole list, the Patreon banner, the music and the cards along the foot get smaller a step at a time, then the list's rows close up, so it shows from Play to the end. Held sideways, the music no longer runs over the feature demo's card. If the list still has to scroll, it starts at Play, fades at whichever end there's more past, and says More at its foot (a tap scrolls it on).
- Nothing in the park floats off sloping ground any more: the ramps, the blocks, the stair set's steps, the planters, the shed, the sandbox, the kiosk and the slide reach down into the ground where it falls away under them (their tops are where they were). Up on the mountain, the ski lift's huts stand on stone footings on the slope instead of in the air on its downhill side, and the lift's posts and towers and the ski run's floodlight masts reach the snow.
- The buildings' windows no longer flicker or streak when you look at them from far off, and their mullions stay whole; nor does the Float Shop's door glass or its OPEN sign.
- Graffiti on the buildings stays off the windows: it goes between them, beside the door (never over it, nor the shop's canopy) or low under the sills.
- The snowboarders' tracks fade out behind them once they're down, rather than vanishing the moment they sit on the chair.
- Snow settles on what grows, not only on the ground: as it lies, the trees and the bushes take caps of snow on their tops (the pines along their tiers, green still showing underneath), the planters' plants and the flowers in the beds go white on top, the long grass turns white at the tips and bows under it before deeper snow buries it and the wildflowers, and the forest on the hills goes white with it. It melts off them as it melts off the ground, and none settles under the parking garage's decks.

## v0.1.80 (2026-12-04)

- The park's benches are all the same bench now, by the fountain, at the basketball court, out on the lawns and in the Training Lot: wooden slats on cast-iron frames, a steel edge along the front of the seat. You can grind that edge: ride alongside a bench and grind pop onto it, as onto a ledge. A bench is short (1.8 m), so pop a little before you reach it; pressing a moment too early waits for it rather than hopping you off beside it. The Training Lot's bench faces the lot now, its back to the wall.
- The fountain's rim is lower, 40 cm (a ledge's height), the water inside it lower with it, and you can grind the rim round in a circle: ride past it, grind pop onto it, and the board turns with the rim as you slide round.
- The picnic tables are all the same table now, in the park and the Training Lot: timber, the benches' wood, a steel edge along each seat and along the top. Their seats are solid now (you used to ride straight through them), and you can grind them: ride alongside a table and grind pop onto a seat's outer edge, as onto a bench. From a seat you can pop up onto the top's edge and grind that too. The tables on the lawns stand level now, wherever the grass under them slopes. Grind popping onto a block's edge from a little before its start no longer comes down short of it.

## v0.1.79 (2026-12-04)

- Footprints in the snow: walk or run on foot where snow's lying and each step leaves a shoe print, left and right, the size of your shoes and turned the way they point. While it's snowing they fill in, gone after a minute or so of steady snow, and the board's tracks in the snow now do the same; once it stops, both stay until the snow melts. On the cleared paths you leave faint wet prints in the slush instead, and none under the parking garage's decks.
- Lights at night: the plane flies with its navigation lights on, red and green at the wingtips, white strobes and a red beacon flashing on its fin. The villas round the park have lit windows and a lamp by the door. The ski run is floodlit, pools of light down the piste between the masts, with lights on the lift's towers and in the station hut's window. The basketball court has a floodlight over it from the hoop's pole.
- The lamps round the plaza light up at night like the others.
- The basketball hoop's net no longer glows white at night: it's lit like everything else, and bright only under the court's floodlight.
- The board's shadow and yours blend together: no more grey patches round the board and your shoes on sunlit paving, just a soft shadow under the board that runs into yours.
- Rewind and replays: no more spikes and smears round your shoes as the ride plays back.
- Changing weather: the first change now comes within a couple of minutes of starting, to some other weather; it used to stay clear for up to eight minutes, which looked as if it wasn't changing at all.

## v0.1.78 (2026-12-03)

- Reflections in the puddles (Settings › Graphics, on High, with temporal anti-aliasing): the puddles mirror the park round them, not only the sky. The trees and the buildings across the park show in them upside down, and at night so do the lit windows. Where nothing's there to mirror, they show the sky as before. The wet paving in the rain is too rough to mirror and keeps its sheen as it was.
- Bounce light in the Training Lot too, and on you and your board (Settings › Graphics, on Medium and High): the lot's sunlit paving and wall bounce light into its shade, and the foot of its wall is no longer lit blue by a sky it can't see. You and your board take the same light as the park: no longer glowing in the dark of the parking garage, lit warm by its lamps there, and from below by the sunlit ground out in the open. The paving round the fountain no longer glows faintly.
- Auto-exposure: the open park looks as it did in any weather now (fog and snow were a little darkened by day), and it no longer stays a shade darker after you ride out of the garage. The garage brightens less on a dull or rainy day, when there's less to adjust from, and at night the lit garage is a little darker so it doesn't glare, as the lamps' pools are.
- Physical sky (still off unless you switch it on): now the usual sky's colours, at every hour and in every weather, with the way sunlight scattering in the air changes them round the sky: brighter and warmer toward the sun, deeper on the far side, and the haze over the far hills the same, so with the sun low the hills opposite it catch a warm haze. No longer greyer than the usual sky, nor brown at sunset, and the park is as brightly lit as with it.

## v0.1.77 (2026-12-03)

- Cinematic replays (Settings › Graphics, on High): the clips you save look as if a film camera shot them. Depth of field keeps you and the board sharp while the park behind and the paving close up go soft, and motion blur streaks the ground and the park past you at speed. Riding looks the same as before; this is only in the saved clips.
- Skin and hair (Settings › Graphics, on Medium and High): the riders' skin is a little softer and warmer where it turns into shadow, as light gets under it, and their hair has a sheen running along the strands where the sun catches it.
- Auto-exposure (Settings › Graphics, on Medium and High): your eyes adjust. Ride into the parking garage and its dark storeys brighten a moment later, then dazzle a little as you come back out into the sun. At night the pools of light under the lamps are a little darker so they don't glare. Out in the open, by day or night, the park looks as it did.
- Physical sky (Settings › Graphics, off unless you switch it on): the sky's colours worked out from how sunlight scatters in the air, deep blue overhead and paler toward the horizon, and the haze over the far hills the colour of the sky behind them rather than one flat colour. It doesn't change clouds, rain, fog, the moon or the aurora. It looks noticeably different from the usual sky (greyer, and less pink at sunset), so it stays something to try for now.
- Bounce light in the park (Settings › Graphics, on Medium and High): the light baked round the whole park, so sunlight bounces off the paving and the walls into the shade, warm off the bricks and green off the lawns, and the sky's light stays out of where it can't reach: the parking garage's storeys are dark inside (each its own), the bowl's shaded side and the corners under the ramps are no longer lit blue by a sky they can't see. It follows the sun round the day.
- Contact shadows (Settings › Graphics, on High): a fine shadow traced where the wheel, your shoes, the board or a bench touch the ground, as strong as the sun is (none at night or under the garage's decks).
- Temporal anti-aliasing (Settings › Graphics, on Medium and High, in place of the old 4× multisampling): edges, the slab joints far off, the grain and the grass no longer crawl and shimmer as you move. The rider and the board stay sharp while riding, nothing leaves a ghost behind it. No slower: the post-processing no longer resolves multisampling at every step.
- Surface maps (Settings › Graphics, on Medium and High): the paving's grain, the concrete's slab joints and the pavers' bevelled edges catch a low sun and the lamps at night, each brick its own shade and a little out of true. Wet, the pores and joints fill first. On High the pavers' joints have depth as you look along them. No slower than the old relief.

## v0.1.76 (2026-12-03)

- On a phone: ⏪ at the top right, held, rewinds; ½× beside it turns slow motion on and off.
- The snowboarders' tracks on the mountain are a board's width again, not up to 18 m wide.

## v0.1.75 (2026-12-03)

- The board's front footpad no longer glows green or amber as its sensors are pressed: the pads panel, bottom left, shows that.
- Rewind: hold LB in the Stick controller layout (M on a keyboard) and the ride plays backwards, up to 15 s, speeding up the longer it's held, with slow motion's look and the sound and music played backwards. Let go and the ride carries on from that moment exactly: the physics and Refloat are put back as they were (the sim keeps a snapshot of itself every quarter second), with the combo, the score, the replay's log, a ghost being recorded and the ground's marks back to then too, and the music picking up from where it was. Through a crash it goes back to before it. Everything else goes back with it: the playground's balls, swings and seesaw, the birds, squirrels and pigeons, the skiers and the lift, the yeti, the plane, the sky (sun, moon, aurora), the rain and snow, the fountain and the flags, the dirt, dust, spray, sparks and leaves, the gold bolts, the board's lights, the HUD (speed, duty, the balance meter, the landing cue, the sticks) and the minimap. Challenges ticked off, gold bolts and secrets found and the money they paid after that moment are taken back (so a combo banked again doesn't pay twice); unlocks stay. Not in the daily challenge or the demos; needs the sim running in the browser (the published site; ?wasm on the dev server).
- Slow motion slows the whole world down now, not just the ride: the birds, the playground, the skiers, the weather, the particles.

## v0.1.74 (2026-12-03)

- Trim an instant replay: ✂ Trim under the finished clip, drag the two handles (or ← → and Tab; a controller's d-pad and X), and it's recorded again from the first to the second. Ended early (the clip button again while it records, or ■ End here), Trim can still take it past where it stopped.
- Controller: View / Select saves an instant replay (held a second it still switches DIRECT / ASSIST); D-pad ↑ takes you back to your marker, held it sets one; D-pad ↓ is the next camera. The ride mode has no button now: you start in Trick, and Settings › Ride mode remembers what you pick. LB in the Stick layout is kept for the rewind.

## v0.1.73 (2026-12-03)

- Slow motion looks and sounds slow: the screen's edges darken, cool and smudge, what moves leaves fading ghosts of itself behind, the game's sounds go muffled and lower, the music slows and drops in pitch, and a whoosh marks going in and out.
- Replays keep your slow motion: where you held it, the instant replay and the saved clip play slow too, with the same look and sound. A clip that ends on a bail slows down for the crash.
- Replays no longer show the ride's skid, slush and grind marks before the board gets there: the marks go down again as the replay rides over them.

## v0.1.72 (2026-12-03)

- Stick controller layout: Y is the foot plant again (as in the other layouts), LB saves an instant replay, and holding RB is slow motion at half speed while held (not in the daily challenge; Y on a keyboard). The Debug tab's slow motion still works; the slower of the two wins.
- The tutorial's last lesson points to Progress in the pause menu (the side panel's gone) and Settings › Controls, and names the clip and slow-motion buttons.

## v0.1.71 (2026-12-03)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.70 (2026-12-03)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.69 (2026-12-03)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.68 (2026-12-03)

- Coming back is quicker: the rider models, music, the sim and the game's code are kept on your device after the first visit, and a new version downloads only what changed (never an old version: the page always checks for the newest).
- Standing still on foot, the rider's idle moves play on the website too (their file was left where the game didn't look for it).

## v0.1.67 (2026-12-02)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.66 (2026-12-02)

- How the game runs, for making it run better: once a visit, a sample of the frame rate while riding, with the graphics chip, the preset and the screen in rough bands (the drop-off count, off where the browser asks not to be tracked).

## v0.1.65 (2026-12-02)

- On foot, the rider's fingers no longer go into their hips and thighs, standing or running: the hands hang and swing just clear of the body.

## v0.1.64 (2026-12-02)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.63 (2026-12-02)

- The drop-off count is on: how far visits get through the first minutes, as bare daily tallies (no IDs, no cookies, nothing where the browser asks not to be tracked).

## v0.1.62 (2026-12-02)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.61 (2026-12-02)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.60 (2026-12-02)

- First minute: a phone held upright starts on the Chase camera (the close Low one showed the rider and no board); sideways and on a computer it's Low as before, and a camera you pick stays.
- Loads faster on a slow connection: a new visitor's browser fetches the title's theme once the title's up (or at the first tap), not alongside the game itself.
- New to the board? is asked again if the first visit was reloaded or left before the title; the tutorial's offer says what the basics are.
- On a phone, the "turn sideways" note and the music player keep off the lesson's panel.
- The drop-off count (how far visits get through the first minutes), built and off: funnel-worker/ README.md.

## v0.1.59 (2026-12-02)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.58 (2026-12-02)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.57 (2026-12-02)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.56 (2026-12-02)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.55 (2026-12-02)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.54 (2026-12-02)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.53 (2026-12-02)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.52 (2026-12-02)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.51 (2026-12-02)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.50 (2026-12-02)

- Getting up after a crash, the rider unfolds smoothly instead of bending through themselves half way.
- No more squashed or stretched torso riding: a hand down to the ground in a carve, a hard lean, a push off a wall, a hand onto a low wall, and the idle stretches all keep the body its own length.
- On foot, the rider bends right down to reach a knee-high rail ahead.

## v0.1.49 (2026-12-02)

- Standing by a rail, the rider no longer squashes reaching for it: they bend at the hips as far as it takes, don't reach for a rail behind them, and leave one that's out of reach.

## v0.1.48 (2026-12-01)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.47 (2026-12-01)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.46 (2026-12-01)

- Riders on phones: the skin under the clothes is taken out, so it no longer comes through the jeans at the backs of the knees and thighs when running.

## v0.1.45 (2026-12-01)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.44 (2026-12-01)

- Install app: ReWheel can be added to a phone's home screen or a computer as an app, opening in a window of its own (the main menu's Install app; on iPhone and iPad, Share then Add to Home Screen). Updates still arrive as they're published.

## v0.1.43 (2026-12-01)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.42 (2026-12-01)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.41 (2026-12-01)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.40 (2026-12-01)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.39 (2026-12-01)

- Blaize wears the same moustache as Mike (the short one was too thick), and Syler's brows are
  fuller and natural (they were a thin line, hardly there).

## v0.1.38 (2026-12-01)

- More natural hands: the fingers rest curled a little more toward the little finger, the thumb
  in, and open up as the arms go out; each drifts a little, never quite still.
- Stopped on the board, riders sway gently toe to heel, look round now and then, and glance
  down at the board.

## v0.1.37 (2026-12-01)

- Blaize has a short moustache to go with his beard.

## v0.1.36 (2026-12-01)

- No more neck roll standing still (the figure's neck can't bend, so it looked stiff): the two
  stretches stay.

## v0.1.35 (2026-12-01)

- Standing still a while, a rider now and then stretches or rolls their neck: motion capture from
  CMU's library, played on the rider's own figure, eased in and out (gone as soon as you move).
- Mike's moustache keeps its shape when he smiles (it bunched up into a flat block).

## v0.1.34 (2026-12-01)

- The crew smile and blink: each rider's face has a smile and a blink built in (MakeHuman's
  expression units), and the game holds a smile and blinks every few seconds.

## v0.1.33 (2026-12-01)

- A shirt and trousers from two different outfits no longer clip at the waist: riding, bent over,
  the trousers' waistband came out through the back of the shirt (Sean's tee and chinos). The
  trousers under the shirt are left out, as the skin under clothes is.
- Long hair lies over the top and moves with it: it went into a jacket's back (the thickest top)
  and into others when bent over or turning the head.
- The jacket's shirt under it is a shade darker than the jacket, not near black: through the open
  front, its dark collar looked like something coming through the jacket.

## v0.1.32 (2026-12-01)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.31 (2026-12-01)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.30 (2026-12-01)

- No changelog notes for this build (its commits are in its release notes).

## v0.1.29 (2026-12-01)

- The minimap sits beside the rider's head, not on it (on phones held upright, at the side under
  the buttons).
- The injury report in two, either side of the rider: the skeleton on the left, what broke and
  the score on the right; on phones, both small and out of the way.

## v0.1.28 (2026-12-01)

- In-game music: Helicity's "ReWheel In Game" plays while you ride (the theme stays on the
  menus). The music's volume starts at 35%.

## v0.1.27 (2026-12-01)

- The version is v0.1.<build>: each deploy's build number is its last part (sim/VERSION, 0.1).
- The raglan is gone (its two-colour sleeves didn't look right); a saved raglan is a tee.
- Beads on every rider in every top: strung over each top's collar, moving with the shoulders.
- Leggings and trousers no longer show the socks through them at the ankle.
- Sean's long hair hangs naturally, cut to length, with no gap behind the neck.

## v1.0.0.26 (2026-12-01)

- A shorter main menu: Play (ride, change level, multiplayer soon), Garage (rider, board, Float
  Shop, and the level editor), Settings and Credits. Progress is in the pause menu, for the level
  you're riding; the Wardrobe is on each rider's card in Garage ▸ Rider.

## v1.0.0.25 (2026-11-30)

- One version number: v1.0.0.<build> (sim/VERSION, 1.0.0, with each deploy's build number as its
  fourth part), in the game, the changelog and the releases, in place of "0.1.0-beta.2 · build <n>".
- The crew's faces remade from their photos (Syler, Mike, Blaize, Sean); fuller beards (WDG's
  scruffy beard, CC0), Mike's moustache and glasses, Blaize's receding hairline.
- A cap no longer clips through the back of the head: each haircut is fitted under each hat.
- The raglan has its own sleeves, in a colour of their own (the Wardrobe's Sleeve colour).
- Shorts: no more leg coming through them, tight or with the knee bent.

## Build 24 (2026-11-30)

- No changelog notes for this build (its commits are in its release notes).

## Build 23 (2026-11-30)

- No changelog notes for this build (its commits are in its release notes).

## Build 22 (2026-11-30)

- No changelog notes for this build (its commits are in its release notes).

## Build 21 (2026-11-30)

- No changelog notes for this build (its commits are in its release notes).

## Build 20 (2026-11-30)

- No changelog notes for this build (its commits are in its release notes).

## Build 19 (2026-11-30)

- No changelog notes for this build (its commits are in its release notes).

## Build 18 (2026-11-30)

- No changelog notes for this build (its commits are in its release notes).

## Build 17 (2026-11-30)

- No changelog notes for this build (its commits are in its release notes).

## Build 16 (2026-11-29)

- No changelog notes for this build (its commits are in its release notes).

## Build 15 (2026-11-29)

- No changelog notes for this build (its commits are in its release notes).

## Build 14 (2026-11-29)

- No changelog notes for this build (its commits are in its release notes).

## Build 13 (2026-11-29)

- No changelog notes for this build (its commits are in its release notes).

## Build 12 (2026-11-29)

- No changelog notes for this build (its commits are in its release notes).

## Build 11 (2026-11-28)

- **The log-in says where you stand** (`patreon-worker/worker.js`, `app.js`): a free member of the
  campaign comes back `#patreon=free` (a paid tier opens supporter mode, and from what), a
  declined payment `declined`, a lapsed pledge `former`; only someone who isn't a member is
  `none`. The supporters' cards (the banner, the Patreon note, the locked cards) say "from $2 a
  month" (`patron.js` `fromPrice`, the Rider tier's amount), list what supporters get now, and
  Support on Patreon opens the page's tiers (`patreon_config.js` `page`).

## Build 10 (2026-11-28)

- **Tier amounts match the Patreon page** (`patreon_config.js` `tiers`, `patreon-worker/wrangler.toml`):
  Gold $2 is Rider, Platinum $10 is Crew (named in the Credits), Founder $50 (no tier there yet).

## Build 9 (2026-11-28)

- **The Credits' supporters, from Patreon** (`patreon-worker/worker.js` `/supporters`,
  `sim/tools/fetch_supporters.mjs`, `.github/workflows/deploy.yml`). The log-in server reads the
  campaign's members with the creator's token (renewed from its refresh token, kept in a KV store,
  `SUPPORTERS`; the list worked out at most once an hour) and gives the active ones pledging at
  least the Crew amount, by name and tier (`TIER_CREW_CENTS`, `TIER_FOUNDER_CENTS`). Each deploy
  fetches it into `web/supporters_live.js` (not committed); if it can't, the build goes on with
  the list as it was. `web/supporters.js` keeps what's by hand: names to add, `HIDDEN`, `SHOW_AS`
  (`supportersNow` merges them). Setup: `patreon-worker/README.md` step 10. `patreon_check.mjs`
  checks the server's side (renewal, pages, who's named, the cache), the build's, and the merge.

## Build 8 (2026-11-28)

- **The main menu's Feature demo card** (`frontend.js` `_mainExtras`, `index.html` `.fr-democard`):
  a play button that glows, over the news card at the bottom right (`#fr-side` stacks them); M,
  or View on a controller. **Levels & modes** loses Ghosts (the pause menu has them), the Feature
  demo and the Tutorial: choosing the Training Lot in the level select starts the tutorial
  (`_pickLevel`), and the pause menu's End the tutorial leaves you riding there.
- **A lifted heel pivots on the ball of the foot** (`world3d.js` `poseRider` `opt.heel`): the
  front shoe pitches about the board's length so its ball stays on the sensor pad's toe side
  (still pressed) as the ankle comes up 5 cm, instead of the whole foot hovering 7 cm up.
- **No rumble while paused or in a menu** (`input.js` `_rumble`: `quiet`, set by `app.js` each
  frame). What's playing stops at once (`reset()`; a phone's `navigator.vibrate(0)`).
  `controls_check.mjs` checks it.
- **Supporter tiers** (`patron.js` `tierOf`, `patreon_config.js` `tiers`): the log-in server
  puts the pledge in the pass (`cents`); the tier is by amount (Rider 300, Crew 800, Founder 2000
  cents, to set to the Patreon tiers' prices); a pass the owner made is Founder, an older pass
  without the pledge Rider. A need can ask for a tier (`{ kind: "patron", tier }`; an item's
  `patron: "crew"`); nothing asks above Rider yet. Settings › Account names the tier.
  `web/supporters.js`: Founder and Crew names, kept by hand, in Credits › Game.
  `patreon_check.mjs`, `unlocks_check.mjs` check it.

## Build 7 (2026-11-28)

- **The tutorial moves to the Lot, now the Training Lot** (`levels.js`). Its start is the Lot's
  open line at y -6.5, facing east (55 m to the wall); the later lessons' spots are the Lot's
  middle, its curb island, its flat bar, its drop and its new tower. Done, it points you at the
  Park. `levels_check.mjs` checks the tutorial's level, its open ground and every lesson spot.
- **The Training Lot's tower** (`lot.c`): a platform 4.5 m up (x 0..8, y 14..18), a 20 m ramp up
  its east side (`ramp_x1`: `lot_terrain` reads ramps along x now), the drop off its west end
  onto open ground. The 75 cm drop moved 4 m south (8 m of run-out before the tower), the cars to
  the south-east, the planters east of the long rail; the bolts on them followed, and the level
  editor's copy of the lot (`editor.js`, without the tower: taller than it builds).
  `trick_tests.py`: up the ramp and off the end, perfect crouched in the green, a bail hands off.
- **No more standing tall by hand** (`physics.c` `knee_target`, `input.js`). Coming down from a
  drop too big for the stance's bend (`phys_land_need` 1), the rider straightens up by
  themselves; the landing is the crouch's timing alone. `I` and the right stick held up do
  nothing now (the controls table, `tricks.md`), the landing cue's STAND TALL is gone, and the
  touch screen can land the 4.5 m drops. The tutorial's big-drop lesson is the tower's.
  `trick_tests.py`'s garage-roof case and `controls_check.mjs` follow.

## Build 6 (2026-11-28)

- No changelog notes for this build (its commits are in its release notes).

## Build 5 (2026-11-28)

- **The crew's own things open with them** (`unlocks.js`: new needs `rider` and `any`). Holo,
  Cobalt and Rasta (Mike's, Blaize's, Sean's boards) open with their rider; Sean's beads
  (`outfits.js` ITEMS) with Sean; the open-face helmet with Blaize or ten challenges. A lock says
  whose and how far along that is. A board look kept on one of them goes back to Rider's own
  until it opens, as any locked design does.
- **More for supporters**: the Rose gold (gold-leaf finish) and Ice (chrome) designs, and a
  Supporter tee (black, the game's print in gold) and Supporter cap (a gold patch), flagged in the
  look (`suptee`, `supcap`) so the wardrobe knows them from a tee or cap of your own. The
  wardrobe's locks read `needsOf`, so a supporters' item is locked as a supporters' rider is.
- **Checks**: `unlocks_check.mjs` (what each rider opens, the helmet's either-or, a crew lock's
  progress, the supporters' things), `outfits_check.mjs` (the tee and cap on and off).

## Build 4 (2026-11-28)

- No changelog notes for this build (its commits are in its release notes).

## Build 3 (2026-11-28)

- **Six more tutorial lessons** (`tutorial.js`): after the basics, a hard stop on the balance meter
  (a tail scrape that comes and goes), slides and wash-outs (a slide ridden out, or a wash-out
  saved), a curb grind, a rail slide (balanced to the end), a drop (a great or perfect landing:
  the crouch in the landing cue's green) and the garage roof's big drop (standing tall off the
  4.5 m gap; on the touch screen, which can't stand tall, the step-downs). Each is detected from
  the frames (the trick names, `land` and `scrape` events, `sliding`), and done only once you've
  ridden away from it. Each is practised at a spot of the level's (`levels.js` `lessons`): the
  page sets you down there as it starts and puts your marker there, so going back is another go.
  The texts name the controls for the keyboard, a controller in the stick layout or the classic
  one, and the touch screen.
- **The basics still open Mike** (`unlocks.js`): the "lessons" need counts the first twelve
  (`tutorial.js` `BASICS`), so a save with those done keeps what it had.
- **A first visit asks about the tutorial** (`frontend.js` "ask", `app.js`): with nothing of the
  page's saved in the browser yet, "press any key" leads to "New to the board?": take the tutorial,
  or not now (the main menu). Either answer's kept (`float-sim.tutorial-asked`); the tutorial's in
  Levels & modes as before.
- **Checks**: `tutorial_check.mjs` plays the student through all eighteen lessons on the real sim
  (and a stiff-legged drop that mustn't count), and checks each device's control names;
  `levels_check.mjs` sets the board down at every lesson spot (the garage roof on its roof);
  `unlocks_check.mjs` checks the basics open Mike and an old save keeps him.

## Build 2 (2026-11-28)

- **The stick layout is the default controller layout** (`input.js`). A new player (nothing saved
  under `float-sim.triggers`) gets it; Classic and Lean are still in Settings, and one already chosen
  is kept. `controls_check.mjs` checks the default, then sets Classic for its trigger checks.
- **A broken sim state is put right** (`sim_api.c` `recover_if_broken`). A value gone NaN or
  infinite (the physics, the motor, Refloat's filters) made every frame invalid JSON ("nan"): the
  page dropped them all and the game looked frozen (the board in the air, the HUD stuck, home not
  answering) until the level was changed. After every step the state's checked; broken, the sim
  starts again on the same level with the same options, and says so on stderr. The page logs an
  unreadable frame (with the value) instead of dropping it silently, and the sim worker's loop goes
  on if a step throws. `tools/sign_crash_check.mjs`: crashes into the park's signs from every side
  and on foot, every frame JSON; and the backstop put to the test with the board placed nowhere.

## Build 1 (2026-11-28)

- **Every deploy is a numbered build** (`.github/workflows/deploy.yml`, `tools/cut_build.py`). A
  push to main is built as the next build (tags `build-<n>`): what's under Unreleased here becomes
  that build's section, "Build <n> (<date>)", committed to main as "Build <n>"; the site's version
  says "· build <n>" (Settings, the title screen); and a GitHub release "Build <n>" has its notes
  and its commits. Deploys run one at a time, in order. After one, main has the Build commit: pull
  before pushing again.
- **The copyright on the loading screen and the menus, and a disclaimer in Settings › About**:
  Rewheel is independent, not affiliated with or endorsed by Future Motion, Inc.; the names of
  their boards are their trademarks.
- **Footpad sides aren't grip tape** (`world3d.js` `padSkin`). The model pads (concave, wide,
  textured; front and rear) took as tape every face within 3 mm of the pad's top, so the top strip
  of each side wall came out grip coloured and turned to face up. A steep face is tape now only
  with the top at its height on both sides of it (a moulded bump, a hole's edge); on the outline
  it's foam. Steep faces taken as tape at the pads' outer edges: 58-106 cm2 a pad before, 0-0.5
  after.
- **The name: Rewheel: Float Simulator.** The title screen's wordmark is REWHEEL with FLOAT
  SIMULATOR under it (sized for the longer word), and the page's title, Settings, the credits, the
  Patreon prompts, the music's album name, the local server, the VESC Tool bridge's device name
  and the Patreon worker's text follow. "Float Simulator" stays as the subtitle, for search.
- **The site's code is bundled and minified, and runs only at rewheel.app.** `package_web.sh`
  bundles the page (esbuild 0.24.2: `app.js` and the sim worker's `sim_worker.js`, from a copy of
  `web/` with the site's `fw_url.js`) with a copyright banner; none of `web/*.js` as written is
  published (1.39 MB of source, 0.73 MB shipped). The page (`web/site.js`, imported first) and
  `sim.wasm` (`web_init`, the address kept scrambled) both start only at rewheel.app and locally
  (localhost, 127.0.0.1, the local network): a copy anywhere else says where the game is.
  `tools/wasm_check.mjs` checks both. The notice is in Settings, the credits, the bundle, `sim.wasm`
  and `LICENSE.txt`: (c) 2026 Syler Clayton, all rights reserved.
- **The firmware loads from its own site** (`web/fw_url.js`). rewheel.app no longer carries
  `refloat.wasm` or its source archive: refloat-sim publishes every commit's browser build, with
  that commit's complete source, at https://sylerclayton.com/refloat-sim/b/<commit>/, and the page
  loads the version `sim/firmware` is pinned to. `package_web.sh` checks it's published and
  byte-identical to the build it tested before it writes the site. Locally nothing changes.
- **Half fenders are gone from the Float Shop.** Their model is GPL 3.0, which a part of a game
  that isn't open source can't be; they're paid back what they cost ($45: `boards.js RETIRED`),
  and a board that had them is stock there. The shop check now only takes CC0 and CC BY models.
- **The firmware in a folder and a repository of its own** (`sim/firmware/`: refloat-sim, GPL v3;
  the game is closed source from here on). Refloat is a submodule in it (lukash/refloat at
  `v1.3.1`, identical to the vesc_pkg copy it was built from), and the six bldc files it compiles
  are in `third_party/bldc/`: no more `repos/` or `fetch_deps.sh` for the site's build. Everything on the firmware's side of the boundary moved there: the
  VESC_IF shims, the scheduler, the IMU path, `port/`, the shims, the config generator, and the
  motor model (it ports bldc's limits, field weakening and filters, so it's the firmware's: the
  VESC drives the motor). Its state is in the register block, which the game reads; the motor
  steps through its own export in the browser. `fw.h` is the whole interface (no Refloat or VESC
  header in it), MIT as well as GPL, and the game compiles against it alone. The site's source
  archive is the firmware's. Frames and speed unchanged (the tours' digests match).
- **The firmware in a WebAssembly module of its own** (`fw.h`). The browser build is now two
  modules: `refloat.wasm` (Refloat, unmodified, and the virtual VESC it runs on: the `VESC_IF`
  shims, the thread scheduler, bldc's AHRS, `port/`) and `sim.wasm` (the game). They talk only
  through `fw.h`, the way a VESC and the rest of a board do: sensor readings in, motor commands
  and status out, with the register block (`sim.h`, up to `FW_REGS_END`) copied across with every
  call. The native build goes through the same calls. Nothing behaves differently: the native
  scenarios' output and both tours' frame digests are identical to before. The game no longer
  needs Asyncify, only refloat.wasm does. The IMU is split the same way: the sensor chip
  (`fake_imu.c`) on the game's side, bldc's `imu_read_callback` and AHRS (`fw_imu.c`) on the
  firmware's.
- **Big landings** (`physics.c` `step_legs`). Taking a landing on purpose (the crouch held as it
  touches down), the legs give what it takes to stop the body within ~80% of the bend that's left,
  up to `leg_fmax_absorb` (10.5x body weight: eccentric, a drop's landing), falling to 60% deep in
  the bend (pushing: 40%); `leg_stroke_active` 0.60 m. The garage roof (9.4 m/s): from the stance
  it bails whatever the timing; standing tall (8 cm more bend) and the crouch started 0.02-0.06 s
  before touchdown, perfect; 0.2 s early, a bail. Ratings are now the crouch's timing
  (`land_lead`: perfect within `land_rate_perfect` 0.07 s, great 0.13, else good), not the bend
  used; whether it holds is the physics. `land_need` in the frame (`phys_land_need`: the leg model
  run for the coming impact, calibrated to the roof): 0 the stance holds it, 1 only standing tall
  (the roof), 2 too big. The cue shows STAND TALL / TOO BIG from it. Tests: the roof cases; the
  1.2 m drop crouched from the top now lands (rated good).
- **The server survives a rebuild** (`tools/server.py` `_load_private`). Rebuilding
  `build/libsim.so` while the server ran killed it (exit 139), even with the link renamed into
  place: on WSL's `/mnt/c` the old file's pages aren't kept. The page then sat on its last frame
  (a crash's ragdoll, "Press A to jump on", nothing answering, not even the places). The server
  now loads a private copy from the system's temp folder, unlinked once loaded. And the page
  says so when the sim stops answering (`hud_messages.js` "lost": "The sim stopped", after a
  second without a frame) instead of looking stuck.
- **Stretched legs after a crash** (`world3d.js` `_startRagdoll`). The riding and running poses
  put the knee where the 0.47 m thigh reaches, then draw the shin straight to the ankle however
  far that is; thrown with the feet still on the deck (a ledge at 12 km/h: shins 0.84 and
  0.98 m), and the ragdoll kept its bones at the lengths they started at. The shin and the
  forearm are now cut to the thigh's and upper arm's length as it starts (the foot or hand drawn
  in along it, its speed kept), and the bones' lengths are taken from those points.
- **The crash ragdoll's legs** (`world3d.js` `_ragBones`). Only the joints met blocks and bars,
  so a bone could lie straight through one (pushed up against a curb and ollied until the crash:
  knees on this side, feet past the ledge, the shins through it). Each bone is now looked at
  along its length (legs and spine at a quarter, half and three quarters; arms at half) against
  the blocks (out the way it's least far in, up over the top included) and the bars, the push
  shared by its ends, half each solver pass. Laid across the 40 cm ledge: six points 18.5 cm
  inside it before, none after (the feet rest on its top). And a point still inside the loose
  board 0.25 s into the crash (a foot left on the deck) is eased out of it, 30% a pass, its speed
  its own: before, it stayed in the board for good.
- **Refloat's roll after the board moves in an instant** (`fake_imu.c` `fake_imu_teleported`).
  Picked up and set down somewhere (fetch, a level's places, `/api/place`, a reset), the board
  turned without the gyro seeing it: bldc's Mahony filter (what `imu_get_roll` reads) kept the
  old tilt, pulled round only slowly by the accelerometer, hardly at all from upside down (off
  its side on the bank, set down upright: Refloat read -94 degrees). `sim_api.c` now tells the
  fake IMU when it moves the board (`phys_reset_board`, `place_at`); the next sample, if the
  filter's gravity is more than 5 degrees off, reseeds it as the firmware does at power-on
  (roll and pitch from gravity, the yaw kept, the accel lowpass seeded). Set down the way it was,
  the filter is left alone (the line demo's nose hook is that sensitive). Refloat is untouched;
  its own balance filter catches up by itself. The frame's `imu_reseeds` counts them. Test:
  lying on its side, set down upright: Refloat's roll 0.0 at once; riding, an ollie and the
  roof landing never reseed.
- **The rider's body: Realistic / Arcade** (`physics.c` `phys_body_profile`, Settings ›
  Gameplay › Rider). Realistic is the defaults. Arcade multiplies the body's limits, nothing
  scripted: `leg_fmax_absorb` x2.5, `land_bottom_v` x1.75, the landing ratings' windows x1.7,
  `land_sideways_deg` x1.4; `pop_fmax` x1.64 and `jump_v_max` x1.4 (a full pop 0.5 -> 1.0 m;
  not `jump_v_min`: a hop onto a curb stays one); the air's spin and twist x1.3-1.5; saves
  (`save_hold` x1.15, `save_gone_deg` x1.5, `save_drift` x0.6, `save_gain` x1.5,
  `lean_fall_deg` x1.2); scrapes and grinds steadier. The grind balance's constants are settings
  now (`grind_unstable` 0.9, `grind_unstable_t` 0.35, `grind_wobble` 0.35, `grind_bal_k` 2.6),
  Arcade x0.5 and x1.3. The board (Refloat, motor, tire) is the same in both. The option `body=`
  (`realistic` / `arcade`), live `sim_api_set_body` (`/api/body` in the server and the wasm
  build); the frame's `body` and `land_win` (the perfect and great windows: the landing cue's
  bands follow them). The page keeps the choice in this browser and the HUD's foot says ARCADE.
  Tests: the roof from the stance in Arcade (perfect; hands off still bails), the pop twice as
  high, a curb grind hands off staying near level, the live switch.
- **Step-downs off the garage roof** (`terrain.c`). The roof's east parapet gap is 10 m now
  (`G_GAP0` -32 to `G_GAP1` -22): south of y = -28.5 the 4.5 m drop as before; north of it a
  one-storey annex against the garage's east wall (3 m) and a loading dock against that (1.5 m,
  a plain concrete block, kind "dock"), on a new pad east of the garage (`PADS`, after
  `NPADS_OLD`: the ground the trees, rocks and furniture were placed on doesn't have it, so none
  of them moved). Low buildings get no shop canopy (it would stand on the roof). Tests: the
  step-downs at 16 km/h from the stance, crouched in the green: three perfect landings, on
  between the bin and the bench up the bank; hands off, the first bails. The roof tests ride
  the gap's south part (y = -30).
- The landing cue's gamepad hint showed "right stick â†“" (mangled in the last release): fixed.
- **Landing cue** (`index.html` `#landcue`, `app.js`; `land_t` in the frame). A big landing
  coming (`land_pred` >= 3 m/s), its last 0.6 s: the time to touchdown falling to the ground line,
  with the bands where starting the crouch rates (measured on the 1.2 m drop: perfect within
  0.07 s of touchdown, great to 0.13, good to 0.22, earlier a bail; the test "landing cue" pins
  them), "TOO EARLY" while crouched before the bands, and a tick where you pressed.
- **No rail grabs** (3, 4) for now: the input sends only nose and tail; the sim takes only those.
- **Ragdoll and the board** (`world3d.js`). A point that starts inside the lying board's box (the
  feet, on the deck as you're thrown) isn't held by it until it's been clear of it: it held the
  feet and knees at the board while the body flew on, and the legs came apart at the knee.
- **Getting on** (`sim_api.c`, `physics.c` `phys_stepped_on`, `loose.c`). No `hold_level` when
  stepping or jumping on (it put the deck level in a step, froze the rider, and waited for
  Refloat: the IMU saw no turn and took a second or more to believe it, "Leveling…"). Now: for
  `step_on_t` (0.5 s) the feet press the raised end down (a torque, so the gyro sees the turn),
  you're in control, and Refloat engages when level (about 0.1 s after a running jump-on, the
  board rolling on with the shared momentum). A loose board is stood up on its tire turning when
  you step onto it too, and rolls on as it's stood up. The "Leveling…" banner is gone; "Refloat
  stopped" waits out the getting on. Tests: the manual box's ledge slide pops 20 cm further along
  (at the corner it was a hair from missing the edge); the flat bar's level start within 0.25;
  the fetch ride-off checks the speed it reached.
- **The log** (`physics.c` `sample_ground`). Under a bonk block (the trail's log), the tire sits on
  the envelope of its profile (seven points across the tire's radius) and the pitch frame is the
  chord across the whole lump (±35 cm): the point under the axle on its flank read as a 33-64
  degree slope, the deck flipped that far in a step on touchdown and the body with it, ending
  folded over the nose at a standstill. 7-16 km/h now bonk or roll over upright.
- **Side contacts** (`step_side_contacts`). Points on the tire's sidewalls (as its lean tips
  them), the deck's side rails, and the legs (deck to knee, against bars): standing, creeping or
  pivoting (under 0.6 m/s), something beside the board stops the turn that put a point in it, and
  what's still in is eased out sideways. Not ahead or under the deck (the plates', the edges'),
  not deeper than 6 cm (`step_unstick`'s).
- **Heel lift** (dead board). The torque levelling a stopped board to gravity is gone: only the
  rider's weight shift (the stick) tips it; hands off it stays on its end.
- **Stepping on** (`sim_api.c` `interactive_driver`). The foot holds the board level until
  Refloat is running (and catches it again if Refloat drops straight back out while its pitch
  settles), for up to 3 s; it was a fixed 0.6 s, the dead board's self-levelling carrying it on.
- **Low bars on foot** (`sim_api.c`). Solid: walking into one stops you; at over 1.5 m/s into it,
  a step over it (`runner_vault`). Was: walked through. Test "the gap B->A short" now at 17 km/h
  (18 is the edge: the step-on change shifts the run-up a little).
- **Camera** (`world3d.js`). Banks with the board's roll only while riding (on foot, a board lying
  on its side rolled the view ~30 degrees).
- **Balance arms** (`world3d.js` `_balanceArms`). Out along the board on rails and curbs with
  the grind balance, against a save's fall, tucked or wide with the air spin's arms
  (`air_arms`, new in the frame, with `dead`).
- **Air spins are momentum** (`physics.c` `air_spin`, `take_off`, `land`). A spin asked for within
  `air_pop_s` (0.3 s) of the pop sets `air_w` to come round by the predicted landing
  (`air_t_left`); later, nothing to push against. Taking off from a carve keeps its yaw rate. In
  the air: the core stick spinning is the arms (`air_arms_in` 1.5 / `air_arms_out` 0.65 of the
  rate), not spinning it twists the board under the body (`air_twist_deg` 50, at
  `air_twist_rate`). Hands off, the rider spots the landing: arms by bisection for the target,
  hips for the rest (the requested angle; once taken over with the stick, the nearest straight, or
  across a bar below). Touchdown takes `land_spin_k` (1.5 rad/s per m/s down) of spin out; the
  rest the pivot stops. With `lat_model`, a crooked landing keeps its travel and the tire's slip
  model decides (the `land_sideways_deg` crash is only without it). The ground spins (snap 180,
  revert, pivot) keep their angle controller: the ground gives the feet something to push on.
  Tests rewritten: "let go mid-turn" and the long rail spin now pop the spin.
- **The body carries on** (`body_carries_on`). The board stopped dead (a tall face, the nose
  plate digging into a ledge's face, the tire into a bar, a foot planted over `plant_v_max`): the
  body pitches over the feet at v / its height, the ankles limited to `ankle_stopped` (150 N m)
  for `thrown_t`, the pitch save from there (put down to the cause). A ledge face: caught below
  ~11 km/h, over the front above (was: thrown over 6.5). A wall: the arm takes up to
  `wall_push_v`; what's left over 1.5 m/s is a hit, under it a lurch. A pop within it spends it.
- **Grind exits tip off** (`tip_off`). Losing the balance on a rail / curb tips the deck off the side
  the end that went down is on, still across the line (was `grind_exit`: a pop back onto your
  line). `grind_off_t` keeps it from catching the same bar again. Stalls and a bar's end still hop.
- **Landings through the knees** (`phys_legs_take`). The rail landing's `max_landing_v` cutoff and
  the hop-on's are gone: the legs take them like any landing. Bottoming out gives over
  `land_bottom_v` (2.0 m/s still coming down; was 0.5 for big landings, 2.6 small), and the legs'
  push falls to 40% over the last 40% of the bend (landing already crouched leaves little). A
  bottomed-out landing sat through rates the lowest tier.
- **No crouch meter** for the bar at body height (duck before you get to it) or the tire hitting a
  bar (`body_carries_on`).
- **Slides start from the landing** (`tricks.c` `grind_bal_start`, `rail_lock`; `physics.c`
  curb grinds). `grind_bal` started at `0.18 sin(7.3 t)` (a pseudo-random lurch); it now starts
  from where the weight is against the point of balance: the bar's offset from the middle of
  the deck half it landed under, plus the rider's body ahead of their feet (`x_c`), over the
  ~10 cm there is to balance in, scaled up by how hard it came down. Curb grinds (no bar
  position) take the lean alone. Leaning into a pop onto the flat bar at 12 km/h: braking -0.19,
  steady +0.17, speeding up +0.60. The other rail-lock snaps checked across the tests: the spin's
  always done by then, the deck is within 0.5 degrees of level and the height doesn't jump; the
  landing's downward speed stops there as on any landing.
- **Hooking a lip, physically** (`tricks.c` `try_hang`, `physics.c` `step_states`). The nose
  plate hooks when it actually reaches the lip (from 1 cm above to 5 cm below, the bumper riding
  up; was 18 cm below to 3 cm above, snapped onto it). Short of the face, it slides on at its
  speed until the tire meets it (`hang_gap`; was a jump of up to 25 cm), and that hit's impulse,
  through the tire's grip, stops the wheel end sliding down. The tire at the face with the plate
  still above the lip: the face stops it (`hang_pre` keeps the push) and it falls until the
  plate lands. The board keeps the angle it came in at and swings square over ~0.12 s
  (`hang_yaw`); more than 35 degrees off (mid-spin) it doesn't hook. Still snapped: the deck's
  pitch levels as it lands (within a couple of degrees), and the tire's air spin stops.
- **Stand tall** (`rider.c`, `physics.c` `knee_target`, `step_legs`; `input.js`). The crouch
  input runs -1..1: below 0 the knees straighten past the riding stance, up to `tall_depth`
  (8 cm; the knee goes negative, straight legs are the stop). The crouch's pace is in metres of
  knee either side. Landings get the extra knee travel (off the 75 cm platform hands off: tier 1;
  standing tall: 3; an ollie off it, tall then crouching into it: 3, crouching alone: 2). A bar
  at head height meets you that much lower. Right stick up held (a slow push, or straight up
  from the middle: the pop needs a crouch in the last 300 ms) / I; a flick up out of a crouch
  still pops.
- **Saves are the body's own** (`physics.c` `phys_fall`, `step_save`, the lateral lean in
  `step_turning`, the ankle torque). A lean save (SAVE_LEAN, lat_model) or a pitch save
  (SAVE_PITCH) no longer freezes the lean and runs a timer: past the edge (`lean_fall_deg`,
  `pitch_fall_deg` 43) the body's reflexes hold `save_hold` (0.8) of gravity's pull plus
  `save_damp` (0.15) of their damping, the stick toward getting back adds `save_push` (0.6) of
  the rider's authority (`lean_max_acc` / `ankle_max`; the wrong way half that, outward), and
  `save_gone_deg` (24) further over it's gone. Back within 4 deg of the edge: caught. `save` is
  now how far over the body is. A save started by a wash-out or a sideways landing places the
  body at the edge, still going. Hands off: ~1.3 s sideways, ~1.6 s over the nose at 5 km/h;
  falling back at speed, the board braking under you catches it. The impact saves (SAVE_CROUCH)
  keep their meter. `sim_api_fall` (tests) starts one.
- **A save per axis, one circle for all of them** (`physics.c` `phys_fall`, `step_save`;
  `sv_cause` / `sv_dir` / `sv_amt` / `sv_t` / `sv_grace` by kind; the frame's `sv`; `app.js`,
  `index.html` `#balance`). Side to side (SAVE_LEAN), fore and aft (SAVE_PITCH) and a hit to
  ride out (SAVE_CROUCH) each run at the same time, each its own way down; before, one save
  running made every other fall wait on it, held frozen, and the page showed one meter, so the
  scrape meter could nosedive you unseen behind a wash-out's. `save_cause` .. `save_t` are now
  the most urgent one. The page's meter is a circle laid out as the left stick: x a lean save
  or a grind's balance, y (up = falling forward) a pitch save or else the scrape meter, a ring
  for a hit (crouch). A pitch save owns fore and aft while it lasts: the scrape meter pauses
  (leaning back to catch a forward fall puts the tail down, which would ask the other way).
- **Grinds you steer** (`physics.c` `step_slide`, `grind_from_ground`, `slide_off`;
  `tricks.c`). A curb grind's speed is `grind_v` along `grind_line` (the curb's line), whichever
  way the board's turned; `v_side` stays the speed left of the heading (the page's).
  - Without a pop (`grind_from_ground`, first in `step_edges`, before the tire meets the face):
    a plate over a low curb's top, the board at least `grind_enter_deg` (40) across the curb's
    line (read from the ground's slope across the face under that plate) and 15 deg more across
    it than you're going, at 1 m/s or more along it: locked in, sliding along the curb at the
    speed you had along it. Ridden straight at it, the board not turned: the tire meets the face
    (a bonk). Works coming in from along the curb to ~30 deg in (trick tests at 0 and 20 deg).
  - On a curb or a rail the core turns the board (`grind_turn_rate`, 2.4 rad/s at full). The
    tire's share of a curb grind's friction scales with how far across the line the board is.
    Within `grind_exit_deg` (25) of the line: `slide_off`, the tire takes over (off a curb: rolling
    on at the slide's speed along the board; off a rail: dropping to the tire's side, clear of
    the bar). On a rail the deck pivots on the bar (`rail_t`: where the bar crosses the deck, held
    as it turns), and it stays on down to 25 deg (`rail_under_deck_at`; locking on still wants 50).
    Turned the other way, its nose back across the bar, you ride into the bar.
  - A popped-in curb grind slides square to the board, as before.
- **The core, analog** (`physics.c` `step_turning`, `input.js`). Held while rolling and not
  crouched, the core turns the board at any speed (the pivot's speed fade lifted): the tire grips
  as long as it can and then breaks away (lat_model): an analog slash. Crouched, it's the wind-up
  for a spin pop. The snap 180 (revert / slash) is a double tap of the core on the controller
  (both layouts; the keyboard's Z / X already were).
- **Curb bonks and the nose hook, physics** (`physics.c`, `tricks.c`): a low curb hit square is
  `bonk_impact`'s, as a block's (the scripted hop is gone), and that now has the tire's spin: its
  front grips the edge (μ) and climbs it, the motor holding the spin (≤ 80 N·m). The sidewalk curb
  bonks from ~12 km/h. The hook (`step_states`): the tire's grip on the face is μ·N with N the rider
  leaning in (`lip_lean`, the stick toward the lip, 0.2 s; plus `beta`) and the body's momentum at
  the hook (`hang_push`, ~0.5 s); the deck's wedge is next to nothing. `lip_load`: the wheel end's
  load from the CoM and the hips over the lip, shared by the hang, the nudge and the climb (which
  now keeps reading the lean). The tire spins against the face past what it grips. Wiggle cuts the
  need by up to half. HUD: no "Hanging on!" banner, no catch %. Tests: curb square at 7 and 16
  km/h; a hook with the stick centred slides off; the gap helper leans in.
- **Curbs without the lock** (`physics.c`): a low curb's face met at an angle (`curb_glance`, under
  70° in, the face's normal from the terrain's step, `steep_face_normal`: steeper than ~55°, so a
  kicker isn't one) stops only the part of the speed into it; the tire's turned along it. Leaning
  toward it (board roll) while pushing in: the tire catches and climbs (`start_climb`, the nudge's
  torque test with the need cut by the lean). A plate over the top, the board ≥ `grind_enter_deg`
  across: `curb_lock`. `grind_from_ground` also locks rolling in toward the face, and needs only
  `grind_min_v + 0.3` along it. On a curb grind the tire drives: g·tan(rider lean) along the board,
  its part along the curb, up to half the tire's grip. An end on a low face's corner drags at most
  a quarter of the weight at μ 0.2 (it stopped you a nose length short). The `bonk-ready` HUD
  prompt is gone; the nudge hint mentions leaning onto it, which square at a curb now helps like a
  wiggle. `trick_tests`: the glance, the turn-in grind with and without the lean, the lean-in nudge.
- **Grind controls** (`input.js` `grindBalX`, read by `app.js` `withMove` as the grind's `bal`
  while `on_rail` / `curb_grind`): the left stick ↔ balances every grind; the right stick ↔ is the
  twist that turns the board on the line in every layout (Classic: plus the triggers). Keyboard
  unchanged. The meter is the plain needle again (no push marker).
- **Drags on the left stick**: double-tapped all the way back (or forward) and held: the tail
  (or nose) pressed down, any layout.
- **No body varial**: `phys_body_varial` and its buffered pop-varial are gone; a varial pressed in
  the air off a pop does nothing (A / B in the air too). The hippy varial stays. The park's
  "varial" challenge (Sean's unlock) is the hippy varial now, under its old id; the Body varial
  move is gone from the trick list; the tours lose their body varials (the line tour's is a plain
  ollie, its 180 ollie challenge swapped for the ollie).
  - Trick tests: curb grinds without a pop at 0 and 20 deg in, steered off; the flat bar steered
    off; the analog slash; no body varial. `controls_check`: double taps, left-stick drags.
  - The balance on every grind, and the board following it: curb grinds get `grind_bal` (as
    rails: it tips on its own, the balance input holds it; all the way over, `grind_exit`, not a
    crash) and the page's meter (CURB). Held level, a curb grind's plate glides (its friction 35 %
    at level, full at the edge of falling off): balanced 3.7 m against 3.0 hands off (trick test).
    On a rail or ledge the deck pivots on the bar with the balance (pitch toward 0.3 rad x
    `grind_bal`; the axle rises and falls round the bar at `rail_t`), and a tipped deck drags its
    edge (rail friction x (1 + 1.5 bal^2)); on a curb it rocks about the pitch it locked in at
    (`grind_theta0`, 0.15 rad x `grind_bal`). The tests and the tours balance curb grinds too.
- **The ragdoll lands on the board** (`world3d.js`): the crashed board's loose pose is a box (nose to
  tail, the rails' width, the tire top to bottom) its points are kept out of, the speed into it
  dropped. One way: the board doesn't feel the body (the sim has the board).
- **The stick controller layout** (`input.js`, Settings › Controls › Controller layout, kept as
  `float-sim.triggers` = `stick`; Classic stays the default). The core twist is the right stick ↔
  (`shape1`, its middle widening as the stick's pulled down to crouch: a crouch a little off
  straight isn't a wind-up): held, a wind-up and pivot; tapped and let go, a snap 180 (the
  triggers' tap logic). Crouch down and to one side, flick up: a 180 ollie that way; the stick
  swept right out to the side within the pop's window: a 360 (a round stick pulled down can't
  also be all the way across, so "full" is the sweep, not the pull). A grind pop now wants the
  crouch straight down (`ryHist` keeps the stick's x), so a wind-up sweeping round to the pop
  isn't a grind. In the air the twist follows the stick (slow to fast) instead of a full pull
  only. LT / RT press the trailing / leading end, analog (`press` / `nose` are sent as 0..1 now,
  from every layout); LB is the foot plant riding (Y still climbs on foot); RB still presses the
  nose; A's varial direction reads the core. The controls table shows each layout's column
  (`.lay-trig` / `.lay-stick`, `body.stick-layout`); the hippy varial and foot plant hints and the
  180 lesson name the stick.
  - Physics (`step_turning`): a fast air spin let go of over a rail, curb or ledge edge you're
    travelling along (within 35 deg, 0.6 m, below the board) settles on the first quarter turn
    across it it can still stop on (not the next half turn), to land in a slide.
  - Checks: the stick layout in `controls_check.mjs` (twist, snap 180, grind pop, 180 and 360
    ollies, a crouch off straight still an ollie, air turning, analog presses, LB plant / Y climb,
    back to classic); a trick test angling in to the long rail, spinning and letting go over it:
    settles across it into a rail slide.
- **Curbs are bonked, not crashed into** (`physics.c` `step_edges`, `step_dynamics`). A face lower
  than the axle (95 % of the wheel's radius: the park's 12 cm curbs) hit faster than
  `curb_crash_v` is a bonk: the board's kicked up to clear it by 5 cm, keeping 92 % of its speed
  less 20 % of the face's height over the wheel's radius (9 of 13 km/h over the sidewalk's curb),
  the knees taking it; popped as the tire hits it, it's a bonk pop, as at a bonk block. (The bonk
  blocks' tire-squash model stopped a tire dead against a face this close to the axle's height.)
  A low face the tire doesn't get over stops it without throwing you, and a plate digging into
  one rides up onto it. A taller face (a ledge, a box) hit at speed throws you at once: the
  "HIT IT!" save window is gone (it held the board stopped while it ran, so the body went down
  with none of its speed, and stopped you dead even when it was caught).
  - Trick tests: the curb at 13 km/h (bonked over, no save window, no crash, speed kept); a ledge
    face at 12 km/h (thrown at once, still moving the frame before); a bonk block too slow to get
    over never throws you. The save test into the curb is gone; the feature tour's crash is into
    the manual box.
- **The loose board** (`src/loose.c`, new). With nobody on it (stepped off, thrown off, standing
  beside it), the board is a 3D rigid body instead of the ridden pendulum: position, orientation,
  velocity and spin, the wheel's own spin on the axle (its inertia, rolling resistance, the
  motor's torque if Refloat still drives it, and its angular momentum on the frame). The tire's
  tread is a 16 cm curve across the crown (flatter than the centre of mass is high: it stands on
  its tail and rocks back) running into 4.5 cm shoulders; the bumpers, rails and deck corners are
  contact points; contacts are stiff springs and dampers with smoothed Coulomb friction (the
  tire's slip including its spin), plus rolling and scrub losses as it's pressed down. A step
  face (a curb, a block's side) pushes a point out sideways. At 1 kHz, sub-stepping the sim's
  10 kHz; the ground looked up once a step round the axle and again only for points near it; still
  for 0.6 s, it sleeps until something moves it. Letting go isn't symmetric: stepping off pushes
  the deck to the toe side (harder the faster), a crash throws it rolled and twisted, and at a
  standstill the tail drops.
  - The sim API (`sim_api.c`) says when it may be loose (`phys_set_loose_ok`): not ridden, and
    nobody in the air about to land on it (a hippy jump keeps the ridden model). Jumping onto a
    loose board stands it up first, turning (6.5 rad/s) onto its tire and nearer bumper during the
    hop, so the IMU's gyro sees the turn and Refloat's attitude is right on landing (put upright in
    one step, Refloat took seconds to believe it and wouldn't start). Moves the API makes (placing
    it, pulling it out from under a bar, the level's edge) carry the body with them.
  - The feet on foot push it (`phys_loose_kick`): a capsule from the ground to the knee against
    the deck's length; the board is moved out of it and given the feet's speed there (+15 %),
    turning about its centre as much as the point's off it.
  - The IMU reads it any way up (yaw-pitch-roll angles and their own rates, so the gyro agrees
    with the accelerometer on its side or upside down).
  - The page draws it from its axle and quaternion (`"loose"` in the frame; `world3d.js`).
  - On a ladder, A jumps off it (it hopped for the board when the board was within 2 m).
  - Cost: a loose board on the park is ~22 ms per simulated second on a desktop, against 130-174
    before (the riderless board ran the whole ridden model, with its ground lookups, 10,000 times
    a second). Riding is unchanged.
  - Trick tests: let go at a standstill (on its tail, upright, still), on a 25 % cross slope (over
    onto a rail), stepped off at 15 km/h (comes to rest), walked into (pushed and knocked over),
    jumped onto lying on its side (stood up, Refloat engages).
- **The head turns round the front** (`world3d.js` `poseRider`). Changing direction, the riding
  head's turn from the nose (look 1) to the tail (-1) went by way of +90 deg about up: halfway, it
  faced the heel side, behind the body. It turns by -90 deg now, through the toe side the body faces.
- **Ragdoll joint limits** (`world3d.js` `_ragLimits`, `_ragLoosen`). Every other solver pass,
  in the body's own frames (the pelvis: the hips' line and the spine; the chest: the shoulders'):
  the hip keeps the thigh within ~25 deg behind, ~55 out, ~25 across and ~125 up; the knee is a
  hinge that bends one way only, never past straight, at most ~45 deg to the side; the shoulder
  keeps the upper arm within ~55 deg behind the back; the elbow never folds the wrong way. The
  knee's and the elbow's "which way" is the body's front carried round with the thigh or upper
  arm as it swings up from hanging. Corrections are soft (a fifth, at most 2 cm a pass) and keep
  the momentum (the joint one way, the bone's other ends the other): moving only the joint pushed
  bodies twice as far, and stiffer limits fought each other and stopped bodies in mid-air. These
  replace the old knee and elbow hinges, which used the chest's front. A broken bone loosens the
  joints beside it (a femur: that hip and knee; a humerus: that shoulder and elbow; the pelvis:
  both hips). Over 60 test throws: knees bent the wrong way in 2% of frames (21% before), elbows
  3% (15%), the thigh's worst behind the back ~35 deg (straight up behind it before); bodies slide
  as far as before (4.7 m on average, 5.0 before).
  - The head turns with the body: held to the shoulders in the turn it had when the crash began,
    easing over a second toward looking where the chest faces (`_headFrame`). It used to keep its
    upright turn while the body flipped. Off the ragdoll the idle head's whole turn is reset.
  - Faster: the solver's loops in plain numbers (no vectors made per constraint, no arrays per
    box test), and each point's ground height looked up again only once it has moved 2 cm (it was
    looked up every pass and was most of the time). 0.06 ms a frame on a desktop while the body
    moves, against 0.11 before, joint limits included.
- **Necks and face shapes** (`human.js`, `riders.js`). The neck is a function of its height
  (`neckRing`, 26 sides, 16 on Low): a little deeper than wide, the sternocleidomastoids standing
  out from behind the ears down to the breastbone, the hollow at the throat's foot, the larynx (a
  man's Adam's apple), the trapezius and the nape sloping back, a groove down the nape, up to the
  back of the skull at the top; it leans forward as it rises and is shaded a little darker under
  the jaw. The jaw's underside rises from the chin to below the ear, and behind the ears the
  skull's base sits higher, where the nape meets it. A short cut's hair goes down to the nape.
  Necklaces and beads sit on the neck's surface (`neckPt`).
  - `look.face`: `{ wide, long, jaw, chin, cheek, full, brow, nose, noseW, lips }`, each about
    -1 .. 1 (0: the build's own), in `skull()`; hair, hats, beards and glasses follow it. Each of
    the crew has one in `riders.js` (not in the Wardrobe: their faces stay theirs).
- **Joints and shape** (`human.js`, `world3d.js` shoes). The arms have muscle: a deltoid over
  the shoulder, biceps and triceps, the point of the elbow behind, the forearm's muscle near the
  elbow (per ring, in front, behind and outside: `shaped`; half as much through a sleeve); a bare
  forearm runs on into the wrist (no step at the hand). Hips are wider than the thighs leaving
  them, the seat fuller and lower (both builds' `pantsRings`); a kneecap and the calf's bulge
  (`bump` on the leg's rings); the ankle wider across than deep. Shirts hang over the waistband:
  a lower hem ring, its sides following the thighs as the trousers do, out over the seat, and at
  every trousers' ring up to a few cm above the waistband kept clear of them (`clear`), so a
  crouch never shows the trousers through. Hands: a palm with more sides and rings and a rounded
  edge the fingers come out of (no jagged joins), a slimmer thumb, smaller nails.
  - Shoes: a cupsole thicker at the heel, the toe turned up; a padded collar round the ankle's
    opening, a tongue, laces crossing, a rubber toe cap and heel tab, a stripe round the top of
    the sole. Merged into three meshes a shoe (six before), ~5.6k triangles.
  - Riders 17-21k triangles on Low, 28-39k on High (+~0.5k).
- **The wardrobe** (`outfits.js`, `frontend.js` the `wardrobe` screen). What each rider wears,
  changed and kept per rider: Garage ▸ Wardrobe, or Wardrobe on a rider's card in the rider
  select. Rows head to feet (hat and its colour, hair and its colour, glasses or sunglasses and
  their frames, earrings, what's round the neck, top, sleeves, its colours, bottoms, length,
  their colour, shoes, soles, gear and its colour), each tried on as it's picked; the camera
  circles the rider themself (`world3d.js riderSpot`), close on what the row's about. The crew's
  faces, skin and build stay theirs. Kept in `float-sim.outfits` as only what's changed from the
  rider's own look (null: taken off), so a change to a crew member's real look still comes
  through; "their own look" clears it. `world3d.js` dresses the rider (`dress`, `dressRider`,
  built again only when the look changes); ghosts record what was worn (`look`, `gear` in the
  file's header) and ride in it.
  - New things to wear (`human.js`, in `gearColor`): sunglasses (dark lenses in the frames),
    headphones round the neck, a backpack with straps over the shoulders, a watch, wrist guards,
    knee pads (on the knee's own blend: they bend with it).
  - Earned (`ITEMS`, unlockables `outfit:<id>`, said when they open like riders and designs):
    sunglasses (5 challenges), the open-face helmet (10), headphones (the tutorial), a backpack
    (5 gold bolts), a watch (15). Anything can be tried on; Done waits until what's worn is open.
    A rider's own (Blaize's helmet) is theirs already.
  - Sean's logo prints on a tee, a raglan or a hoodie, not over a shirt's buttons or a flannel.
  - `tools/outfits_check.mjs` (in `make test-web`): every row's every choice for every rider,
    kept and read back the same, taking things off, toggles, what's earned, a reload, a broken
    save. `unlocks_check.mjs` expects the wardrobe's unlocks.
- **The riders, up close** (`human.js`). Looked at from a foot away, the riders were mannequins:
  an egg of a head, sticker eyes, a pill for lips, a faceted beard with a stair-stepped edge,
  mitten hands. Reworked by what game characters do, within the phones' budget:
  - **The head** is built on its own sphere (`faceSphere`), its rows and columns closer together
    over the face than round the back, so the face has the vertices to be shaped: a brow, eye
    sockets, cheekbones and the hollows under them, a nose with a bridge, a tip and wings, the
    muzzle, an upper and lower lip, the line between, the chin; the face shorter below the eyes
    and flat under the jaw so its line reads. The lips are the face's own surface coloured in
    (`b.lips`), not a part stuck on.
  - **Eyes**: a round eyeball, an iris coloured in fine spokes with a dark rim and a pupil, a
    touch proud of the white (the cornea), glossy; upper and lower lids as sheets of skin round
    it (a crease, the inner edge tucked onto the eye), lashes along the upper lid. Brows lie on
    the brow. Ears have a bowl, a rolled rim and a lobe (earrings hang from it).
  - **Hands**: a palm in a rounded section; fingers of three bones each, fuller at the knuckles,
    rounded at the tips, curled a little more toward the little finger, with nails; the thumb on
    its own ball of muscle, along the index finger.
  - **Hair and beards** are shells on the face's own grid (no saw-tooth where they cross the
    skin), indexed so they shade smooth, thinning into the skin across a soft edge whose vertices
    sit on the hairline itself (`toEdge`); a strand texture runs down them, with a bump of the
    same. Hats' rims put their edge vertices on the rim's line (`rimmed().clamp`); the open-face
    helmet's stripes sit on the sphere's rings at either detail.
  - **Shading**: skin's light wraps past the terminator, red furthest (the cheap stand-in for
    subsurface scattering); cloth gets a fuzz at grazing angles. One line of the standard
    material's lighting each (`shaded()`): no extra passes. Normals are welded across seams.
  - **Cost**: Detail off (the Low preset) builds the riders lighter (`Human` `lod`, `setLod`;
    `world3d.js _riderLod`): 16-21k triangles a rider against ~29k before; High 27-38k (the
    open-face helmet more). Draw calls 7-8 a rider (10 before): the iris is in the eye's mesh,
    the lips in the skin's; the eyes, lashes and jewellery no longer cast shadows. Ghosts use
    the low build. The figure's joints, poses and ragdoll are untouched.
- **Every bail ragdolls from where you are.** The ragdoll starts from the joints of the body as last
  drawn. The figure on foot kept its joints only while running, and riding never let go of them: a
  hippy jump that ended in a slam, or a crash while off the board, started the fall from where you'd
  last run about (a teleport, flung by the gap), or with none, a fixed lying pose ahead of the
  board. Now every pose on foot (running, a hippy jump, standing) keeps them, stamped with the frame
  (`world3d.js _keepFootJoints`, `_footNow`: only last frame's count), a crash off the board uses
  them too, and getting up after a tumble starts where the body lies, easing over to where the sim
  has you (`_upOff`), not 1 m off in a frame.
- **Phones: no ☰ in the corner.** Progress is in the pause menu (⏸); the tutorial says so.
- **The title's logo, the board's rails.** The bumpers sit between the rails, but the side outline
  drew them over the rails, so the part of each inside the rail showed across it. The rails are
  drawn over the bumpers now: in the logo (index.html), the 2D board (`boardart.js PARTS`: the
  plaza's paint, the shirts, the signs, the stencils) and the tracer (`tools/parts/profile.py`).
  The logo's two light pixels at the board's ends are gone (they looked like specks).
- **Smooth menus on a phone.** Under the title and the other menus the park behind was drawn at
  the screen's full rate (3.4 ms a frame of a desktop's time, nearly all of it three.js's draw), so
  a phone had little left for the menu's taps and slides. On a touch screen or the Low preset it's
  drawn 30 times a second while a menu's up (`world3d.js render`, `menuSlow`, by the clock so a
  120 Hz screen is the same); the title's camera turns too slowly for it to show. Riding is as it was.
- **Smooth on the trail, on a phone.** Riding the park's dirt trail fast (jumps, tricks) made
  phones drop frames badly. The cause was the sim, not the drawing: the physics steps 10,000
  times a second and asked for the park's ground about 27 times a step, each time working out
  the whole plan (the roads, paths, pads, trail, side trails, the slope by finite differences):
  3 ms of every 8 ms tick on a desktop, more than a phone has. Now, to the bit the same (both
  tours' frame digests unchanged): a point asked about again within a step is answered from that
  step's own short memory (`physics.c terrain_q`); most asks want only the height and get a
  height-only lookup (`Level.height`, `park_height`: no slope, grip or puddles); the roads and
  paths are skipped by their boxes, the blocks found through a 4 m grid, the landscape's surface
  worked out once. 0.7 ms a tick on the trail, from 3. And the in-browser sim runs in a worker of
  its own (`sim_worker.js`; `?simpage` for the old way, which is also the fallback), so it no
  longer takes the page's time to draw in. The WebAssembly is built for workers too
  (`-sENVIRONMENT=web,worker,node`).
- **A crash is cheaper.** The ragdoll checked every block, ramp, wall and bar in the park for
  each of its points, 10 passes, 240 times a second: it looks at what's within 3 m of it now
  (`world3d.js _ragNear`), a seventh of the time.
- **View distance** (Graphics): the park's own things (its trees, blocks, furniture, buildings)
  past 130 m (or 90 m) aren't drawn; the Low preset (phones) has 130 m, the others all of it.
  Looking across the park from its edge, a third fewer draw calls. The tire's tracks send only
  the new piece to the GPU (they sent the whole 3,000-piece ring, 340 kB, nearly every frame on
  the dirt or the grass).

- **The crew.** The riders are the creator's local crew now, and only them: **Syler** (the
  creator: VESC and ReWheel developer, hacker of things), **Mike** (@mikethehuman: snowboarding and lizards; long
  hair, a beard, glasses, a mustard cap with a patch, a sage shirt), **Blaize** (@blaize360:
  trails and mushroom hunting; his white open-face helmet with two black stripes over the top,
  a red flannel, grey jeans) and **Sean** (@onewheelwanderer: tricks and racing; a gold tee
  with his logo on the chest, wooden beads, long khaki shorts with a patchwork patch). Mike opens with the
  tutorial, Blaize with the trail loop, Sean with the 180 ollie, body varial and hippy jump (the
  places Juno, Bear and Nova had); the other made-up riders are gone, the supporters' two with
  them. A rider saved from before comes back as whoever rides in their place (`riders.js
  riderById`), else Syler. Each card has the rider's Instagram, a link out. New looks
  (`human.js`): an open-face helmet (its sphere on its side so the stripes' edges are its rings,
  a rubber trim round the rim, padded ear flaps, a chin strap, vents), a flannel's check colour, a
  beard's own colour, glasses, wooden beads, a patchwork patch, shorts to the shin, a cap's patch,
  a picture of the rider's own printed on the chest (`printLogo`).
- **Each rider's own board.** "Rider's own" is the whole design of the rider's own board now
  (`riders.js board`; it was their rails and fender on stock): Syler's Pride, and three new
  designs from the crew's real boards, Blaize's Cobalt (black, blue bumpers and axle blocks),
  Sean's Rasta (green rails, a gold fender and hub, red bumpers and blocks) and Mike's Holo
  (purple rails, a chrome fender, mint bumpers, pink blocks). The board editor says whose a
  design is. The rider select shows each rider on their own board while they're on show (their
  design's colours on the parts you've fitted: what "Rider's own" gives you riding as them);
  Back, or picking one, puts the board you keep back. Each card says which board they ride, by
  their Instagram; the card's and the roster's names have room under them for a y's tail.
- **Sean's logo in the park.** His logo (his own artwork, at the creator's request: not under
  the GPL; release/THIRD_PARTY.md) is painted on the gap's south platform, its tall end facing
  the plaza: the picture's yellow disc cut from the white round it, a sprayed edge, runs of paint
  (`graffiti.js crewPiece`), and on his tee. The picture is loaded and cut to its disc once
  for both (`crew.js`).

- **Footpads and fenders.** A pad of its own (the concave, wide and textured ones) has its tape
  over the whole of its top now (`world3d.js padSkin`): what lies on the top, whichever way it
  faces or is wound, turned to face up, and over its holes and channels (the sensor wire's slot in
  the concave pad, the screw holes, the wide pad's grid of holes: under the sensor and the tape on
  a real board). The wide pad's model has stretches of its top wound upside down: drawn by their
  facing they came out bare foam or not at all, a mess of holes; the pads' bodies draw both sides.
  The textured rear pad sits on the rails (its underside level on them, its kick on top, as the
  concave one's: it lay with its top level, its underside climbing off the rails toward the
  middle). The half fender's arcs each meet the pad at their end, wherever it starts (the XR's
  own pads start 13 mm further out). The mini fenders are off the shelves (their model didn't sit
  right): paid back, and a board that had them is stock there.

- **The roads beyond the fence are graded.** The hillside came up through them where it bulged
  between the points they were drawn at: now each road has an even rise along it (`roads.js
  gradeRoads`: the ground smoothed, held at the gate, where a drive branches off and at the
  terrace it ends at) and the mountains' mesh is cut and filled to it (`carver`: level under the
  road and a few metres either side, easing back to the hillside), the forest standing on the
  ground as cut. Roads flat across, a drive under the road it leaves where they meet.
- **The backdrop's forest** in 160 m tiles, each with a far version from 60 m past its edge (a fir
  one cone, a broadleaf one round crown): 35 to 45 % fewer of its triangles from the park, the
  same to look at, about five more draw calls.
- **Your feet on the board.** The soles stood 20 mm up off the grip (two allowances made before
  the pads were the XR's own): 2 mm now. And each foot stands in the middle of its pad along the
  board (it stood 20 cm out, by the fender): the pads' ends are measured from their models.
- **The cameras.** The close-up is a low view now, down by the ground just behind the board,
  looking past it up the line (it was beside the board looking across at the deck, nothing ahead
  in it); the side view stands a little behind you and looks ahead of you.
- **Off the road.** A bench and its bin stood in the south road, a bin on its verge: the furniture
  laid out before the roads is moved off any road or car park (and its verge), its blockers with
  it, a bench's bin with the bench (`terrain.c off_paving`); nothing else moves.

- **A third less to draw.** Measured in the park on the phones' settings: 520,000 triangles a
  frame where it was 800,000 looking across the plaza, about 30 % fewer from every view, for 10
  to 15 more draw calls. Only what's in the frame was ever drawn, but object by object, and some
  objects were the whole level:
  - the ground was one mesh of 115,000 triangles, drawn whole every frame, a third of it sunk out
    of sight under the backdrop's hills: now 36 tiles that frustum culling skips (no seams: each
    tile has the whole's edge normals), the sunk part left out (82,500 triangles in all);
  - the finely shaped ground (the mini ramp, bowl, pump track, fountain plaza, the kickers) was
    drawn at 20 cm wherever you were: now 40 cm from 15 m past its edge, 1 m (the coarse grid's
    own points, so no cracks) from 40 m (`THREE.LOD`);
  - the trees' crowns, the shrubs and the bushes have a far version (the same clumps, coarser),
    merged tile by tile (`perf.js mergeStatic`: `userData.lodGeo`), from about 55 m: a third of
    the triangles, the same to look at;
  - the wildflowers' heads were spheres of 100 triangles, 6 cm across, thousands of them: 20 now,
    lit the same; their stems open-ended.
  The shrubs along the trail keep off the new roads.
- **Fewer draw calls for the small things.** The gold bolts and their glows, the squirrels, the
  butterflies' wings and the knockable cones, cans and cups were a draw call each (two with their
  shadows): now an instanced mesh to a kind (each one's own transform kept, out of the scene, and
  copied in as it moves; the bolts' glows face you as the sprites did). About 40 fewer draw calls
  where they're about, the chase view 408 to 371.

- **A ground plan that makes sense, and roads out to the villas.** Everything within 70 m of the
  middle that wasn't something else was asphalt; now (src/terrain.c `ZONES`, `PATHS`, `ROADS`)
  the skate plaza is concrete, the street south of its curb is asphalt, closed and skated, with
  a car park at its end, the court has its blacktop, the mini ramp concrete round it, and paved
  paths go out to the bowl, the pump track, the Float Shop, the playground, between the kiosk
  and the café and from the shop to its picnic tables; the rest is lawn. Three roads come in
  through gates in the fence (west to the Float Shop's lay-by, south to the car park, east to
  the garage's lot), each gate shut (stone pillars, iron gates, a padlocked chain, PRIVATE ROAD:
  `scenery.js buildGate`), PRIVATE and a stop line painted before it, the roads' lines on them
  (`ground.js`; the painted ring road round the old asphalt is gone). Beyond the gates the
  roads go on up the foothills to every villa (`web/roads.js`: routed the gentlest way up,
  round the ski run, the lift, the mountain and the other villas' terraces, drives branching
  off, drawn on the mountains' own mesh; the forest keeps off them). Where a road crosses the
  main trail its rollers and banking level out under it. The trees, rocks and furniture stand
  where they did (placed on the old plan, `legacy_surface`); two rocks by the south-east side
  trail that were on the east road are gone. Five puddles that were on the new lawns lie on the
  roads, the car park and the court now. The trick tests: the plaza's puddle is on concrete; a
  side trail may be asphalt where a road crosses it. The park map's key: the skate park, roads.
- **The wet paint** is a small patch now, 2 m by 5 m, where the plaza meets the garage's lot (it
  was a stripe 16 m long down the plaza's east side): a zebra crossing just painted, glossy, a
  cone at each corner (two of the four used to land on the lawn and weren't there; the cones by
  three puddles are gone) and a yellow CAUTION WET PAINT A-frame by it that you can knock over
  (`dynamics.js`). The cones have a lip round their foot and two reflective bands.
- **Doors.** The buildings' doors are a pair of glazed doors in the shop's colour (push bars,
  kick plates, OPEN hung in the glass, a lit shop behind) in a surround of the walls' trim with
  a transom light and a cornice, a mat on the step; no painted window behind them any more (the
  front wall has its own facade with that window left out). The shed's door is boards on three
  ledges with braces, strap hinges and a latch, in a frame; its window framed, with a sill.

- **Better signs and picnic tables.** The park's signs are routed timber (`web/signs.js`): cream
  letters and a picture (trees, mountains, the board) cut into a green board between two posts,
  a cap over it; the trail sign's arrow points the same way on the ground from either side. Each
  shop has a canopy over its door on two struts, its line along the front edge, its sign standing
  on it, lit, three lamps over it (the Float Shop's with the XR on it, the café's cups, the
  corner shop's baskets); the kiosk's sign says what it sells, and its awning slopes down and out
  (it sloped up, as the shops' did). The garage's P faces the street (it faced in). The park map
  is the park, drawn from the level (its ground, trees, trails, buildings, the fountain), turned so
  what's in front of you is up, where you are marked, a key beside it, a little roof over it. The
  picnic tables are built as they are: a top of five planks on two A-frames or a painted steel
  frame, a seat of two planks each side, a brace and bolts, each plank its own shade. Signs half
  the size on the phones' settings.

- **The board everywhere it's drawn is the XR.** The graffiti paints it from pictures the game
  renders of its parts' models as it loads (`world3d.js boardSnapshots`: side on and from the
  front three-quarters, in six designs' colours; drawn on the view's canvas just before a frame,
  over black and over white for how see-through each pixel is): two-tone stencils, board pieces
  (its tones banded into a piece's colours, a keyline round it, popping, speed lines), stickers
  and wheatpaste posters. The title's logo, the 2D side view, the plaza's paint, the shirts' print
  and a new board on the Float Shop's sign are drawn from its side profile, traced from the same
  models (`tools/parts/profile.py` -> `web/boardshape.js`, drawn by `web/boardart.js`).
- **Better graffiti.** Pieces get a soft light keyline, a 3D block, a pattern in the fill (a
  split, stripes, bubbles) and a highlight on the letters' edges, arrows, sparkles, a cloud or
  bands behind, the writer's tag; throw-ups a keyline and a shine; tags tapered drips, an
  underline arrow, the odd crown, older tags faded under them and a buffed patch, now and then
  one crossed out. Eight of each kind, shared round the walls.

- **No trademarked board names.** The game calls the board by its model, the XR; the brand name
  is gone from the page, the docs, the code and the parts' credits (each model's title is its
  maker's less that name, its link by the model's number; `bake_parts.py --credits` writes
  them). What the page keeps in your browser is named `float-sim.` now: whatever it kept under
  the old names moves across the first time you open it, nothing lost (`web/storage.js`). The
  VESC bridge reports itself as Float Sim.

- **Play goes straight in.** The main menu's Free ride is gone: **Play** rides the level you're
  in (its name under it), and what was Play ▸ is **Levels & modes ▸** (Level, Tutorial, Ghosts,
  Feature demo, Level editor, Multiplayer).

- **The board is a real XR**, drawn from models of its real parts that their makers
  shared openly (found through pubparts.xyz; `sim/tools/parts` fetches them from Printables,
  checks each licence, places and bakes them into `web/models/parts/`, `web/partmodels.js`
  loads them), checked against huff_designs' XR assembly. Built up as the XR is, from the CAD's
  measurements, its front the controller's end with the ports: the rails (C-channels), the
  bumpers' plates under their ends, the controller and battery boxes between the rails, their
  lids, the footpads (18 mm) flush on the rails out to the bumpers' ends, the grip tape; the
  fender's and the pads' screws in the rails' holes. On a SuperFlux hub motor (its 6" rim, an
  11.5x6.5-6 tire) on SuperFlux-to-XR axle blocks, each against its rail's inner edge; those
  blocks hold the deck 8.35 mm higher up the axle than the XR's own. A power button and a charge
  plug in the rails' ports. The light bars sit in the boxes' ends and peek out through the slot
  across each bumper's nose; the status bar is in the front pad's end by the fender, and dim LEDs
  glow as LEDs do. The front pad's two sensor zones light as clean halves. The board's drawn in
  full on every graphics preset: it's what you look at most. Who made each model: the Float Shop
  says under each part, and `models/CREDITS.md`.
- **The sim's board is that board** (`src/physics.c`): the deck (the grip's top) 46.6 mm above
  the axle; an end meets the ground where the bumper's plate bends (304 mm out, 18 below the
  axle: it rests at ~24 degrees, not 22), and the bumper's nose (377 mm out) is the board's reach,
  for walls, lips and hooking a ledge; the board's centre of mass 13 mm up (the battery and
  controller sit low between the rails), the IMU 8 mm. To ride the same with it: a nose press
  leans out over the bumper's contact, not past it (`rider.c` nose_extra 0.20 to 0.12); a dragged
  bumper's plastic grips 0.20, not 0.25; a foot plant pulls the nose to where it rests, not a
  fixed 23 degrees; on a curb's lip the rider leans a little further into the nudge. The tests
  that measured the old board's reach use the new one.
- **The Float Shop sells real parts only**, each drawn from its model, at about real prices:
  concave and wide front pads, concave and textured rear pads, half fenders (front and back) and
  mini fenders, each seated on the rails (fenderless is free), finned hub covers (in place of the
  motor's own side plates, which are the stock covers). The names are the game's own. Everything
  it sold before that there's no model of (the low, toe-hook and light-up pads, the kick block,
  foot fins, cut-out and swept rails, rail guards, the low-cut fender, the tire treads, and the
  older Slab rails, Flat-out and Spoon pads, Ribbed and Mud guard fenders), and for now the
  bumpers (bash, UHMW float plates, skid plates) and rim guards, is paid back once, at what it
  cost (`shop.js retireParts`).
- **The board's lights play in the board editor and the Float Shop.** Opened over a ride, with
  the game paused, they used to stop where they were. Now Refloat's own LED code runs on by
  itself while the rest of the sim's held, as the board would be at rest: its idle animation
  (`port/led_driver_sim.c`, on a clock of the lights' own; `sim_api_leds_run_on`; the server's
  and the page's clock take `{"type": "pause", "lights": true}`). Back to the ride, the riding
  lights come back and the sim carries on from where it was.
- **The axle blocks have a colour of their own** (the board editor), in the colours blocks are
  anodised: until you pick one they go with the rails, in the rails' finish.
- **Garage ▸ Float Shop goes in.** From either menu it opens the shop where you are; it used to
  load the park and set you down at its door (and, in demo mode from the Garage, it did
  nothing).

- **A Debug tab, and cheats.** Settings › Debug is hidden until the version in Settings › Account
  is tapped seven times (or `?debug`), then stays in this browser until it's hidden again. What
  was for testing moved there: the flat test ground's slope, the rider's mass, the motor's current
  and Restart with these (out of Gameplay), the flat test ground (the level list shows it only
  while the tab's there), the One-line run (out of Play; `L` only with the tab). The cheats, for
  this visit only: slow motion (½, ¼, a tenth: the page's sim, the server's clock, which takes
  `{"type": "rate"}` now, and the POST loop; the interpolation follows), every rider and board
  design open (not the supporters' ones), the gold bolts drawn through walls.

- **km/h or mph** (Settings › Gameplay, kept in this browser, `web/units.js`): the speedometer,
  the tire slip, the messages, the lessons, the challenges, the trick list, the tours' captions,
  the rider cards, the injury report and the controls table.

- **Where you are**, on the Full on-screen display: x · y · z in the sim's metres (on foot you,
  else the board) and the heading.

- **The tests run side by side.** `make test` went from about 8½ minutes to just over a minute,
  `make test-web` from 72 s to about 45, and the new `make test-all` runs both in about 75 s (on
  16 CPUs). Every check runs at once (`JOBS`, one per CPU) and prints a line as it finishes, with
  its time; its whole output is in `build/checks/` (`tools/run_check.sh`). The trick suite runs
  its cases in a pool of processes (`-j`); each server check starts a server of its own. The lot
  builder's check asks the server for each block's ground in one request (`/api/ground` takes a
  list of points now): one point at a time, it took 3½ of those minutes. The browser build is
  only linked again when something in it changed.

- **The pause menu is for where you are; the main menu is for starting something.** Play ▸ is
  the main menu's alone (Level, Tutorial, Ghosts, Feature demo, the One-line run, now there too,
  Level editor, Multiplayer); from the pause menu, the tutorial started over, a demo that was
  running did nothing, and the level editor was there twice. The pause menu: whatever's going on,
  to stop it (a ghost recording or ride, a **tour**, which it couldn't stop before, the tutorial),
  then Resume, where the cursor now starts · Edit the lot · **Back to the start** (or your marker)
  · Ghosts · Change level · Garage ▸ · Progress · Settings · Main menu.
  - Changing level is in one place: Progress lost its "Change level…" and its tour buttons, and
    Settings › Gameplay its level list. The flat test ground is last in the level select.
  - A ghost being recorded stops, kept, whenever you're moved or the sim starts over (a place,
    the tutorial, a tour, the shop's door, another rider, Back to the start): it used to jump.

- **The main menu has a Patreon banner and a news card.** The banner (top right, `P` / `Y`) says
  what supporters get and leads to the Patreon log-in; supporters see a thank-you. The news card
  (bottom right, `N` / `X`) shows the newest update, NEW until it's read, and opens **What's
  new**: the news written for players, and this full changelog.

- **The menus in groups, and no side panel.** The main menu is Free ride · Play ▸ (Level,
  Tutorial, Ghosts, Feature demo, Level editor, Multiplayer) · Garage ▸ (Rider, Board, Float
  Shop) · Progress · Settings; the pause menu has the same groups. What the side panel showed (the
  level's count, your money, its tours and places, challenges, the trick list, gold bolts,
  secrets) is **Progress**, a menu in tabs: `J`, ☰ on a phone, or the Progress button top right.
  The view now fills the window.
  - **On-screen display** (Settings › Graphics, or `U`): Full (Refloat's numbers and the charts,
    as before), Standard (the new default), Minimal, Off.
  - **The level editor is for Patreon supporters** (and its lot with it); anyone else gets its
    card, with the Patreon log-in.

- **Patreon: log in, supporter mode and demo mode.**
  - **Log in with Patreon** (Settings › Account, the Patreon note, a locked rider's card, the
    closed shop). It goes through a small log-in server, `patreon-worker/` (a Cloudflare Worker:
    the site is static and can't keep Patreon's client secret), and comes back with a
    **supporter pass**, signed by the server and checked in the page, kept in the browser for a
    month. No name, no email, no password ever reaches the game.
  - **Supporter mode** opens the supporters' riders (**Rue** and **Taz**, new), the **Backer**
    board design, and the **Float Shop**, and the Patreon note stops. **Demo mode** is
    everyone else: the whole park and every other goal and unlock. The main menu says which.
  - **The Patreon note** now comes every 20 minutes of riding in demo mode, with Log in with
    Patreon on it, and no "don't show again". `Esc`, `Enter` or a controller's `A` / `B` put it
    away.
  - Riders, designs and levels can be for supporters (`patron: true`); the rider and level
    selects show the lock and what opens it.
  - Until the log-in server's set up (`patreon-worker/README.md`: the owner's Patreon client and
    Cloudflare account), the Account tab says log-in isn't set up yet. `tools/patreon_keys.mjs`
    makes the pass key, `tools/patreon_pass.mjs` makes a pass by hand (for friends).

- **Money and the Float Shop.** Money is earned riding: challenges, gold bolts, secrets, tutorial
  lessons, banked combos (what you've already done is paid for once). It shows beside the score.
  The **Float Shop**, the building west of the plaza, opens its door to supporters: rails (Slab,
  Fang, Lattice), footpads (Flat-out, Deep concave, Kicktail, Spoon), fenders (Fenderless,
  Ribbed, Mud guard), bumpers (Block, Skid plates), tire treads (Slick, Zigzag, Trail knobs), each
  tried on your board before you buy it. What you buy is in the board editor, with the colours.
  Looks only, and drawn inside the stock board's outline below the deck: what touches the ground
  is where it always was.

- **Ghosts.** Record a run (pause menu › Ghosts), then ride alongside it: back to where it
  started, 3, 2, 1, and a see-through rider on a see-through board rides it beside you. Ride
  with it and record to race it. Three kept per level, and as files to save and load (send one
  to a friend). The Low graphics preset draws them in one flat colour.

- **Multiplayer** is in the main menu, locked: coming soon.

- Phones: the main menu scrolls on a screen held sideways when it's longer than the screen.

- **Level editor: build your own lot.** In the main menu. Start from the lot as it is (every one
  of its features yours to move) or an empty one, inside its wall.
  - **Put things in it:** boxes and manual pads, ledges, curbs, bonk blocks, kickers, tabletops,
    drops, rails and down rails, and the lot's bench, planters, cars and shed. Click (or tap) a
    kind, then the ground; things snap to a grid and to what's beside them. Pick one to move it
    (drag it, or the arrows), turn it (`R`), make it longer, wider or higher where it can be,
    copy it, take it away; undo and redo all of it.
  - **The sim decides:** nothing past the wall, nothing on the start, nothing over anything
    else, ramps no steeper than 18° (a higher kicker gets longer). A ghost shows green where the
    next one will go, red where it won't, and why. What's drawn is what the sim made of it, so
    it's solid exactly where you see it.
  - **Ride it** from the start, and come back to it (✎, `` ` ``, or Edit the lot in the pause
    menu).
  - **Kept** in the browser as you build, as many layouts as you like, and as files to save,
    open and share.
  - The sim: a new level, `build` (`src/build.c`), and `sim_api_layout` / `POST /api/layout`
    (server and WebAssembly). Blocks can now have their ramps along x (a block turned a quarter
    turn) and rails can slope (a down rail); the park and the lot are as they were.
    `tools/layout_check.mjs` (in `make test` and `make test-web`) checks the layout is solid
    where it's drawn and rides.

- **Settings are a menu**, in either the pause menu or the main menu, in tabs as a game has them:
  Gameplay · Controls · Graphics · Audio · Refloat. Every setting can be reached and changed from
  a controller (`LB` / `RB` tabs, the D-pad to pick and change) or the keys (`Q` / `E`, arrows,
  `Enter`), as well as by mouse or touch. New in them: one **volume** for everything; the riding
  style, the camera, the view and the ride mode as settings (each still has its key). They came
  out of the side panel, which now keeps what's about the level you're in.

- **Syler, unlockable riders, a board editor.**
  - **Syler** rides first: long dark hair down the back, lighter at the ends; a striped linen
    button-up with its collar open; teal bead earrings and a fine gold chain; a camera on a strap
    round the neck. At the sim's stock weight. New players start as Syler.
  - **The other riders are unlocked** by doing things: the tutorial's lessons, challenges, the
    park's laps and street goals, gold bolts. Their card says what and how far along you are;
    "UNLOCKED" comes up when one opens. What you've already done counts.
  - **Board editor:** designs, or each part's colour and the rails' finish, on the board turning
    on screen; Gold, Chrome, Glow and Hazard designs are unlocked by the big goals (every bolt,
    every challenge, every secret).
  - Body: a button-up shirt with an open collar, long hair down the back, jewellery and a camera
    are new looks any rider can have (`web/human.js`).

- **Refloat's settings, all of them, work in the page's editor.**
  - **Lists and switches the right way round:** the editor had VESC Tool's enum and bool types
    swapped, so every LED colour and mode was a checkbox (Black or White, no Knight Rider) and
    every on / off setting an empty list. Colours (all 32), LED modes (Knight Rider, Felony,
    the rainbows...), transitions, the remote type are lists again, switches are switches.
  - **Values stay as written:** decimals went to Refloat truncated (9.9 arrived as 9.89, so
    most typed values came back "changed"), and a few settings whose limits are wider than
    what they're sent in wrapped round (an ERPM of 82950 came back 17414, `ki` 0.4 negative).
    Now values are rounded to their step and kept in what they can carry; an LED colour or mode
    that names nothing is refused, not stored (Refloat indexes its tables with them). Writing
    with nothing changed moves nothing.
  - Imported VESC Tool files get the same checks (`true` / `false` read as switches).
  - **The board has LEDs:** a status bar across the fender and light bars in the nose and tail
    bumpers, drawn from what Refloat really paints, so a colour or a mode shows on the board as
    soon as it's written. Changing the LED hardware (counts, order) restarts the sim's Refloat
    to use it, keeping the rest of the tune; Defaults leaves the board's LED hardware alone.
  - The sim's own tune (a little Turn Tilt) is set up with the board, its first boot: a restart
    or a level change no longer puts it back over what you've set.

- **Levels.** The game was one hard-wired park; now a level is an entry, and there are two.
  - **Level select:** **Level** in the main menu and the pause menu (and "Change level…" in
    the side panel) lists the levels, each with one count of what you've done there (things
    done of things there are) and its parts: challenges, gold bolts, secrets. Keyboard,
    controller, mouse or touch. The loading bar follows a level load; the level you last
    played is where the page opens next time; `?level=<id>` opens one.
  - **The Lot:** a second, small level: flat asphalt behind a wall, with a manual pad, a curb
    island, a tabletop, a drop, a ledge, a flat bar and a long rail, a bonk block, a shed (and
    the way onto its roof), cars. Four places, eight challenges, eight bolts, a secret.
  - **Progress is per level.** Challenges, bolts and secrets are saved under each level; what
    you had before (all of it the park's) is taken over the first time, nothing lost. The side
    panel's Places, Challenges, Gold bolts and (new) Secrets sections show the current level's.
  - **The park is unchanged:** the same places, challenges, bolts, secrets, tours and
    tutorial, and the same ground to the last number (its terrain, a scripted ride and both
    tours' frame digests are identical to before the change). The tutorial and the tours are
    the park's: choosing them from the lot goes there first.
  - **Under the hood:** the sim takes `terrain=<level id>` (`park`, `lot`, or `flat`, the bare
    test ground, as before) and reads everything about the ground from that level's row of a
    table (`src/level.h`); the page's side of a level is `web/levels.js`. New checks hold every
    level to the same things on the real sim (`tools/levels_check.mjs`) and ride the lot's
    lines to complete its challenges (`tools/lot_lines.mjs`).
  - A failing controls, tour, tutorial or levels check now fails `make test` / `make
    test-web` (piped to `tail`, a check could fail and the build still pass).

- **A title screen, a main menu, riders to pick, a tutorial.**
  - **Title:** the name over the park, with a loading bar that follows what's really loading
    (the engine, the sim, then the park piece by piece), then "press any key". `?notitle` skips
    it.
  - **Main menu:** Free ride · Tutorial · Rider · Feature demo · Settings. **Pause** (`P` /
    `Esc` / `Menu` / ⏸) is a menu now too: Resume · Tutorial (or skip a lesson / end it) ·
    Rider · Main menu. Keyboard, controller, mouse or touch.
  - **Riders:** eight, each with their own build, clothes, hair, helmet / beanie / cap, shoes
    and board colours, picked on a select screen with the rider turning in the park and a stat
    card. They differ under the hood in weight only, and the card shows what that does as
    measured in the sim (not much): no invented skill numbers. Replaces the Male / Female
    setting (which carries over to Mack / Juno).
  - **Tutorial:** twelve lessons on the real board, from stepping on to a 180, each ticked off
    by what you actually do. Skippable lesson by lesson.
- **The rider looks like a person in clothes.** They were a one-colour top and one-colour
  trousers with two dots for eyes. Now the clothes are drawn: hoodies with a pouch pocket and
  drawstrings, zipped jackets, a plaid flannel, tees with a print, jeans with seams, pockets
  and worn thighs, joggers, cargos, chinos, leggings; short sleeves and shorts show bare arms
  and legs. Eyes have an iris, a pupil and a lid; there's a mouth, colour in the cheeks,
  strands in the hair, and the shoulders are rounded where the sleeve used to stand out of
  the body like a cut pipe.

- **On foot, a pass over the controls** (against how the skate games do it: you carry your
  board, you set a marker and retry a line, a jump is steerable and forgiving).
  - **Your board comes to you:** `X` / `E` on foot (the "board" button on a phone) sets it down
    at rest beside you, wherever you left it. There was no way to get it up onto a roof you'd
    climbed to, or back after it rolled off, except walking to it (`R` takes you to it).
  - **Session marker:** hold D-pad ↑ / `K` / hold ⌂ to set it (a ring painted on the ground);
    `View` / `Backspace` / ⌂ comes back to it, board and you. Until then it's the start.
  - **Jumps:** the stick steers a little in the air (a standing jump could go nowhere); an edge
    nearly cleared is stepped onto instead of stopping you dead in mid-air (a jump at the 40 cm
    ledge, which walking stepped straight up; the 75 cm platform with a run-up).
  - **On a phone:** drag on the view to turn the camera (there was no way to on foot); on foot
    POP is RUN (sprint), "off" is "board", A reads "jump" or "get on"; riding, A reads "hippy"
    on the ground and "varial" in the air.
  - **Animation:** a step up or down (a kerb, a box, a bench) is taken over a stride, not
    snapped in one frame; landing, the knees give and the arms come forward; in the air the
    knees tuck going up and the legs reach for the ground coming down; standing, the arms hang
    and the chest breathes (they stayed in a runner's carry); a sprint leans further and lifts
    the knees.
  - Holding the heel lift at speed now says why nothing happens (Refloat's dismount is for
    walking pace).
  - The controls table said `R` puts the board beside you; it takes you to the board.
- **Popping again and again no longer throws you.** Holding the crouch again in the air (POP
  held straight after a pop, loading the next one) landed an ordinary ollie on fully bent
  knees, which bottomed out: "Bailed the landing!" on every second ollie in a row. A small
  landing that bottoms out with a couple of m/s left is now sat through; a big one (4 m/s and
  up, a metre's drop) still goes if you crouch too early or not at all: its timing is the skill.

- **Things to ride on the side trails.**
  - Four small dirt kickers (tabletops): two in a row across the south-east lawn, one round the
    north-east lawn, one in the field west of the fountain. Roll over them slowly, or take off
    the lip at speed and come down on the landing. Part of the ground, sampled finely.
  - A fallen log across the north-west lawn's trail, its top 13 cm up: a bonk like the bonk
    blocks (hit it at speed and you hop over; pop and you're launched; too slow and it throws
    you). Bark, moss, broken-off branches, rings in its ends.
  - Roots across the trails where they pass the trees: a few centimetres up, slippery. The
    board rides up over each one without being thrown off it (their slope isn't taken as a
    ramp's: a soft tire swallows a root).
  - Tests: each kicker rolled over at 8 km/h and jumped at 22, the two in a row at 20; the log
    bonked, popped and ridden into too slowly; the roots at 8, 16 and 24 km/h.

- **The playground is solid.** You rode and walked straight through the slide and the seesaw.
  - The slide is a block with a ramp in the sim: a tower 1.2 m up, its chute down the south
    side at 17 degrees. Ride down it off the tower, or up it with a run; on foot, `Y` at the
    ladder on its north face climbs up, and you can walk down the chute. Its side stops you.
  - The seesaw is a plank of ground that tips under what's on it: ride (or walk) up the end
    that's down, and past the pivot it comes down the other way under you. Back over it the
    other way does the same. Wide, bare, lying north-south with a clear line at both ends
    (north, between the swings' two frames).
  - The swings' seats hang the right way: along the beam, a chain from the beam to each end,
    swinging across it (they hung end-on, their chains from the air either side of the beam).
  - "Playground" in the side panel's places puts you south of the seesaw, facing up it.
- **Side trails.** Ten lines of dirt singletrack, 430 m, off the paving, the path and the main
  trail and through the lawns: between the trees of the grove by the fountain, between the
  picnic tables and through the field, over the big hill's shoulder, through the playground
  and the steel arch, past the park map, the barbecue, the gazebo and the garden, round the
  lawns outside the main trail. More grip than the grass beside them (0.65 against 0.45). No
  tree, bench or bush moved for them (a test counts them); rocks beside each.
- **The fountain.** A moulded rim with a coping, a mosaic floor with coins under clearer water,
  a pedestal and a dished bowl brimming over in a falling sheet, foam where it lands, a jet
  1.6 m up out of the bowl and eight jets arcing in from the basin. Half the drops on Low.
- Fixed:
  - the steel arch stood on a concrete plinth you rode through: gone, its legs into the lawn;
  - a lamp post stood in the fountain's basin: out at the edge of its plaza (in the sim too);
  - two benches at the fountain and the two at the basketball court had their backs to it;
  - two cones by the wet paint stripe that couldn't be knocked over stood inside the two that
    can: gone;
  - the test that the fountain's rim stops you was stopped by a bench first: it comes in
    between the benches now.
- The flag on the flagpole is the trans pride flag.

- **The ski run comes down to the fence.** A strip of snow from the big mountain's snowfield
  to the picket fence (the ground, the mountains and the grass blades all agree where it is),
  the chairlift beside it from a station just outside the fence to the top. The riders carve
  down to the bottom, slide over to the station, wait their turn, sit on a chair and ride back
  up, then set off down another line.
- **Faster.** The frame was limited by the number of draw calls, not by the graphics card's
  fill: a third to nearly half fewer now, and about a quarter less time a frame (1920 x 1080,
  High: the plaza 6.6 to 5.1 ms, 470 calls to 276; the lawn 8.4 to 5.9 ms, 725 to 407).
  - Materials made with the same settings merge (each part of the scenery made its own); a
    mesh with a material per face (buildings, signs) is taken apart and merged by material.
  - Every tree's and bush's leaves are one material, their greens baked in as they merge.
  - The board's 38 parts are a handful of meshes; a squirrel, a duck and a gold bolt one each;
    the birds two instanced meshes; the clouds one mesh (a hundred sprites); the fence's
    pickets and their points one shape, in bigger tiles; all the graffiti on one texture sheet.
  - The ground and the far hills read their textures from above only (a third of the reads).
  - Ambient occlusion at half resolution from 1280 x 800 up.
  - Particles, leaves and sparks do nothing while none are in the air; which small things cast
    shadows is looked at every fifth frame.

- **Fixed: a phone kept showing the old build of the website.** Each published build's code is
  now under its own address (`b/<hash>/`), so reloading the page reloads all of it, not a
  ten-minute-old cached copy of some of its modules; and the page checks which build is current
  as it starts, and when you come back to its tab, and reloads itself once if it's behind.
- The snowboarders' lines are all worked out as the park loads, not one each time a rider sets
  off (a stutter every few seconds on a slow phone).

- **Puddles are slippery now.** The water on the paving and the mud in the trail's low spots
  are in the sim (`PUDDLES`, src/terrain.c): about two thirds of the dry ground's grip in them
  (wet asphalt 0.61, mud 0.44). Riding through upright is fine; carving or braking hard in one
  isn't. The page draws exactly those patches, and the HUD names the ground "wet asphalt" or
  "mud" in them. Three that lay on the scripted tours' lines were moved off them.
- **The mountains, rebuilt** (web/backdrop.js). The dark, scalloped "shadows" on the hills and
  the two needle-sharp green peaks were the park's own ground: past the fence the sim's rise
  climbs to 94 m at the corners of its square, and those corners stood through the mountains,
  casting and catching shadows. They're sunk under the backdrop now; the clouds' shadows are
  softer edged and fainter on the far hills; the hills take no shadow maps. In their place:
  rolling foothills, a ring of far snow-capped peaks, one big snow-topped mountain, coloured
  per pixel (meadow, forest, rock, snow by height and slope).
- **Out there:** six thousand trees on the slopes; fifteen villas on terraces (tiled roofs,
  shutters, pergolas, cypresses, a pool here and there); a chairlift up the big mountain with
  chairs going round, snowboarders carving down the snow and leaving tracks; a yeti that
  stands up from behind its rocks for a look round (look straight at it); a light aircraft
  circling over the hills towing a rippling FLOAT ON banner, with its drone in the world sounds.
- **Models:** trees with flared, leaning trunks and crowns of separate leaf clusters in several
  shades; buildings with a sill, head and jambs to every window and glass in them that reflects,
  corner pilasters, courses at each floor, balconies up the tower, drainpipes, a doorstep and a
  sign over each door; cars in three bodies (saloon, estate, people carrier) with pillars, door
  seams, handles, mirrors, plates, a grille and roof bars.
- **Phones:** the injury report is a short card along the top (an eighth of the screen, clear
  of every button; a tap puts it away): it was a third of the screen, over the buttons you get
  up with. "Tap for sound", not "Click", on a touch screen.

- **The ground reads as a real place.** On the paving: puddles and damp patches with the sky in
  them (a splash going through, spray off the tire, a wet track that dries behind you), long
  tar-sealed cracks, a dark skirt of grime where blocks and walls meet the ground, oil in the
  parking bays; painted bays by the cars and in the south lot, a road round the plaza (dashed
  centre line, edge line), a stencil in the middle of the plaza, chalk hopscotch by the court.
  On the lawns: blades of grass round you (moving in the wind, pressed aside by the tire and
  your feet), worn through to the soil under benches and swings, along the short cuts across
  the grass and round the trees; fallen leaves, twigs, cones and mushrooms under the trees;
  pebbles on the gravel and the trail. Only looks: surfaces and grip are unchanged.
- **Things you can knock about:** a basketball on the court and a football on the lawn (kick
  them running, ride into them; jump with the ball at your feet near the hoop and it goes up
  at it), traffic cones (the two by the wet paint and more) that tumble and lie where they
  fall, cans and cups round the bins, the swings (through them and they swing; the wind stirs
  them) and the seesaw, pigeons that walk about pecking and take off when you come at them.
  Each with its sound. Their physics is the page's own: they don't slow the board.
- **Graphics:** clouds' shadows drifting over the park, leaves and grass moving in the wind,
  ripples on the fountain's water, an airliner's trail crossing the sky now and then. A new
  setting, Graphics → Grass and small things (Off on the Low preset, Some on Medium, Lots on
  High); the Low preset's ground shader reads fewer textures a pixel.
- **A few things hidden round the park** to find.
- **Fixed:** adaptive resolution no longer sinks to 60% when the frame rate is held down by
  something else (a 30 or 50 Hz display, a phone in low-power mode): a step down that buys
  nothing is taken back. The local server answers HEAD requests (it logged a 501 in the
  browser's console on every load). The butterflies' drift no longer depends on the frame
  rate. Fifty console warnings a load from the trees' geometry are gone. A graphics setting
  added after yours were saved now takes your saved preset's value, not High's. Rebuilding the
  park (changing Ground detail, or the grass setting) frees what the old one held on the
  graphics card: each rebuild used to leave some 200 geometries and 30 textures behind. The
  tall grass tufts' back faces no longer render black.

- **More round the park**, where it was empty: a south lot with a stair set to ride off (up a
  ramp at its back), a ledge and light poles; a basketball half-court with benches on the west
  lot; a playground (swings, a slide, a seesaw, a sandbox), a community garden (raised beds, a
  shed), a gazebo with a picnic table and flowers round it, a barbecue spot, a polished steel
  arch among boulders, a flagpole (its flag waves) in a flower bed, and a park map, on the lawns.
  All solid where they stand; the trees already there stay where they were.
- **World sounds** (Sound → World sounds, on by default): the wind (rising with speed, and in
  the air), birds in the park, the fountain (louder as you near it, from where it is), the town
  far off and the odd car going by; the tire on each surface (a low rumble on the paving, the
  pavers' joints, gravel crunching, dirt, grass), a scrub sliding (a faint squeal in a hard slide
  on the paving); footsteps by what's underfoot, a thud landing on foot, a clank per ladder rung.
- **Skid marks:** black rubber where the tire slides on the paving (a real slide: not at walking
  pace, nor while you catch your balance after a landing), ruts in the dirt (and a faint
  track just rolling on it), torn turf on the grass (pressed flat rolling), scuffed gravel, pale
  scratches where a bumper drags. They stay a minute or so, then fade.
- **What the tire throws up:** dirt and its dust, gravel, bits of grass (more the faster, and
  sliding), tire smoke in a hard slide on the paving, a burst landing or crashing on soft ground.
- **Every Refloat setting in the page** (Refloat tune → All settings): VESC Tool's Refloat Cfg
  pages, built from Refloat's own description (names, limits, units, help), one write for all
  your changes, Defaults and Undo, a search, a phone layout. In the browser-only version too.
- **VESC Tool files in and out:** import a Refloat config saved from VESC Tool (Save XML) to ride
  your own board's tune; export one to load onto your board (Load XML). Motor and app configs
  are refused; settings another Refloat version doesn't share are skipped and counted.
- **Faster drawing:** the park's static scenery merged by material (1,157 meshes into 151), the
  flowers, grass tufts and fence in tiles that drop out off screen or past where they fade, the
  shadow maps drawn once a frame (not again by the ambient occlusion pass), small things'
  shadows only near you. High: 1,745 draw calls a frame down to about 600-800, with shadows
  reaching six times as far; Low: about 270.
- **Shadows across the park:** on High, three cascades (sharp under the board, out to 160 m:
  the trees and buildings over the way shade the ground too); the far ones redrawn every 2nd
  and 4th frame.
- **Adaptive resolution** (Graphics, on by default): drops a little while the frame rate does,
  and comes back. And the dedicated GPU on a laptop with two.
- **Reflections of the park** in steel, car paint and the board (captured once as it loads),
  not only the sky.
- **Contact shadows** under the board and your feet; **motion blur** round the edges of the
  view at speed (Graphics); a touch more contrast; ambient occlusion at half resolution on
  phones and very big screens.
- **Under the parking garage's decks** the sky's blue light fades out, the ceiling lights' warm
  fill in its place (the decks' shade came out blue once shadows reached them).
- **The fountain:** no more jagged edges round its rim (the ground's grid under it is flat now,
  the stone its shape). Y climbs onto its rim from any angle, down into the water, and Y at the
  bowl in the middle puts you on top of it (1.65 m).
- **Bushes:** none of them solid now (the ones round the skate park were): ride and walk
  through them. Going through a bush or a tree's low leaves rustles, and leaves fly off.
- **Y climbs, A jumps (on foot):** Y (C on a keyboard) grabs a ledge and climbs up, vaults a
  bar or a low wall, and gets you on a ladder; holding it in the air grabs a ledge you reach.
  A is just a jump now.
- **Ladders, by hand:** Y at the foot (or at the top, from the roof) gets you on; then the stick
  climbs, up or down, and you hang there when you let go. A jumps off backwards.
- **Walking off a roof, you fall:** walking off an edge used to snap your feet straight to the
  ground below; now you step off and drop (and from a roof, go down).
- **Feet on the roofs:** the roofs' slabs were drawn 30 cm above where you stand, so feet sank
  into them.
- **Solid rooftop units:** the air handlers on the roofs were only drawn; you walked into them.
  They're solid now, and clear of the ladders' tops.
- **Parking garage pillars:** solid now, in the walls' line (you rode through them before).
- **Ride off the garage roof:** a 4 m gap in the roof's east parapet; ride off it, 4.5 m down.
- **The foot plant, done right:** the back foot steps off backwards onto the ground behind the
  tail, the front foot stays on its pad pressing the nose down into a nose grind, and the board
  swings round the front foot (it used to turn about the axle, the planted foot turning with it
  and passing through the deck). As the board comes round, the back foot scoots after it in
  quick little steps; at 180 it steps back onto the back pad. You stand tall through it, the leg
  on the nose pad nearly straight, pressing down. Riding switch it's the same: the foot on the
  nose's sensor pad stays on and presses, the one on the tail pad steps off.
- **Ankles:** the bottom of the leg stays with the shoe and the shin bends above it, so leaning
  into a carve no longer pushes the shin through the laces.
- **Shoes the right way round in a hippy jump** (and standing beside the board): they were
  turned back to front.
- **Feet in the heels of the shoes:** the leg comes down over the heel, and the shoes sit centred
  across the pads.
- **Flight Fins is just how it works now:** the option's gone; your feet always stay on the pads
  in the air.
- **Ladders up the buildings:** the corner shop (6.5 m), the tower (15 m) and the west building
  (7.5 m) each have a steel ladder. On foot, walk into its foot and you climb it hand over hand
  and step off onto the roof; on the roof, walk out over its top and you climb down. (Or step off
  the edge: from 15 m that's a lot of broken bones.)
- **Gold bolts to find:** 26 hidden round the park: on the features, in the bowl, on the trail,
  under and on top of the garage, up on the roofs, and a few only with a jump (over the gap, over
  the hippy bar, over the fountain). Ride or run through one: a chime, the count, and where it
  was. They stay found in this browser; the side panel has the tally and "Hide them again". The
  demos don't pick them up.
- **The camera follows you in a crash:** it tracks the body as it tumbles (behind it, along the way
  it's flying), not the board left behind.
- **Broken bones:** every part of the body keeps score of what it hits in a crash; past each
  bone's limit it breaks (a snap, a red flash naming it, the moment slowing for a beat). Once
  you're still: an injury report with the broken bones marked on a skeleton, a bail score, the
  hospital bill and your best bail. A fall from a height or a hard slam breaks things; a tumble
  at riding speed mostly bruises. (Looks and score only: you get up and ride on.)
- **No more flying ragdolls:** a crash's body sometimes went wild and launched itself into the
  sky (the solver kept limbs out of the chest too hard, fighting the arms' and legs' lengths and
  pumping in energy). It's soft now, a limb tucked in at the start is moved out before anything
  moves, and no part of the body can ever go faster than the crash threw it plus what falling
  gives it.
- **Crashes land on everything:** the body now lands on and bounces off the ramps' slopes, the
  low blocks (the manual pad, the bonk blocks), the garage's decks, walls and columns, and the
  tree trunks; it used to fall through them. Lying still for a second, it settles (no more slow
  spinning on the spot), and the camera holds still instead of circling it. The torso keeps
  its width when the arms flail across it.
- **Slams break bones:** a wall, a block's side or a bar takes the whole hit (you can't roll out
  of it), so they count harder than the ground: into the shop's wall at 18 km/h breaks a wrist,
  at 28 a dozen bones.
- **Bailing too fast goes down:** jump off a hippy jump in mid-air, or come off a board going
  ~22 km/h or more, or drop ~2 m onto your feet, and you can't land it running: you go down in a
  tumble (the ragdoll, with its injuries). Slower, you still land and run it out. (Stepping off
  on the ground that fast already threw you.)
- **Broken bones, tuned:** a tumble at riding speed bruises, ~35 km/h breaks about one bone, a
  2 m drop two or three, the garage roof half a dozen; every real crash ends in a report.
- **The pump track sits in its own lawn:** grass in the infield and round it, the asphalt ribbon
  of the track through it with a concrete edge. (A corner of a round field used to lie across its
  east berm, and it was asphalt all round.)
- **Park furniture:** benches (each with a bin), bins and bushes on the lawns round the skate
  park, just off the asphalt. They're solid, like the lamps.
- **Detail in the ground:** concrete curbs where the asphalt meets the lawn, patched repairs and
  old stains in the asphalt, the odd manhole cover and drain grate; and no more faint outlined
  rectangles round the pump track, the bowl and the mini ramp.
- **Fewer glints in the distance:** thin details fade out far off, glossy paint, glass and the
  fountain's water are less mirror-like, and no single bright pixel can flash through the bloom.
- **The rider is a person now:** one smooth body that bends at the knees, elbows, hips, waist and
  neck (no more ball joints), a head with a face (eyes, brows, nose, lips, ears) and hair, and
  hands. It follows the same riding, running and crash poses as before. **Male or female** in the
  side panel (Graphics > Rider): different builds, hair (short, or a ponytail) and clothes.
  Rounded sneakers (a toe box, a padded heel and collar, laces, a rolled white cupsole) planted
  on the pads, tipping with the legs in a crash. Knees and elbows fold about a hinge and keep
  their shape bent; the shoulders blend into the arms; the hips and seat move with the legs; and
  the hands have a palm, fingers and a thumb.
- **A new look:** a sky that lights the scene (soft fill from above, the ground's bounce, the
  sun in reflections), sharper and wider shadows, ambient occlusion in corners and under things,
  a touch of bloom, haze into the distance, and colour grading. Asphalt, concrete, pavers and
  grass have real texture, in world space (no stretching on ramps and slopes): aggregate, cracks,
  stains, slab and paver joints, grass blades, dry patches.
- **The rider:** tapered limbs, a shaped torso, a heather hoodie and denim with a weave, skate
  shoes with white soles, a face that reads which way it looks.
- **Trees, shrubs, rocks and mountains:** leafy crowns in clumps, ragged pines, lumpy rocks;
  forest and bare rock on the mountains; bladed grass tufts; cars with shaped bodies, clear-coat
  paint, glass and alloy rims.
- **Graffiti:** pieces, throw-ups and tags (all generated, made-up words) on the skate park's
  blocks, the buildings and the garage.
- **The ground's edges:** where asphalt, grass, dirt, gravel and paving meet, the edge is now
  crisp (ragged where it's natural), not a metre-wide smear; trees grow only in the grass, and
  flowers and grass tufts stay a metre clear of paths and paving.
- **No more sparkles in the distance:** the picket fence, flowers and tufts fade into the
  landscape instead of twinkling, and far-off ground detail softens instead of glinting.
- **Graphics settings** in the side panel: a quality preset (Low / Medium / High), or set
  shadows, resolution, ambient occlusion, bloom and ground detail one by one. They apply as you
  change them and are saved in your browser. Phones default to Low (`?gfx=low|medium|high` still
  picks a preset).
- **On touch screens:** the duty bar shows under the speed (how close you are to pushback). On a
  tablet or an unfolded foldable the controls are a size up and sit where your thumbs are (spins
  and drags just above each thumb, not up at the top), and it no longer asks you to turn the
  screen sideways; only a phone held upright does.

- **Grind balance:** on a rail or ledge slide a meter shows your balance, tipping on its own (more
  the longer you're on it); hold it with the left stick left / right (the needle goes the way
  you're tipping, push away from it). Let it go all the way and you hop off the grind onto your
  line, no crash.
- **Into a rail at an angle:** come at a bar at 45 degrees, the nose already under it, and grind as
  the tire hits it: you go into a rail slide instead of being thrown.
- **The hippy bar on foot:** only sprinting into it knocks you down (running, it stops you), and
  then you fall as a ragdoll, over it, instead of snapping to the ground.
- **A board stopped under the hippy bar:** hopping back on, it's pulled clear first; it used to
  throw you off again every time.
- **Signs:** the posts are at the ends of the boards again (they were mirrored), and the signs'
  collision matches.
- **A street line** south of the plaza to chain tricks: a roll-in deck, a kicker onto a manual pad,
  a grind ledge and a hubba to grind down beside it, into the flat bar, the curb, across the plaza
  and up the drop. "Street line" in Places starts you on the roll-in. And a **funbox** in the
  plaza's north-west: ramps both ends, every edge grindable.
- **Lamp posts, signs and rocks are solid** now, like the trees: ride into a post slowly and you
  push off it, faster and you hit it; on foot you stop at them. A few that stood right on the
  lines people ride (one behind the hippy bar, the skate park sign in the gap's run-in) moved.
- **Smoother ground:** where a flat lot was cut into a hill (the garage's lot against the big hill
  east of the plaza, the pump track, the fountain's plaza) the edge was a cliff, up to 5.5 m in
  3 m; it's a bank now (at most ~18 degrees).
- **No more grass through the ramps:** grass and flowers stay off the blocks and their ramps.
- **Your own combo sound:** in the side panel under Sound, choose an audio file (up to 1.5 MB) and
  it plays when a combo banks instead of the built-in one. It stays in your browser only;
  "Built-in" goes back.
- **The mouse turns the camera:** drag on the view. On foot it turns freely; riding it moves the
  camera round the board, like the D-pad.
- **The camera** now also stays out of the parking garage (walls, decks, columns) and the trees.
- **Vaulting walls:** jump at a narrow wall up to chest height (the garage's low walls, a fence)
  with ground beyond and you vault it; a parapet with a drop behind it you don't.
- **Ledge slides from on top:** riding along the top of a block near its edge, grind pop off onto
  the edge.
- **The ragdoll's** knees only bend forward and elbows back, and its limbs stay out of its body.
- **Rolling off a lip** the board's tail is drawn resting on the edge as it drops, not through it.
- **The save meter** for falling forward or back points the way you're falling, like every other
  meter (it pointed the other way, so the input looked inverted); push away from the needle.
- (The site's build uses current GitHub Actions on Node 24.)
- **Ledge slides:** grind pop alongside a ledge, the manual box, a bench or a platform and the
  deck lands across its edge and slides along it, like a rail. The sides of the ramps (the drop,
  the gap, the tabletop) slope, and so does the slide: gravity slows you going up one and speeds
  you down one. They're "Ledge slide" in the trick list.
- **Climbing and vaulting on foot:** jump at anything from knee height to about 2.2 m (the drop
  platform, a car, a picnic table) and you grab its edge and climb up onto it; jumping into one
  grabs it in the air too. Jump at a bar up to chest height and you vault over it.
- **Bars on foot:** a low one you step over, a higher one stops you like a railing; only running
  into one flat out knocks you over (it used to knock you down at a touch). Riding, the 36 cm rail
  can't be ridden through any more: it hits your shins.
- **More realistic running:** about half a second to a run, a stop in about 0.7 m, quick pivots
  standing but wider arcs at a run, and a lean into turns of at most ~12 degrees.
- **The ragdoll** falls against bars and rails instead of through them, can't fold its legs, arms
  or spine flat, and settles instead of twitching.
- **Fixes:** getting up after a crash under a bar no longer throws you straight back down, over
  and over (the board's dragged out from under it first). Rolling slowly off the drop, the tail
  no longer hooks the lip behind and hangs there, or flips the board. Running past walls, the
  body no longer clips into them (it has a width now). A nose hook hooked a little high no longer
  drops off. The camera no longer flickers down in the gap, and stays out of a building you're
  standing right against.
- **Running around on foot** feels like a third-person game now: push the stick (or WASD) and
  you turn to face that way and run, relative to the camera, instead of tank controls (forward
  plus turning on the spot). Quick to a run (~0.25 s), stopping in under half a metre instead of
  sliding about 3 m, and you turn round on the spot to go the other way. The camera stays put
  while you run across the view and swings round behind you slowly as you run away from it; on
  a gamepad the right stick turns it. Stepping off a rolling board you still run it out. On the
  keyboard, WASD respond at once on foot (riding they still ease in).
- **The runner's body moves like a runner's:** it leans into turns (more the faster and tighter),
  forward as you speed up, and sits back with the feet planted ahead and the arms out when you
  stop hard. A 180 is a quick pivot, leaning into it, rather than a snap round; the head and
  shoulders turn into a turn ahead of the hips.
- **Walls:** ride into a wall (anything above the knee: a building, a car, the platforms, a
  picnic table) at up to about 12 km/h and you put a hand out and push off it: the board
  rolls back the way it came. Creeping in, the hand stays on the wall. Faster than 12 km/h,
  "Hit the wall!": you're thrown into it. Only the speed *into* the wall counts: come in at an
  angle and the hand turns you off it and you ride on along it, even at speed. The rider's
  shoulders, not just the deck, now meet a wall at an angle; the deck's nose meets one before
  the tire does (it used to poke into it); and a crashed rider falls against walls instead of
  through them. Tree trunks count too. A wall lower than your chest (a picnic table, the
  garage's walls) gets a hand on its top edge, bending down to it.
- **Knee-high stuff** (ledges, benches, boxes): the tire meeting one slowly bounces back off it a
  little instead of stopping dead. A riderless board (after a crash) rolling into one stops at
  its face; its nose used to be shoved up the face hard enough to kick it away or wedge it.
- **Never stuck inside things:** if the tire or the deck ends up inside a block, a wall or a car
  (after a crash, a pick-up, a pivot beside it), the board eases back out. Getting up or picking
  the board up puts you on whichever side of it is clear, not inside a wall or up on a roof.
- **No more highsides.** The tire gripping back after a slash or a slide still jolts you
  toward the outside of the turn, but you always ride it out: no save meter, no crash.
- **Camera:** it no longer goes inside buildings, cars or platforms. With a wall behind you it
  comes in and looks down over your head, then eases back out as you ride away.
- **Combo sound:** banking a combo now plays a punchy "chk-a-BOW!" (two clicks and a brassy hit)
  instead of the little arpeggio. It gets bigger and brighter the longer the combo is, with a
  sparkle on top from 4 tricks.
- **Touch controls** for phones and tablets: a floating lean / carve stick on the left; POP
  (hold to crouch, let go to pop), the spins, drags, varial, plant, heel, grind and jump-off as
  buttons on the right; pause, back to start, camera, fullscreen and the menu along the top. They
  switch on by themselves on a touch screen (or with `?touch`), and they drive the rider through
  the same code as a gamepad, so every trick works the same way.
- **Gamepads:** when the browser lists more than one (Steam Input, DS4Windows or a DualSense
  driver add a virtual pad), the sim now uses the one you touched last instead of the first in
  the list. The HUD says "press a button" until the browser has shown it a pad.
- A note asking for support on Patreon, once, after a few minutes of riding, when you've
  stopped (it pauses the sim while it's open). "Maybe later" asks again after a long ride; "Don't
  show this again" or following the link ends it. There's also a link in the side panel.

## 0.1.0-beta.2: a rider with legs

Much more of the riding now comes out of the physics instead of scripted moves. Expect it to
feel different, especially pops, landings and bonks.

**Your legs**
- The rider stands on knees that bend: a spring between body and deck, as strong as legs are.
  Bumps load them and landings are absorbed in them.
- **Landings:** crouch as you touch down to absorb on purpose. Crouching too early leaves less
  bend for the landing; not crouching gives less strength and bend. The good / great / perfect
  rating is how much of your bend the landing took, not a timing window.
- **Pops:** the pop is your legs pushing you up from the crouch; the board (feet in the fins)
  comes with you when they're straight, about 0.2 s after the flick. The deeper the crouch,
  the bigger the pop. **Pop a little before a lip, not at it.**

**Carving and slides**
- The board's roll is a balance of your ankles against the tire's round profile: it leans in
  with a little lag and rights itself when you let go.
- The tire sticks and slips: past its grip it slides on less grip, then bites again. A
  crouched carve past grip drifts.
- **Highsides** come from the tire biting back after a slide (harder the faster you go and the
  grippier the ground): no longer a speed rule. On slippery ground a fast slash washes out
  instead.

**Tricks**
- **Bonk blocks:** the hit is simulated (the tire squashing on the edge kicks the board up).
  With no pop you hop over from ~16 km/h and get stopped slower; **pop as the tire reaches the
  block** for a real bonk launch.
- **The gap** has kickers at its lips instead of bonk blocks: ride off and fly, no pop needed.
  The nose hook window is ~20–23 km/h.
- **Hanging on the lip** is held by the tire gripping the face and your weight on the nose
  plate, not a timer: lean onto the lip and drive your front foot down to climb out; lean back
  and you slide off.
- **Curb nudge:** with the tire pinned against the curb, leaning into it makes the motor push
  harder; the wheel climbs when that beats the load on it. Weight onto the nose, a quick dip,
  or the Flight Fins move (front foot down, back foot pulling up) all help.
- **Body varial:** start it with the pop (there's nothing to push off once you're in the air);
  tucked in you spin faster.
- **Rail slides** keep the angle you land at.
- A sideways landing's save is now a lean (left stick), like a highside.

## 0.1.0-beta.1: first beta

The first build for testers. Everything here is new.

**Two ways to run it**
- In the browser, nothing to install: the whole sim, Refloat included, compiled to
  WebAssembly and running in the page. Any OS with a recent Chrome, Edge or Firefox.
- The download (Windows via WSL, Linux), which also takes a VESC Tool connection.

**The core**
- Refloat 1.3.1 runs unmodified against a simulated VESC: FOC motor, battery, IMU (through
  the firmware's own AHRS), a tire with grip and slip, a two-body board and rider. Simple Start
  and Dirty Landings are on.
- VESC Tool connects over TCP and sees a real board: realtime data, tune changes live.
- Three ride modes: Stock, Trick (a footpad fault delay so hippy jumps don't cut the motor) and
  Soft (less motor current, so the nose drags).

**Riding and tricks**
- Ollies, 180s and 360s off the core (triggers), reverts, slashes, body varials, hippy jumps
  and hippy varials, nose and tail drags, foot plant 180s, curb nudges and grinds, rail
  slides, bonks, grabs.
- Trick names, combos and a score from what the physics actually did; park challenges and a
  trick list.
- Big landings: crouch as you touch down for a good, great or perfect landing.
- **Saves:** almost any fall gives you a moment to catch it (a meter shows what to press):
  lean against a highside or wash-out, crouch into a curb or under a bar, lean back from going
  over.
- Off the board: jump off and run, let the board ghost, jump back on.

**The park**
- A street plaza (gap, tabletop, hippy bar, rails, ledges), a mini ramp, a concrete bowl, a
  pump track with berms, a dirt trail loop; timed laps on the pump track, trail and bowl.
- A town: a three-level parking garage you ride up through, a lot, a café, apartments, a
  shop.
- A nature park: lawns, a paved path past a fountain to the trail head, flowers, birds,
  squirrels, ducks and butterflies.
- Foothills and mountains round the park, a white picket fence at its edge.
- Trees are solid: ride into one and you hit it; on foot they stop you. On foot you slide
  along walls and car sides instead of stopping dead, and a jump into something taller than
  you drops you at its side instead of onto its top.
- In the parking garage the camera stays under the deck above you.
