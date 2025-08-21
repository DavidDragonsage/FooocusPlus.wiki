# How to Generate a New Image from a Photograph

This is a demonstration of a way that FooocusPlus can turn a photograph into an image with a different style. To achieve this, we use the _Image Prompt_ input option with the _PyraCanny_ Controlnet. These the settings were used for this example:

* Image Prompt: PyraCanny (default settings)
* Preset: AnimaPencil (default settings)
* Prompt: man, dog
* Styles: Fooocus V2, Fooocus Semi Realistic, Fooocus Masterpiece (defaults), SAI Digital Art, Artstyle Abstract
* Steps: Quality (60 steps)


<img src="https://github.com/user-attachments/assets/77bc4088-e69e-4677-9877-7c033f291607" width="28%"> <img src="https://github.com/user-attachments/assets/a8afc218-f429-4861-8fe0-97ba2b2ed9c2" width="34.5%"> <img src="https://github.com/user-attachments/assets/c01d6016-221a-46aa-a0bf-73e7da1d1e33" width="34.5%">

## Notes:

- Increasing the _Stop At_ PyraCanny setting would preserve more of the original image structure. By default, PyraCanny stops influencing the structure of the generated image at 0.5, half way through generation.
- PyraCanny converts the source image to a simple line drawing. Preserving colors would require adding to the text prompts, e.g. "dog" -> "cute black and white dog"
- AnimaPencil is an anime-style checkpoint and exerts a strong influence over the generated style. Selecting other checkpoints and adding style LoRAs would result in differences in the generated images.