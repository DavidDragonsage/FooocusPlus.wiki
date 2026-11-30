<img width="890" height="509" alt="Krea 2 HiRes Luminance Adjusted" src="https://github.com/user-attachments/assets/b3dc74d5-651f-47e0-b553-db880d6b0e81" />

# Krea 2 Optimal VAEs

Compared to other popular large models such as Flux, SD3.5 and Z-Image, Krea 2 typically produces somewhat darkened images. All FooocusPlus Krea 2 presets default to Felldude's hdrVAEAnimaKrea2QWEN_bf16.safetensors VAE to sharpen the image, but in addition a Luminance adjustment of +0.20 is automatically applied to lift the shadows and midtones without clipping the highlights. An example of an optimized image (using the Krea2-Turbo_5G preset) is attached as the header, and for reference the image as it would be without luminance correction is shown below.

<img width="890" height="509" alt="Krea 2 HighRes" src="https://github.com/user-attachments/assets/bcefe726-77e4-4618-95ab-e33ffae56ede" />

## The Krea 2 Standard VAE

The generic or Standard VAE for Krea 2 models is qwen_image_vae.safetensors, which is available from the VAE dropdown selector located under the VAE Control tab. Unlike the Felldude HighRes version, the image is somewhat softer and the luminance correction is not applied. For those who prefer darker images the Standard VAE is a good alternative, but if you also want the sharpness supplied the HighRes VAE, set the VAE Softness/Sharpness slider to 0.5. The image below is an example of the output from the Standard VAE, without Sharpness adjustment.
 
<img width="890" height="509" alt="Krea 2 Standard" src="https://github.com/user-attachments/assets/b25781a8-67ef-40f4-833e-4ff9968b8297" />

## Krea 2 Greyscale & Sepia VAEs

Like all the other FooocusPlus VAE sets, Krea 2 is also provided with Greyscale and Sepia options. They are based on the Standard qwen_image VAE but to achieve similar results to the HighRes, they use a hidden sharpness offset of 0.5.

<img width="890" height="509" alt="Krea 2 Greyscale" src="https://github.com/user-attachments/assets/b15d31a4-93fb-496a-8ce3-cc3482d57c43" />

<img width="890" height="509" alt="Krea 2 Sepia" src="https://github.com/user-attachments/assets/a06fd1c0-f006-4382-9a50-30e47f8a6219" />
