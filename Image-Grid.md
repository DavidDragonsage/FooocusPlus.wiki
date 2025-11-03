<img width="890" height="498" alt="2025-10-09_12-26-49_9179 - 890" src="https://github.com/user-attachments/assets/a4be1547-66c2-4ec7-941f-b6190fd06a49" />

# Generate an Image Grid for Each Batch

While original Fooocus did have the option to produce an image grid, unfortunately the grid was only available as a preview and it could not be saved. Reflecting the fact that the grids were not intended to be saved, the layouts often looked awkward if they diverged from a 4x4 layout, which represents a batch count of four images. For example, if there was an odd number of images the grid would contain a half-row.

FooocusPlus not only saves the grid but the layouts are improved, adjusting for both image count and aspect ratio. To activate image grids, select "Generate an Image Grid for Each Batch" from the Batch Control accordion, located under the Settings tab as shown below. If image grid creation is a feature you always use, "default_generate_image_grid" can be set to "true" in config.txt - but you may need to add this option to config.txt if it is not already there.

<img width="700" height="803" alt="Image Grid Checkbox" src="https://github.com/user-attachments/assets/4f412558-3479-423b-9feb-e84fc61c4c27" />

## Image Grids are Saved with the Generated Images

Image grids are saved with the generated images in the Outputs directory within the current day's subdirectory, for example "2025-10-19". An image grid can be viewed within the FooocusPlus Generated Images Catalog but it does not form part of the log because it is not actually a generated image. Both the area in pixels and the filesize of image grids can become quite large because the original images are simply "stuck together" to created one large picture. An image grid containing 16 square 1024x1024 pixel images will be 4096x4096 pixels and be about 23MB in size.

Original Fooocus had this warning about Image Grids:  
`(Experimental) This may cause performance problems on some computers and certain internet conditions.`

This warning would be equally valid for FooocusPlus, although I have not encountered any significant problems with an NVidia 12GB VRAM card and system RAM of 48GB. Considering this, the Image Grid size is intentionally limited to a maximum of 16 cells, any quantity in excess of that is omitted from the grid. On my system there is a significant delay while saving a grid with an Image Grid size of 16 but there has never been a failure.

## Image Grid Optimization

This table shows the grid configurations for each Image Quantity (batch size) from 2 to 16. Quantities of 11 and 13 are truncated to 10 and 12 respectively.

 | | Image Quantity | | Landscape          | | Portrait & Square  | |
 |-|:--------------:|-|--------------------|-|--------------------|-|
 | |       2        | | 1 Columns, 2 Rows  | | 3 Columns, 1 Row   | |
 | |       3        | | 1 Columns, 3 Rows  | | 3 Columns, 1 Row   | |
 | |       4        | | 2 Columns, 2 Rows  | | 2 Columns, 2 Rows  | |
 | |       5        | | 1 Column,  5 Rows  | | 5 Columns, 1 Row   | |
 | |       6        | | 2 Columns, 3 Rows  | | 3 Columns, 2 Rows  | |
 | |       7        | | 1 Columns, 7 Rows  | | 7 Columns, 1 Rows  | |
 | |       8        | | 2 Columns, 4 Rows  | | 4 Columns, 2 Rows  | |
 | |       9        | | 3 Columns, 3 Rows  | | 3 Columns, 3 Rows  | |
 | |      10        | | 2 Columns, 5 Rows  | | 5 Columns, 2 Rows  | |
 | |      12        | | 3 Columns, 4 Rows  | | 4 Columns, 3 Rows  | |
 | |      14        | | 2 Columns, 7 Rows  | | 7 Columns, 2 Rows  | |
 | |      15        | | 3 Columns, 5 Rows  | | 5 Columns, 3 Rows  | |
 | |      16        | | 4 Columns, 4 Rows  | | 4 Columns, 4 Rows  | |

The remainder of this article demonstrates several of the smaller grid layouts.

## Image Grid for Two Portrait Style Images

In the image shown below, the grid is made of two portrait images placed side by side. Both images with a portrait style aspect ratio - in which the height is greater than the width - and square images are grouped this way when there are only two of them.

<img width="890" height="593" alt="2025-10-09_13-57-22_9896 -890" src="https://github.com/user-attachments/assets/d6c81e84-b328-475c-b1af-7dbc9f83c831" />

## Image Grid for Two Landscape Style Images

For two images with a landscape style aspect ratio - in which the width is greater than the height - they are stacked in one column containing two rows, as shown below:

<img width="890" height="996" alt="2025-10-09_13-54-14_3637 890" src="https://github.com/user-attachments/assets/dc2c6973-5092-496f-ab9d-2a58f37e1298" />

## Image Grid for Three Portrait Style Images

For image grids with two, three, five or seven images in which the height is greater than or equal to the width, all images are placed side-by-side in one row:

<img width="890" height="396" alt="2025-10-09_16-38-37_6937" src="https://github.com/user-attachments/assets/b5a160e2-7dac-4fec-92e1-e5889baff4c5" />

## Image Grid for Three Landscape Style Images

And for image grids with two, three, five or seven images in which the width is greater than the height, all images are stacked in one column:

<img width="890" height="1494" alt="2025-10-09_13-55-44_8328" src="https://github.com/user-attachments/assets/0d27395b-8b94-4251-bb7e-8ef5136a6ff9" />

## Image Grid with Four Images

Images grids containing four, nine or sixteen images are arranged in squares in which the number of columns and rows are equal:

<img width="890" height="1483" alt="2025-10-09_11-25-23_1985" src="https://github.com/user-attachments/assets/e6b2345f-a492-4046-87f4-1e92e435878b" />

## Image Grid with Six Portrait Images

This last example shows a grid of six portrait style images which are arranged in a grid that is three columns wide and two rows high:

<img width="890" height="791" alt="2025-10-10_00-51-46_3041" src="https://github.com/user-attachments/assets/0c2a7616-10c1-40f4-97dc-cbfe696b1047" />

