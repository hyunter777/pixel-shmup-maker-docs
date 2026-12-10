# Bosses

A boss has one or more **phases**. Each phase has its own health bar, movement and patterns, and the boss moves to the next phase when the bar is empty. Beating the last phase ends the fight.

![The Bosses page with a boss of the horizontal stage.](../../assets/studio-boss.png)

## Preview

The boss at rest with the patterns of the selected phase playing. The orange box is the core that takes damage, the green cross is where the core's bullets leave, and white boxes are parts. Drag a part to move it.

## Boss fields

| Field | Meaning |
|---|---|
| Title | Shown under the health bar during the fight and in the warning before it |
| Hit Extents | Half the width and height of the core |
| Muzzle | Where the core's bullets leave |
| Rest Y | How far from the top edge the boss stops |
| Score | Points for beating it |

## Phase fields

| Field | Meaning |
|---|---|
| Health | Health of this phase |
| Move | Hold, Drift or Figure Eight |
| Seconds per pattern | Patterns play in turn, each for this long |
| Patterns | The patterns of this phase |
| Sprite, Side sprite | Change the boss's look from this phase on. Leave empty to keep the look |
| Breaks parts | Parts still whole blow up when this phase ends. The last phase always does this |

## Parts

Turrets, pods, plates or seals with their own health, up to 12 per boss.

- A part appears from phase **From Phase** on, fires its own pattern from its own muzzle, and gives Score when destroyed.
- With **Protects Core** on, the core takes no damage while that part is whole: the health bar turns pale and shows *SHIELDED*.
- A destroyed part shows **Broken Sprite**, or disappears if that is empty.
- **Drops Power** drops a weapon upgrade.

## Play Test

**Play Test** starts a short stage with only this boss, at full weapon power.

![A boss in the third stage.](../../assets/game-boss3.png)

## Related pages

- [Patterns](patterns.md)
- [Stages](stages.md) for the Boss event
