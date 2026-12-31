# Built-in Graphs

Every VFX graph that comes with Photon, in the groups of the resource panel. They are ready to use, and the best way to learn.

Find one in the resource panel under **VFX Graph** and drag it into the scene to play it. The built-in graphs are read-only: double-click one to look inside. To change one, choose **Copy** in its context menu, then where to keep the copy and what to call it.

Variables can be set on the object that plays the graph, or by the [timeline and code](./playing.md). Events are sent from outside, and the effect reacts to them.

## Basics {#basics}

| | Name | What it shows |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/fountain.webp" alt="Fountain" width="96"> | **Fountain** | Glowing dots shot up that change their color as they fall. This is also what a new graph starts with. |
| <img src="/assets/photon2/vfx/graphs/sparks.webp" alt="Sparks" width="96"> | **Sparks** | Bursts of sparks that bounce off the ground and stretch with their speed. |
| <img src="/assets/photon2/vfx/graphs/fireworks.webp" alt="Fireworks" width="96"> | **Fireworks** | Shells that rise with a tail of sparks and burst into stars of their own color. Shows triggers over time and at death. |
| <img src="/assets/photon2/vfx/graphs/vortex.webp" alt="Vortex" width="96"> | **Vortex** | Particles drawn into a whirl. Shows forces that work together. |
| <img src="/assets/photon2/vfx/graphs/ribbons.webp" alt="Ribbons" width="96"> | **Ribbons** | Wandering heads that leave ribbons behind. Shows how a trigger feeds the points of a ribbon. |
| <img src="/assets/photon2/vfx/graphs/mesh_dust.webp" alt="Mesh Dissolve" width="96"> | **Mesh Dissolve** | Particles that sit on the surface of a model and drift off it. Set the variable "mesh" to use another model.<br>**Variables**: `mesh` |
| <img src="/assets/photon2/vfx/graphs/flock.webp" alt="Flock" width="96"> | **Flock** | Parrots that look at their neighbours: keep together, keep apart, fly the same way. Shows particles as creatures with their own animation. |
| <img src="/assets/photon2/vfx/graphs/colliding_balls.webp" alt="Colliding Balls" width="96"> | **Colliding Balls** | Fifty thousand balls that push each other and the blocks, stack up and roll. |

## Fire, Smoke {#fire}

| | Name | What it shows |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/fire.webp" alt="Fire" width="96"> | **Fire** | Flames, smoke, embers and a light that flickers with them, without any simulation of gas. The cheap way to make fire. |
| <img src="/assets/photon2/vfx/graphs/explosion.webp" alt="Explosion" width="96"> | **Explosion** | A flash, a ball of fire, a shock wave, sparks, smoke and pieces of stone, each an emitter of its own. Shows how they are timed. |
| <img src="/assets/photon2/vfx/graphs/meteor_impact.webp" alt="Meteor Impact" width="96"> | **Meteor Impact** | Something burning falls out of the sky and bursts into spikes of smoke. The gas is simulated and lit by a lamp from the side.<br>**Variables**: `comesFrom`, `fallsFor`, `size`, `coldLight` |
| <img src="/assets/photon2/vfx/graphs/cartoon_blasts.webp" alt="Cartoon Blasts" width="96"> | **Cartoon Blasts** | Drawn explosions: a bolt, a ball of fire, then jets of flame and puffs of smoke that are solid meshes. Each blast pushes away what is left of the earlier ones.<br>**Variables**: `secondsBetween`, `reach`, `boltColor`, `ballColor`, `push`, `smokeColor`, `fireColor`, `stoneColor` |
| <img src="/assets/photon2/vfx/graphs/smoke.webp" alt="Smoke Column" width="96"> | **Smoke Column** | A column of simulated smoke. The simplest graph with a Smoke output, and a good one to start from.<br>**Variables**: `color`, `wind`, `thickness` |
| <img src="/assets/photon2/vfx/graphs/tactical_smoke.webp" alt="Smoke Grenade" width="96"> | **Smoke Grenade** | A canister lands and its smoke fills the space around it, walls and doors included. The events "shot" and "blast" tear holes into it.<br>**Variables**: `thrownFrom`, `lasts`, `smokeColor`, `volume`, `ownShots`, `shotFrom`, `ownBlasts`, `blastAt`<br>**Events**: `shot`, `blast` |
| <img src="/assets/photon2/vfx/graphs/burning_gas.webp" alt="Burning Gas" width="96"> | **Burning Gas** | Simulated fire: hot gas that glows, rises and cools down to smoke.<br>**Variables**: `fireColor`, `dyingFireColor`, `wind` |
| <img src="/assets/photon2/vfx/graphs/missile_swarm.webp" alt="Missile Swarm" width="96"> | **Missile Swarm** | A shell bursts overhead, and more than a hundred burning pieces rain down. They all feed one gas. |
| <img src="/assets/photon2/vfx/graphs/fire_ribbons.webp" alt="Ribbons of Fire" width="96"> | **Ribbons of Fire** | Ribbons of fire that curl, fall and slide over the ground. Shows ribbons whose points all move by themselves.<br>**Variables**: `ribbons`, `from`, `turns`, `speed`, `lasts`, `falls`, `fire`, `wide` |
| <img src="/assets/photon2/vfx/graphs/rotor_wash.webp" alt="Rotor Wash" width="96"> | **Rotor Wash** | Dust blown up from the ground under a rotor or large wings. "radius" fits it to what turns above.<br>**Variables**: `radius` |

## Water {#water}

| | Name | What it shows |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/pond.webp" alt="Pond" width="96"> | **Pond** | A pool whose surface answers to whoever wades through it. Shows a grid that computes waves. |
| <img src="/assets/photon2/vfx/graphs/sea_shore.webp" alt="Sea Shore" width="96"> | **Sea Shore** | Waves that come in, break where the ground rises, run up the beach and leave foam and wet sand.<br>**Variables**: `waves`, `tide` |
| <img src="/assets/photon2/vfx/graphs/water_jet.webp" alt="Water Jet" width="96"> | **Water Jet** | A jet of real liquid that bursts on whatever is in its way.<br>**Variables**: `speed`, `color` |
| <img src="/assets/photon2/vfx/graphs/force_field.webp" alt="Force Field" width="96"> | **Force Field** | Rapids that part around a creature as if a shield stood there.<br>**Variables**: `force`, `radius`, `color`, `depthColor`, `showSpeed` |
| <img src="/assets/photon2/vfx/graphs/floodgate.webp" alt="Floodgate" width="96"> | **Floodgate** | Water comes out of a gate, falls, and runs wherever the ground lets it.<br>**Variables**: `colors`, `depthColor` |
| <img src="/assets/photon2/vfx/graphs/sand.webp" alt="Sand" width="96"> | **Sand** | Sand that piles up, slides, and keeps the tracks of whoever walks through.<br>**Variables**: `pours`, `colors` |

## Nature {#nature}

| | Name | What it shows |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/rain.webp" alt="Rain" width="96"> | **Rain** | Rain that splashes and leaves ripples where it hits blocks. Shows triggers at a collision. |
| <img src="/assets/photon2/vfx/graphs/snow.webp" alt="Snow" width="96"> | **Snow** | Snow that drifts down in the wind and melts where it lands. |
| <img src="/assets/photon2/vfx/graphs/wind_field.webp" alt="Wind Field" width="96"> | **Wind Field** | Grass, leaves and feathers in air that moves along with whoever walks through it. The events "blast" and "slash" stir it up.<br>**Variables**: `showWind`<br>**Events**: `blast`, `slash` |
| <img src="/assets/photon2/vfx/graphs/sandstorm.webp" alt="Sandstorm" width="96"> | **Sandstorm** | A storm all around: haze that hides the distance, wandering columns of dust, and sand along the ground. Shows the Haze output.<br>**Variables**: `columns`, `sandColor`, `dust`, `airColor`, `sight`, `wind` |
| <img src="/assets/photon2/vfx/graphs/fish_school.webp" alt="School of Fish" width="96"> | **School of Fish** | Schools of fish that avoid rocks and burst apart when somebody comes.<br>**Variables**: `fish`, `roams`, `shyFrom`, `speed`, `colors` |
| <img src="/assets/photon2/vfx/graphs/silverfish_horde.webp" alt="Silverfish Horde" width="96"> | **Silverfish Horde** | Thousands of silverfish that crawl over blocks, crowd around creatures and shun the light.<br>**Variables**: `creatures`, `comeFrom`, `strikeAt`, `strikeReach`, `keepsOff`, `hunts`, `shunsLight`, `speed` |
| <img src="/assets/photon2/vfx/graphs/swimming_cells.webp" alt="Cells in a Glowing Cave" width="96"> | **Cells in a Glowing Cave** | Hundreds of thousands of cells that stream towards what glows. One mesh with several levels of detail.<br>**Variables**: `cells`, `speed`, `way`, `wide`, `glowAt`, `glow` |
| <img src="/assets/photon2/vfx/graphs/anemones.webp" alt="Sea Anemones" width="96"> | **Sea Anemones** | Hundreds of soft arms that sway and give way to whoever walks through them. Shows particles tied to each other.<br>**Variables**: `beds`, `kinds`, `colors`, `otherColors` |
| <img src="/assets/photon2/vfx/graphs/mycelium.webp" alt="Mycelium" width="96"> | **Mycelium** | Slime mould that follows its own scent and draws a picture. Shows particles that read and write a grid. |
| <img src="/assets/photon2/vfx/graphs/stone_patterns.webp" alt="Stone Patterns" width="96"> | **Stone Patterns** | Pebbles that push each other into circles, rosettes and the figures of a sounding plate. |

## Creatures {#creatures}

| | Name | What it shows |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/gommage.webp" alt="Gommage" width="96"> | **Gommage** | A creature falls apart into petals, beginning where the edge has reached. Uses the creature's own model and skin.<br>**Variables**: `creature` |
| <img src="/assets/photon2/vfx/graphs/ink_dissolve.webp" alt="Ink Dissolve" width="96"> | **Ink Dissolve** | A creature is painted in ink, and then the ink runs. Shows a sheet that a flow draws on.<br>**Variables**: `creature` |
| <img src="/assets/photon2/vfx/graphs/teleport_out.webp" alt="Teleport Out" width="96"> | **Teleport Out** | A creature turns to points of light that shoot up. Goes together with "Teleport In".<br>**Variables**: `creature` |
| <img src="/assets/photon2/vfx/graphs/teleport_in.webp" alt="Teleport In" width="96"> | **Teleport In** | Points of light come down and become a creature. Goes together with "Teleport Out".<br>**Variables**: `creature` |
| <img src="/assets/photon2/vfx/graphs/afterimage.webp" alt="Afterimages" width="96"> | **Afterimages** | A moving creature leaves coloured images of itself behind.<br>**Variables**: `creature`, `shade` |
| <img src="/assets/photon2/vfx/graphs/polygon_swap.webp" alt="Polygon Swap" width="96"> | **Polygon Swap** | A creature comes apart into panes of glass, and another one is put together out of them. "into" says which.<br>**Variables**: `creature`, `tint`, `ring`, `into` |
| <img src="/assets/photon2/vfx/graphs/living_lightning.webp" alt="Living Lightning" width="96"> | **Living Lightning** | Arcs leap from a creature's body to the ground and walls, and stay with it while it moves.<br>**Variables**: `arcsPerSecond`, `body`, `reach`, `thickness`, `glow`, `core` |

## Magic {#magic}

| | Name | What it shows |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/guardian.webp" alt="Guardian" width="96"> | **Guardian** | A storm of dust gathers into a figure, strikes whoever is near with lightning and collapses. A large graph with many emitters.<br>**Variables**: `figure`, `glow` |
| <img src="/assets/photon2/vfx/graphs/chain_lightning.webp" alt="Chain Lightning" width="96"> | **Chain Lightning** | Bundles of lightning go from the effect to the nearest creature, and from each to the next. Those that are hit glow white and burn on. |
| <img src="/assets/photon2/vfx/graphs/smoke_portal.webp" alt="Portal of Smoke" width="96"> | **Portal of Smoke** | A burning ring with thick smoke going round it, lit from the inside.<br>**Variables**: `radius`, `turningSpeed`, `fireColor`, `dyingFireColor`, `wind`, `lightColor`, `light` |
| <img src="/assets/photon2/vfx/graphs/reactive_smoke.webp" alt="Smoke of Hands and Feet" width="96"> | **Smoke of Hands and Feet** | Hands and feet of a creature draw smoke behind them, and its body cuts through what hangs in the air.<br>**Variables**: `smokeOfHands`, `smokeOfFeet`, `wispRadius`, `reach`, `amount` |
| <img src="/assets/photon2/vfx/graphs/haunted_shelf.webp" alt="Haunted Bookshelf" width="96"> | **Haunted Bookshelf** | Books burst out of a shelf when somebody comes, whirl around them, and go back to their places.<br>**Variables**: `wakesFrom`, `calmsAfter`, `whirl`, `covers` |
| <img src="/assets/photon2/vfx/graphs/breaking_statue.webp" alt="Breaking Statue" width="96"> | **Breaking Statue** | A statue breaks where it is hit, and the rubble stays lying. Send the event "hit" with a position. "mesh" can be any model.<br>**Variables**: `radius`, `hitsPerSecond`, `mesh`, `rubbleLasts`<br>**Events**: `hit` |
| <img src="/assets/photon2/vfx/graphs/frost_prison.webp" alt="Frost Prison" width="96"> | **Frost Prison** | Frost runs to a creature and shuts it in ice and spikes, which burst in the end.<br>**Variables**: `from`, `holds`, `body`, `ice` |
| <img src="/assets/photon2/vfx/graphs/black_hole.webp" alt="Black Hole" width="96"> | **Black Hole** | A black hole bends the picture behind it, with a disk of clouds around it. Shows a material that reads the scene.<br>**Variables**: `lasts`, `height`, `size`, `brightness`, `innerColor`, `middleColor`, `outerColor` |
| <img src="/assets/photon2/vfx/graphs/incinerator_beam.webp" alt="Incinerator Beam" width="96"> | **Incinerator Beam** | Energy gathers in a hand, then a huge beam in the style of a drawing. "from" and "to" place it.<br>**Variables**: `from`, `hot`, `rim`, `lasts`, `to`, `width` |
| <img src="/assets/photon2/vfx/graphs/holy_swords.webp" alt="Holy Swords" width="96"> | **Holy Swords** | A seal, a wall of light, swords that rain into it and a large one that breaks the ground. Shows a long scene told with envelopes over the effect's time, a shaking camera and post effects.<br>**Variables**: `radius`, `gold`, `light`, `swordsPerSecond` |
| <img src="/assets/photon2/vfx/graphs/breaking_shield.webp" alt="Shield of Fire and Ice" width="96"> | **Shield of Fire and Ice** | A shield of fire that turns to glass where it is struck, cracks at the third blow, and breaks. The pieces are cut from the shield itself and come loose from the hit outwards.<br>**Variables**: `radius`, `fire`, `heart`, `struckFrom`, `ice` |
| <img src="/assets/photon2/vfx/graphs/water_storm.webp" alt="Storm of Water" width="96"> | **Storm of Water** | Bubbles that lift whoever is inside, then a whirl of water that runs together and bursts. All of the water is drawn, none of it simulated.<br>**Variables**: `first`, `second`, `third`, `water`, `foam`, `bubbleSize`, `firstBody`, `secondBody`, `thirdBody`, `radius`, `caster` |
| <img src="/assets/photon2/vfx/graphs/spark_portal.webp" alt="Portal of Sparks" width="96"> | **Portal of Sparks** | A ring of sparks that opens onto another place. What is seen in it are blocks taken from some way off.<br>**Variables**: `radius`, `glow`, `hot`, `sparksPerSecond`, `spin`, `cool`, `sky` |
| <img src="/assets/photon2/vfx/graphs/spirit_serpent.webp" alt="Serpent of Light" width="96"> | **Serpent of Light** | A serpent of light that swims in, coils up and breathes light. Its body is one ribbon that slides along a path without twisting.<br>**Variables**: `strike`, `way`, `thickness`, `glow`, `eyes`, `breath` |
| <img src="/assets/photon2/vfx/graphs/ward_orb.webp" alt="Ward of Light" width="96"> | **Ward of Light** | A ball of light that closes around whoever casts it, half full of water, with small serpents around it.<br>**Variables**: `radius`, `light`, `color` |
| <img src="/assets/photon2/vfx/graphs/boiling_dome.webp" alt="Boiling Dome" width="96"> | **Boiling Dome** | A dome of dark red glass with something boiling inside, until it is told to end. Shows surfaces eaten out of textures that slide over each other.<br>**Variables**: `radius`, `glow`, `fire`, `mirror` |
| <img src="/assets/photon2/vfx/graphs/dark_whirlwind.webp" alt="Dark Whirlwind" width="96"> | **Dark Whirlwind** | A whirlwind of torn sheets with arms that lash out. Shows ribbons whose points follow a path that moves.<br>**Variables**: `height`, `fire`, `glow` |

## Melee {#melee}

| | Name | What it shows |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/hammer_strike.webp" alt="Hammer Strike" width="96"> | **Hammer Strike** | A fist falls out of a ring of burning clouds, splits the ground open and leaves columns of fire standing around it. Shows cracks, decals and one start for many emitters.<br>**Variables**: `glow`, `embers` |
| <img src="/assets/photon2/vfx/graphs/great_sword.webp" alt="Great Sword" width="96"> | **Great Sword** | A great sword that is charged, cuts, and is set on fire. Whoever is hit leaves as sparks. Shows spilled ink and smoke at the edges of the screen as a post effect.<br>**Variables**: `gathers`, `gold`, `fire`, `target`, `shoulder`, `red`, `body`, `ink` |
| <img src="/assets/photon2/vfx/graphs/water_slash.webp" alt="Water Slash" width="96"> | **Water Slash** | A sword that pulls water behind it, in four cuts that end in a fountain. Shows ribbons that are torn from one end to the other, and drops that take over their speed.<br>**Variables**: `draws`, `blade`, `raises`, `water`, `firstCut`, `foam`, `lamp`, `stream`, `dash`, `first`, `wideCut`, `second`, `above`, `leap`, `otherSideOfTheLeap`, `lands`, `strikes` |
| <img src="/assets/photon2/vfx/graphs/impact_frames.webp" alt="Impact Frames" width="96"> | **Impact Frames** | Half a second of ink on paper: speed lines, blots, and those nearby as black or white figures. Shows post effects that treat creatures differently from the rest.<br>**Variables**: `first`, `every`, `place`, `towards`, `sparks`, `dust` |

## Technology {#tech}

| | Name | What it shows |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/lidar.webp" alt="LiDAR Scanner" width="96"> | **LiDAR Scanner** | Sensors scan the dark, and every ray leaves a point of light where it lands. Shows raycasts by the thousand.<br>**Variables**: `sensors` |
| <img src="/assets/photon2/vfx/graphs/laser_smoke.webp" alt="Burning Laser" width="96"> | **Burning Laser** | A beam writes glowing lines on blocks, which burn and smoke. "from" and "target" aim it once "ownMovement" is off.<br>**Variables**: `ownMovement`, `target`, `from`, `firing`, `lineWidth`, `coolsIn` |
| <img src="/assets/photon2/vfx/graphs/hologram_map.webp" alt="Hologram Map" width="96"> | **Hologram Map** | A map of the land around, drawn in light above a table, with everyone who is there. |
| <img src="/assets/photon2/vfx/graphs/scan_morph.webp" alt="Scan Turning into Another" width="96"> | **Scan Turning into Another** | A scan comes apart into a cloud of points and gathers as another one. Reads .ply files.<br>**Variables**: `points`, `from`, `wide`, `holds`, `takes`, `to`, `wideTo`, `scatters`, `bright`, `grain` |
| <img src="/assets/photon2/vfx/graphs/strand_curtain.webp" alt="Glowing Curtain" width="96"> | **Glowing Curtain** | A curtain of glowing strands that part when somebody walks through, and light up where they are touched. |
| <img src="/assets/photon2/vfx/graphs/living_picture.webp" alt="Living Picture" width="96"> | **Living Picture** | A picture made of particles. Whoever walks through tears a hole into it, and it heals.<br>**Variables**: `picture` |
| <img src="/assets/photon2/vfx/graphs/music_ring.webp" alt="Music Ring" width="96"> | **Music Ring** | A ring of bars that dance to what is playing, each to a pitch of its own, around the wave of the sound. Play a disc in a jukebox.<br>**Variables**: `radius`, `tall` |
