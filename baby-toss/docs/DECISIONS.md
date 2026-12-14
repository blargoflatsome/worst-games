# Decisions

Significant decisions and changes of mind for Baby Toss, with the reason, newest at the bottom. Add new decisions at
the end.

- 2026-11-27: Build it as a browser game first (one web page, phone and computer, nothing to install), published as
  a private claude.ai Artifact; app store versions only later, if the game is fun. User approved the plan.
- 2026-11-27: Can values and sizes from the user: front can small, 2 points; middle can big and tall and easy,
  1 point; back can very small and hard to see behind the middle can, 5 points. A baby must be fully in to count.
  3 babies a turn. Target chosen at the start, default 20. Set throwing distance, multiplayer, teams optional. (user)
- 2026-11-27: Look: realistic, but the babies stay dolls with doll physics. In the game they can move and cry like
  they're alive, with a setting to turn that off. Name "Baby Toss", tagline "Kid Tested, Mother Approved!", no
  opening intro. (user)
- 2026-11-27: Tech (Claude's call): three.js r128 and cannon.js 0.6.2 from cdnjs, chosen because the Artifact page
  only loads pinned UMD builds from a few CDNs; both are old but stable, and swapping them is a big job.
- 2026-11-27: Win at exactly the target, and everyone gets the same number of turns. (user) The first version had
  the game end the moment someone reached the target; changed so the round always finishes.
- 2026-11-27: Babies are stuffed and flexible in the body with hard vinyl head, arms and feet; seven grips (head,
  each hand, each foot, both feet, overhand by the body), each valid with different physics. (user) Built the baby
  as a ragdoll of seven parts with soft joints, replacing the first version's one stiff piece. How each grip throws
  (arc, power, spin, accuracy, curve) is Claude's first version, for the user to tune.
- 2026-11-27: Going over the target is a **bust**: the score goes back to the start of that turn. (user) Replaces
  Claude's first version, where the throw just didn't count. Claude's call: a bust also ends the turn (open
  question in SPEC §13).
- 2026-11-27: Ties at the target are settled by tiebreak turns, most points wins, repeated until one leads. (user
  confirmed Claude's proposal)
- 2026-11-27: Splat! (the HORSE-style mode) is set aside; focus on Baby Toss. (user)
- 2026-11-27: Project rules carried over from the user's other repos (My Brain, Catacombs of Despair): spec first,
  don't guess, decisions log, glossary, accessibility, reuse, modern web, branch per change. (user asked; Claude
  picked which rules fit)
- 2026-11-27: Rule clarifications (user, in a grilling session). Teams removed to keep it simple: players go in the
  order listed. A bust ends the turn, and so does reaching the target exactly. A baby that stops fully in keeps its
  points even if knocked out later. A baby that stops anywhere else can still be **late in**, knocked in by a later
  baby or wriggling in by itself, at any time until the turn ends (waiting is allowed); it scores then, once. Points
  that land at the same moment are added together before the bust check. Stacked babies count if fully in. Over
  the fence is just 0. Babies stay where they land until the turn ends. Cans wobble but never tip (may revisit).
  1–12 players; target 1–500 in steps of 5. Replaces Claude's first version, where each baby was scored only once,
  when it stopped.
- 2026-11-27: Built the rule clarifications. Teams are gone from the page. Each baby has a state (flying, in, out,
  gone) and the yard is watched until the turn ends, so late ins score whenever they happen, even while the player
  aims. Fully in now uses each part's whole size (before, half of it could poke over the rim). Cans wobble in the
  picture only. Claude's calls: "same moment" is 0.35 s (open question in SPEC §13), stopped is 0.5 s still, the
  wait for the last baby is capped at 6 s, and a late in's call says "Late in!". Also moved the script's messages
  into one `MSG` table and the scoring and turn order into plain functions (CODING_STANDARDS §2, §4).
- 2026-11-27: Swipe controls reworked after the user played on a Samsung phone: the swipe area felt small, the front
  can was hard to aim for, and releasing often threw short or far. A swipe can now start on the grip buttons (the
  bottom of the screen, where the thumb starts), full power needs a longer swipe and power is spread evenly across
  the cans (front to tall can went from about 40 px to about 90 px of finger travel), aim follows sideways
  movement instead of the swipe's angle, and the last 0.08 s before the finger lifts is ignored. (user agreed to
  Claude's proposal)
- 2026-11-27: Throwing changed from swiping up to pulling back like a slingshot. (user) Full power had needed a
  swipe of 70% of the screen. Claude looked at similar games (slingshot, darts, golf, cornhole): pull-back is the
  common one-gesture design, needs only a short pull and keeps the finger off the target; timed power meters are
  hard to hit on touch. Full power is now a third of the screen. If it doesn't feel good, a backswing and toss
  (slide down for power, flick up to throw) is next (SPEC §13).
- 2026-11-27: The aim guide is now a dashed line on the grass pointing where the throw heads, plus the power bar.
  The dotted arc it replaces spread up the screen near the camera, so the user couldn't tell how aiming worked and
  thought pressing over a can should aim at it. The line has a fixed length, so it still never shows the landing
  spot. (user asked for clearer aiming; Claude's design)
- 2026-11-27: Pull back with the aim line on the grass feels good; the backswing-and-toss fallback is dropped. (user)
- 2026-11-27: More realistic graphics for the yard and light, the babies and the cans (user picked those three, not
  camera effects); quality drops by itself on slow devices, with no setting (user). Built with the three.js r128
  already loaded, no add-on files: the sky dome is also the light and reflection source; grass blades are one
  instanced mesh that doesn't write depth (drawn far to near) so the aim line stays visible over it. Colours picked
  by eye are now converted to linear, which fixed babies looking washed out. A frame slower than 0.5 s was first
  ignored as a tab switch, which would have stopped a very slow phone ever dropping detail; now only the first
  frame back from a hidden tab is ignored.
- 2026-11-27: Over the fence sets off fireworks before the 0 PTS call (user). They burst low over the fence, at 2.9
  to 4.4 m, so they show on a phone screen and in front of the trees; the first try burst too high and too soft to
  see. Only the foot grips clear the fence at full power in the current tuning (open question 1, grip feel).
- 2026-11-27: The held baby blinks, sometimes one eye then the other (user); tied to Living babies (Claude's call,
  following SPEC §2: acting alive is what that setting turns off).
- 2026-11-27: Scoreboard fixed at 320 px: the settings button was squeezed to 22 px and long names ran into the
  scores. Long names now end in "…" there.
- 2026-11-27: The tall can now looks like the user's real can from their photo: galvanized, "BABY TOSS" and the logo
  in black vinyl (not shiny), no orange "SPLAT!" (user). The lettering looks like Cooper Black, which isn't free for
  the web; Fraunces 900 with its softness axis at 100 is the closest Google Font (Claude's call). The logo is Claude's
  vector tracing (a baby diving into a wheelie bin with its lid open), kept once in the page's markup and drawn on the
  can from the same paths; the user can supply the original to replace it. The home screen shows the logo and uses
  the font for the name.
- 2026-11-27: Phase 2 added to the spec: multiple baby skins, some unlockable (user).
- 2026-11-27: On the home screen the logo's baby is drawn smaller and further from the bin, which reads better at
  logo size; the can keeps the logo as drawn, which the user liked. (user)
- 2026-11-27: The winner screen shows the user's Worst Human medal, cut out of their photo as a 24 KB WebP inside the
  page (so the game stays one file), and the user's throne stands empty left of the cans (user). The throne is
  modelled from simple shapes, not the photo. Skull and flesh lumps use a smooth indexed sphere (the first try was
  faceted), and the eye sockets are unlit black so they read as holes.
- 2026-11-27: Fixed the turn banner squeezing long names into a narrow column: a box centred at left 50% only got
  half the screen.
- 2026-11-27: The throne was rebuilt after the user said the first one looked bad: padded satin with diamond tufting
  and wrinkled shine, a pointed gothic arch with a stained border and turned spire, folded two-layer drapes,
  tapering monster arms with talons hooked over the front corners, and skulls with brow, cheekbones and deep sockets.
- 2026-11-27: Throne rebuilt again from the user's straight-on photo of it empty: one giant skull base (not a heap),
  a flat arched plywood board (not a pointed frame), a box cushion, six-button tufting, wing-like arms. (user)
- 2026-11-27: The throne's skull looked sad and the little side skulls seemed to float (user): the side skulls are
  gone, and the skull is now one sculpted surface, pushed in and out with darker hollows, brows low in the middle.
- 2026-11-27: Fixed the throne seat floating off the skull and 34 cm in front of the board (missed because only a
  front view was checked). The skull is now squared off into a solid block base, wider than the seat. Throne
  changes are now checked from the side as well as the front.
- 2026-11-27: The throne is removed from the yard (user), after several tries that didn't look right.
- 2026-11-27: More realistic babies and varied cries (user). The head is one sculpted surface with colour in the
  skin, like the throne's skull; glassy textured doll eyes with real eyelids replace painted eyes (blinks now move the
  lids). The skin glows slightly warm and takes less of the lawn's reflected light, which had turned shadows olive.
  Cries are built from a per-baby voice and six patterns (Claude's call).
- 2026-11-27: Fixed the held baby keeping one look all game (it was made once at page load); now every toss is a new
  baby, and the thrown baby keeps the held baby's look instead of getting a random one (user).
- 2026-11-27: Cries rebuilt after the user said they sounded harsh, too close and not like babies: a soft glottal
  tone through three vowel resonances (instead of sawtooth and square through narrow bandpass filters), baby pitch
  contours, less breath noise, a little distance and echo, and a limiter. Babies no longer cry while lying idle (the
  quiet wriggle stays); they give a short startled cry when tossed (user).
- 2026-11-27: Cries rebuilt a third time; the user said they still clipped, hurt and didn't sound natural or far
  away. Measured this time: the previous cries weren't clipping in the file but were heavily squashed (the browser's
  compressor adds its own makeup gain) and loud, with most energy near 900 Hz, which phone speakers can't reproduce
  well and overdrive on. Now each cry is synthesised sample by sample (vocal pulses with natural jitter and shimmer,
  breath, three parallel baby formants), normalised to a modest peak, heard through a yard bus (220 Hz high-pass,
  gentle 5.2 kHz low-pass, dark 1.4 s echo) and a soft limiter on all game sounds; no compressor. Measured result:
  centred near 1.5 kHz like a real infant cry, peaks about 0.2, crest 6-11, nothing over the limit even mixed with
  landing thuds.
- 2026-11-27: The cries' 1.4 s echo made them sound like they were in a tunnel (user). Replaced with a faint 0.3 s
  reflection mixed low: the tail after a cry went from 11 dB to 45 dB below the cry.
- 2026-11-27: The metal can's high three-tone ding was too cartoonish (user). Now a low modal bong: 20 uneven ringing
  pitches from 165-200 Hz up, higher ones dying faster, a short knock; also for the stuffed body, which had no metal
  sound before. Measured centre about 600 Hz for a head hit, 390 Hz for the body (the ding was 844 Hz, pure tones).
- 2026-11-27: Fixed grips out of reach with a mouse when the row doesn't fit (user): wheel scrolls the row, picking a
  grip scrolls it into view with room for the next, edges fade (following the modern-web-guidance tabs pattern).
- 2026-11-27: A baby landed in the front can but scored 0 because a foot slid in a second after it stopped (user).
  Cause: a baby is judged when its head and body have been still for half a second, while fully in needed every
  part, so a limb still moving could miss the check. The user changed the rule: a baby counts if its **body is in**
  (chest and belly inside and below the rim), whatever the head, arms and legs do. The scored parts are now parts
  the stopped check watches, which also fixes the timing.
- 2026-11-27: The feet looked like balloons (user): each was one 6 cm ball with beads for toes. Now a sculpted foot
  (ankle, heel, flat sole, wider ball of the foot, big toe on the inside, about 7 cm by 4 cm) built from a
  `FOOT_SHAPE` table. Looks only: the physics ball and the grips are unchanged.
- 2026-11-27: The logo is now the user's own (user): decoded from their Silhouette Studio file (BabyTossCup.studio3:
  outlines with curve handles, each piece's scale and position applied), without the B, so the bin is solid like
  the earlier tracing. Used on the home screen, the tall can and the website's Baby Toss card.
- 2026-12-14: The user sent 11 photos of the real game for the home page's "As seen in real life" gallery, the same
  one as Genghis Pong's (see genghis-pong/docs/DECISIONS.md, 2026-12-14). Stored in `baby-toss/photos/`; the row
  scrolls sideways, and only the open photo loads at once (the rest load as they come near), since the 11 large
  copies are about 900 KB together.
