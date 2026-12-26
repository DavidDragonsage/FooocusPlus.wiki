<img width="890" height="767" alt="Features - VAE Profiles" src="https://github.com/user-attachments/assets/9d0b83b2-aefc-48ff-a05a-64e362301ace" />

# The Variational Autoencoder (VAE)

The generative process for diffusion based models consists of three stages:

### Stage 1
CLIP text encoders translate the prompts into references for the generative process.

### Stage 2
The diffusion denoising process develops a random noise source into a coherent latent image using a number of cycles or steps. A tiny VAE Approximator is used to provide provide low resolution previews at the end of each step.

### Stage 3
Once the denoising process is over the latent image is transferred to the VAE for final conversion into a high resolution pixel based image.

All presets specify which VAE to use, even if the entry is simply "Default (model)" which indicates that the VAE is built-in to the model. 
Whether built-in or not, FooocusPlus enables the user to select an external VAE Profile from the dropdown selector, located in the Features section under the VAE Control tab. As the finishing stage in the generative process, the VAE settings are considered to be creativity focused.

<img width="890" height="509" alt="SD3  Standard" src="https://github.com/user-attachments/assets/f45c2ffd-a17f-43bc-9fa5-3f5221cf3e13" />

## The Finishing Stage

In its role of converting the latent image into it pixel form, the VAE has final control over colour, contrast and lighting. It cannot add detail or change the composition, but its influence over the result can be anywhere from a subtle tuneup to something more radical. The image above shows the use of the standard SD3x VAE, but the Greyscale and Sepia images below shows more extreme VAE Profiles. Unlike LoRAs, there is no additional overhead in creating these effects and the output is immune to colour contamination.

To explore the VAE Profiles available for other model groups, please see the articles on [Flux & Z-image](https://github.com/DavidDragonsage/FooocusPlus/wiki/VAE-Profiles-for-Flux-&-Z%E2%80%90Image), [SD1.5](https://github.com/DavidDragonsage/FooocusPlus/wiki/VAE-Profiles-for-SD1.5) and [SDXL, Pony, HyDiT & Kolors](https://github.com/DavidDragonsage/FooocusPlus/wiki/VAE-Profiles-for-SDXL,-Pony,-HyDiT-&-Kolors).

<img width="890" height="509" alt="SD3 Greyscale" src="https://github.com/user-attachments/assets/f84fa2f2-b241-40dd-8724-b01036b76c37" />

<img width="890" height="509" alt="SD3 Sepia" src="https://github.com/user-attachments/assets/7ce79ca4-af2c-49de-b7b8-e4c4948227ce" />

## VAE Softness / Sharpness Slider

Each VAE Profile controls the softness or sharpness of the result, but in addition the Softness / Sharpness Slider allows for precise user control, independent of whatever profile is in use. Like the VAE Profile, the VAE Sharpness settings are preserved in the log and image metadata so that they can be recalled during image regeneration or transformation. The VAE profile and sharpness defaults are set in each Preset.

The sample images show the results with the Slider at the zero (neutral) position, then at 0.5 to increase image sharpness, and -0.5 to increase image softness. The effect of the slider varies according to the base model in use. For example, the effect with SD3.5 models is more subtle than with SDXL models.

<img width="890" height="509" alt="SD3 Sharpness 0 0" src="https://github.com/user-attachments/assets/c3c3db08-9218-4df7-b00c-60e61690d7e0" />

<img width="890" height="509" alt="SD3 Sharpness 0 5" src="https://github.com/user-attachments/assets/d2969747-9da3-4522-81d3-db47bbf09f97" />

<img width="890" height="509" alt="SD3 Sharpness -0 5" src="https://github.com/user-attachments/assets/ab2e0ae9-df97-4abb-b769-7c451784636d" />

## Luminance

The Luminance control adjusts midtones, leaving the darkest and lightest areas of the image untouched. This contrasts with the Image Editor's Brightness control which adjusts all tonal levels simultaneously. Similar to the VAE Sharpness setting, the Luminance value is saved to the log and image metadata, allowing for an accurate reproduction using image regeneration or transformation. A default Luminance is also set in each Preset.

### Technical Note on Luminance

Luminance actually adjusts the gamma value of the image. A slider value of 0 represents an effective gamma of 1. At -1.0 the effective gamma is 0.33 and at +1.0 the gamma is 3.0. The slider uses an exponential curve to maintain consistent sensitivity across its entire range. 

### Luminance Examples

In the examples below, the test image is shown in Luminance values ranging from -0.5 to +0.5. In this particular case, I prefer the +0.5 setting because it reduces the subject's overly red complexion (as if she had applied to much rouge) bringing her skin to a more natural colour while preserving the rich pinks of the flowers and the dramatic blacks between the leaves.

<img width="890" height="509" alt="SD3 Luminance -0 5" src="https://github.com/user-attachments/assets/408b278e-c614-4d35-b983-f7dcdfdd3701" />

<img width="890" height="509" alt="SD3 Luminance -0 25" src="https://github.com/user-attachments/assets/9506b729-7303-4309-8c52-ad0aafd55240" />

<img width="890" height="509" alt="SD3 Luminance 0 0" src="https://github.com/user-attachments/assets/4ad3bb87-db4c-4d1e-925f-11b7749b01ca" />

<img width="890" height="509" alt="SD3 Luminance 0 25" src="https://github.com/user-attachments/assets/06851cd8-f8da-4dae-aeca-524455a23ba7" />

<img width="890" height="509" alt="SD3 Luminance 0 5" src="https://github.com/user-attachments/assets/a279d29e-e0e5-4c00-9cee-ce671a88fae8" />

## Another Take on VAE Control

Morpheus at Pinokio has a great article on [VAE Control and PAG](https://pinokio.co/posts/01maqz58jmj9s5xf273s5yn77p).
