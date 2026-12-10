# Your own game

## Start from the sample

The fastest way is to change the sample:

1. In the Studio, duplicate the sample's stages, patterns, enemies and bosses, or edit them directly.
2. Replace sprites with your own. Keep 1 pixel per unit (**Pixels Per Unit** 1, **Filter Mode** Point, **Compression** None).
3. List your stages, in order, on the **Shmup Game** object of your scene.

## Start from an empty scene

1. Make a **Game Settings** asset (**Create > Pixel Shmup Maker > Game Settings**) or duplicate `Assets/PixelShmupMaker/Data/Game Settings.asset`.
2. Add a camera with the **Pixel Screen** component and set its material to `Assets/PixelShmupMaker/Settings/ShmupQuad.mat`.
3. Add an empty object with **Shmup Game**, and assign the Game Settings and your stages.

## The effects sheet

Bullet sprites, player shots and effects share one texture, the effects sheet, because they render as one mesh. Put new bullet art on `Assets/PixelShmupMaker/Art/effects.png` or on a sheet of your own and set it in Game Settings.

## Check your result

- **Tools > Pixel Shmup Maker > Validate Content** prints no problems.
- Your first stage starts from the title screen.

## Related pages

- [Rules](../studio/rules.md)
- [How the game works](how-it-works.md)
