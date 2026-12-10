# Feature overview

Everything below is in the package and runs in the sample game.

![The second stage scrolls sideways.](../../assets/game-horizontal.png)

## The game

- **Vertical and horizontal stages.** Each stage scrolls upward or sideways. The same waves, patterns and bosses play in both; a horizontal stage turns them a quarter.
- **Three ships.** Each has its own guns, three main weapons, a skill and a look.
- **Weapons and items.** Weapon power up to 4, weapon capsules that switch the main weapon, missiles, option drones, shields, bombs and extra ships.
- **Skills.** Barrier, Dash and Shockwave, each on its own button with a recharge.
- **Overdrive.** Close calls, kills and medals fill a gauge. When it is full, every bullet on screen turns into medals and the ship fires faster and harder for a few seconds.
- **Upgrades.** Between stages the player picks one of three upgrades that last for the run.
- **Scoring.** Medals, close calls and a chain multiplier. The best score is kept on the device.
- **Three difficulty levels** with their own lives, bullet speed, fire rate, enemy health and score multiplier.
- **Desktop and phones.** Keyboard, gamepad and touch, with on-screen button names that follow the last controller used.

## The Studio

- **Stages:** a timeline with a live field preview at the playhead.
- **Patterns:** up to 12 layers per pattern (fan, ring, spiral, aimed, wall, laser), bullet motion, splits, and a live preview that runs the game's own bullet code. 40 ready patterns.
- **Bosses:** health phases, moves, and up to 12 parts that fire and can shield the core.
- **Enemies, Ships and Rules:** every number of the game on one page each.
- **Problems panel and Validate:** anything that would break a run is listed and opens the asset in one click.
- **Play Test from the playhead**, with ship, difficulty, start power and invincibility.

## Under the hood

- 960 × 540 pixel picture, scaled with square pixels.
- 60 fixed steps per second, so patterns look the same on every machine.
- Up to 4,096 enemy bullets in plain arrays, drawn as one mesh, with no memory allocated per frame during play.
