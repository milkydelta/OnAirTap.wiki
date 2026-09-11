With Shaders, you apply a single [shaderfilter](https://github.com/exeldro/obs-shaderfilter) to the background source, and feed the other sources in as inputs. The output of that filter is the finished composite, so your background source needs to be in front of the others.

Your background spout source must be Opaque.

I should note that source inputs for the shaderfilter plugin exhibit a behaviour that is not entirely obvious. If the source meets [certain conditions](https://github.com/exeldro/obs-shaderfilter/issues/105#issuecomment-5223546526), it may be captured without filters. Spout2 sources are unaffected, but PipeWire sources are not.

These configurations are named after their equivalents in the manual section.


### Just Optimised

Because Optimised uses only one texture, I have not made a shader for it. See the Manual section.

### Foreground/Background
The shader to use for most games.
Your foreground source must be premultiplied.

`OnAirTap-FGBG.shader`
```hlsl
uniform string Important_Notice<
    string widget_type = "info";
> = "The sources below may be fetched without any filters. If you need to apply filters to them before this compositing, add a Source Clone and set that as the target instead.";

uniform texture2d ForegroundImage<
    string label = "Foreground Source";
>;

uniform texture2d ModelImage<
    string label = "VNyan Source";
>;

uniform string Description<
    string widget_type = "info";
> = "'FGBG' Compositing Shader for OnAirTap by milkydelta. Apply to Background Spout/PipeWire source";

//END OF INPUT VARIABLES

float4 mainImage(VertData v_in) : TARGET
{
	float4 base = image.Sample(textureSampler, v_in.uv);
	float4 model = ModelImage.Sample(textureSampler, v_in.uv);
	float4 fg = ForegroundImage.Sample(textureSampler, v_in.uv);

	float thresholdModelAlpha = model.a;
	if (thresholdModelAlpha >0.01){ thresholdModelAlpha = 1;}

	float4 comp = base;
	comp.a = 1;

	comp.rgb *= 1-model.a;
	comp.rgb += model.rgb;
	comp.rgb  = saturate(comp.rgb);

	comp.rgb *= 1-(fg.a * thresholdModelAlpha);
	comp.rgb += fg.rgb * thresholdModelAlpha;
	comp.rgb  = saturate(comp.rgb);

	return comp;
}

```


### All three
For misbehaving games that don't have a usable foreground.
This is based on my `urpbroken` scene, so it will also deal with the *special* games that have unusable optimised color data.

The foreground source's alpha channel is discarded, so you can safely set it as either Opaque or Premultiplied.

The optimised source is used only for it's alpha channel. Set it as either Premultiplied or Straight (Default).

`OnAirTap-All3.shader`
```hlsl
uniform string Important_Notice<
    string widget_type = "info";
> = "The sources below may be fetched without any filters. If you need to apply filters to them before this compositing, add a Source Clone and set that as the target instead.";

uniform texture2d ForegroundImage<
    string label = "Foreground Source";
>;

uniform texture2d OptimisedImage<
    string label = "Optimised Source";
>;

uniform texture2d ModelImage<
    string label = "VNyan Source";
>;

uniform string Description<
    string widget_type = "info";
> = "'All3' Compositing Shader for OnAirTap by milkydelta. Apply to Background Spout/PipeWire source";

//END OF INPUT VARIABLES

float4 mainImage(VertData v_in) : TARGET
{
	float4 base = image.Sample(textureSampler, v_in.uv);
	float4 model = ModelImage.Sample(textureSampler, v_in.uv);
	float4 op = OptimisedImage.Sample(textureSampler, v_in.uv);
	float4 fg = ForegroundImage.Sample(textureSampler, v_in.uv);

	float thresholdModelAlpha = model.a;
	if (thresholdModelAlpha >0.01){ thresholdModelAlpha = 1;}

	float4 comp = base;
	comp.a = 1;

	comp.rgb *= 1-model.a;
	comp.rgb += model.rgb;
	comp.rgb  = saturate(comp.rgb);

	comp.rgb *= 1-(op.a * thresholdModelAlpha);
	comp.rgb += fg.rgb * thresholdModelAlpha;
	comp.rgb  = saturate(comp.rgb);

	return comp;
}

```

