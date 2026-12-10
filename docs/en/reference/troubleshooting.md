# Troubleshooting

| Problem | Fix |
|---|---|
| The Game view is empty or pink | Run **Tools > Pixel Shmup Maker > Set Up Project**. The project needs a URP asset assigned in Graphics settings |
| Keys or gamepad do nothing | **Active Input Handling** must be *Input System Package* or *Both*. Set Up Project does this |
| A new bullet look is invisible | Its sprite must be on the effects sheet set in Game Settings |
| Art is blurry | **Pixels Per Unit** 1, **Filter Mode** Point, **Compression** None |
| A wave never appears | Check the Problems panel: the wave has no enemy, or its time is after the stage ends |
| Play Test starts the wrong stage | Play Test uses the stage selected in the Studio. Stop Play Mode and press Play Test again |

**Tools > Pixel Shmup Maker > Validate Content** lists every problem in the Console.

Still stuck? Open an [issue](https://github.com/hyunter777/pixel-shmup-maker-docs/issues) or write to hyunter@flycat.co.kr.

## Related pages

- [Installation](../getting-started/installation.md)
- [Menus](menus.md)
