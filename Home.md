Welcome to the OnAirTap wiki!

On the right side of this page, you will find a list of all pages.

## Setup

[**Linux users should also read the Linux Differences page.**](/milkydelta/OnAirTap/wiki/Linux-Differences)

First, you should install and configure your mod loader of choice. OnAirTap currently supports the following loaders.
 - Beat Saber IPA
 - BepInEx 5
    - Some games may require `HideManagerGameObject = true` in `BepInEx.cfg`
 - MelonLoader
 - Outer Wilds Mod Loader

Go to Releases and download a build that's appropriate for your mod loader.
Release assets are named in a specific way: `OnAirTap-[Version]-[Loader]-[BuiltAgainstGame]-[BuiltAgainstGameVer].zip`

For any loader except OWML, extract that zip onto your game folder.
As long as the loader is the same, builds made for another game *should* work.
You will just need to rename the release's `GameName_Data` folder to put the KlakSpout plugin in the correct location.

After that, launch the game once, to create a config file.
For Beat Saber and Outer Wilds, you can configure settings in-game, though some may require a restart to take effect. For other games, you will need to open `OnAirTap.cfg` in a text editor.
Explanations of all config options are available at the [Config page](/milkydelta/OnAirTap/wiki/Config). I have tried to set sensible defaults where possible.

When everything's configured, open up your sending program - VNyan or Static-OAT - and activate communication.
At that point, the in-game camera will begin rendering, and Spout texture feeds will appear.

You can then get started with Compositing.

<details>
<summary><h4>Notes on premultiplication</h4></summary><br>

If you don't know what premultiplication is, watch [this video](https://www.youtube.com/watch?v=XobSAXZaKJ8).
It's about compositing in general, but does explain premultiplication, as part of that.

OBS seems to prefer straight alpha. OBS' plugin API gives direct enough control for a plugin source to set blending correctly for premultiplication, but adding almost any effect filter will set it back to straight alpha. That means that things like glow and fog will disappear.

I've seen this with an empty shaderfilter, the render delay filter, and colour correction.

If you _**need**_ to apply a filter to a premultiplied source, either find a way to apply it to a group further up, or separate the source into two with different blend modes.
<br><br>
</details>

There are two pathways available for compositing: Shaders and Manual.

With Shaders, you apply a single [shaderfilter](https://github.com/exeldro/obs-shaderfilter) to the background source, and feed the other sources in as inputs.
All of the compositing work then happens inside the shader, and the background source appears as the final product.

The Manual workflow has you tweak things more directly.
The ordering of your sources matters, and there are multiple ways to achieve the same result.
That means it is significantly easier to make certain adjustments and customisations, but your setup can get a bit messy.

I, personally, use Shaders. Make your choice and proceed to the relevant wiki page.
 - [Manual](/milkydelta/OnAirTap/wiki/Compositing-Manual)
 - [Shaders](/milkydelta/OnAirTap/wiki/Compositing-Shader)

## Post-setup steps

 - Test out some in-game scenarios. To check that your compositing works correctly, load into a few different scenes and place a variety of objects between you and the camera.
 - Check the Game Compatibility page. If your game is not listed there, leave a comment on issue #14, so I know it works.
 - (For VNyan) configure a few different camera positions. It is very possible that your camera may end up behind a wall in the game world. You should have an easy way to fix that without leaving VR.
 - Say a nice thing about me on the internet :)