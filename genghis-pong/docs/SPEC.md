# Genghis Pong spec

The source of truth for what Genghis Pong is and does. Rules and decisions, not code. When something is built
differently, this file changes in the same commit. Decisions and changes of mind, with reasons, are logged in
[DECISIONS.md](DECISIONS.md). Terms are defined in [GLOSSARY.md](../GLOSSARY.md).

Each rule says who decided it: **(user)** for the user's choices, **(Claude's call)** for choices made while
building that the user hasn't confirmed yet. Claude's calls are open to change; the ones that matter most are
also listed in §13 Open questions.

**Status: draft, waiting for the user's OK. Nothing is built yet.**

## 1. Overview

Genghis Pong is a tabletop game the user made, turned into a video game. Players launch corpses from a catapult
over a castle wall, trying to land them in three towers behind it. It plays like beer pong: the towers take the
place of the red cups. (user) Photos of the real game are in [photos/](photos/).

- **Name:** Genghis Pong. (user) The logo is the user's own: red angular "GENGHIS" with a yellow line through it,
  and "PONG" in orange outline letters ([photos/logo.jpg](photos/logo.jpg)).
- **First version: the basic game only.** Calls, taglines, winner lines and other flavour come later, in the user's
  words. (user, 2026-12-12) Until then the calls are plain: "1 PT", "0 PTS", "BUST!".

### How to work
- **Spec first.** Before building something new or different, say which parts of this spec change and get the
  user's OK. Update the spec in the same change as the code.
- **Don't guess.** If the spec is silent or unclear, ask, then write the answer here and log it in DECISIONS.md.
  When an open question (§13) is answered, move the answer into its section and remove the question.
- **Keep the user's words.** Names and any joke lines stay exactly as the user wrote them. Claude writes no jokes.

## 2. Guiding principles
1. **The real tabletop game.** Rules come from how the user plays it. (user)
2. **Cartoon look, full gore.** (user, 2026-12-12)
3. **Plays anywhere.** A web page that works on a phone (iPhone Safari, Android Chrome) and a computer, with nothing
   to install. (Claude's call, same as Baby Toss)
4. **Multiplayer first.** 1 to 12 players take turns on one device. No teams. (user, 2026-12-12)
5. **Accessible.** WCAG 2.2 Level AA for everything outside the 3D scene: labels, keyboard use, visible focus,
   contrast, 44 px tap targets, works at 320 px wide. Launching works with the keyboard as well as by dragging (§8).

## 3. Platform and tech (Claude's call)
- One self-contained web page, `genghis-pong/index.html`, built the same way as Baby Toss: three.js r128 and
  cannon.js 0.6.2 from cdnjs, no build step. It starts from Baby Toss's code (ragdolls, scoring, turns, screens,
  settings, sound, automatic quality drop) with the yard, cans, babies and grips replaced.
- Played on the website at https://worst-games.netlify.app/genghis-pong/, with a Play link on the home page, and
  published as a private claude.ai Artifact the user can share.
- Nothing is sent anywhere. The device remembers only the settings (§11) and the last setup.

## 4. The field, the wall and the towers
- **Fixed launch spot.** The catapult always sits in the same place and the view doesn't move. (Claude's call, as
  in Baby Toss)
- **A castle wall** stands between the catapult and the towers: grey brick with crenellations along the top, as in
  the real game. (user, from the photos) A corpse has to go over it.
- **Three towers** behind the wall, in a triangle: **one near, two behind.** (user, 2026-12-12) All three are the
  **same size** and each is worth **1 point**. (user) Round, grey stone, crenellated at the top, open so a corpse
  can drop in. (user, from the photos)
- **No limit** on how many corpses a tower holds. (user, 2026-12-12)
- Sizes and distances: (Claude's call, open question 2) the wall about 1.3 m from the catapult in scene units,
  towers 1.0 to 1.6 m behind the wall, tall enough that their tops show over it.

## 5. The corpses
- Ragdolls with a head, body, arms and legs, like Baby Toss's babies but grown men. Cartoon look, full gore.
  (user, 2026-12-12) What the gore is: blood that sprays when a corpse lands hard and splats on the stone and
  grass, stays for the turn, and a wounded, bloodied look. Limbs stay on. (Claude's call, open question 4)
- A different corpse every launch: clothing, skin, hair and wounds vary. (Claude's call)
- Corpses stay where they land for the rest of the turn; the field is cleared between turns. (Claude's call, as
  in Baby Toss)

### Live corpses
- **A live corpse** is still alive. Before launch it **twitches and groans** in the catapult, so it's clear you have
  one. In flight it **wiggles and spins and drifts to a random side**, which mildly changes where it goes. It
  screams as it flies. (user, 2026-12-12)
- How often depends on the difficulty (§6): (user, 2026-12-12)
  - **Easy:** never.
  - **Normal:** 1 in 6 corpses, and **never more than one in a turn**.
  - **Hard:** every corpse is alive.
- How strong the drift is, and when its side is picked (at launch): Claude's call, for the user to tune.

## 6. Rules
### Setup
- Players type their names, 1 to 12 (one player is practice). (user, 2026-12-12)
- **Difficulty:** Easy, Normal or Hard (§5). (user) Default Normal. (Claude's call)
- **Target: 6 points.** (user, 2026-12-12) Whether it can be changed at setup: open question 1.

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
- Whether a corpse that misses can still count if a later corpse knocks it in (a late in): open question 1.

### Winning
- **First to 6** wins. (user, 2026-12-12) Whether a player must hit 6 exactly (bust if over), and whether the round
  finishes so everyone gets the same number of turns, with a tiebreak: open question 1. Baby Toss does all three.

## 7. The catapult
- **Pull the catapult arm down to set power, aim side to side, release.** (user) The corpse is loaded in the
  catapult's bucket before each launch.
- The catapult turns on its base to aim. (Claude's call)

## 8. Controls (Claude's call)
- **Touch or mouse:** press anywhere on the field and drag down to pull the arm down; how far sets the power. Drag
  sideways to aim. Let go to launch. The same feel as Baby Toss's pull-back (its §8): a ring where the pull started
  (dragging back to it cancels), a power bar, and a short aim line on the ground.
- **Keyboard:** Left and Right aim, Up and Down set power, Space or Enter launches.
- A hint explains dragging before the first launch of a game.

## 9. Screens
- **Setup:** the logo, players, difficulty, Sound, and a start button.
- **Playing:** the current player, how many of their 3 corpses are left, the scoreboard (every player's score and
  the target), and a settings button.
- **Paused:** Sound, Keep playing, Quit to setup.
- **Game over:** the winner's name, the final scores, Play again (same players) and Change players.
- (Claude's call: the layout, as in Baby Toss. Button and screen words are plain until the user gives theirs.)

## 10. Sound (Claude's call)
- Creak and thunk of the catapult, thuds on grass, stone knocks on the wall and towers, wet splats for gore, a
  short tune for points, and groans and screams for live corpses. All made by the page; no sound files.
- Sound has its own on/off setting, on by default.

## 11. Settings
- **Sound:** on/off, on by default, on the Setup and Paused screens, remembered on the device. (Claude's call)
- Difficulty is chosen at setup and remembered with the last setup. (Claude's call)

## 12. Later
- Flavour: calls, taglines, winner lines, skulls on the wall's crenellations as in the photos. (user, 2026-12-12)

## 13. Open questions
1. **Winning and late ins** (§6): must a player hit 6 exactly, with a bust going back to the turn's start score?
   Does the round finish so everyone gets the same turns, with tiebreak turns for ties? Can a missed corpse count
   later if knocked in? Can the target be changed at setup, or is it always 6?
2. **Look of the scene** (§4): the real game is a model on a green felt table with black boards behind it. Should
   the video game look like that tabletop model, or like a full-size siege (open ground, sky, a real catapult)?
3. **Tower layout** (§4): in the photos the towers stand at different heights. Same size was chosen; confirm, and
   say whether the near tower is in the middle.
4. **Gore** (§5): blood sprays and splats, limbs stay on. Is that right, or should limbs come off?
