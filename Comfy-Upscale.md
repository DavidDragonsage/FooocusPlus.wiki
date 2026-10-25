<img width="890" height="829" alt="Comfy Upscale UI" src="https://github.com/user-attachments/assets/d76ca269-311e-4fd6-a053-e89ee8bd23eb" />

# Upscaling and Resampling ComfyUI Models

The Comfy Upscale tab is available when the Input Image checkbox (located below the main canvas) is enabled and a Comfy preset is selected. The upscaler operates in two modes:

> 1. To increase the size of the image loaded into the Upscale Canvas.

> 2. If Auto-Upscale is enabled, to automatically increase the size of all Comfy based images as they are generated.

By default, Comfy Upscale uses to the current preset to generate an image at the desired size, as set by the "Adjust Upscaling Multiplier" slider. First the 4x-UltraSharp model is downloaded if necessary, then the UltimateSDUpscale node uses it to create an intermediate image at 4 times (4x) the size of the initial image. This intermediate image is downscaled to the desired image size if needed, then it is cut into several tiles. Each tile will be regenerated using the current preset before being assembled into the final image.

This regenerative process can easily take 10 times longer than it took to create the initial image, using the same Comfy model. For this reason, the most practical application of regenerative upscale is with models that already operate extremely quickly, such as the Stable Diffusion 1.5 (SD1.5) group.

Additional details are added as part of the regenerative process, and the degree to which the image is changed is determined by setting the "Adjust the Strength of Upscale Variation" slider. The default slider value is 0.35 and the most useful values are in the range 0.25 and 0.40.

Alternatively, the Fast Upscale option provides an almost instantaneous result. First the 4x-UltraSharp model provides a 4 times larger intermediate image with increased detail. A Lanczos resampling algorithm then scales this image to the chosen size.