<img width="728" height="948" alt="System Information - Location" src="https://github.com/user-attachments/assets/9d454c27-d73b-42f5-a91f-14e2868c9bc1" />

# The System Information List

Whether out of interest or for troubleshooting, the System Information list can be a useful resource. After selecting the Advanced Checkbox below the main canvas, it can be accessed from the Extras tab - at the very bottom of the pane.

The [System Requirements](https://github.com/DavidDragonsage/FooocusPlus/blob/main/readme.md#system-requirements) for FooocusPlus are listed on the general information page, and this list shows the memory you actually have:
* 6GB of video RAM (8GB recommended for SDXL base models, 12GB for Flux)
* 16GB of system RAM (32GB recommended for SDXL, 48GB for Flux)
The first line of the System Information list displays the System RAM and Video RAM values. These numbers are a rough guide to the performance levels you can expect, for FooocusPlus and personal generative AI platforms in general. The greater the amount of Video RAM, the faster image generation will proceed. The amount of System RAM is not as critical but for loading generative base models, 48GB is ideal. My own preference would be for 64GB to allow some headroom. At least RAM upgrades are lower in cost than most other computer enhancements.

<img width="700" height="298" alt="System Information - Closeup" src="https://github.com/user-attachments/assets/c629214e-07af-4c80-a9e1-556cec5d3658" />

## Smart Memory

On the second line, Smart Memory is a feature that allows generative base models and LoRAs to remain in VRAM instead of being flushed out. This may speed up image generation, although there is some debate about that. Smart Memory is automatically enabled if the video card contains 12GB of VRAM or greater. Regardless of VRAM size, Smart Memory can be enabled with the "--disable-offload-from-vram" command line argument or disabled using the "--always-offload-from-vram" argument.

## Video System and Software

The remainder of the Information lists video card data, installed programs, Gradio User Interface version, Torch and Xformer information (used to support the video card) and the current FooocusPlus version. These lines can be helpful for troubleshooting, especially to confirm whether the video card is being properly supported.

For further details on the video system, press the [Check Performance](https://github.com/DavidDragonsage/FooocusPlus/wiki/Performance-Check) button located just above the System Information section.

## For Further Information

At the bottom of the pane there is a set of four links: to the Wiki article [Performance Check](https://github.com/DavidDragonsage/FooocusPlus/wiki/Performance-Check), to this page, to the Wiki article [Updates & Versions](https://github.com/DavidDragonsage/FooocusPlus/wiki/Updates-&-Versions), and to the FooocusPlus Version log, [Version Info](https://github.com/DavidDragonsage/FooocusPlus/blob/main/fooocusplus_log.md).

<img width="890" height="443" alt="System Information with Links" src="https://github.com/user-attachments/assets/545508b7-92ae-491a-a6c6-5398b0fef8bb" />




