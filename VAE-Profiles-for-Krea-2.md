<img width="890" height="509" alt="Krea 2 HiRes Luminance Adjusted" src="https://github.com/user-attachments/assets/b3dc74d5-651f-47e0-b553-db880d6b0e81" />

# Krea 2 Optimal VAEs

Compared to other popular large models such as Flux, SD3.5 and Z-Image, Krea 2 typically produces somewhat darkened images. All FooocusPlus Krea 2 presets default to Felldude's hdrVAEAnimaKrea2QWEN_bf16.safetensors VAE to sharpen the image, but in addition a Luminance adjustment is automatically applied to lift the shadows and midtones without clipping the highlights. An example of an optimized image is attached as the header, and for reference the image as it would be without luminance correction is shown below.

<img width="890" height="509" alt="Krea 2 HiRes" src="https://github.com/user-attachments/assets/bcefe726-77e4-4618-95ab-e33ffae56ede" />

## The Krea 2 Standard VAE

The generic or standard VAE for Krea 2 models is qwen_image_vae.safetensors, which is available from the VAE dropdown selector located under the VAE Control tab. Unlike the Felldude HighRes version,
 
<img width="890" height="509" alt="Krea 2 Standard" src="https://github.com/user-attachments/assets/b25781a8-67ef-40f4-833e-4ff9968b8297" />
