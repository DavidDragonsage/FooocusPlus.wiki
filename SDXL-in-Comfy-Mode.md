<img width="700" height="464" alt="SDXL in Comfy Mode" src="https://github.com/user-attachments/assets/1038930d-0351-4d0c-b59f-7a14f8ef663d" />

# Two Generative Engines: A Choice

From its beginnings FooocusPlus has supported two generative environments, Fooocus and ComfyUI. The Fooocus engine enables the use SDXL and Pony compatible models and Comfy provides access to everything else - including Flux, Krea 2, SD3.5 and Z-Image. More recently, the Comfy environment has been extended to include coverage for SDXL and Pony.

The primary method of enabling "SDXL in Comfy Mode" is to select the Advanced checkbox below the main canvas, then enable the "SDXL in Comfy Mode" checkbox located directly below the Settings tab, as shown above. This option causes all SDXL and Pony compatible presets to use the Comfy generative pipeline instead of the Fooocus one.

Perhaps more importantly, "SDXL in Comfy Mode" give SDXL and Pony presets access to the Comfy Input Image functions, extending the options for image manipulation.

If you prefer to always start FooocusPlus in Comfy SDXL mode, edit UserDir/config.txt to either edit or add this line:

`"default_comfy_sdxl_checkbox": true`

&nbsp;

<img width="890" height="509" alt="Elsewhere in Fooocus" src="https://github.com/user-attachments/assets/71d594c0-969a-4fb8-9e2a-f421a294e799" />

<img width="890" height="509" alt="Elsewhere in Comfy" src="https://github.com/user-attachments/assets/77932798-be9c-4d49-9e34-59185e5f4f5a" />

## Comfy vs. Fooocus

The two images above were each created with identical parameters using the Default preset, Elsewhere. The first image was created in Fooocus mode and the second in Comfy. As to which mode is better, I think that varies by subject, prompt and the desired the outcome. With this particular test I think the subject in Fooocus mode is a little more realistic. However, since the prompt was "Eurasian goddess, captured in soft, unlit atmospheric lighting, with intricate, realistic skin textures, background field of flowers, sharp focus, 8k resolution", I would suggest that the Comfy interpretation is more goddess-like and therefore more appropriate to the prompt.

<img width="890" height="509" alt="Elsewhere Q8 GGUF" src="https://github.com/user-attachments/assets/1ef0660c-26b1-4581-9e0c-e87db054993a" />

## SDXL_GGUF Mode: The GGUF Advantage
Extending this idea further, the new SDXL_GGUF Preset Category uses a Comfy GGUF workflow to provide access to SDXL and Pony models that use the GGUF file format. They provides a smaller VRAM footprint and faster execution with all GPU systems, at the same quality level as their safetensors counterparts, as follows:

> 1) Lower VRAM usage: 6.5GB versus 8.7GB in standard Comfy mode and 9.7GB in Fooocus mode. This will automatically improve performance in video cards with 8GB of VRAM or less.
> 2) A speed increase of 28% compared to Fooocus mode and 31% faster compared to Comfy mode. This increase was very noticeable in my testing environment with a 12GB VRAM GPU.
