<img width="890" height="509" alt="Z-Image HighRes" src="https://github.com/user-attachments/assets/430548a3-99d3-41dd-aa51-35c6011e1ae5" />

# The Flux & Z-Image HighRes VAEs

Flux and Z-Image both use the same [VAE Profiles](https://github.com/DavidDragonsage/FooocusPlus/wiki/VAE-Control,-with-SD3.5-Examples). The default for these models is UltraFlux.safetensors - the HighRes VAE - as demonstrated in the header image.

### The Legacy VAE Option

To support accurate image regeneration, the original or Standard VAE is available for use with legacy images, as demonstrated below.

<img width="890" height="509" alt="Z-Image Standard" src="https://github.com/user-attachments/assets/c1b05c80-21e7-4f7c-ad0c-8ec2d6737d68" />

## The Greyscale & Sepia VAEs

The Greyscale and Sepia VAE Profiles (shown below) are adaptations of the HighRes UltraFlux VAE, so there is no sacrifice of quality for these options.

<img width="890" height="509" alt="Z-Image Greyscale" src="https://github.com/user-attachments/assets/49a331a3-c55d-430b-9a05-48ed6cf00297" />
<img width="890" height="509" alt="Z-Image Sepia" src="https://github.com/user-attachments/assets/4b328775-e4a0-4856-b227-874a32c39f80" />

## Upgrading All-in-One Z-Image Models

In comparison to modular Z-Image models, the performance of All-in-One (AIO) models is sub-optimal. There are several reasons for this but one of the most significant is that the built-in VAE is either overcompressed or already of minimal size. The FooocusPlus AIO presets ensure that the UltraFlux (HighRes) VAE overrides the default VAE included in an AIO model, as shown in the final two images.

<img width="890" height="509" alt="Z-Image AIO Default" src="https://github.com/user-attachments/assets/595ffefe-7749-40ce-acb1-d1638b1a2d3d" />

<img width="890" height="509" alt="Z-Image AIO UltraFlux" src="https://github.com/user-attachments/assets/d8278063-c7b0-4e4f-86c0-9c70f8cd61b9" />
