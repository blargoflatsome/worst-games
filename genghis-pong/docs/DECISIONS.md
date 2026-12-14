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
- 2026-12-12: "When we score a point can the camera show the new Severed head being added to the pole since they
  are still hard to see when zoomed out? Also, can a mouse wheel or pinch to zoom on a phone bring them into view
  during a turn?" (user) Answers (user): the camera shows the spikes "After all players in a round have played - it
  shows the spikes and each players earned heads that round sliding down onto their stack. Then starts the next
  round as normal"; the scores and +1 floats still update at once; zoom goes towards the spikes; "zoom has nothing
  to do with aiming"; coming back to the overview resets the zoom; instead of pinch, "what if instead of pinch to
  zoom, you zoom in by double tapping around the spikes and then zoom out by double tapping again" (asked because
  WCAG 2.5.1 needs a one-finger way to zoom). Claude's calls in SPEC §4 (the heads, zoom), §8 and §13.6.
- 2026-12-12: "make the severed heads more realistic (only when zoomed in if that saves resources) and the top spike
  is not alligned with the pole. it has shifted to the right. When we watch the heads being added to the spikes could
  it show A wheelbarrow full of heads on the ground. A person standing by the wheelbarrow while another person is on a
  ladder. The first person takes a head and hands it to the other on the ladder who then places the head on the
  pole?" (user) The point was off because each stake leaned a little at random while its point and heads stayed
  upright; the stakes now stand straight. Claude's calls in SPEC §4 (head spikes, the crew) and §13.7.
- 2026-12-12: "You cannot launch while zoomed in. Zooming in is only to get a closer view of the heads of spikes."
  and "The wheelbarrow crew should always be visible" (user). Claude's calls in SPEC §4 (zoom, the crew) and §13.7.
- 2026-12-12: "2.5 seconds per head is fine, but show a skip button if the players want to bypass the animation. The
  heads are too big when compared to the heads of the people. They should be to scale." (user) Claude's calls in SPEC
  §4: the heads are now the same scale as the crew (1.2 times life), the stack is tighter, the Skip button sits
  bottom centre.
- 2026-12-12: "Is there a way to improve the graphics so its not just simple shapes?" Options offered: real 3D
  models, richer shapes built in code, or textures and lighting only. The user chose "Real 3D models"; look:
  "Stylised low-poly" free CC0 packs; for people, castle and walls, village, and catapult and props; downloading
  the packs to choose from: "Yes, download". Claude's calls in SPEC §3.
- 2026-12-12: "Can you make a custom 3d severed head?" then "Match the cartoon, but also make the realistic one so
  I can compare" (user). Both are built in code on a comparison page next to a Quaternius character, before the
  model plan in SPEC §3 is approved. No sculpting program is available, so the shapes are made in code.
- 2026-12-12: "the realistic is way better, lets leave everything as it is but switch the severed heads to be the
  realistic one you made. If you can improve the nose that would be great. It lacks definition" (user). The model
  plan in SPEC §3 is not being built (moved to §12 Later); the severed heads use the realistic custom head with a
  better-defined nose. Claude's calls in SPEC §4 (head spikes).
- 2026-12-12: "fix the aiming text and wheelbarrow cutoff. Lets make the wheelbarrow people look like genghis khan
  era mongolians - if you can find 3d models for that do so otherwise do the best you can to design them yourself.
  Lets update the city to use the 3d models but leave the people for now I want to see how that looks" (user).
  The aiming hint now shows only while aiming from the overview; on a tall screen the heads camera stands farther
  back and more to the left. No free CC0 Mongol models turned up (a web search, and the Kenney and Quaternius packs
  on hand), so the crew are designed in code. The village and city buildings are built from two CC0 packs by Kenney
  (www.kenney.nl), downloaded earlier from kenney.nl: **Fantasy Town Kit 2.0** (houses, tavern, blacksmith, church
  hall) and **Castle Kit 2.0** (the church's bell tower), both "Creative Commons Zero, CC0" per their License.txt;
  credit is not required. The pieces are converted to compact vertex data in the page (no new library). Claude's
  calls in SPEC §3, §4 and §13.8.
- 2026-12-13: "The windows cant be hit so just remove the breaking windows idea. the winds impact on things in the
  game should be more obvious especially at the stronger winds. fix the nobles skirts" (user). The tavern's glass,
  its breaking and its sound are gone and its front collides as a solid wall. Claude's calls in SPEC §6 and §8: the
  wind pushes harder (35% of the corpse's weight strong, 15% light, was 20% and 10%), measured so a full-power shot
  in a strong headwind with rain still carries about 5 m past the back towers; aiming at 24° could not reach the far
  back tower in a strong side wind (it landed about 3 m off), so aim now goes on to 36° at the same drag rate; the
  arrow, flags, smoke, rain, grass and trees show the wind more, and streaks of wind blow past. The nobles' robe
  skirt had no size set, so it was drawn at a unit size; it now has the robe's size.
- 2026-12-13: "Keep 36" (aim up to 36°), "add 3D models for the people, but keep our severed heads, and update the
  models you use to look like mongols when you do the wheelbarrow people", "The windows on the buildings should be
  filled in so when you look past them you don't see an empty shell" (user). Asked which pack: the user chose
  **Quaternius RPG Characters** (over Kenney Mini Characters); asked whether bodies get our realistic head: "Spikes
  only", so bodies keep the model's head. Source: Quaternius (quaternius.com), "RPG Characters - Nov 2020", CC0
  (public domain), credit not required; downloaded earlier with the Kenney packs. The FBX models are re-skinned
  offline to the ragdoll's eleven parts and stored in the page as compressed vertex data and 512 px textures (no
  loader library). Warrior, rogue, ranger and monk are corpses and drinkers; the wizard is the nobles and, recoloured
  with a hat or helmet and a sash, the Mongol crew (no CC0 Mongol models exist). The cleric and the weapons are not
  used. Windows: a dark inside behind every building's walls. Claude's calls in SPEC §3, §4, §5 and §13.9.
- 2026-12-13: "The people who vomit should be running out the door or up the trap door to get to the edge, they
  move too slow. When a body is thrown full power could we have a griffon or a dragon or a roc swoop down and catch
  the corpse then fly away with it?" and "Fix the scaling on the houses, the one directly behind the middle tower for
  example is way too small" (user). Asked: the user chose a **dragon**, **no score and the turn goes on**, **a 70%
  chance** on each full-power throw, and nobles running **about 3x** the old speed. Houses are now life-size
  (storeys about 3 m), so only those near the towers stay below the tower tops. Claude's calls in SPEC §4, §5, §7,
  §10 and §13.1.
- 2026-12-13: A weather test (all 34 patterns: calm, and light or strong wind from 8 directions, each with and
  without rain) found every tower winnable, but the near tower's window in a strong tailwind was only about 7 points
  of power, because the curve was pinned between "a quarter clears the wall" and "the near tower at about 40%". The
  user chose to have the wall cleared at **about 17%** instead (SPEC §8): the curve point at 25% (12.9 m/s) moves to
  20%. Measured in headless Chromium with the game's physics (best aim, at least 3 of 5 throws in), near tower
  window before → after: calm 37–46% → 34–45%; light tailwind 34–41% → 31–40%; strong tailwind 31–37% → 28–36%;
  strong tailwind and rain 33–39% → 32–38%; strong headwind and rain 50–66% → 50–68%; wall first cleared about
  21–24% → about 17%. The back towers (above 40%) are unchanged, and the dragon (full power only) is still never
  needed: the hardest case, a strong headwind with rain on a back tower, needs 81–95%.
- 2026-12-14: "I wish to add image galleries to the Worst Games ... a small thumbnail carousel under each card with
  images of the real life version of that game. When you click the thumbnails it loads a large carousel in a Dialog
  that can be closed by an X in the top right corner" (user). The user chose the gallery **after the Play button**
  with the heading **"As seen in real life"**, and said where the photos live is a rule for this project only, not
  for the shared coding standards. Photos are stored in the game's own `photos/` folder as WebP (AVIF is smaller
  but slower to encode and less reliable on older iPhones). The cards became a subgrid so the two Play buttons still
  line up when only one card has photos (SPEC §9).
