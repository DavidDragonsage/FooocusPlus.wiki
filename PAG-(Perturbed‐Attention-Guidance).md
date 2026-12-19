<img width="890" height="516" alt="PAG_tab" src="https://github.com/user-attachments/assets/269d6c08-3943-4080-a284-6527c3248d26" />

# PAG Image Enhancement

Perturbed-Attention Guidance (PAG) is an image enhancement protocol designed for Stable Diffusion 1.5 (SD1.5) and XL (SDXL) compatible models. Although it extends generation times by up to 50% it can create significantly improved results, especially for SDXL presets.

<img width="890" height="498" alt="Elsewhere_SDXL" src="https://github.com/user-attachments/assets/0f624c51-cba5-4835-8920-377dc81a617e" />

<img width="890" height="498" alt="Elsewhere_Comfy" src="https://github.com/user-attachments/assets/4e6744d6-be76-4807-8ac3-2278855b966f" />

<img width="890" height="498" alt="Elsewhere_Auto-PAG" src="https://github.com/user-attachments/assets/5bb17c1e-f320-42a2-92bc-b40576dd7793" />

## SDXL Results with Auto-PAG

To use PAG with SDXL models, 

<img width="890" height="498" alt="Elsewhere_Comfy-PAG" src="https://github.com/user-attachments/assets/b9071567-378a-4a1b-8bac-2a8d21743e06" />

<img width="890" height="498" alt="Elsewhere_Comfy-PAG_Auto-Upscale" src="https://github.com/user-attachments/assets/e606d1b2-14fd-4a19-84cc-82903b74af38" />

<img width="890" height="498" alt="Elsewhere_Upscale_Auto-PAG" src="https://github.com/user-attachments/assets/5acf8f5f-7bad-4d65-9793-482d720a316a" />



<img width="890" height="501" alt="SD1 5_Upscale" src="https://github.com/user-attachments/assets/6d877f05-faf5-4842-ab1e-8c9baa4f0c5e" />

<img width="890" height="501" alt="SD1 5_Upscale_AutoPAG_Stength2 0" src="https://github.com/user-attachments/assets/cf6fdd34-ab6c-432b-a18d-d5dfb650495b" />


<img width="890" height="509" alt="Kolors" src="https://github.com/user-attachments/assets/384813f5-1c3d-466f-8b36-438bb0a95c07" />

<img width="890" height="509" alt="Kolors_AutoPAG_Strength2 0" src="https://github.com/user-attachments/assets/5037495d-945d-402e-b0ce-da7336f284dc" />

## Technical Notes on PAG

During image generation, SD1.5 and SDXL compatible models conduct _two guidance passes_ during each sampling step. During each of the sampling steps, comparisons are made with the image created in the previous step and the proposed image refinements to be developed in the current step. This part of the guidance process is called "Self-Attention" and it ensures the structural integrity and symmetry of the developing image.

One of the guidance passes is the positive one, based on the positive prompt. The second pass is based on what to avoid, a combination of "without the prompt" and the negative prompt. The draft of the image is guided towards the positive pass and away from the negative pass.

### The Third Pass

With "Pertubed-Attention Guidance" (PAG) enabled, a third guidance pass is executed during each sampling step. A deliberately distorted ("perturbed") interpretation of the positive prompt is made and the developing image is guided away from that perturbed version. This process can produce cleaner anatomy, firmer structure and sharper details but at the expense of about 40% to 50% more generation time, due to the inclusion of this extra guidance pass in every sampling step.

FooocusPlus test results showed that PAG slowed generation times by 41% for SDXL models through to the worst case of 51% for Kolors.

### PAG and DiT Models

Standard PAG methods are not compatible with Diffusion Transformer (DiT) models such as HyDiT, Flux, Krea 2 and Z-Image. The images created with DiT models using PAG vary from very slight improvement at best to significantly degradation at worst. FooocusPlus disables PAG for all presets except SDXL, SD1.5 and Kolors.
