<img width="890" height="516" alt="PAG_tab" src="https://github.com/user-attachments/assets/269d6c08-3943-4080-a284-6527c3248d26" />

# PAG Image Enhancement

Perturbed-Attention Guidance (PAG) is an image enhancement protocol designed for Stable Diffusion 1.5 (SD1.5) and XL (SDXL) compatible models. Although it extends generation times by up to 50% it can create significantly improved results, especially for SDXL presets.

<img width="890" height="498" alt="Elsewhere_SDXL" src="https://github.com/user-attachments/assets/0f624c51-cba5-4835-8920-377dc81a617e" />

<img width="890" height="498" alt="Elsewhere_Comfy" src="https://github.com/user-attachments/assets/4e6744d6-be76-4807-8ac3-2278855b966f" />

<img width="890" height="498" alt="Elsewhere_Auto-PAG" src="https://github.com/user-attachments/assets/5bb17c1e-f320-42a2-92bc-b40576dd7793" />

## SDXL Results with Auto-PAG

To use PAG with SDXL models, FooocusPlus must be using [SDXL in Comfy Mode](https://github.com/DavidDragonsage/FooocusPlus/wiki/SDXL-in-Comfy-Mode) or using an SDXL_GGUF preset. Note that PAG is incompatible with all Turbo and Fast presets and the PAG tab will be hidden in that case. 

For the greatest PAG effect, use Auto-PAG by selecting the checkbox under the Input Image PAG tab, as shown in the header image. However, any image present on the PAG Canvas will disable the Auto-PAG checbox.

Images using Auto-PAG can be generated in the usual way, but with enhancements. For reference, the first example above shows a test image in standard (Fooocus) SDXL mode, the second example is with "SDXL in Comfy Mode" active, and the third shows the results using Auto-PAG.

<img width="890" height="498" alt="Elsewhere_Comfy-PAG" src="https://github.com/user-attachments/assets/b9071567-378a-4a1b-8bac-2a8d21743e06" />

## SDXL Results with Canvas PAG

If an image is placed on the PAG canvas, Auto-PAG is automatically disabled. Key parameters from the image are loaded if available - similar to the Transform Image function - then the image is ready for enhancement using Generate. In canvas mode, the degree to which the image is changed is set with the "Adjust the Strength of PAG Variation" slider, with a default value of 0.6.

As with all PAG modes, the "PAG Strength" slider optimizes the effect of PAG. The default value for SDXL compatible models is 3. The example above is generated from the test image loaded on the PAG canvas.

<img width="890" height="498" alt="Elsewhere_Comfy-PAG_Auto-Upscale" src="https://github.com/user-attachments/assets/e606d1b2-14fd-4a19-84cc-82903b74af38" />

<img width="890" height="498" alt="Elsewhere_Upscale_Auto-PAG" src="https://github.com/user-attachments/assets/5acf8f5f-7bad-4d65-9793-482d720a316a" />

## Canvas PAG with Auto-Upscale vs. Canvas Upscale with Auto-PAG

The first example is of a Canvas PAG image with [Auto-Upscale](https://github.com/DavidDragonsage/FooocusPlus/wiki/Comfy-Upscale) enabled, and the second is generated from the Comfy Upscale canvas loaded with the test image and with Auto-PAG enabled.

There are differences between the two modes - Canvas PAG with Auto-Upscale and Canvas Upscale with Auto-PAG - as follows:

1.  Canvas PAG with Auto-Upscale allows the user to easily vary the PAG Strength and PAG Variation slider after loading the image on the PAG Canvas. Prior to pressing Generate, the Upscaling Multiplier, Upscale Variation values and Auto-Upscale checkbox can be set from the Comfy Upscale tab.

2.  Canvas Upscale with Auto-PAG allows the user to readily vary the Upscaling Multiplier and Upscale Variation after loading the image on the Upscale Canvas. Prior to Generating, the PAG Strength and PAG Variation sliders can be set before enabling Auto-PAG. Once Auto-PAG is enabled the PAG Variation slider disappears but the value set by the slider is honoured.

Note that if all the settings are the same, the results for these two methods will be identical.

<img width="890" height="501" alt="SD1 5_Upscale" src="https://github.com/user-attachments/assets/6d877f05-faf5-4842-ab1e-8c9baa4f0c5e" />

<img width="890" height="501" alt="SD1 5_Upscale_AutoPAG_Stength2 0" src="https://github.com/user-attachments/assets/cf6fdd34-ab6c-432b-a18d-d5dfb650495b" />

## PAG with SD1.5

All the same PAG modes are available with SD1.5 and with Kolors, but for SD1.5 and Kolors the default PAG Strength is reduced to a value of 2 (instead of 3 for SDXL). The examples above show test images using the SD1.5_RealVis preset with Auto-Upscale enabled and an Upscaling Multiplier value of 2. The first image is without PAG and the second image is with Auto-PAG enabled.

<img width="890" height="509" alt="Kolors" src="https://github.com/user-attachments/assets/384813f5-1c3d-466f-8b36-438bb0a95c07" />

<img width="890" height="509" alt="Kolors_AutoPAG_Strength2 0" src="https://github.com/user-attachments/assets/5037495d-945d-402e-b0ce-da7336f284dc" />

## PAG with Kolors

The workflow for Kolors presets is similar enough to SDXL that they are PAG compatible. However, the effects of PAG tend to be fairly drastic, making significant structural and detail changes. The first Kolors image was generated without PAG and the second was with Auto-PAG enabled.

<img width="890" height="509" alt="Elsewhere_Auto-PAG Demo" src="https://github.com/user-attachments/assets/b89a9fdc-5b84-4373-be67-6593f5ae5db3" />

<img width="890" height="509" alt="Elsewhere No PAG" src="https://github.com/user-attachments/assets/5681b0bb-c732-4acd-8641-1e9dd0757fdb" />

## Technical Notes on PAG

During image generation, SD1.5 and SDXL compatible models conduct _two guidance passes_ during each sampling step. During each of the sampling steps, comparisons are made with the image created in the previous step and the proposed image refinements to be developed in the current step. This part of the guidance process is called "Self-Attention" and it ensures the structural integrity and symmetry of the developing image.

One of the guidance passes is the positive one, based on the positive prompt. The second pass is based on what to avoid, a combination of "without the prompt" and the negative prompt. The draft of the image is guided towards the positive pass and away from the negative pass.

### The Third Pass

With "Pertubed-Attention Guidance" (PAG) enabled, a third guidance pass is executed during each sampling step. A deliberately distorted ("perturbed") interpretation of the positive prompt is made and the developing image is guided away from that perturbed version. This process can produce cleaner anatomy, firmer structure and sharper details but at the expense of about 40% to 50% more generation time, due to the inclusion of this extra guidance pass in every sampling step.

FooocusPlus test results showed that PAG slowed generation times by about 41% for SDXL, 42% for SD1.5 and 51% for Kolors models.

### PAG and DiT Models

Standard PAG methods are not compatible with Diffusion Transformer (DiT) models such as HyDiT, Flux, Krea 2 and Z-Image. The images created with DiT models using PAG vary from very slight improvement at best to significantly degradation at worst. FooocusPlus disables PAG for all presets except SDXL, SD1.5 and Kolors.

## Another Take on PAG

@6Morpheus6 @6Morpheus6 at Pinokio has a great article on [PAG and VAE Control](https://pinokio.co/posts/01maqz58jmj9s5xf273s5yn77p).