# Genghis Pong spec

The source of truth for what Genghis Pong is and does. Rules and decisions, not code. When something is built
differently, this file changes in the same commit. Decisions and changes of mind, with reasons, are logged in
[DECISIONS.md](DECISIONS.md). Terms are defined in [GLOSSARY.md](../GLOSSARY.md).

Each rule says who decided it: **(user)** for the user's choices, **(Claude's call)** for choices made while
building that the user hasn't confirmed yet. Claude's calls are open to change; the ones that matter most are
also listed in §13 Open questions.

**Status: agreed with the user 2026-12-12; the basic game is built (`genghis-pong/index.html`).**

## 1. Overview

Genghis Pong is a tabletop game the user made, turned into a video game. Players launch corpses from a catapult
over a castle wall, trying to land them in three towers behind it. It plays like beer pong: the towers take the
place of the red cups. (user) Photos of the real game are in [photos/](photos/).

- **Name:** Genghis Pong. (user) The logo is the user's own: red angular "GENGHIS" with a yellow line through it,
  and "PONG" in orange outline letters ([photos/logo.jpg](photos/logo.jpg)).
- **First version: the basic game only.** Calls, taglines, winner lines and other flavour come later, in the user's
  words. (user, 2026-12-12) Points show as severed heads on each player's spike (§4), not as a call on the
  screen. (user, 2026-12-12)

### How to work
- **Spec first.** Before building something new or different, say which parts of this spec change and get the
  user's OK. Update the spec in the same change as the code.
- **Don't guess.** If the spec is silent or unclear, ask, then write the answer here and log it in DECISIONS.md.
  When an open question (§13) is answered, move the answer into its section and remove the question.
- **Keep the user's words.** Names and any joke lines stay exactly as the user wrote them. Claude writes no jokes.

## 2. Guiding principles
1. **The real tabletop game.** Rules come from how the user plays it. (user)
2. **A full-size siege, cartoon look, full gore.** Open ground, sky, a real-size catapult, wall and towers, not
   the tabletop model. (user, 2026-12-12) The on-screen text matches the logo's style: red angular letters with
   the yellow line for headings, orange outline letters as the second colour. (user; Claude's call: how that's
   applied to buttons and the scoreboard)
3. **Plays anywhere.** A web page that works on a phone (iPhone Safari, Android Chrome) and a computer, with nothing
   to install. (Claude's call, same as Baby Toss)
4. **Multiplayer first.** 1 to 6 players take turns on one device. No teams. (user, 2026-12-12; cut from 12 to 6
   the same day)
5. **Accessible.** WCAG 2.2 Level AA for everything outside the 3D scene: labels, keyboard use, visible focus,
   contrast, 44 px tap targets, works at 320 px wide. Launching works with the keyboard as well as by dragging (§8).

## 3. Platform and tech (Claude's call)
- One self-contained web page, `genghis-pong/index.html`, built the same way as Baby Toss: three.js r128 and
  cannon.js 0.6.2 from cdnjs, no build step. It starts from Baby Toss's code (ragdolls, scoring, turns, screens,
  settings, sound, automatic quality drop) with the yard, cans, babies and grips replaced.
- Played on the website at https://worst-games.netlify.app/genghis-pong/, with a Play link on the home page, and
  published as a private claude.ai Artifact the user can share (https://claude.ai/artifact/RxYqkQj26tsvkcgDFpzsmB).
- Two short recorded sounds, a scream and a groan, are built into the page as compressed MP3 so it stays one
  file (§10). (user, 2026-12-12)
- Nothing is sent anywhere. The device remembers only the settings (§11) and the last setup.

## 4. The field, the wall and the towers
- **Fixed launch spot.** The catapult always sits in the same place. (Claude's call, as in Baby Toss)
- **The camera.** (user, 2026-12-12) Aiming is always from the overview, behind and above the catapult, **about
  26 m up** so the back towers' feet show over the wall (the wall stays 16 m away so it stays hittable). On launch
  the camera **swoops in behind and above the corpse and follows it**. On landing it **holds on the body until it
  stops**. If it scored, it **stays on that tower while the nobles come out** (§5), then **glides back to the
  overview**. With reduced motion (the device's setting), it **cuts between views instead of gliding**. (Claude's
  calls, for the user to tune: the overview sits 28 m up and 12 m behind the catapult, a little over the 26 so the
  feet clear the wall's spikes; the follow sits about 6.5 m behind and 3 m above the body, and once it lands, higher
  and closer so it looks down over the wall; the tower view holds at least 3 s, and up to 6 s until the first noble
  out has vomited and gone down; the glide back takes about 1.1 s; a late in on an earlier corpse brings nobles out but doesn't move the
  camera; with reduced motion the follow still tracks the body, without the swoop; the names under the head spikes
  hide while the camera is away)
- **A green meadow, not a desert.** (user, 2026-12-12) Real grass blades that sway in the wind (like Baby
  Toss's lawn), with clover and wildflowers among them.
- **A lively scene.** (user, 2026-12-12) Trees and bushes around the field, clouds in the sky, warm
  late-afternoon light and stronger colours, a Mongol camp behind the catapult (gers, banners and a campfire with
  smoke), and smoke rising from behind the castle. (Claude's call: where each goes, how many, and how they look)
- **A medieval village behind the wall**, with the towers still the clear targets. (user, 2026-12-12) (Claude's call:
  houses with steep roofs, a church spire and rooftops filling the ground behind and around the towers, lower than
  the towers and in duller colours, kept clear of the towers' pits and the back towers' doors)
  - **More realistic, and corpses can hit the buildings.** (user, 2026-12-12) A corpse that hits a house bounces off
    its walls and roof like stone. (Claude's call: each house collides as a box with a sloped roof; the church too;
    the walls tear limbs off like the castle's stone)
  - **A tavern at the front of the village**, just behind the wall near the towers, where overshot corpses land.
    (user, 2026-12-12) **Corpses break through its windows.** (user) **People outside the tavern cheer with raised
    drinks when someone scores.** (user) **They can be hit: they fall and their tables overturn.** (user)
    (Claude's calls, for the user to tune: the tavern stands behind and to the left of the left back tower, facing
    the catapult, two storeys, timber-framed, with a hanging sign; four glass windows on its front (two down, two
    up), each big enough for a corpse to go through: a hard enough hit shatters the glass and the corpse goes in;
    three tables out front with mugs, five drinkers standing round them with a mug in hand; when a corpse touches
    one, they fall as a ragdoll like the nobles; when a corpse hits a table it tips over; they cheer for about 2 s;
    windows, tables and drinkers are back at the start of each turn)
  - **A blacksmith at the front of the village** that corpses can hit. (user, 2026-12-12) (Claude's call: mirrored on
    the right, behind and to the right of the right back tower: a stone smithy with a forge under an open lean-to,
    an anvil, a glowing forge with a little smoke; all of it collides)
  - **None of it scores.** (user, 2026-12-12) A corpse in the village is out, as before.
  - **Cobblestone streets, not grass, behind the wall**, round the buildings and the towers, up to the wall. (user,
    2026-12-12) Grass stays in front of the wall. (Claude's call: the cobbles cover the whole width behind the wall
    and reach past the church)
- **A castle wall** stands between the catapult and the towers: grey brick with crenellations along the top, as in
  the real game. (user, from the photos) A corpse has to go over it.
- **Spikes on the wall.** (user, 2026-12-12) A limb that hits one can be torn off (§5). Where they sit: iron spikes
  pointing up from the tops of the crenellations. (Claude's call)
- **Three towers** behind the wall, in a triangle: **one near, in the middle, and two behind it to the left and
  right.** (user, 2026-12-12) All three are the
  **same size** and each is worth **1 point**. (user) Round, grey stone, crenellated at the top, open so a corpse
  can drop in. (user, from the photos)
- **No limit** on how many corpses a tower holds. (user, 2026-12-12)
- **Head spikes.** (user, 2026-12-12) One spike per player, in a row **close in front of the wall** (user,
  2026-12-12, so they show from the overview), each with the player's name; a severed head goes on a player's spike for each point they score. They show on a phone too.
  (Claude's call: sharpened wooden stakes in one row either side of the track to the wall, in player order from left to
  right, closer together the more players there are; heads a little bigger than life so they read on a phone; a
  new head drops onto the spike; tiebreak points add heads too; the name is a label under each spike, the current
  player's highlighted, staggered in two lines when the spikes are close)
- **A floating +1 for a bonus point.** (user, 2026-12-12) When a player gets a bonus point (all three in, or one
  in each tower), a "+1" floats up above their stack of heads. (Claude's call: one +1 per bonus point, one after
  the other; it rises and fades in about 1.5 s; it shows from the overview)
- **The towers stand well apart:** the back towers about 8 m to each side of the middle. (user, 2026-12-12)
- Sizes and distances (Claude's call, for the user to tune): the wall 16 m from the catapult and 4.5 m high, with
  merlons and spikes on top; the near tower 20.5 m away, the back towers 27 m away and 8 m to each side; towers
  7 m tall, 4.8 m across, with a pit 3.8 m across and 1.2 m deep at the top. The overview looks down from behind
  and above the catapult, about 26 m up (user); there is no strip of sky any more. (Claude's call)
- **Doors for the nobles** (§5). (user, 2026-12-12) The near tower has a door at the top, **facing the catapult**
  (user, 2026-12-12); the back towers have a door at the foot, on the ground behind the wall. **The near tower's door is a trapdoor in the floor of its
  pit, where the corpses land, not on the battlements.** (user, 2026-12-12) (Claude's call: at the back of the pit,
  its lid standing open against the pit wall; the back towers' doors face out to the side, where they show over the
  wall. Neither door touches the physics, so the towers play as before, and a corpse lying on the trapdoor still
  counts (user, 2026-12-12).)

## 5. The corpses
- Ragdolls with a head, body, arms and legs, like Baby Toss's babies but grown men. Cartoon look, full gore.
  (user, 2026-12-12)
- **Floppy, not stiff, in the air too.** (user, 2026-12-12; still too stiff in flight, the same day) Arms bend at the elbows and legs at the knees, and every joint is loose,
  so a corpse flops and flails as it flies and lands. A torn-off limb comes off whole, from the shoulder or hip.
  (Claude's call: how loose each joint is, for the user to tune)
- **Limbs come off.** (user, 2026-12-12)
  - When the body hits the wall or a tower hard enough, a limb can tear off from the impact.
  - When a limb hits a spike on the wall, it can be torn off, and that sends the body spinning or spiralling.
  - A torn-off limb is just a limb: it never scores, and a corpse still counts by its body (§6). (Claude's call)
  - How hard a hit has to be, and how much spin a spike gives: Claude's call, for the user to tune.
- Blood sprays when a corpse lands hard or loses a limb, and splats on stone and ground for the rest of the turn;
  corpses look wounded and bloodied. (Claude's call)
- A different corpse every launch (Claude's call): pale or greenish skin, a ragged tunic in one of a few colours
  (never the same twice in a row), trousers and boots, hair or a pointed helmet or bald, red wounds, sometimes a
  gash on the head and up to two arrows stuck in the chest. A dead corpse has crosses for eyes; a live one has wide
  open eyes and opens its mouth when it groans or screams.
- In the catapult the corpse lies across the bucket, face up. (Claude's call)
- Corpses stay where they land for the rest of the turn; the field is cleared between turns. (Claude's call, as
  in Baby Toss)

### Sick nobles
- **When a corpse scores, 1 to 3 nobles come out, stagger and vomit, then collapse and lie there for the rest of
  the turn.** Corpses can knock into them. (user, 2026-12-12)
  - **Near tower:** they climb up out of the trapdoor in the pit floor, among the corpses lying there, then up onto
    the battlements and stagger along them. (user, 2026-12-12)
  - **Back towers:** they come out of a door at the tower's foot. (user)
- (Claude's calls, for the user to tune) They wear noble clothing: a rich robe in one of a few deep colours with a
  gold belt and chain, a velvet cap, pale hose, no wounds, eyes open. **A little smaller than the corpses.** (user,
  2026-12-12; Claude's call: 85%) They come out one after another, stagger a
  few steps (along the top of the battlements on the near tower, climbing over the merlons; out onto the grass at
  the back towers), stop, lean over and vomit (on the near tower, over the outside), then go limp as ragdolls like
  the corpses. On the near tower they fall back onto the top, which may tip them into the pit; a noble never
  scores. A corpse that touches a standing noble knocks them down at once. Vomit splats where it lands, like blood.
  The field is cleared of them between turns. Late ins bring nobles out too. The turn's last corpse waits for its
  nobles to go down before the turn ends.

### Live corpses
- **A live corpse** is still alive. Before launch it **twitches and groans** in the catapult, so it's clear you have
  one. In flight it **wiggles and spins and drifts to a random side**, which mildly changes where it goes. It
  **screams as it's thrown** and as it flies. (user, 2026-12-12)
- How often depends on the difficulty (§6): (user, 2026-12-12)
  - **Easy:** never.
  - **Normal:** 1 in 6 corpses, and **never more than one in a turn**.
  - **Hard:** every corpse is alive.
- How strong the drift is, and when its side is picked (at launch): Claude's call, for the user to tune.

## 6. Rules
### Setup
- Players type their names, 1 to 6 (one player is practice). (user, 2026-12-12)
- **Difficulty:** Easy, Normal or Hard (§5). (user) Default Normal. (Claude's call)
- **Target: always 6 points**; it can't be changed. (user, 2026-12-12)

### Wind and rain
- **Wind** is a mechanic that makes the physics more interesting. (user, 2026-12-12) **Each round** the weather is
  picked at random: **calm, light or strong wind, from a random direction**. (user) A side wind pushes a flying
  corpse off its line: **strong about one tower-width, light about half that**. (user) Wind **straight on at the
  catapult resists, so the corpse goes less far**. (user) (Claude's calls: a tailwind adds distance the same way a
  headwind takes it away; the wind is a force on the flying corpse, a share of its weight, like the live-corpse
  drift: 20% strong, 10% light; calm, light and strong are equally likely)
- **Rain**, picked each round with the wind, **about 1 round in 4**. (user) In rain the corpses are **heavier, so
  they need about 10% more power to reach the same tower**. (user) (Claude's call: a little extra pull down on a
  flying corpse, 6% of its weight)
- **Difficulty:** Easy is always calm, with no wind and no rain; Normal and Hard have both. (user)
- A tiebreak round picks its weather like any round. (Claude's call)
- How it shows: a **wind arrow on the left of the screen**, its size showing the strength (user); the camp's and
  towers' **banners blow in the wind's direction** (user); in rain, **rain falls** (user). (Claude's calls: the
  arrow shows the wind as seen from the catapult, with a word under it (Calm, Light wind, Strong wind, and Rain
  in rain) and a screen-reader text, and screen readers are told the weather when a round starts; the smoke
  drifts with the wind too; rain falls as streaks all around the view and the light is a little dimmer; with
  reduced motion the arrow doesn't move and the rain streaks stand still)

### Turns
- Each player launches **3 corpses** a turn. (user)
- Players go in the order listed. (Claude's call, as in Baby Toss)

### Scoring
- **1 point** for each corpse that lands in a tower. (user)
- **+1 bonus** if all three of the turn's corpses land in towers (any towers). (user, 2026-12-12)
- **+1 more** on top of that if there's one in each tower. (user, 2026-12-12)
- So a turn scores at most **5**: three in, one in each tower. (user)
- A corpse that doesn't end up in a tower scores **0**. (user, 2026-12-12)
- A corpse counts if its **body is in** a tower: its body is inside the tower and below the top, even if its head,
  arms or legs stick out. (Claude's call, same as Baby Toss's "body in")
- **Late ins count:** a corpse that stopped outside a tower scores if its body ends up in one later in the same
  turn, for example knocked in by a later corpse. (user, 2026-12-12) It scores once, and the bonuses count it.
  A corpse that stops with its body in scores right away and keeps its point even if knocked out. (Claude's
  call, as in Baby Toss)
- The turn ends when its last corpse (and everything it set moving) stops; the wait is at most 6 s. (Claude's
  call, as in Baby Toss) A corpse counts as stopped after 0.35 s still; the next corpse is loaded 0.6 s after the
  last one stops, and the turn banner shows for 1 s. (Claude's calls, made shorter at the user's ask, 2026-12-12)

### Winning
- **First to 6** wins, **not 6 exactly**: going over is fine, there is no bust. (user, 2026-12-12)
- **The round finishes** so everyone gets the same number of turns. (user, 2026-12-12)
- At the end of a round, if anyone has 6 or more, the highest score wins. If several share the highest, they each
  take a tiebreak turn of 3 corpses; the most points in that turn wins, repeated until one leads. (Claude's call,
  as in Baby Toss)

## 7. The catapult
- **Pull the catapult arm down to set power, aim side to side, release.** (user) The corpse is loaded in the
  catapult's bucket before each launch.
- The catapult turns on its base to aim. (Claude's call)
- **Quick.** (user, 2026-12-12) The arm swings fast and winds back fast, and the next corpse is loaded soon after
  the last one lands. (Claude's call: how fast)

## 8. Controls (Claude's call)
- **Touch or mouse:** press anywhere on the field and drag down to pull the arm down; how far sets the power (full
  power at a third of the screen height, 160 to 320 px). Drag left to aim left and right to aim right, up to about
  24° each way, reached in **about a quarter of the screen width** from where the press started (user,
  2026-12-12; at most 320 px, Claude's call); the catapult turns to show it. Let go to launch.
- **Low power may not clear the wall.** (user, 2026-12-12) (Claude's call: the lowest power falls short of the wall,
  about a quarter of the way up clears it, the towers stay about where they are on the power bar; the corpse
  always leaves the bucket at the same point of the arm's swing, whatever the frame rate)
- **A flatter, faster throw** (user, 2026-12-12): the corpse leaves at about 34° and gets there sooner. The near
  tower is at about 40% power and the back towers about 65%. (user) Power sets the speed along a curve (Claude's
  call, for the user to tune): 9 m/s at no power (falls short of the wall), 12.9 at 25% (just clears it), 15.6 at
  40%, 18 at 65% and 21.4 at full. The same feel as Baby Toss's pull-back (its §8): a ring where the pull started
  (dragging back to it cancels), a power bar, and a short aim line on the ground.
- **Keyboard:** Left and Right aim, Up and Down set power, Space or Enter launches.
- A hint near the top explains dragging before the first launch of a game.
- A live corpse shows an **ALIVE** badge under the player's name while it's in the catapult, and screen readers
  are told. (Claude's call)

## 9. Screens
- **Setup:** the logo in the logo's lettering, the rules in the user's words, players, difficulty (Easy, Normal,
  Hard, with a line saying what each means, wind and rain included), Sound, and a Start button.
- **Playing:** the current player, how many of their 3 corpses are left, the wind arrow (§6), a scoreboard button,
  and a settings button. **The scoreboard is a menu you open and close**, so it's not in the way of the view. (user, 2026-12-12)
  (Claude's call: closed by default and between turns; a Scores button top right opens every player's score and
  the target over the view; the button again or Escape closes it) The head spikes (§4) show the points; there is no big points call. Screen
  readers are still told each score. (user, 2026-12-12)
- **Paused:** Sound, Keep playing, Quit to setup.
- **Game over:** "<name> wins", the final scores, Play again (same players) and Change players.
- Pause and Game over are native modal windows: Escape closes Pause and keeps playing. (Claude's call)
- The website's home page has a Genghis Pong card in the logo's colours with a Play button. (Claude's call)
- (Claude's call: the layout, as in Baby Toss. Button and screen words are plain until the user gives theirs.)

## 10. Sound (Claude's call)
- Creak and thunk of the catapult, thuds on grass, stone knocks on the wall and towers, wet splats for gore and a
  short tune for points, made by the page.
- **A real recorded scream** when a live corpse is thrown, as it flies and when it loses a limb, and **a real
  recorded groan** from a live corpse in the catapult. (user, 2026-12-12) **Three different groans, picked at random,
  with a longer pause between them**, so it isn't repetitive. (user, 2026-12-12; Claude's call: never the same one
  twice in a row, 2.5 to 4.5 s between) All are public-domain (CC0) recordings
  from Freesound, so no credit is needed; sources in DECISIONS.md. Pitch varies a little each time. (Claude's
  call)
- A retch when a noble vomits, made by the page. (Claude's call)
- Sound has its own on/off setting, on by default.

## 11. Settings
- **Sound:** on/off, on by default, on the Setup and Paused screens, remembered on the device. (Claude's call)
- Difficulty is chosen at setup and remembered with the last setup. (Claude's call)

## 12. Later
- Flavour: calls, taglines, winner lines, skulls on the wall's crenellations as in the photos. (user, 2026-12-12)

## 13. Open questions
1. **Feel** (§4, §5, §8): distances, catapult power, live-corpse drift and how easily limbs come off need the user
   to play and tune them.
2. **Tiebreak** (§6): the highest score wins, with tiebreak turns for a tie. Confirm.
3. **Wind and rain** (§6): how strong the wind feels, and whether the rain's extra weight is about 10% more power.
4. **Camera and nobles** (§4, §5): how close the follow camera sits, how long it holds on the tower, how long the
   nobles take, and the near tower's nobles climbing over the merlons need the user to see them in play.
5. **Village** (§4): where the tavern and blacksmith stand, how hard a hit breaks a window, how many drinkers and
   tables, and whether broken windows and fallen drinkers should stay for the whole game instead of each turn.
