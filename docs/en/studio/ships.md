# Ships

Ships are the player's choices on the select screen. A ship is used in the game when it is in the **Ships** list of Game Settings; the page shows **Add to Game Settings** for ships that are not.

![The Ships page with each gun's line drawn on the ship.](../../assets/studio-ship.png)

## Guns

Each gun fires when the weapon power is between **From Power** and **To Power**.

| Field | Meaning |
|---|---|
| Offset | Where the shot leaves, from the middle of the ship |
| Angle, Slow Angle | The angle, and the one used while moving slowly, so guns can close in to a focused stream |
| Damage, Speed | Per shot |
| Every | The gun fires every n volleys |
| Homing | How hard the shot turns toward enemies |
| Shot | The look from Game Settings' player shots |
| Pierce | The shot passes through enemies |
| Length | Turns the shot into a beam of that length, for laser weapons |
| Follow | The shot moves sideways with the ship after it is fired, so a stream of beams stays one straight line |

The preview draws each gun's line at the chosen power, solid for normal and dashed for slow movement.

## Weapons

A list of main weapons, each with a name and colour (shown on the HUD and on weapon items), its own time between volleys and its own guns. The ship starts with the first; weapon items switch between them. When the list is empty the ship uses the Guns above.

## Look

Still (level flight), Bank (leaning), and for horizontal stages Side, Side Up and Side Down, plus the Engine flame point. **Life Icon** is the small spare-ship icon in the score panel; like the other HUD icons it must be on the effects sheet. When it is empty the Game Settings life icon is used.

**Ship sheets.** Instead of the separate sprites you can give a ship **Lean Frames**: five lean steps from hard left to hard right, each with the same number of flame frames, in that order. A sheet with four flame frames per step has 20 sprites. Slice it in the Sprite Editor, then use **Read a ship sheet > Fill Lean Frames** on the Ships page; you can also fill the list by hand for any other number of flame frames. Lean frames replace all the other sprites.

## Handling

Move speed, slow speed, hit radius, bombs per life and the time between volleys.

## Skill

Barrier, Dash or Shockwave, with its Recharge time, how long it lasts, its Size (barrier radius, dash distance or wave radius), the Damage it does and its **Sound**. Leave the sound empty to use the bomb sound. Leave the skill at None for a ship with no skill.

## Related pages

- [Rules](rules.md) for missiles, options, shields and overdrive
- [Sample game](../getting-started/sample-game.md) for the three sample ships
