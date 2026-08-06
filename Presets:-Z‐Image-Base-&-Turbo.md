<img width="890" height="509" alt="ZI-Base_5GGUF Preset" src="https://github.com/user-attachments/assets/8ceaebab-5939-4a06-bd01-9f6afdcbe808" />

# Z-Image Base & Turbo Images

This collection of images from Z-Image all use the same seed and prompt, as follows:

Prompt: "Eurasian goddess, captured in soft, unlit atmospheric lighting, with intricate, realistic skin textures, background field of flowers, sharp focus, 8k resolution"<br>
Negative Prompt: "(NSFW, naked, nude, nudity:1.8)" (Z-Image Base only)<br>
Styles: Fooocus V2, Fooocus Enhance (Z-Image Base only)<br>
Substyle: Unlit<br>
Original Resolution: 1344*768<br>
Seed: 5378081921406669728<br>

## The ZI-Base_5GGUF & ZI-Base_8GGUF Presets

Z-Image Base typically uses 30 sampling steps and generation speed is fairly slow. It has the advantage of supporting negative prompts and styles. In the images above (Z-Image-5GGUF) and below (Z-Image-8GGUF) it adapted well to the horizontal aspect ratio, displaying the subject in a reclining position. But its prompt following was disappointing, with no hint of the Eurasian ethnicity. Also the subject's right hand only has three fingers, but I have seen this model create very good hands.

<img width="890" height="509" alt="ZI-Base_8GGUF Preset" src="https://github.com/user-attachments/assets/58f7cc36-a459-4fa8-b4af-96138b197501" />

## The X Factor & Z-Image

Much of the magic of Z-Image comes from the use of the "ModelSamplingAuraFlow" node in their workflows. This powerful diffusion noise scheduler emphasizes compositional form, anatomy and detail in the early sampling steps while avoiding overexposure and artifacts in the later steps. The strength of the emphasis is determined by the "shift" value of the node.

The default shift value of 3 is best paired with a moderate Guidance Scale (CFG) of 3.5 in Z-Image Base presets, but for a shift of 6 (the "X" presets) a higher CFG of 4.25 is appropriate. For Z-Image Turbo it is typically best to use a CFG of 1.0 with both shift values.

The presets take care of these settings without user intervention. The image below shows the startling transformation accomplished by the X factor (shift 6) with the ZI-BaseX_8GGUF preset.

<img width="890" height="509" alt="ZI-BaseX_8GGUF Preset" src="https://github.com/user-attachments/assets/287b34ff-1ecb-4bbf-9fe7-7ae237b85da6" />

## The Z-Image Base Preset

This preset uses the FP8 base model to maximize image detail. But in practice I have found that the 8GGUF version typically gives equally good results and it runs faster in 12GB of VRAM. And a major disadvantage of FP8 versions is that due to their higher VRAM requirements, the use of LoRAs can significantly slow down the generative cycle. The image below displays the result for Z-Image Base with the standard test configuration.

<img width="890" height="509" alt="ZI-Base Preset" src="https://github.com/user-attachments/assets/8016795c-d9e7-46ba-82ea-5731bbebaf59" />

## The Z-Image BaseX Preset

And to round out the Z-Image Base collection, this image shows the Z-Image model with the "X" factor applied.

<img width="890" height="509" alt="ZI-BaseX Preset" src="https://github.com/user-attachments/assets/e109441a-4ca1-497b-9c72-a0c025e4e049" />


# Z-Image Turbo Presets

Z-Image Turbo produces excellent results and runs in only 8 sampling steps. In all four of these images the prompt following was very good, responding well to the Eurasian ethnicity and skin texturing. Even with the heavily quantized model in the ZI-Turbo_4GGUF preset below, the image is beautiful and creative.

<img width="890" height="509" alt="ZI-Turbo_4GGUF Preset" src="https://github.com/user-attachments/assets/b6ef74f8-758e-4efd-8535-ec3114fcc75b" />

## The ZI-Turbo_5GGUF Preset

In the ZI-Turbo_5GGUF image below is very similar to the 4GGUF version but in this case I prefer the detail and artistry of the smaller model.

<img width="890" height="509" alt="ZI-Turbo_5GGUF Preset" src="https://github.com/user-attachments/assets/7762e448-b1ce-4bc6-a60f-04d647899753" />

## The ZI-Turbo_8GGUF Preset

There is a noticeable increase in detail at this quantization level, as the image below illustrates.

<img width="890" height="509" alt="ZI-Turbo_8GGUF Preset" src="https://github.com/user-attachments/assets/0470d54f-b8ff-41bd-b273-8c37b68ecb35" />

## The ZI-TurboX_8GGUF Preset

The image below uses the "X" variant with the 8GGUF model. The embossing effect is somewhat more pronounced but I think the eye detail is less convincing than the standard 8GGUF version. I have noticed that "X" factor does not always produce a better image. In fact, I would suggest it's a 50% chance whether an image will have better output quality and artistry. So it is helpful to have options.

<img width="890" height="509" alt="ZI-TurboX_8GGUF Preset" src="https://github.com/user-attachments/assets/0de4914e-9de2-42f7-8dec-7565951ce2b2" />

## The ZI-Turbo Preset

While I have often seen minimal differences between the FP8 safetensors version and the 8GGUF quantization, the image below shows that in this case Z-Image Turbo rendition has noticeably more detail. However there is something strange going on with the subject's right forearm.

With this FP8 version, the LoRA strength must be reduced to about half the normal value or the images will be very noisy and likely useless.

<img width="890" height="509" alt="ZI-Turbo Preset" src="https://github.com/user-attachments/assets/355db02b-4593-4fa1-ba16-e25b84098af6" />

## The ZI-TurboX Preset

The final image again uses the "X" (shift 6) option and the results are spectacular. For general information on presets, please see this Wiki article: [Presets An Introduction](https://github.com/DavidDragonsage/FooocusPlus/wiki/Presets-An-Introduction).

<img width="890" height="509" alt="ZI-TurboX Preset" src="https://github.com/user-attachments/assets/d3b8feb4-341f-48b5-9623-fc40e76bbed2" />

