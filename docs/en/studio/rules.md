# Rules

The **Rules** page edits the Game Settings asset: difficulty, bullet looks, items, overdrive, upgrades, screens and sounds.

![The Rules page.](../../assets/studio-rules.png)

## Difficulty

Each level has Lives, Bullet Speed, Fire Rate (how quickly patterns run), Enemy Health and a Score multiplier. The sample uses EASY, NORMAL and HARD. **Default Level** is the one chosen first.

## Ships

The ships on the select screen, in order; Start Power; and the Graze Radius used for close calls.

## Bullet looks

Each look has a name, a sprite, a hit radius and *Face direction* (turn the sprite along its flight). All bullet sprites must be on the effects sheet, because bullets render in one batch.

## Lives and bombs

The most bombs a player can hold, and the scores that give one more ship.

## Items

A picture and a glow colour for each kind of item; how often an enemy with no item of its own leaves a random one, and the odds of each kind; how fast a weapon item changes the weapon it shows; and how near the ship pulls items in.

## Missiles, options and shield

Missile guns per level and their interval; the most options, their formation (*Follow* trails the ship, *Fixed* sits beside it, *Orbit* circles it), their pictures, guns and interval; and the most shields at once.

## Overdrive

How much a close call, a kill and a medal fill the gauge, how long overdrive lasts, and how much faster and harder the ship fires.

## Upgrades

The upgrades offered between stages. Each has a name, a short note, a kind, an amount, the most times it can be taken and an optional icon.

## Effects sheet, screen and sound

Player shots, the hit dot, medals, explosions, flames, smoke, the logo, the title background, the HUD sheet, music and sound cues.

A **Sound Cue** can hold several takes that play in turn, so a frequent sound does not tire the ear. **Min Gap** and **Max Voices** keep rapid sounds from piling up.

Some events have a sound of their own that you can leave empty:

| Sound | Where | When empty |
|---|---|---|
| Skill | Ships page, per ship | Bomb sound |
| Overdrive | Overdrive card | Bomb sound |
| Shield Break | Shield card | Player hit sound |
| Upgrade Pick | Upgrades card | Confirm sound |

## Related pages

- [Ships](ships.md)
- [Your own game](../making/own-game.md) for the effects sheet
