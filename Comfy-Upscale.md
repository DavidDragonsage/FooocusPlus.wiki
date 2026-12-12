<img width="890" height="934" alt="Comfy Upscale UI" src="https://github.com/user-attachments/assets/b9b506e8-70aa-4450-99fa-9ea41028e395" />

# Upscaling and Resampling ComfyUI Models

The Comfy Upscale tab is available when the Input Image checkbox (located below the main canvas) is enabled and a Comfy preset is selected. The upscaler operates in two modes:

> 1. To increase the size of the image loaded into the Upscale Canvas.

> 2. If Auto-Upscale is enabled, to automatically increase the size of all Comfy based images as they are generated.

By default, Comfy Upscale uses to the current preset to generate an image at the desired size, as set by the "Adjust Upscaling Multiplier" slider. First the 4x-UltraSharp model is downloaded if necessary, then the UltimateSDUpscale node uses it to create an intermediate image at 4 times (4x) the size of the initial image. This intermediate image is downscaled to the desired image size if needed, then it is cut into several tiles. Each tile will be regenerated using the current preset before being assembled into the final image.

This regenerative process can easily take 10 to 16 times longer than it took to create the initial image, using the same Comfy model. For this reason, the most practical application of regenerative upscale is with models that already operate extremely quickly, such as the Stable Diffusion 1.5 (SD1.5) group. The upscaling of [SDXL compatible models in Comfy Mode](https://github.com/DavidDragonsage/FooocusPlus/wiki/SDXL-in-Comfy-Mode) is also quite useful.

Additional details are added as part of the regenerative process, and the degree to which the image is changed is determined by setting the "Adjust the Strength of Upscale Variation" slider. The default slider value is 0.25 and the most useful values are in the range 0.25 and 0.40.

Alternatively, the Fast Upscale option takes about 2 seconds for a SD1.5 source, 16 seconds for a Z-Image source at x2 scaling, and 20 seconds at x4. First the 4x-UltraSharp model creates a 4 times larger intermediate image with increased detail. A Lanczos resampling algorithm then scales this image to the chosen size.

<img width="890" height="509" alt="Z-Image Turbo Source Image" src="https://github.com/user-attachments/assets/ca246c9a-a63f-4069-b8bd-5a317cede4ce" />

## Full Diffusion Upscale using the ZI-TurboX_8GGUF Preset

As an example, the image above was created with the Z-Image TurboX 8GGUF model using the prompt:

> "Eurasian goddess, captured in soft, unlit atmospheric lighting, with intricate, realistic skin textures, background field of flowers, sharp focus, 8k resolution"

The image below was created using the Comfy upscaler and the ZI-TurboX_8GGUF Preset, with the Upscaling Multiplier set to x2 (twice the size) and Upscale Variation (Denoising) set to 0.25, the default. Note that due the limitations of the Wiki format, almost images in this article appear at the same size, even after upscaling. However, differences in quality and detail are in most cases readily visible.

<img width="890" height="509" alt="Z-Image Turbo x2 Denoise 0 25" src="https://github.com/user-attachments/assets/59e5a82d-a2e9-415a-9f11-31e49444da1c" />

## Phantom Background Subjects & Creative Effects

An increase in Upscale Variation can introduce more detail and increased creative expression. In the example below the the Variation value was set to 0.35. Notice that there is a phantom subject in the background, and this may be seen as an interesting addition to the upscaled image. But if this is undesirable then lowering Upscale Variation eliminates unwanted details.

<img width="890" height="509" alt="Z-Image Trubo x2 Denoise 0 35" src="https://github.com/user-attachments/assets/84483130-d471-4c7a-a8cd-ab181bd39eb4" />

## Phantoms Galore with x4 Upscaling

The creation of phantom subjects can go to an absurd level when the regenerative Upscaling Multiplier is set to 4. For demonstration purposes, the first image below was created with the Upscale Variation (denoising) value set to 0.35. But these phantoms can all be dispersed by reducing this value to 0.15, as shown in the second image.

<img width="890" height="509" alt="Z-Image Turbo x4 Denoise 0 35" src="https://github.com/user-attachments/assets/2425055e-5488-4c24-9ad6-86c7bd6f5d04" />

<img width="890" height="509" alt="Z-Image Turbo x4 Denoise 0 15" src="https://github.com/user-attachments/assets/6afeefd0-19de-4a88-9243-d3ffebb3689d" />

## "Clarify Only" with x1 Regenerative Upscaling

If the Upscaling Multiplier is set to 1, the image size is not increased. However, the 4x-UltraSharp model still processes the image at four times the size, then the current preset is used to regenerate the image, increasing detail, texture and lighting effects. In the examples below, created with the HyperFluxFast_4G preset, the first image is the original and the second image shows the regeneration in "Clarify Only" mode at x1 Upscaling with Upscale Variation set to 0.35. Notice how the shoulder of the dress has been repaired, the skin textures are more subtle and the subject's lighting is more natural.

<img width="890" height="509" alt="HyperFluxFast_4G Source Image" src="https://github.com/user-attachments/assets/7541b2dd-fff0-4100-8f60-81a2468a6b9e" />

<img width="890" height="509" alt="HyperFluxFast_4G Upscale x1 Denoise 0 35" src="https://github.com/user-attachments/assets/cfdf1f83-acae-4455-bae0-65e715b86934" />

## Examples of Fast Upscaling

If you do not need to add extra details and texturing, Fast Upscaling may be all that you need. Using the same source image, the images below show the original image again, and then Fast Upscaling at x2 and then at x4. Notice that there is a very slight increase in clarity in the upscaled images due to the action of the 4x-UltraSharp model, prior to the Lanczos resampling.

<img width="890" height="509" alt="Z-Image Turbo Source Image" src="https://github.com/user-attachments/assets/b1969419-d6c0-4f7a-b25a-ec601fe240e0" />

<img width="890" height="509" alt="Z-Image Turbo Fast x2" src="https://github.com/user-attachments/assets/faae3d3e-7955-4720-8ce7-e9d0f904492e" />

<img width="890" height="509" alt="Z-Image Turbo Fast 4x" src="https://github.com/user-attachments/assets/ff4f520d-91b5-437b-becb-bae12662157d" />

## Stable Diffusion 1.5 (SD1.5) Dreamshaper Upscaling

The final three images are examples of full regenerative upscaling using the SD1.5_DreamShaper Preset. The source image is followed by the results at x2 and lastly at x4 upscaling with Upscale Variation set to 0.15.

SD1.5 defaults to the Auto-Upscale mode. This default is set by the "default_sd1_5_upscale" parameter in config.txt.

<img width="512" height="320" alt="SD1 5 Dreamshaper Source Image" src="https://github.com/user-attachments/assets/f6ad02d4-19ca-4498-a6d6-b6b48224bf92" />

<img width="890" height="556" alt="SD1 5 Dreamshaper x2" src="https://github.com/user-attachments/assets/a8453b17-fd58-49fd-970b-7eba90cec142" />

<img width="890" height="556" alt="SD1 5  Dreamshaper x4 Denoise 0 15" src="https://github.com/user-attachments/assets/47f05f4c-9750-46d0-bceb-1091fa537164" />

