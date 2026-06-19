
<img width="890" height="452" alt="Fooocus FreeU Controls" src="https://github.com/user-attachments/assets/bd422716-8d67-4668-a15c-916bfefcb220" />

# FreeU: Free Lunch in Diffusion U-Net

FreeU is another possibility for image variation. FreeU is not really an open university but instead its full title is "FreeU: Free Lunch in Diffusion U-Net". Like the Fooocus Vary function, FreeU operates at the denoising level of Stable Diffusion, as detailed [here](https://stable-diffusion-art.com/freeu/).

As shown in the image above, there are two pairs of settings for FreeU. Backbone Stages 1 and 2 (B1 and B2) adjust composition and colour while Skip Connections Stages 1 and 2 (S1 and S2) adjust texture and detail. There are no settings that are best for all images, and choosing the best - or using FreeU at all - is often a matter of taste. However, selection is made somewhat easier by a set of eight presets selected from the dropdown menu at the top left of the interface.

The settings for any one of these presets can be adjusted manually with the sliders, but if you wish to return to the default values the Restore Preset Values button at the top right will do so.

Most importantly, ensure that the Enabled checkbox is activated if you wish to use FreeU. The FreeU feature will apply to text-to-image (normal generation mode) as well as to all the Input Image functions.

### Fantasy Landscape Examples

The first set of test images use the following settings:

* Prompt: a Congolese woman walks away towards a mystic mountain portal on a Dark and Stormy Night. Sharp background, deep depth of field
* Negative Prompt: blurry background
* Styles: Fooocus V2, Fooocus Semi Realistic
* Substyle: Spellcasting Druid
* LoRA: blur_control_xl_v1.safetensors, strength 1
* Preset: Magick

The first image shows the result without using FreeU, then the results for each FreeU preset are shown in alphabetical order:

<img width="890" height="498" alt="No FreeU Landscape" src="https://github.com/user-attachments/assets/e6479196-491c-401b-a7b7-be0589d86b13" />

<img width="890" height="498" alt="A - Automatic1111 Default" src="https://github.com/user-attachments/assets/8c12bb01-4d5a-4b74-9589-f3d1be4d4f0e" />

<img width="890" height="498" alt="B - Realistic Portraits" src="https://github.com/user-attachments/assets/26f14838-7cd7-45d0-934b-1579100885d4" />

<img width="890" height="498" alt="C - Minimal" src="https://github.com/user-attachments/assets/cd0ceb29-3578-4e6b-98bb-5f65830c8b64" />

<img width="890" height="498" alt="D - FooocusPlus Default - Realism" src="https://github.com/user-attachments/assets/08e0da07-8f69-4f11-98e7-fa5f0bf0ab97" />

<img width="890" height="498" alt="E - Creator&#39;s Default - Fantasy" src="https://github.com/user-attachments/assets/b6c40148-c03c-46a6-a983-92213bdefe98" />

<img width="890" height="498" alt="F - Original Fooocus - Subtle" src="https://github.com/user-attachments/assets/531734b4-8d63-41c7-a598-b62fd361778c" />

<img width="890" height="498" alt="G - GreyScope Default" src="https://github.com/user-attachments/assets/985785e3-e765-4f87-aab5-277380b09a49" />

<img width="890" height="498" alt="H - SD1 5 Default" src="https://github.com/user-attachments/assets/9b58e559-acae-4084-8ed7-0361592bd266" />

## Fantasy Landscape Results

All of the images satisfied the requirements of the very basic prompt, "a Congolese woman walks away towards a mystic mountain portal on a Dark and Stormy Night", but there were quite different levels of fantasy and detail between the images. 

In the non-FreeU image there was just the hint of a castle at the mountain peak. All FreeU images expanded on the castle theme with _F: Original Fooocus - Subtle_ providing a nicely proportional building and a more convincing storm. Landscape work is typically not a strength for _B: Realistic Portraits_ but if did produce an interesting tower. And _C: Minimal_ produced a surprisingly detailed castle built into the mountain that went right down to its base.

Next, _D: FooocusPlus Default - Realism_ and _G: GreyScope Default_ both produced well formed archways for the portal interpretation, as appropriate for their typically realistic bias.

_A: Automatic1111 Default_ and _E: Creator's Default - Fantasy_ have gone more strongly into the fantasy realm, where the portal is a great illuminated gash in the castle/mountain.

And lastly, _H: SD1.5 Default_, which is really designed for Stable Diffusion 1.5 base models, is probably the winner in terms of detail with a fully formed castle and a well built portal archway.

The overall trend for this set is that all the FreeU processed images provided a higher level of detail than the non-FreeU rendering. The choice between any of them - including the original - is a matter of creative expression.

***

### Portrait Examples & Prompt Fidelity

This set of images use the following settings:

* Prompt: Full body portrait: Faroese woman, gentle smile, (sunlight:1.4), clearly defined facial features, perfect hands. Sharp background, deep depth of field
* Negative Prompt: blurry background
* Styles: Fooocus V2, Fooocus Enhance
* Substyle: Unlit
* Preset: Default

These tests give more opportunity to evaluate the accuracy of prompt interpretation. As before, the first image shows the result without using FreeU, then the results for each FreeU preset are shown in alphabetical order:

<img width="890" height="498" alt="No FreeU Portrait" src="https://github.com/user-attachments/assets/4d6e973a-0683-47b1-99aa-aa64c515c678" />

<img width="890" height="498" alt="A - Automatic1111 Default Portrait" src="https://github.com/user-attachments/assets/1a4963c5-f0a5-469b-8f93-89780ed1b20b" />

<img width="890" height="498" alt="B - Realistic Portraits Portrait" src="https://github.com/user-attachments/assets/7f2e55bb-38e0-4a67-85bf-900b99b6e549" />

<img width="890" height="498" alt="C - Minimal Portrait" src="https://github.com/user-attachments/assets/f84bcecf-9497-4b0b-a4c4-717ccf04d518" />

<img width="890" height="498" alt="D - FooocusPlus Default - Realism Portrait" src="https://github.com/user-attachments/assets/f3330233-7841-41e5-8567-9929a1996652" />

<img width="890" height="498" alt="E - Creator&#39;s Default - Fantasy Portrait" src="https://github.com/user-attachments/assets/e76e8914-d4fa-402a-9849-ca24325a5c34" />

<img width="890" height="498" alt="F - Original Fooocus - Subtle Portrait" src="https://github.com/user-attachments/assets/698c1cbb-6523-44e7-ad5c-3740b957bbf9" />

<img width="890" height="498" alt="G - GreyScope Default Portrait" src="https://github.com/user-attachments/assets/54f3a2fb-3d05-4fba-87e4-889bc4a13958" />

<img width="890" height="498" alt="H - SD1 5 Default Portrait" src="https://github.com/user-attachments/assets/04669a7f-9ccc-4ca0-8bcf-601f85ea2127" />

## Outdoor Portrait Results

The prompt for these portraits was more specific than for the fantasy landscapes: "Full body portrait: Faroese woman, gentle smile, (sunlight:1.4), clearly defined facial features, perfect hands. Sharp background, deep depth of field". This provides an opportunity to measure prompt fidelity when using FreeU.

First, unlike almost all the FreeU examples, the non-FreeU image did not depict the "perfect hands" described in the prompt. Also the sun rays seemed to be emerging from inside a rocky bluff and the ocean lacked detail.

_A: Automatic1111 Default_ had nicely formed hands with convincing sun rays and a more details ocean.

_B: Realistic Portraits_ had a nicely detailed face and good hands, but the ocean on the right side was a bit anemic.

_C: Minimal_ had good hands and the interesting addition of some white birds, but I found the sun somewhat bland.

_D: FooocusPlus Default - Realism_ had good hands and more detailed birds but, like the non-FreeU image, the sun rays were emerging from the cliff.

_E: Creator's Default - Fantasy_ is perhaps my favourite of the set, with good hands, dramatic sun rays, ocean detail and an attractive use of colour in the grassy background.

_F: Original Fooocus - Subtle_ had the faults of the non-FreeU image: no hands, a mushy ocean and sun rays emerging from the cliffside.

_G: GreyScope Default_ had good hands and it was the only one with sheep! The sun however was lacking in impact.

And lastly, _H: SD1.5 Default_ had distorted hands and I found the background rather bland.

In conclusion, I felt that _A: Automatic1111 Default_, _B: Realistic Portraits_ and _E: Creator's Default - Fantasy_ were an improvement over the non-FreeU version, for prompt following, enhanced detail and creative impact.

***

## For Further Study

I found that Rodney's [FreeU video](https://www.youtube.com/watch?v=Vao6QnBI_jQ) at the Kleebz Tech AI YouTube site was a great resource for learning about FreeU. The settings for the _B: Realistic Portraits_, _C: Minimal_ and _D: FooocusPlus Default - Realism_ presets all came from there. The _G: GreyScope Default_ settings are sourced from [Greyscope's article](https://www.reddit.com/r/fooocus/comments/1bouku2/fooocus_config_file/) at reddit.

When watching the video, top left = _C: Minimal_, top right = _B: Realistic Portraits_, bottom left = _E: Creator's Default - Fantasy_ and bottom right = _D: FooocusPlus Default - Realism_.

### The Final Image

To close this article, I added an [Outpainted](https://github.com/DavidDragonsage/FooocusPlus/wiki/Outpainting) version of my favourite image from the Fantasy Landscape set, _H: SD1.5 Default_. This image was extended to the Bottom by 78.8% to [make it square](https://github.com/DavidDragonsage/FooocusPlus/wiki/Outpainting#variable-extension-to-square-an-image), with FreeU _H: SD1.5 Default_ active.

<img width="890" height="890" alt="H - SD1 5 Default - Extended" src="https://github.com/user-attachments/assets/fc3c6cad-2e8f-4b84-8928-df33883e111d" />
