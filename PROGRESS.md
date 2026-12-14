# Progress

Current state only. Update at the end of every session. What a game does lives in its SPEC, not here.

## Website
- **https://worst-games.netlify.app** (from `main`): a home page with a Play link to each game. **The user still
  needs to create the Netlify site** (Import from GitHub → `blargoflatsome/worst-games`, branch `main`, site name
  `worst-games`; `netlify.toml` has the build settings).

## Tutorial
- The root `README.md` is a tutorial on how Baby Toss was made, with a small working example game in
  `tutorial/starter.html` (not published on the website).

## Baby Toss
- **Playable:** https://claude.ai/artifact/5kRh1GF6sBmgAuCuHN92g6 (private; share from the page's Share menu).
- **Phase 1 is complete** (user, 2026-11-27): everything in the [SPEC](baby-toss/docs/SPEC.md) is built and on `main`.
- **Phase 2 (later):** multiple and unlockable baby skins (SPEC §12).
- **Photos on the home page** (2026-12-14, branch `home-gallery`, not merged): "As seen in real life" under the Play
  button, 11 photos of the real game in `baby-toss/photos/` (SPEC §9), the same gallery as Genghis Pong's.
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
  houses and the church. A tavern (front left) with five
  drinkers round three tables who cheer with raised mugs when someone scores, fall when hit, and whose tables tip
  over; a blacksmith (front right) with a forge, anvil and barrel that all collide. Cobblestones cover the ground
  behind the wall. None of it scores; it is all put back each turn (SPEC §4).
- **End-of-round heads and zoom** (2026-12-12, same branch): new severed heads wait until everyone
  in the round has played, then the camera visits each spike that got heads, left to right, and they slide down
  onto the stack before the next round; scores and +1s still show at once. Zoom towards the spikes in the
  overview: mouse wheel, double tap or double click (again to zoom out), or the + and − keys; it resets when the
  camera leaves the overview (SPEC §4, §8, §13.6).
- **Realistic heads, a head crew, straight stakes** (2026-12-12, same branch): stakes stand straight
  so the point lines up; during the end-of-round heads a wheelbarrow full of heads, one person by it and one on a
  ladder put each new head on, newest on top, about 2.5 s a head (SPEC §4, §13.7). The crew are always there; no
  launching while zoomed in; a Skip button (bottom centre) puts every head on and goes back to the overview.
- **The realistic custom head** (2026-12-12, same branch): the user chose the realistic head from the
  comparison page (`genghis-pong/prototypes/heads.html`); the game's severed heads are now that head, with a
  better-defined nose (bridge, tip, nostril wings, dark nostrils, a crease to the mouth), at the crew's scale,
  detailed within about 11 m and a cheap version of the same face farther off; up to 16 faces a game, reused. The
  CC0 3D-model plan is not going ahead (SPEC §12 Later). Checked in headless Chromium at 1280x800 and 360x740;
  republished (game 1797146918-a18c, head comparison 1797146919-9272).
- **A model village and a Mongol crew** (2026-12-13, same branch): the houses, church, tavern and
  blacksmith are built from Kenney's CC0 Fantasy Town Kit 2.0 and Castle Kit 2.0 pieces, stored in the page as
  compact vertex data (about 84 KB, no loader library) with toned-down colours; collisions are unchanged. The head crew are Mongols of Genghis
  Khan's time built in code (deel, sash, boots, a fur-trimmed hat and a helmet); no CC0 Mongol models exist. The
  aiming hint shows only while aiming from the overview; on a phone the heads camera shows the whole wheelbarrow
  (SPEC §3, §4, §8, §13.8). The people are still simple shapes (models for them are in §12 Later). Republished
  (1797148848-a9ee).
  The head comparison page is `genghis-pong/prototypes/heads.html` (private artifact
  https://claude.ai/artifact/WB8TPRcD29P2bAS86CrnH8); the user chose the realistic head.
- **Stronger wind, no breaking windows, robe skirts** (2026-12-13, same branch): the tavern's
  breaking windows are gone (its front is solid). The wind pushes harder (35% of a corpse's weight strong, 15%
  light) and shows more: a bigger arrow (orange in strong wind), harder-flapping flags, smoke blown over, more
  slanted rain, grass and trees leaning, streaks of wind past the view. Aim now goes to 36° at the same drag rate
  so the far back tower can be hit in a strong side wind. The nobles' robe skirt now shows (it had no size).
  Republished (1797149926-bccb).
- **3D people and filled windows** (2026-12-13, same branch): corpses, nobles, tavern drinkers and
  the head crew are Quaternius RPG Characters models (CC0) re-skinned to the ragdoll, recoloured per person, with
  the cartoon eyes on their blank faces; the crew are the wizard dressed as Mongols (deel, sash, black beard, fur
  hat or helmet); the severed heads are unchanged; torn-off limbs come off as their own piece. Every building has
  a dim inside behind its windows. The page is about 940 KB. Checked in headless Chromium at 1280x720/800 and
  360x740: standing lineup, flight, a torn limb, nobles walking, drinkers cheering, the village up close; not
  checked: the crew at the end-of-round heads close up, speed on a real phone (SPEC §3, §4, §5, §13.9). Republished (1797159088-5c98).
- **Running nobles, a dragon, life-size houses** (2026-12-13, same branch): sick nobles run (about 3x faster) out
  of the trapdoor or door to the edge before they vomit. A full-power throw is caught by a dragon 70% of the time;
  it flies off with the corpse, which scores nothing, and the camera watches it go. Village houses are life-size
  (storeys about 3 m) (SPEC §4, §5, §7). The tavern and blacksmith keep their old size.
  Republished (1797160261-e31e).
- **Better dragon and roar** (2026-12-13, branch `genghis-dragon-art`): the dragon is rebuilt with a smooth body and
  neck, pale belly, horns, spines and a spade tail; its wings have shoulder, elbow and wrist joints with four fingers,
  and a scalloped membrane that stretches as they beat and sweeps back in the dive. The roar is a growling, open-mouthed
  roar instead of a low buzz. Checked in the in-app browser (no errors); the roar not listened to.
- **Wall cleared at about 17% power** (2026-12-13, merged to `main`): the launch curve's
  12.9 m/s point moved from 25% to 20%, so the near tower's window is wider in a tailwind (strong tailwind 28–36%,
  was 31–37%). A weather test of all 34 patterns found every tower winnable; back towers unchanged and the dragon
  never needed (SPEC §8, DECISIONS.md). Checked in headless Chromium at 1280x800 and 360x740: no errors, a 40%
  throw lands in the near tower. Republished (1797206745-a723), with the better dragon and roar.
- **Photos on the home page** (2026-12-14, branch `home-gallery`, not merged): Genghis Pong's card has "As seen in
  real life" under its Play button: three thumbnails of the real game (`genghis-pong/photos/`, WebP) that open a
  large photo window (SPEC §9). Checked in headless Chromium at 1280x800, 360x740 and 320x640: no errors, opening,
  arrows, wrapping, Escape, the X and clicking outside. Not checked: swiping on a real phone, Safari's click-outside
  fallback. The alt text (both games) is Claude's, for the user to check.
- **Next:** the user plays it and tunes the feel (SPEC §13), including how floppy the corpses are and the camera and
  nobles' timing; then flavour (calls, taglines, winner lines, skulls on the wall) in the user's words.
- Noticed, not fixed: the HUD's name pill wraps a short name at 360 px; before the first launch the hint covers
  the towers on a phone.

## Not yet done to the standards
- No automated tests.
