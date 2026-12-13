# Decisions

Significant decisions and changes of mind for Genghis Pong, with the reason, newest at the bottom. Add new
decisions at the end.

- 2026-12-12: New game, Genghis Pong, from the user's tabletop game (photos in `photos/`). Launch corpses from a
  catapult over a wall into three towers, like beer pong with towers for cups. (user)
- 2026-12-12: 3 corpses a turn; 1 point each in a tower; +1 for all three in, +1 more for one in each tower, so 5
  at most. Three same-size towers in a triangle, one near and two behind, no limit per tower. First to 6. Misses
  score 0. 1 to 12 players. Cartoon look with full gore. (user)
- 2026-12-12: Live corpses twitch and groan before launch, then wiggle, spin and drift to a random side. Easy: none.
  Normal: 1 in 6, never more than one a turn. Hard: all of them. (user)
- 2026-12-12: Basic game first; flavour (calls, taglines, winner lines) later in the user's words. (user)
- 2026-12-12: Built from Baby Toss's code and tech (three.js r128, cannon.js 0.6.2) so the two games behave alike.
  (Claude's call)
- 2026-12-12: First to 6, not exactly 6 (no bust). A full-size siege, not the tabletop model, with on-screen text
  in the logo's style. Towers all the same size. Limbs tear off when the body hits the wall or a tower hard, or
  when a limb hits a spike on the wall, which sends the body spinning. Live corpses scream as they're thrown. (user)
- 2026-12-12: The round finishes after someone reaches 6. Late ins count. Target always 6. Near tower in the middle,
  two behind to the left and right. Spec agreed; build the basic game. (user)
- 2026-12-12: Basic game built (Claude's calls, for the user to tune): the wall 16 m away and towers 21 and 27 m
  away, closer than first planned so one view shows the catapult and the tower tops over the wall; drag left aims
  left (Baby Toss's slingshot aims the other way, but a catapult turns towards the drag); the corpse lies across the
  bucket so it's in view; crosses for dead eyes, open eyes for live corpses.
- 2026-12-12: After playing: "The game looks very bland and boring. The sound when you throw a corpse is nothing like
  a scream. The bodys are too stiff. The ground should be grassy not a desert. The towers should be further apart."
  So: a green meadow with swaying grass, clover and wildflowers; back towers about 8 m to each side; floppy corpses
  with elbows and knees; trees, bushes, clouds, warm late-afternoon light and stronger colours, a Mongol camp
  behind the catapult and smoke behind the castle; a real recorded scream and groan instead of made-up voices,
  which ends the "no sound files" rule. (user)
- 2026-12-12: The sounds, both CC0 1.0 (public domain, no credit needed), trimmed and built into the page as MP3:
  the scream is 2.85 s (19.05–21.9 s) of "Man screaming.wav" by Archeos, https://freesound.org/s/325548/ ; the
  groan is "Groan_male_normalised.wav" (uploader's account since deleted), https://freesound.org/s/171758/ ,
  0.35–3.65 s. Taken from Freesound's MP3 previews. (Claude's call: which recordings and which part)
- 2026-12-12: With the towers farther apart (Claude's calls, for the user to tune): near tower 20.5 m, back towers
  8 m to each side; aim up to about 24° each way and a little more top speed so the near tower is still about 40%
  power and the back towers about 65%; joints much softer, with elbows and knees; wide screens use a lower camera
  that shows a strip of sky, phones keep the higher one so the towers show over the wall.
- 2026-12-12: After playing: "Launching a body feels slow, aiming is difficult depending on where you touch the
  screen maybe the catapult doesnt move as far as it should as you drag. Instead of points displaying on the screen
  could each player get a spike and as they get points severed heads are placed on the spike." So: a flatter,
  faster throw, a faster catapult and shorter waits between corpses; full aim in about a quarter of the screen
  width from the press; a head spike per player in front of the camp instead of the points call. (user)
- 2026-12-12: How (Claude's calls, for the user to tune): the throw leaves at about 34° instead of 49° and takes
  about 1.6 s to the near tower instead of 2 s (near tower still about 40% power, back towers about 65%); the arm
  swings 60% faster and winds back twice as fast; a corpse counts as stopped after 0.35 s, the next is loaded 0.6 s
  later, the turn banner shows 1 s; full aim at a quarter of the width, at most 320 px; stakes either side of the
  catapult in player order, heads bigger than life, tiebreak points add heads, names as labels under the stakes.
- 2026-12-12: The wall hides the back towers' feet. The user: keep the wall at 16 m (it must stay hittable) and
  raise the overview camera to about 26 m so the feet show. (user)
- 2026-12-12: Sick nobles: when a corpse scores, 1 to 3 nobles come out, stagger and vomit, then collapse and lie
  there for the rest of the turn; corpses can knock into them. Near tower: a door at the top, staggering along the
  battlements. Back towers: a door at the tower's foot. (user)
- 2026-12-12: Follow camera: on launch it swoops in behind and above the corpse and follows it; on landing it holds
  on the body until it stops; if it scored it stays on that tower while the nobles come out, then glides back to
  the overview. Aiming is always from the overview. Reduced motion cuts between views instead of gliding. (user)
- 2026-12-12: How (Claude's calls, for the user to tune): the near tower's door is in a small stair turret on the
  back of its top and the back towers' doors face the catapult, neither touching the physics; nobles in rich robes,
  gold belt and chain, velvet cap, no wounds; near-tower nobles climb over the merlons as they stagger and fall back
  onto the top; a corpse touching a standing noble knocks them down; vomit splats like blood; a page-made retch;
  the overview at 28 m up and 12 m behind the catapult (26 m left the near feet behind the spikes), with no strip of
  sky; the follow sits about 6.5 m behind and 3 m above, the tower view holds 3 to 6 s (until the first noble is
  down), the glide back about 1.1 s;
  late ins bring nobles but don't move the camera; the head-spike names hide while the camera is away; the turn's
  last corpse waits for its nobles to go down.
- 2026-12-12: After playing the nobles build: "The corpses are still very stiff when flying in the air, when you get a
  bonus point a +1 should float above your stack of skull. Lets cut the max players down to 6 and the top score
  board should be a menu you can open and close so its not in the way of your view. Can we find a different groan?
  Maybe 3 that it randomly switches between so its not so repetitive and a longer pause between them. The power
  level needs to be adjusted so that at lower levels you have a chance to not clear the wall [...] Front Tower -
  the door should face the catapult, the person should be a little smaller. From the new camera angle I cannot
  really see the spikes with the heads, maybe if they were closer to the wall? Can the area behind the wall look
  more like a medieval city with the towers still being the clear targets?" (user) The flag they also mentioned
  is no longer an issue with the new view (user). Groans: three new CC0 recordings from Freesound (user OK to
  download). Scoreboard: closed by default, a button opens it (user).
- 2026-12-12: How (Claude's calls, for the user to tune): looser joints in flight; one floating +1 per bonus
  point; scoreboard closed between turns, Escape closes it; groans never the same twice in a row, 2.5 to 4.5 s
  apart; the lowest power falls short of the wall; nobles at 85% size; head spikes in a row close in front of the
  wall; the city is houses, roofs and a spire, lower and duller than the towers, scenery only.
- 2026-12-12: Built (Claude's calls, for the user to tune). The three groans, CC0 1.0, from Freesound's MP3 previews,
  trimmed at frame boundaries: "GROANING.wav" by vmgraw, https://freesound.org/s/257706/ , 1.15–2.75 s (quiet, so
  played 4.5 times louder); "Groans from a Man" by FuzzyTuesday, https://freesound.org/s/730386/ , 6.75–7.75 s;
  "Pain part 1: groan, torture, suffering, despair, man, male" by kentspublicdomain,
  https://freesound.org/s/344682/ , 4.55–7.1 s. The old groan (171758) is gone. In flight the joint springs are at
  15% (the waist stays firm) and the limbs get a random kick at release. Power no longer sets the square of the
  speed: a curve through 9 m/s (none), 12.9 (25%), 15.6 (40%), 18 (65%) and 21.4 (full), because with the old one
  the wall was cleared well below a quarter; and the corpse now always leaves at the release angle (before, a slow
  frame let the arm swing past it, so shots changed with the frame rate). The near tower's turret stands out over
  the back of the tower between two merlons, on a corbel, its door facing the catapult; nobles step out and walk
  along the battlements. Head spikes 13.4 m out, just in front of the wall, from 3.3 m either side of the track.
  The city: about 100 timber-framed houses (instanced) and a church with a slate spire behind, none within 2.5 m
  of a tower, none on the open ground around the towers or on the back towers' noble ground.
- 2026-12-12: About the near tower's stair turret, with a screenshot crossing it out: "get rid of the thing I crossed
  out in this image" (user); the door at the top facing the catapult stays. Replaced by a wooden trapdoor in the
  battlements at the back of the top, its lid standing open towards the catapult, which the nobles climb out of
  (Claude's call); "trapdoor is fine" (user).
- 2026-12-12: "can we add Wind Resistance as a mechanic to help make the physics more interesting? Each Round the
  wind changes direction or is calm at random and the direction impacts how the corpses angle or if its straight on
  at the catapult it adds resistance to distance. If its raining the bodies are heavier so they require more power
  to arc? A wind direction arrow would show on the left side of the screen and the banners would animate blowing
  in that direction. Rain would have just show rain coming down." (user) Answers (user): each round picks calm,
  light or strong at random, from a random direction; strong can push a corpse about one tower-width off its line,
  light about half that; the arrow's size shows the strength; rain is picked each round with the wind, about 1
  round in 4, and in rain the corpses need about 10% more power to reach the same tower; Easy is always calm (no
  wind, no rain), Normal and Hard have both. Claude's calls in SPEC §6 (Wind and rain).
- 2026-12-12: "the trap door should be in the same platform the corpses land on, not on the palisades as that
  doesn't make sense. The village should improved, more realism, you should be able to hit the buildings with a
  corpse. One building toward the front should be a tavern, maybe you could have corpses break threw windows.
  People outside the tavern cheer with raised drinks when you score. You can also hit them and overturn their
  tables These do not earn points but they be fun easter eggs for a player to uncover when shooting too hard. Have
  another front building be a blacksmith that can also be hit with corpses. The ground around the buildings and up
  to the wall should be cobblestone streets not grass" (user) Answers (user): the nobles come up through the
  trapdoor among the corpses lying in the pit, then climb onto the battlements as before, and a corpse lying on the
  trapdoor still counts; the tavern and blacksmith stand in the front row of the village, just behind the wall near
  the towers, where overshot corpses land, one on each side; the cobblestones cover all the ground behind the wall,
  round the towers too. Claude's calls in SPEC §4 (the village) and §13.5.
