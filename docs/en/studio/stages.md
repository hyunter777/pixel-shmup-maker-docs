# Stages

A stage is a timeline of events and a set of background layers.

![A vertical stage with a wave selected.](../../assets/studio-stage.png)

## Field preview

The top of the page shows the playfield at the moment of the red playhead: enemies on their paths, the boss and the background. When a wave is selected its flight paths show in yellow. Drag the square handle to move the wave sideways, and for a *Hover* path drag the round handle to change where it stops.

## Timeline

Each block is one event. Drag the ruler to move the playhead, drag a block to change its time, and press Delete to remove the selected block. Blocks that would overlap move to a row of their own. **Zoom** changes the scale.

**+ Wave**, **+ Message** and **+ Boss** add an event at the playhead. The enemy buttons under the field add a wave of that enemy.

## Wave fields

| Field | Meaning |
|---|---|
| Time | Seconds from the start of the stage |
| Enemy | The enemy to send |
| Pattern override | Leave empty to use the enemy's own pattern |
| Count | 1 to 16 enemies |
| Formation | Line, Vee, Column or Stairs, with Spacing in pixels |
| Stagger | Seconds between one enemy and the next |
| Center X | Pixels from the middle (in a horizontal stage, the height) |
| Path | Dive, Sway, Sweep Right, Sweep Left or Hover |
| Speed | Pixels per second |
| Stop at, Stay | Hover only: where the enemies stop and for how long |
| Drops Power | The last enemy destroyed drops a weapon upgrade |

A **Message** shows a line of text in the middle of the screen. A **Boss** event stops the stage clock until the boss is beaten.

## Stage fields

| Field | Meaning |
|---|---|
| Title | Shown when the stage starts |
| Direction | Vertical or Horizontal |
| Length | Seconds |
| Music, Boss music | The stage track and the boss track |
| Background | A list of layers; each scrolls at its own speed, and a lower Order is further back |

**Copy Background From…** takes the layers of another stage. **New Vertical** and **New Horizontal** make an empty stage that already has the background and music of a stage with the same direction.

![A horizontal stage: the same timeline, turned a quarter.](../../assets/studio-stage-horizontal.png)

## Play Test

**Play Test** starts the stage at the playhead with the weapon power chosen in **Start power**. When you stop Play Mode you return to the Studio, and the temporary data Play Test makes is removed.

## Check your result

- The Problems panel lists nothing for the stage.
- Play Test from just before a wave shows that wave on screen.

## Related pages

- [Enemies](enemies.md)
- [Bosses](bosses.md)
- [How the game works](../making/how-it-works.md) for horizontal stages
