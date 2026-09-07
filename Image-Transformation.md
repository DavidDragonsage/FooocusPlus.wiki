<img width="890" height="528" alt="Image Metadata Transform Image" src="https://github.com/user-attachments/assets/8623fea1-dcc9-4534-a440-abad7e2712a8" />

# Regeneration versus Transformation

[Image Regeneration](https://github.com/DavidDragonsage/FooocusPlus/wiki/Image-Regeneration) creates an exact duplicate of the original image using the original preset, original model and all the other original parameters. It is ideal for making minor artistic changes to a source image.

Transformation uses only the prompt, negative prompt, styles, substyle, resolution and seed metadata from the original image to create a new image using the current preset. The new image is therefore a reimagining of the original and typically it will look completely different.

Transformation is ideal for exploring and testing new presets and models (something I do a lot) and for playing with creative interpretations of any available AI subject.

### The Transform Image Button

As shown in the screenshot above, even when working in SDXL mode you can have the option to retrieve Comfy based images (in this case one created with Z-Image Turbo) and recreate them using an SDXL type model. The screenshot might be a little confusing. The Transform Image button - located under the Image Metadata tab - is used to revisualize a Z-Image Turbo creation using the Default preset. But the main canvas shows that the image has already been transformed. This is in a sense a composite image.

<img width="890" height="865" alt="Toolbox Transform Image" src="https://github.com/user-attachments/assets/6c405d6b-1807-4e42-b065-8bd9dab488d5" />

## Toolbox Transform Image

Images in the History Gallery can also be used as a source for transformation, as shown above. As shown in the Image Log Metadata listing, the original was created in Z-Image Base.

<img width="890" height="459" alt="Transformed Log Metadata from Catalog" src="https://github.com/user-attachments/assets/23d4859a-fff8-43d2-990c-09000c065a6a" />

This screenshot shows that the selected fields from the Log Metadata have been loaded.

<img width="890" height="766" alt="Transformed Herzegovinian cat" src="https://github.com/user-attachments/assets/3952248c-cfce-4681-ac20-871a593bcc56" />

And now the transformed image has been created.

<img width="890" height="702" alt="Copy HTML Log to Clipboard" src="https://github.com/user-attachments/assets/46db7abc-8e72-44a4-8cbc-6a5fe6534d18" />

## Transform HTML Log Image

And in the third method of transformation, the HTML log for an historical image can be loaded by pressing the Copy to Clipboard button, as shown.

<img width="890" height="324" alt="Transform Parameters" src="https://github.com/user-attachments/assets/29216626-acf9-47c8-8861-fc7530e90b3e" />

Paste the log metadata into the main prompt and press Transform Parameters. The result is a transformation from the original Z-Image Turbo image (a prototype setup in this case) to a new expression using the Magick preset, as shown below.

<img width="890" height="719" alt="Transformed Liberian Adult Man" src="https://github.com/user-attachments/assets/5d1ac5b6-8917-46f8-9252-0018b0e02745" />

