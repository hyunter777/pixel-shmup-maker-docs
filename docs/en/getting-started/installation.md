# Installation

This page brings the package into a Unity project and gets the sample game running.

## Steps

1. Create or open a project in Unity 6 (6000.0 or newer). The **Universal 2D** template is a good start.
2. Import the whole package. Keep the folders inside `Assets/PixelShmupMaker` as they are.
3. When the project has no render pipeline asset, or uses only the old Input Manager, a dialog offers to set up the project. Choose to set it up.
4. Open `Assets/PixelShmupMaker/Scenes/Demo.unity` and press **Play**.

## Set Up Project

**Tools > Pixel Shmup Maker > Set Up Project** runs the same step at any time. It only changes what is missing:

- If no render pipeline asset is assigned, it assigns the included `Settings/ShmupURP` asset.
- If **Active Input Handling** is set to the old Input Manager only, it sets it to **Both** and offers to restart the editor.

A project with its own URP asset keeps that asset.

## Check your result

- The title screen of REEFLINE SQUADRON shows in the Game view.
- **Tools > Pixel Shmup Maker > Validate Content** prints no problems in the Console.

## Related pages

- [Requirements](../introduction/requirements.md)
- [Sample game](sample-game.md)
- [Troubleshooting](../reference/troubleshooting.md)
