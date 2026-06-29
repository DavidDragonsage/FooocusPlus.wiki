<img width="700" height="599" alt="Seamless Tiling Checkbox" src="https://github.com/user-attachments/assets/af969301-1d45-4528-a343-4ecd830e06be" />

# Why & How to Enable Seamless Tiling

Seamless tiling uses a native feature of SDXL technology to generate images that will perfectly align with each other to create large repeating patterns. The ideal subjects are textures and patterns that you wish to expand into a large cohesive result. Seamless tiling is typically not intended for use with conventional subjects such as portraits because it will created images of broken up bodies such a subject with the head at the bottom and the body above that.

To enable any SDXL base model to create a seamless pattern, select the Advanced tab and open the Image Control accordion. Check "Use Seamless Tiling", located just under the Recover Images section - as shown in the header image.

<img width="700" height="617" alt="Freeze Seed" src="https://github.com/user-attachments/assets/1825f725-f317-48b0-9b32-0bb2b7bf35d7" />

## Create Identical Seamless Tiles

Typically seamless tiles will be assembled into groups of adjoining images to create one large image. FooocusPlus supports this technique using the [Image Grid](https://github.com/DavidDragonsage/FooocusPlus/wiki/Image-Grid) feature.

In this example we will create a grid of four identical seamless tiles. First open the Image Seed Control accordion located within the Settings tab. Check the ["Freeze Seed"](https://github.com/DavidDragonsage/FooocusPlus/wiki/Image-Seed-Control#freeze-seed) control, as shown above. This prevents the seed from incrementing and creating different images.

Enter an appropriate patterning prompt. In this case we used "Intricate medieval gothic stone wall carving, repeating gargoyle and ivy leaf relief patterns, weathered grey granite, seamless historical texture" with the Fooocus V2 "Lovecraftian Damnation" substyle and the Default preset.

<img width="700" height="912" alt="Generate an Image Grid" src="https://github.com/user-attachments/assets/5c69cbdc-d5b8-45f2-8030-8dfedb854079" />

## Create an Image Grid

To create a grid four images in size, set the "Image Quantity" value to 4, then open the Batch Control accordion and click [Generate an Image Grid for Each Batch.](https://github.com/DavidDragonsage/FooocusPlus/wiki/Image-Grid#generate-an-image-grid-for-each-batch) Then click Batch Generate or the usual Generate button.

The grid can use any available aspect ratio but in this case we chose to make it square, with each tile 1024x1024 pixels in size.

<img width="890" height="890" alt="1024x1024 Seamless Tile" src="https://github.com/user-attachments/assets/a8b105ff-a2e9-4091-bb87-a11ad88c128c" />

## A Seamless Tiled Example

The image above shows one of the four identical tiles. And the final image displays the Image Grid result, originally 2048x2048 pixels large.

<img width="890" height="890" alt="2048x2048 Image Grid" src="https://github.com/user-attachments/assets/a1ce9856-0c93-43de-a3fb-f42db5532ab6" />



