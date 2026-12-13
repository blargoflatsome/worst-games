# Genghis Pong

A tabletop game made into a browser game. Launch corpses from a catapult over a castle wall into three towers.

## Play

Open `index.html` in a browser (phone or computer). It loads three.js and cannon.js from cdnjs, so it needs an internet connection.

- Press on the field, pull down to load the catapult and let go. Pull farther to launch farther; pull left or right to aim.
- Keyboard: arrow keys aim and set power, `Space` or `Enter` launches.

## Rules

- Each player launches **3 corpses** a turn, in the order listed. 1 to 12 players.
- **1 point** for every corpse that lands in a tower; its body has to be in, limbs can hang out. A corpse knocked in later in the same turn counts then.
- **+1** if all three of your corpses get in on your turn, and **+1 more** if there's one in each tower. 5 at most in a turn.
- **First to 6.** The round always finishes, so everyone gets the same number of turns; the most points wins, and a tie for the most goes to tiebreak turns.
- **Difficulty:** Easy has no live corpses; Normal has one now and then (1 in 6, never two in a turn); on Hard every corpse is alive. A live corpse twitches and groans in the catapult and wiggles, spins, screams and drifts to one side in flight.
- Limbs come off when a corpse slams into the wall or a tower, or catches a spike on the wall.

The full rules are in [docs/SPEC.md](docs/SPEC.md).
