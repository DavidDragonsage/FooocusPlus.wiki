<img width="890" height="877" alt="Comfy Upscale UI" src="https://github.com/user-attachments/assets/0a1a5bf1-7ac7-4bc0-a909-5dd6f4cf0654" />

# Upscaling and Resampling ComfyUI Models

The Comfy Upscale tab is available when the Input Image checkbox (located below the main canvas) is enabled and a Comfy preset is selected. The upscaler operates in two modes:

> 1. To increase the size of the image loaded into the Upscale Canvas.

> 2. If Auto-Upscale is enabled, to automatically increase the size of all Comfy based images as they are generated.

By default, Comfy Upscale uses to the current preset to generate an image at the desired size, as set by the "Adjust Upscaling Multiplier" slider. First the 4x-UltraSharp model is downloaded if necessary, then the UltimateSDUpscale node uses it to create an intermediate image at 4 times (4x) the size of the initial image. This intermediate image is downscaled to the desired image size if needed, then it is cut into several tiles. Each tile will be regenerated using the current preset before being assembled into the final image.

This regenerative process can easily take 10 times longer than it took to create the initial image, using the same Comfy model. For this reason, the most practical application of regenerative upscale is with models that already operate extremely quickly, such as the Stable Diffusion 1.5 (SD1.5) group.

Additional details are added as part of the regenerative process, and the degree to which the image is changed is determined by setting the "Adjust the Strength of Upscale Variation" slider. The default slider value is 0.35 and the most useful values are in the range 0.25 and 0.40.

Alternatively, the Fast Upscale option takes about 2 seconds for a SD1.5 source, 16 seconds for a Z-Image source at x2 scaling, and 20 seconds at x4. First the 4x-UltraSharp model creates a 4 times larger intermediate image with increased detail. A Lanczos resampling algorithm then scales this image to the chosen size.

<img width="890" height="509" alt="Z-Image Turbo Source Image" src="https://github.com/user-attachments/assets/ca246c9a-a63f-4069-b8bd-5a317cede4ce" />

## Full Diffusion Upscale using the ZI-TurboX_8GGUF Preset

As an example, the image above was created with the Z-Image TurboX 8GGUF model using the prompt:

> "Eurasian goddess, captured in soft, unlit atmospheric lighting, with intricate, realistic skin textures, background field of flowers, sharp focus, 8k resolution"

The image below was created using the Comfy upscaler and the ZI-TurboX_8GGUF Preset, with the Upscaling Multiplier set to x2 (twice the size) and Upscale Variation (Denoising) set to 0.35, the default.

<img width="890" height="509" alt="Z-Image Trubo x2 Denoise 0 35" src="https://github.com/user-attachments/assets/84483130-d471-4c7a-a8cd-ab181bd39eb4" />

## The Phantom Background Subject

Notice that there is a phantom subject in the background, and this may be seen as a creative addition to the upscaled image. However, the phantom can also be suppressed by reducing the Upscale Variation from 0.35 to 0.25, as shown below.

<img width="890" height="509" alt="Z-Image Turbo x2 Denoise 0 25" src="https://github.com/user-attachments/assets/59e5a82d-a2e9-415a-9f11-31e49444da1c" />