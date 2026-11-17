<img width="890" height="355" alt="FooocusPlus Preset Selection" src="https://github.com/user-attachments/assets/cb82fb3e-23f7-40df-b2d3-c08268ea597b" />

# Preset Selection

For original Fooocus, presets were one of the central features that made it an easy to use interface. By selecting a preset, the user automatically selected an specific base model, refiner and LoRAs, with all the appropriate setup details that were required to produce beautiful and artistic results. FooocusPlus continues with this helpful innovation. 

One disadvantage of the original selection system was that all presets were collected into one dropdown list, which could become awkward and even overwhelming. FooocusPlus replaces this system with a Preset Bar located above the main canvas and a pair of preset dropdowns - one for Preset Categories and one for specific Presets.

![Preset Catagories](https://github.com/user-attachments/assets/b3993b4c-c871-4e0b-84e9-c3318d1892a1)

At the time these illustrations were made, there were twelve active preset catagories, plus an "All" selection that makes the Presets selector act in an identical way to original Fooocus - showing all presets at once - and a "Random" selection that chooses a preset by chance.

![Preset Dropdown](https://github.com/user-attachments/assets/5892e135-5c56-421e-a6e5-4891c137e027)

## The Preset Bar

The Preset Bar at the top of the main FooocusPlus window gives instant access to Favorite presets. In the case of the LowVRAM mode, the Preset Bar displays presets that are appropriate for systems that have a graphics card with less that 6GB of video RAM (VRAM). In either case the Preset Bar allows one button access to presets without selecting the "Advanced" checkbox that reduces the size of the main canvas.

If you would prefer not to use the Preset Bar it can be removed using the Preset Bar checkbox located under the main canvas, or by setting the "enable_preset_bar" option to false in UserDir\config.txt.

![Preset Menu Bar](https://github.com/user-attachments/assets/b0d3f512-dbfb-42f4-adad-1a20b67c8215)

## Tech. Note: Presets are Text Files

All this preset information is stored in text files, as shown below.

![Preset Default - Upper](https://github.com/user-attachments/assets/82e59b87-e891-462d-86e0-991b5ccb23df)

![Preset Default - Lower](https://github.com/user-attachments/assets/f1742cab-2c8b-4fe8-9c3a-042c296a32f5)