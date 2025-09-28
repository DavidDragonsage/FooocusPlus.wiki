<img width="920" height="231" alt="Startup Batch File - Flux1Krea8" src="https://github.com/user-attachments/assets/d9c8ae93-bea4-41b1-9580-878d2020521a" />

# Startup Batch Files

FooocusPlus has two methods for adjusting the startup configuration, config.txt and command line arguments. The [GPU‐Type, Torch & the Command Line](https://github.com/DavidDragonsage/FooocusPlus/wiki/GPU%E2%80%90Type,-Torch-&-the-Command-Line#command-line-arguments)  Wiki article discusses the basics of command line arguments in FooocusPlus startup batch files.

In cases where the same option is duplicated in both config.txt and the command line arguments, likely the argument method will be removed in the future. Command line arguments can rapidly become overwhelming if several are present in a startup batch file. We will likely continue the trend that started in original Fooocus of moving arguments to config.txt where it makes sense to do so.

The `FooocusPlus/UserDir/batch_startups` directory has a collection of these startup files, including those for several languages, custom presets (as shown in the attachment above) and technical configurations.<br><br>


## Command Line Arguments Detailed

As listed below, there are many more options available. The majority of them are used rarely, if ever, so only the most popular arguments are explained.

* --user-dir - this specifies the location of the user directory. It defaults to `FooocusPlus/UserDir`
* --config - the location of config.txt. By default it is found in `FooocusPlus/UserDir`
* --models-root - the primary location for generative AI models. Typically set by the config.txt "path_models_root" option.
* --temp-path - the location for temporary files. Also set by config.txt "temp_path". Arguments always take priority.
* --output-path - the storage location for generated images. This can also be set with the config.txt "path_outputs" option.
* --disable-image-log - Prevent writing image logs to the Outputs folder.
* --disable-metadata - do not save metadata info. to images. Also set by config.txt "default_save_metadata_to_images"<br><br>

* --language - set to any of the two letter codes in the [Language Pack Codes](https://github.com/DavidDragonsage/FooocusPlus/wiki/Language-Packs-for-Prompt-Translation#language-pack-codes) table. Defaults to "en" (US English).
* --hf-mirror - an alternate source for Hugging Face downloads, for use in East Asia. Set to https://hf-mirror.com/ to activate.<br><br>

* --preset - start FooocusPlus with a specific preset.
* --disable-preset-selection - do not allow presets to be changed in the user interface (UI).
* --always-download-new-model - allow presets to download new models when required.
* --disable-preset-download - prevent presets from downloading new models.<br><br>

* --theme - launch FooocusPlus with a light or dark theme. Defaults to dark.<br><br>

This attachment shows a custom welcome image on a typical startup screen for the `--preset Flux1Krea_8GGUF` argument (as included in run_Flux1Krea8.bat).

<img width="1104" height="959" alt="Flux1Krea Startup Screen" src="https://github.com/user-attachments/assets/c1d66b72-7d0e-4c9b-af1a-3f420971cb25" />

## Technical Arguments

* --always-offload-from-vram - unload VRAM whenever possible. May be necessary for video interfaces with limited video memory.
* --disable-offload-from-vram - operate in Smart Memory mode: VRAM will be unloaded only when necessary<br><br>

* --gpu-type - overrides automatic detection of the video interface. See [GPU Type](https://github.com/DavidDragonsage/FooocusPlus/wiki/GPU%E2%80%90Type,-Torch-&-the-Command-Line#the-gpu-type) for details
* --gpu-device-id - sets the device ID if you have more than one NVIDIA GPU
* --directml - specifies the device ID for DirectML compatible GPUs, if you have more than one<br><br>

* --disable-attention-upcast - reduces stability during attention calculations. Only used for debugging.
* --disable-ipex-hijack - an option used with some Intel XPUs.
* --disable_server_info - used with external images in ldm_patched, function unknown.
* --disable-xformers - disable the xformers library for debugging purposes. Rarely used.
* --pytorch-deterministic, produces identical results but somewhat reduces image generation speed.
* --vae-in-cpu - reduces VRAM usage but significantly slows down image generation.<br><br>

* --dev - use the developer branch, if available. FooocusPlus typically does not deploy a developer branch.
* --disable-comfyd - do not auto-start the Comfy server at launch.
* --in-browser - these two browser related arguments determine whether FooocusPlus will use a user interface.
* --disable-in-browser - either or both of these browser arguments may be removed in the future.
* --rebuild-hash-cache - generates missing model and LoRA hashes. This is normally an automatic function.<br><br>

This attachment demonstrates the Portuguese user interface, activated by the `--language pt` argument (included in run_FooocusPlus_Português.bat).

<img width="1108" height="971" alt="Portuguese User Interface" src="https://github.com/user-attachments/assets/6ea182fa-d29d-4163-9ef5-c083bcec1b4b" />

## Seven Mutually Exclusive Technical Sets
_Only one item in each group can be active._

> --all-in-fp16<br>
> --all-in-fp32

> --attention-pytorch<br>
> --attention-quad<br>
> --attention-split<br>

> --async-cuda-allocation<br>
> --disable-async-cuda-allocation

> --clip-in-fp8-e4m3fn<br>
> --clip-in-fp8-e5m2<br>
> --clip-in-fp16<br>
> --clip-in-fp32

> --unet-in-fp8-e4m3fn<br>
> --unet-in-fp8-e5m2<br>
> --unet-in-bf16<br>
> --unet-in-fp16

> --vae-in-bf16<br>
> --vae-in-fp16<br>
> --vae-in-fp32

> --always-cpu<br>
> --always-gpu<br>
> --always-high-vram<br>
> --always-normal-vram<br>
> --always-low-vram<br>
> --always-no-vram
