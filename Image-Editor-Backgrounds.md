<img width="890" height="498" alt="Input Image" src="https://github.com/user-attachments/assets/f234b19e-b7d2-4e6b-a033-0850422cbdf3" />

# Background Replacement with the Image Editor

As detailed in the [Inpainting Backgrounds](https://github.com/DavidDragonsage/FooocusPlus/wiki/Inpainting-Backgrounds) Wiki article, Inpaint can be used to give the subject a new setting. But there are also advantages to using the Image Editor for background replacement. For example, any image - including non-AI images - can be used for the background, and also, the subject can be easily placed in a different position within that background.

For this example, we are going to start with the same Miao image used in the Inpainting Backgrounds article, shown above.

<img width="890" height="696" alt="Load the Image Editor" src="https://github.com/user-attachments/assets/02e7b6b9-28f6-4b58-b896-5cfefc103119" />

## Load the Subject Image as the Source

To start the Image Editor, select the Features checkbox below the main canvas then open the Edit tab. Load the input window on the left with the source image. It will be automatically copied to the Output window. Next, open the Transparency & Composition accordion by clicking on it, as shown above.

<img width="890" height="667" alt="Image Editor Remove Background" src="https://github.com/user-attachments/assets/f1c37a00-4692-4660-8efe-81bdf39c8d9d" />

## Remove Background with the Image Editor

The image above depicts the Transparency & Composition section. There are three tools associated with background removal: Remove Background, Background Masking Model and Use Alpha Matting.

Select the Remove Background checkbox to do the removal. If the result is not quite right, deselect Remove Background and try a different Background Masking Model. The default model is isnet-general-use but for this example I decided that I wanted the wall removed along with the rest of the background. The birefnet-general model, along with the Use Alpha Matting option, successfully removed the wall.

<img width="890" height="716" alt="Image Editor Apply Transparency" src="https://github.com/user-attachments/assets/f18416bc-d131-4157-8d69-95fd28b4f270" />

## Apply Transparency

Once you are happy with the result, click Apply Transparency before continuing.

<img width="890" height="723" alt="Load the Base Image" src="https://github.com/user-attachments/assets/679366e0-ea2a-47c8-9467-cd34779d47de" />

## Load the Base Image

Open the "Overlay the Output Image onto a Base" sub-accordion and click in the "Load Base Image" window on the left to load the background image you will be using. In this case I used a generated image created with the prompt "tropical forest background".

Once the base image is loaded, the "Composite Image Output" window will display the background with the image we have been working on overlaid onto it.

<img width="1199" height="964" alt="Overlay Contained" src="https://github.com/user-attachments/assets/66c23e55-d911-4826-b3a6-1c75b6fc6f4e" />

## Deselect "Contain Overlay" if Necessary

If you wish to reposition the overlay the Horizontal Position and Vertical Position sliders can be used to do so. However, in this case the base image and the overlay are the same size. Deselect the Contain Overlay checkbox to allow the overlay to be moved.

<img width="890" height="614" alt="Reposition Overlay" src="https://github.com/user-attachments/assets/67f48400-b6e0-4a9c-8080-1713509d3e8d" />

## Reposition the Overlay (Optional)

I used the Horizontal Position slider to move the subject towards the right.

<img width="890" height="634" alt="Save Image" src="https://github.com/user-attachments/assets/483d9720-e283-4654-ae18-fe60b5b13d57" />

## Save Composite Image

And lastly, Save Composite Image will place the result in today's Outputs folder. The Generate button is not used in this case because this is not a generative AI process.

The resulting image is displayed below.

<img width="890" height="498" alt="Image Editor Output Image" src="https://github.com/user-attachments/assets/bee96280-1c82-425b-9a27-afe20bf6d46c" />
