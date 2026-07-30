I'll just copy this from the readme for now.

## Compositing

There's three different ways to do compositing, based on if you're using just the Optimised texture, the Foreground and Background textures, or all three.

### Foreground/Background
---
This is the setup you'll probably be using. An extra camera is used to render the scene two additional times. The foreground texture can then be used as a premultiplied image, so that emissive (glowing) objects and fog will correctly appear in front of the model.

There are some extra steps needed for limit the influence of the foreground, so that areas of the background not covered by your model don't experience doubled glow. That can be done either with an [Advanced Mask](https://github.com/FiniteSingularity/obs-advanced-masks) filter or some adjustments to blend modes.

**Uses Plugin, Uses Groups**<br>
To composite this config:

<img width="368" height="115" alt="CompFGBG1" src="https://github.com/user-attachments/assets/caa1432c-e178-47af-9473-2a4705eb9935" />


**Uses Plugin, No Groups**<br>
To composite this config:

<img width="464" height="107" alt="CompFGBG2" src="https://github.com/user-attachments/assets/3d961077-ae27-4eed-8bb6-02e0302d1c4a" />


**No Plugin, No Groups**<br>
To composite this config:

<img width="368" height="115" alt="CompFGBG3" src="https://github.com/user-attachments/assets/3c26ba82-ac45-4daa-bfd0-d6272677a544" />



### Just Optimised
---
If there are no emissive objects between you and the camera, this is the way to go. The Optimised texture has the RGB channels of a background texture, but with the Alpha channel of a foreground texture. It only adds one render, and is therefore quite efficient.

The OBS layout for compositing Optimised configs is very simple.

<img width="338" height="92" alt="CompOP1" src="https://github.com/user-attachments/assets/6d2dfc00-52f8-4f96-b352-d83b6601d2d7" />


That's it. You don't even need any filters.

### All three
---
This config is not very efficient. You're rendering the active scene three extra times. Avoid, if you can.

In Beat Saber, the alpha channel is overwritten during post-processing. For reasons unknown, Beat Saber is missing the code needed to save and re-apply the original alpha channel at the end of the frame, so our Foreground render does not not produce a usable premultiplied texture. Luckily, the Optimised texture still works as intended, and can be used to fix the problem.

To composite this config:

<img width="464" height="107" alt="CompALL1" src="https://github.com/user-attachments/assets/dde189ac-200d-4e1d-a1e3-4c7cfab73fac" />


You only need a single filter here. The Foreground source must be masked to the Alpha channel of the VNyan source, so that foreground objects don't have double-strength glow.

My settings for that mask are this:

<img width="578" height="338" alt="AdvMask" src="https://github.com/user-attachments/assets/26545fbd-cd22-48fb-88dc-ac1c726df613" />


### Notes on premultiplication
---
If you don't know what premultiplication is, watch [this video](https://www.youtube.com/watch?v=XobSAXZaKJ8).
It's about compositing in general, but does explain premultiplication, as part of that.

OBS seems to prefer straight alpha. OBS' plugin API gives direct enough control for a plugin source to set blending correctly for premultiplication, but adding almost any effect filter will set it back to straight alpha. That means that things like glow and fog will disappear.

I've seen this with an empty shaderfilter, the render delay filter, and colour correction.

If you _**need**_ to apply a filter to a premultiplied source, either find a way to apply it to a group further up, or separate the source into two with different blend modes.

### Compositing notes for Linux
---
Pipewire Video sources can only be premultiplied. It is assumed that the feed always is, and there's no built-in way to change that, so some workarounds are needed.

#### For Default/Straight:

As stated above, most filters will reset the source back to straight alpha. I personally use a shaderfilter with the default shader, but you can use an unmodified Colour Correction.

#### For Opaque/Ignore:

To ignore the alpha channel, we can't use a filter, because those will first re-do the multiplication and blank out areas of the image. Instead, I put the source in a group with a black colour source of the same size. Filters, like Advanced Mask, can then be applied to the group.

Groups cannot be nested, though. If you need to put your source inside a group, you might need to use a separate scene. In that scene, put the pipewire source and a colour. You can then bring the scene into your original scene as a source, at which point it can be inside a group.

