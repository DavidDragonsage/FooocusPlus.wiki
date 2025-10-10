
<img width="1075" height="602" alt="2025-10-09_12-26-49_9179 - 40 percent" src="https://github.com/user-attachments/assets/cd36ffdd-afad-4859-b8ea-737c743c4871" />

# Generate Image Grid for Each Batch

While original Fooocus did have the option to produce an image grid, unfortunately the grid was only available as a preview and it could not be saved. Reflecting the fact that the grids were not intended to be saved, the layouts often looked awkward if they diverged from a 4x4 layout, which represents a batch count of four images. For example, if there was an odd number of images the grid would contain a half-row.

FooocusPlus not only saves the grid but the layouts are improved, adjusting for both image count and aspect ratio. To activate image grids, select "Generate Image Grid for Each Batch" from the Image Control accordion, located under the Advanced tab as shown below. If image grid creation is a feature you always use, "default_generate_image_grid" can be set to "true" in config.txt - but you may need to add this option to config.txt if it is not already there.

<img width="464" height="576" alt="Image Grid Checkbox" src="https://github.com/user-attachments/assets/e0f424ec-c54e-43cb-a233-99aa9c4197e9" />

## Image Grids are Saved with the Generated Images

Image grids are saved with the generated images in the Outputs directory within the current day's subdirectory, for example "2025-10-19". An image grid can be viewed within the FooocusPlus Generated Images Catalog but it does not form part of the log because it is not actually a generated image. Both the area in pixels and the filesize of image grids can become quite large because the original images are simply "stuck together" to created one large picture.

The remainder of this article demonstrates different grid layouts. 

<img width="1728" height="1152" alt="2025-10-09_13-57-22_9896" src="https://github.com/user-attachments/assets/d9fc8faf-7c03-4a4b-aed3-1b5086626e85" />

## Two Portrait Style Images

This grid made of two portrait images placed side by side. Both portrait aspect ratio and square images are grouped this way when there is only two of them.

<img width="1728" height="1152" alt="2025-10-09_13-57-22_9896" src="https://github.com/user-attachments/assets/d6f36f0a-1840-4022-8eb5-ae2de9393eb1" />
