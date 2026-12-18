# Ghost Club Behind (working title, duplicate version)

Behind-camera duplicate of the orb game: camera behind the orb,
monsters come from the front, wider traversable field. Original
top-down game in ~/workspace/adventure-game/ is untouched.
Suggested repo when Maxwell approves: ghost-club-behind.
Local only, not pushed.

Maxwell's personal adventure/action game. Separate from Dune Wanderer, not a
hackathon entry. Live at https://maximusdigitals.github.io/ghost-club/
(repo Maximusdigitals/ghost-club). Local build in this folder; parent pushes
with Maxwell watching.

## Run it

Serve this folder with any static server, then open it on a phone or desktop:

    cd ~/workspace/adventure-game-behind
    python3 -m http.server 8000

Plain static files, GitHub Pages ready. Three.js is vendored in `vendor/`.

## Level 1: School Grounds (first crossover)

Open field, no sections. About 5 minutes normal, about 3 skilled. The
whole school field is walkable from the start, back to front, no gates.
A spawn director trickles shapes in from the field edges with a white
telegraph ring, always well away from the orb, never in front or on top.
Opening grace: first shapes step in far away and settle before coming.
Flow phases ramp rate and mix: opening, pressure, The Keeper mini boss
walks in from the far end with escorts, final surge, The Warden main boss
from the far end. Clear when the Warden falls; remaining small shapes
shatter. Shapes counter shows total remaining including unspawned.
Level clear screen shows time and shapes cleared, primary button goes
Next to Level 2 The Park, with Replay and Home secondary. Progress plus
best times save in localStorage. Death retries the current flow phase
checkpoint with full health, props stay as they are, no story replay.

Story: solid shapes are taking over places people love, one location at a
time, all in the same city. Each orb has their own arc; crossover levels
bring them to the same place. Level 1 is the first crossover: all three
arrive at the school for different reasons. Story only before and
after the level: intro talk (warnings about the court,
classrooms, Keeper and Warden folded in), then pure play with no dialogue
boxes, pauses or barks, then outro talk after the Warden falls, with the
shapes fleeing to the Park. Intro and outro shift by picked orb. Death
retry goes straight back to the phase with no story replay. No orb names
yet: UI and dialogue use power labels. Story bible: `STORY.md`. All lines
live in the `STORY` data in `index.html`, easy to rewrite.

## Orbs and powers (unique sets, icons change per orb)

- Slash-Fire (cyan, horns): thin white curved slash (rapid lines, slow long
  line charges a destructive slash) plus small fire explosion fireballs.
- Magnet (magenta, halo): Magnetize. Tap a thing, it glows red with sparks.
  Tap a second thing, it glows blue. A thin lightning link pulls them
  together; farther apart means a harder smash. Enemy to enemy, enemy to
  prop, prop to prop, or enemy to a ground anchor. Heavy buildings anchor,
  bosses drag slow and take reduced collision damage.
- Swap-Bomber (amber, crystal): Swap trades places with a monster instantly
  and leaves a blinking bomb on it in its new position, exploding in about
  1 second (bosses resist: orb blinks to their side, bomb stays where the
  orb was, boss bomb damage reduced). Tap targeting is forgiving and props
  never steal a swap tap. Plant: 4 dots on the icon. Tap points on the map,
  several fast or together, they queue. The orb blasts to each point in
  order and leaves one bomb at each point, exploding about 1.5 seconds
  after planting. Each jump spends one dot. Dots refill one by one on a
  timer even after partial use, with a half dot showing refill progress.
  No hard lockout. Own bombs never hurt the orb. At full aura the Swap icon
  becomes Nuke: a giant bomb near the orb, wide shockwave, consumes
  all aura.
- Magnet ultimate White Pulse: arm, tap a point, white light grows as it
  travels, electrifies and drags enemies and props into a crashing
  cluster, about 42 second cooldown, aura scales it.
- Time-Stopper (gold and teal clockwork): little levitating robot with
  big fists behind the orb. Time Stop freezes the world about 3 seconds
  in black and white, orb and robot stay coloured. Double dash.
  Jackhammer robot punches in front, works in time stop.
- Pulse for every orb: shockwave ring and particles in the orb colour,
  knockback focused, modest damage, cooldown.
- Aura energy: hold the energy ball button to charge. Aura flames rise in
  the orb colour, ground ring expands, meter and ball fill, tiers at about
  a third, two thirds and full. More aura means harder attacks (up to about
  2.5x, bombs capped lower); attacks spend aura, it decays slowly, getting
  hit loses some, and charging slows movement and blocks attacks.

## World

- Real 3D school field at dusk: court as one area, grass, paths, parking
  edge, classroom blocks, sheds, school building with clock tower, lamps,
  trees, fences. 31 destructible school props with cracks, leaning, smoke,
  rubble.
- Level 2 The Park: same open field flow across gate, playground, pond,
  grove, picnic grounds and bandstand. Grove Keeper mini boss and
  Bandstand Warden main boss walk in from the far end.
  Magnet lead arc, playable with any orb, intro and outro shift by orb,
  shapes flee toward the city street at the end. Destructible swings, slide,
  seesaws, toy crates, fountains, benches, bins, picnic tables, trees,
  lamps, cones and planters. Smaller chess piece kids flee near the
  playground and pond. Clear screen goes Next to Level 3 City Street.
- Level 3 City Street: crosswalks, parked cars, shops, bus stops, cones,
  lamps. Street Keeper and Avenue Warden. City blames the orbs, a bus
  driver witnesses the truth, shapes flee into the mall.
- Level 4 The Mall: tiled floor, escalator ramps, food court, shopfronts,
  glass panels, kiosks, fountain. Food Court Keeper and Mall Warden.
- Level 5 Beach and Pier: sand, water edge, pier, umbrellas, lifeguard
  stand, boats, palms, sandcastles. Pier Keeper and Tide Warden.
  Swap-Bomber memory reveal.
- Level 6 Shape Fortress: obsidian, crystals, banners, braziers, pillars,
  throne platform. Gate Keeper and the Shape Sovereign. Chapter clear
  screen with Replay and Home. Level select shows all six with lock chain,
  progress and best times save, Next buttons chain 2 to 6.
- Enemies are solid opaque shapes: flying pyramids, tumbling tetrahedrons,
  stomping cubes, octahedron Keeper, spiked dodecahedron Warden. No damage
  numbers. Thin health bars appear on damage then fade; boss bars stay.
- 10 tiny chess piece bystanders flee the action. Companions appear beside
  you during dialogue. Pristine indie style throughout; magnet red and blue
  marks are the one deliberate colour pop.

## Controls

- Movement is a fixed low pad, centre 18% across and 86% down, with a
  tight touch radius (about 62px on a 390px-wide phone). Movement starts
  only when the thumb touches that pad; the base never follows the thumb,
  and dragging outside the pad keeps moving. A subtle ring/sphere marks
  the pad at rest and brightens when touched. Right bottom is the fight
  cluster: Boost biggest in the corner, melee beside it, ability icons in
  a casual arc above. The page is locked: no pull to refresh, scroll or
  pinch zoom in play.
- Every touch outside the pad is attack space, including the area above
  the pad where enemies can now be tapped. A tap on the pad itself is
  movement only and never fires an armed ability.
- Heading-locked camera: the pad sets a desired heading relative to
  the camera when that stick direction is chosen, the orb turns to it
  quickly and travels along its heading, and the camera springs in
  behind its back with a slower lag, zoomed out a little so more
  terrain is visible at once. During a sharp turn the orb side
  shows briefly before the camera settles. Holding a direction settles
  on that heading, sweeping the stick arcs around, stick down makes a
  U-turn and the camera swings behind. Boost and melee go along the
  heading; melee auto-faces the nearest shape in a wide front cone.
- Melee button beside Boost, different per orb, short range, aura scales
  it: Flame Arc, Spark Palm, Bomb Punch, Ripple Palm, Robot Fist. Swap trades
  places with shapes or objects and leaves a bomb; buildings stay put, the
  orb blinks to the front and the bomb still damages the building.
- Orb 4 Space-Bender, violet mirror shards, quiet defender: Bend draws a
  warped mirror mesh wall shapes cannot pass, circles isolate, bent space
  pulls shapes together, long or held bends crack and explode, a second
  bend touching the first sets both off. Crack jump teleports to a tapped
  crack. Pulse and aura violet. Charged aura visibly scales every orb
  effects: slash streaks, fireball, magnet lightning, bombs, bend mesh,
  pulse rings, aura flames and trail.
- Hold the Aura ball to charge. Desktop: WASD, mouse, 1 and 2 arm powers,
  3 Pulse, F melee, hold C for aura, Space or Shift to boost, Esc pause.
- Settings: Sound and Vocals toggles saved; vocals gates dialogue blips.

## Placeholder vs real

Placeholder: title (Ghost Club), orb looks, all balance numbers, story lines. Real: layout, controls, level progression,
dialogue system, unique power sets, aura, destructibles, bystanders, saves.

## Verify

    node verify.mjs

Plays all six levels end to end headless at 390x844 (flow speed
test hook plus kill hooks), checks whole field reachable before any
kill, first spawn far with no opening contact, spawns continuing with
no section trigger, mini and main bosses entering by phase, intro
dialogue before play, zero dialogue during play in both levels, outro
before clear screens, Next Level 2 button starting the Park intro, crossover variants, icon sets per orb, aura charging, magnetize
distance scaling and prop pairing, pulse knockback, bottom-screen swap
with a prop in the way, swap again after cooldown, plant 4 queued points
leaving 4 bombs, partial plant use refilling dot by dot back to 4,
floating left joystick in four directions with no page scroll, boost
cooldown, simultaneous movement plus object swap, building swap, plant
dots, left drag while Plant is armed, melee per orb, nuke, fireball and
slash,
Space-Bender bend wall, circle isolation, bend pull, overstretch and
touching bend explosions, crack jump, aura effect scaling, saved progress,
no damage numbers, zero console errors. Screenshots land in `screenshots/`.
Phone gesture feel and real pacing still need Maxwell's playtest.
