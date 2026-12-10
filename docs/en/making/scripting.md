# Scripting

Everything works without code, but the main class, `ShmupGame`, is open to scripts.

## Start a run

```csharp
using PixelShmupMaker;

var game = FindAnyObjectByType<ShmupGame>();
game.SelectStage(0);
game.SelectShip(1);
game.SelectLevel(2);
game.StartStage();          // from the start, with the starting power

if (game.State == GameState.Clear) { /* stage cleared */ }
long score = game.Score;
```

## Events

Events let your own code react without checking every frame.

```csharp
game.StageStarted += stage => Debug.Log("Started " + stage.title);
game.StageEnded += result => { if (result == GameState.Clear) SaveProgress(); };
game.ShipLost += shipsLeft => Debug.Log(shipsLeft + " ships left");
game.BombUsed += () => Debug.Log("Bomb");
game.BossPhaseCleared += (boss, last) => Debug.Log(boss.title + (last ? " beaten" : " changes phase"));
game.BossDefeated += boss => Debug.Log(boss.title + " destroyed");
game.ItemTaken += item => Debug.Log("Picked up " + item);
game.SkillUsed += skill => Debug.Log("Skill " + skill);
game.OverdriveStarted += () => Debug.Log("Overdrive");
game.PerkTaken += perk => Debug.Log("Upgrade " + perk.title);
```

## Items and upgrades

```csharp
game.Give(ItemKind.Option);                                // as if the player picked it up
game.DropItem(new Vector2(0, 100), ItemKind.Weapon);       // falls from that point
game.ShowUpgrades();                                       // opens the upgrade screen now
```

## Volume, pilots and invincibility

- `game.MusicVolume` and `game.SoundVolume` (0 to 1) set the volume from your own menus and save it.
- `ShmupGame.pilot` takes an `IShipPilot` to steer the ship from code, for replays, demos or tests; it also decides when to bomb, use the skill and start overdrive.
- `ShmupGame.invincible` turns off enemy hits.

## Related pages

- [How the game works](how-it-works.md)
