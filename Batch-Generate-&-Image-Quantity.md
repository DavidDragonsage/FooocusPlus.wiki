<img width="890" height="592" alt="Image Quantity   Batch Generate" src="https://github.com/user-attachments/assets/53fcbfbe-b6e9-4ecb-b70d-1023ec54a752" />

# Images are Generated in Batches

When a user clicks on the Generate button in FooocusPlus and similar programs, a batch of new images is created. In FooocusPlus, the size of the batch is specified using the Image Quantity slider.

The slider can vary the quantity from 1 and 50 images, with a default value of 4 images. The maximum and the default values can be changed in UserDir/config.txt using the "default_max_image_quantity" and "default_image_quantity" settings, respectively.

If a batch of 50 images is not enough - perhaps the computer is intended to continue to generate through the night for example - a _right-click_ on the Generate button will bring up the "Generate Forever" option, which will do that just that (within reason):

<img width="651" height="227" alt="Generate Forever" src="https://github.com/user-attachments/assets/0d0922a6-80a6-4888-a658-d9c82b08aff6" />

## The Batch Control as an Image Quantity Multiplier

As a more controlled alternative, the Batch Control accordion contains the Batch Generate button which will automatically restart the generative process. If the Batch Count is set to 1, then pressing Batch Generate will create one batch of images - just like pressing the Generate button itself. However, if Batch Count is set to 10 for example, then 10 batches will be created automatically. If the Image Quantity is set to 50 and the Batch Count is set to its default maximum of 25 batches then its multiplier value will result in the creation of 1250 images.

The maximum value of the Batch Count is relative to the config.txt "default_max_image_quantity": the Batch Count maximum value is always half the Image Quantity maximum.

<img width="533" height="833" alt="Batch Control Accordion" src="https://github.com/user-attachments/assets/b875d50c-4cd8-4205-bed4-644e915cf91b" />

## Was That Generate or Batch Generate?

Through force of habit, I have found that it is very easy to press Generate when I really want Batch Generate. However, there is an Info message that appears in the top right corner of the FooocusPlus window, "Starting batch generate", as seen below. If I do not see that message I know that I did not press the correct button, so it is time to press Stop. 🙂

<img width="700" height="675" alt="Batch Generate Message" src="https://github.com/user-attachments/assets/d4a545aa-89ec-4c88-b1cd-3430599bc5fd" />

## Using Batch Control with Image Grid

Perhaps more importantly, the ability to create several batches at once can be used to create image sets of a certain size automatically - and the size of each set is always determined by the Image Quantity.

For example, if "Generate an Image Grid for Each Batch" is enabled - the control located directly below the Batch Count slider - the set of images within the batch will be automatically grouped together to form one image that contains them all. Please see the [Image Grid](https://github.com/DavidDragonsage/FooocusPlus/wiki/Image-Grid) article for more details. In the example below, the Image Quantity was set to 2 (a grid size of 2) and the Batch Count was set to 2. This allowed two grids to be created automatically using the same prompt:

<img width="890" height="593" alt="Image Grid 1" src="https://github.com/user-attachments/assets/c6999d42-d9c8-461e-bf7c-4e565f6c40ba" />

<img width="890" height="593" alt="Image Grid 2" src="https://github.com/user-attachments/assets/a7cebe81-70c0-4160-9ef1-c12504e3cb01" />

## Image Batch Control with Prompt Arrays

[Prompt Arrays](https://github.com/DavidDragonsage/FooocusPlus/wiki/Prompt-Arrays) allow alternative keywords or phrases to be inserted into a prompt string. Each option will be processed in order within a batch of images. A prompt array is created by surrounding two or more alternatives within pairs of opening and closing square brackets. By default, each alternative is separated by a vertical bar, as follows:
`
__ethnic__ [[man | woman]]
`

In this case the prompt array is preceded by the ethnic wildcard (included in FooocusPlus). An image of a man then an image of a woman will be created, each with a random ethnicity. The examples below combine the prompt array concept with image grids, but this is by no means necessary. The Image Quantity was again set to 2 with a Batch Count of 2:

<img width="890" height="996" alt="Prompt Array 1" src="https://github.com/user-attachments/assets/2beecff7-3dd5-4996-8b37-18e248577244" />

<img width="890" height="996" alt="Prompt Array 2" src="https://github.com/user-attachments/assets/ec109a0c-9416-4794-a437-1e1da938f71d" />
