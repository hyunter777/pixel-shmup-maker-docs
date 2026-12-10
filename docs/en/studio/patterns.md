# Patterns

A pattern is a stack of up to 12 *layers*. Each layer is one stream of shots, and all layers play together. The preview on the left runs the same bullet code as the game.

![The Patterns page with a ring pattern playing.](../../assets/studio-pattern.png)

## Preview

- Left-drag in the preview moves the player; right-drag moves the shooter.
- **Restart**, **Pause** and the speed menu control the preview.
- **Vertical / Horizontal** shows the pattern in either kind of stage.
- **Hit areas** draws the circle each bullet hits with.
- **Try it**: pick an enemy, press **Attach to Enemy**, then **Play Test** to fight it in the game.

## Layer list

The check box turns a layer on and off. **+ Add Layer** asks for a shape. **Copy**, **Up**, **Down** and **Delete** act on the selected layer.

| Shape | What it fires |
|---|---|
| Fan | Count bullets spread over Spread degrees |
| Ring | Count bullets in a full circle |
| Spiral | A ring that turns by *Angle per volley* each time |
| Aimed | Bullets toward the player, with a random spread |
| Wall | A row of bullets Wall Width wide with a gap; the gap moves by Gap Step after each volley |
| Laser | A beam that follows its shooter. A thin line warns first, then the beam opens |

## Layer fields

| Group | Fields |
|---|---|
| Timing | Delay before the first volley, Interval between volleys, Repeat (volleys per cycle, 0 is forever) and Rest between cycles |
| Volley | Count, Spread, Angle, Aim at player, Offset from the muzzle |
| Change per volley | Angle per volley, Swing angle and Swing period (sway back and forth), Speed per volley |
| Bullet motion | Speed, Speed per bullet (a line of bullets at different speeds), Acceleration with Min and Max speed, Turn in degrees per second for Turn Time seconds |
| Split | After a number of seconds each bullet turns into a new burst with its own count, spread, speed and bullet look |
| Laser | Warning time, beam time and width. Turn sweeps the beam while it is on |

Bullet looks are chosen by name from the list in Game Settings (see [Rules](rules.md)).

## Ready patterns

The package includes 40 patterns, from *01 Parting Shot* to *40 Petal Storm*, in `Assets/PixelShmupMaker/Data/Patterns`. Duplicate one and change it, or start from **+ New**.

![Some of the 40 ready patterns.](../../assets/patterns.png)

## Check your result

- The preview plays the pattern the way you want at the speed you picked.
- With **Hit areas** on, the gaps the player is meant to fly through are wider than the ship's hit dot.

## Related pages

- [Enemies](enemies.md) and [Bosses](bosses.md) use patterns
- [Rules](rules.md) for bullet looks
