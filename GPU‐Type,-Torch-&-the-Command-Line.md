<img width="890" height="498" alt="GPU-Type 1 2025-07-28_09-31-20_1806" src="https://github.com/user-attachments/assets/14cc6871-74dd-4cea-bb77-408f787af8cc" />

# The GPU and the Torch Library

The GPU (Graphics Processing Unit) is a microprocessor that is specifically designed to process and display computer video. The GPU may be integrated into the computer motherboard or come on its own discrete circuit board. Typically the discrete GPU systems are more suitable for creating generative AI images, and NVIDIA has become the standard for this work.

Torch is a GPU support library written in C++ and PyTorch is the variant of Torch that has a Python interface. Python is the programming language used by many generative AI systems, including FooocusPlus. Because of its central role in the generative AI process, the Torch software system has a crucial role and it must be customized to support the installed GPU.

In FooocusPlus, the Torchruntime program library analyzes the GPU and the computer operating system and automatically installs the correct versions of Torch and its dependencies.


## The GPU Type

While the built-in Torchruntime module generally makes an optimal setup for Torch and its related components, there may be times when a manual override is desirable or necessary. The GPU-Type command line argument gives FooocusPlus users this ability, as follows:

* "amd64" uses Torch 2.3.1
* "cu124" uses Torch 2.4.1+cu124
* "cu128" uses Torch 2.7.1+cu128
* "cu130' uses Torch 2.10.0+cu130
* "directml" uses Torch "2.4.1"
* "rocm5.2" uses Torch 1.13.1
* "rocm5.7" uses Torch 2.3.1
* "none" is a special option used to support Pinokio installations

<img width="890" height="498" alt="GPU-Type 2 2025-07-28_09-32-55_6948" src="https://github.com/user-attachments/assets/e7bf619d-8adf-4d8c-ae68-0da9f27fc771" />

##  Command Line Arguments

FooocusPlus is typically started with a batch file similar to this one:

> @echo off<br/>
> python_embedded\python.exe -s FooocusPlusAI\entry_with_update.py --language en  %*<br/>
> pause

In this example, the command line argument, "--language en", configures FooocusPlus to run the user interface (UI) with English language text. But to control the GPU type, use this syntax:

> @echo off<br/>
> :: Please copy this file to the FooocusPlus directory to run it<br/>
> .\python_embedded\python.exe -s FooocusPlusAI\entry_with_update.py --language en --gpu-type cu128 %*<br/>
> pause

In this example, the gpu-type is set for "cu128", which uses Torch 2.7.1. This file is available as run_FooocusPlus_cu128.bat in the FooocusPlus/UserDir/batch_startups directory. It needs to be copied  to the FooocusPlus directory to run it.

## Bypassing Comfy Lockout

This particular file, run_FooocusPlus_cu128.bat, is a backdoor that will force legacy GPUs to run in Comfy compatible mode. Normally GPUs such as the NVIDIA GeForce GTX 1xxx (Pascal) series are locked out of Comfy unless they contain at least 11 GB of video RAM (VRAM).

If anyone chooses to use this route to enable Comfy access, please be aware that this is entirely at their own risk. This method is unsupported and any Comfy related bug reports filed for a system using run_FooocusPlus_cu128.bat or a similar file that bypasses Comfy Lockout will be removed. At the very least, expect this method to cause image generation to be slower in both Comfy and SDXL modes, and indeed Comfy may still not work using this option due to hardware limitations. You can revert to optimal mode using run_FooocusPlus_cu124.bat.

Note that these batch files were originally provided for hardware testing, long before Comfy Lockout became an necessity due to ComfyUI no longer supporting legacy video hardware.

## Further Information on Command Line Arguments

This article lists all available [Command Line Arguments](https://github.com/DavidDragonsage/FooocusPlus/wiki/Command-Line-Arguments).

<img width="890" height="489" alt="GPU-Type Batch Folder" src="https://github.com/user-attachments/assets/6e5beb9f-34b2-48ee-a584-5210a537e00a" />
