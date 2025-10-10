<img width="890" height="498" alt="2025-10-09_12-26-49_9179 - 890" src="https://github.com/user-attachments/assets/a4be1547-66c2-4ec7-941f-b6190fd06a49" />

# "Generate Image Grid for Each Batch"

While original Fooocus did have the option to produce an image grid, unfortunately the grid was only available as a preview and it could not be saved. Reflecting the fact that the grids were not intended to be saved, the layouts often looked awkward if they diverged from a 4x4 layout, which represents a batch count of four images. For example, if there was an odd number of images the grid would contain a half-row.

FooocusPlus not only saves the grid but the layouts are improved, adjusting for both image count and aspect ratio. To activate image grids, select "Generate Image Grid for Each Batch" from the Image Control accordion, located under the Advanced tab as shown below. If image grid creation is a feature you always use, "default_generate_image_grid" can be set to "true" in config.txt - but you may need to add this option to config.txt if it is not already there.

<img width="464" height="576" alt="Image Grid Checkbox" src="https://github.com/user-attachments/assets/e0f424ec-c54e-43cb-a233-99aa9c4197e9" />

## Image Grids are Saved with the Generated Images

Image grids are saved with the generated images in the Outputs directory within the current day's subdirectory, for example "2025-10-19". An image grid can be viewed within the FooocusPlus Generated Images Catalog but it does not form part of the log because it is not actually a generated image. Both the area in pixels and the filesize of image grids can become quite large because the original images are simply "stuck together" to created one large picture.

The remainder of this article demonstrates different grid layouts. 

<img width="890" height="593" alt="2025-10-09_13-57-22_9896 -890" src="https://github.com/user-attachments/assets/d6c81e84-b328-475c-b1af-7dbc9f83c831" />

## Image Grid for Two Portrait Style Images

In the image shown above, the grid is made of two portrait images placed side by side. Both images with a portrait style aspect ratio - in which the height is greater than the width - and square images are grouped this way when there are only two of them.

<img width="890" height="996" alt="2025-10-09_13-54-14_3637 890" src="https://github.com/user-attachments/assets/dc2c6973-5092-496f-ab9d-2a58f37e1298" />

## Image Grid for Two Landscape Style Images

For two images with a landscape style aspect ratio - in which the width is greater than the height - they are stacked in one column containing two rows, as shown above.