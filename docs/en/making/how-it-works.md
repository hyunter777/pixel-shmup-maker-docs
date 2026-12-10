# How the game works

| Topic | How it works |
|---|---|
| Pixels | The picture is 960 × 540 pixels and the playfield fills all of it. Positions and speeds are in units, 640 × 360 across the picture, so one unit is 1.5 pixels. Sprites are imported at 1 pixel per unit and shown at their own pixel size |
| Fixed steps | The game runs at 60 steps per second whatever the display rate, so patterns look the same on every machine and stage times are exact |
| Flight space | Content is written once. In a horizontal stage the same waves, patterns and bosses play turned a quarter: *up* in the editor becomes *right to left* on screen. Side sprites are used where they exist, and top views are turned where they do not |
| Bullets | Up to 4,096 enemy bullets (Game Settings > Bullet Capacity) are stored in plain arrays and rendered as one mesh. Play allocates no memory per frame |
| Saved data | The best score, the last ship, the last difficulty and the volume are kept in PlayerPrefs under keys that start with `PixelShmupMaker.` |

## Related pages

- [Stages](../studio/stages.md)
- [Scripting](scripting.md)
