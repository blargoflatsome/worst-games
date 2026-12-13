# Progress

Current state only. Update at the end of every session.

## Website
- **https://worst-games.netlify.app** (from `main`): a home page with a Play link to each game. Merged
  2026-11-27. **The user still needs to create the Netlify site** (Import from GitHub →
  `blargoflatsome/worst-games`, branch `main`, site name `worst-games`; `netlify.toml` has the build settings).

## Tutorial
- The root `README.md` is a tutorial on how Baby Toss was made, with a small working example game in
  `tutorial/starter.html` (not published on the website). Merged 2026-11-27.

## Baby Toss
- **Playable:** https://claude.ai/artifact/5kRh1GF6sBmgAuCuHN92g6 (private; share from the page's Share menu).
- **Built:** everything in the [SPEC](baby-toss/docs/SPEC.md): the yard and three wobbling cans, ragdoll babies,
  seven grips, exact target with bust, late ins, same-moment points, equal turns, tiebreak, 1–12 players (no
  teams), Living babies and Sound settings. Merged to `main` 2026-11-27.
- Throwing is pull back like a slingshot (SPEC §8), merged 2026-11-27.
- More realistic yard, light, babies and cans, with automatic quality drop (SPEC §3–5), merged 2026-11-27.
- Fireworks over the fence, blinking held baby, scoreboard fixed at 320 px, merged 2026-11-27.
- Tall can lettered like the user's real can; logo and can font on the home screen, merged 2026-11-27.
- Worst Human medal on the winner screen, merged 2026-11-27. (The throne was tried and removed.)
- **Body in** replaces fully in: a baby counts if its body is in the can, head, arms and legs may stick out
  (SPEC §6). Fixes a foot that slid in late costing a baby its points. Merged 2026-11-27.
- Sculpted feet instead of balloons (SPEC §5), merged 2026-11-27.
- The user's own logo (from their Silhouette file, without the B) on the home screen, tall can and website,
  merged 2026-11-27.
- Setup rules in the user's words; winner screen shows the name and "You are the #1 tosser!", merged 2026-11-27.
- **Phase 1 is complete** (user, 2026-11-27).
- **Phase 2 (later):** multiple and unlockable baby skins (SPEC §12).
- **Next:** the user plays it and tunes the grips; the open questions (SPEC §13), including how long "the same
  moment" is.

## Genghis Pong
- **Playable:** https://claude.ai/artifact/RxYqkQj26tsvkcgDFpzsmB (private; share from the page's Share menu).
- **Basic game built** on branch `genghis-pong-spec`, not merged: catapult, wall with spikes, three towers,
  ragdoll corpses with gore and limbs that come off, live corpses by difficulty, scoring with both bonuses, first
  to 6 with the round finishing and tiebreaks, setup, pause and game over, sound, a home page card. Everything in
  the [SPEC](genghis-pong/docs/SPEC.md) is built.
- **Livelier and floppier** (2026-12-12, same branch, not merged): a green meadow with swaying grass, clover and
  wildflowers; trees, bushes, clouds, warm late-afternoon light; a Mongol camp with gers, banners and a smoking
  campfire behind the catapult; smoke behind the castle; back towers 8 m to each side; floppy corpses with elbows
  and knees; a real recorded CC0 scream and groan built into the page (sources in DECISIONS.md).
- **Sick nobles and a follow camera** (2026-12-12, same branch, not merged): the overview is 28 m up so the back
  towers' feet show over the wall; the camera follows each corpse, holds where it lands, visits the tower it scored
  in and glides back (cuts with reduced motion); 1 to 3 nobles come out of the tower (a turret door on top of the
  near tower, a door at the foot of the back towers), stagger, vomit and go limp; corpses knock them down.
- **Built the 2026-12-12 feedback** (same branch, not merged): floppier corpses in flight; a floating +1 over the head
  stack for each bonus point; 1 to 6 players; the scoreboard is a Scores menu (closed by default, Escape closes
  it); three groans in turn with longer pauses; low power falls short of the wall (a speed curve, see SPEC §8);
  the near tower's door faces the catapult; nobles at 85%; head spikes just in front of the wall; a medieval city
  with a church behind the castle.
- **Trapdoor, wind and rain** (2026-12-12, same branch, not merged): the near tower's stair turret is gone; nobles
  climb out of a trapdoor at the back of its top. Each round picks calm, light or strong wind from a random
  direction, and rain about 1 round in 4 (never on Easy): the wind pushes flying corpses, rain makes them need
  about 10% more power; a wind arrow on the left, flags and smoke blow with it, rain falls (SPEC §6).
- **Trapdoor in the pit, a village you can hit** (2026-12-12, same branch, not merged): the near tower's trapdoor is
  in the floor of its pit; nobles climb up out of it among the corpses, then onto the battlements. Corpses hit the
  houses and the church. A tavern (front left) has four windows that shatter so a corpse goes through, and five
  drinkers round three tables who cheer with raised mugs when someone scores, fall when hit, and whose tables tip
  over; a blacksmith (front right) with a forge, anvil and barrel that all collide. Cobblestones cover the ground
  behind the wall. None of it scores; it is all put back each turn (SPEC §4).
- **Next:** the user plays it and tunes the feel (SPEC §13), including how floppy the corpses are and the camera and
  nobles' timing; then flavour (calls, taglines, winner lines, skulls on the wall) in the user's words.
- Noticed, not fixed: the HUD's name pill wraps a short name at 360 px; before the first launch the hint covers
  the towers on a phone.

## Not yet done to the standards
- Setup screen labels are still in the markup (fine by §4); the script's messages are in `MSG`.
- No automated tests.
