<img width="890" height="498" alt="Original Image" src="https://github.com/user-attachments/assets/ce03654f-eca0-4ecb-929f-4f16551bee97" />

# Image Regeneration

There are times when you want to recreate a favourite image and perhaps use a different setting, have the subject do something else or interact with another character. There are several ways to do this, including Inpainting and Image Prompt, but sometimes the best way is to ensure you can regenerate the image using the original parameters, then alter the prompt to make changes.

## Three Regenerative Methods

FooocusPlus offers three methods to do so:

1. The "Image Metadata" tab at the bottom of the Settings pane

2. The "Load Log Info" button accessed through the Generated Images Catalog

3. The "Copy to Clipboard" button from the Image Log

<img width="700" height="647" alt="Cannot Apply Metadata" src="https://github.com/user-attachments/assets/5effc7e2-0f6f-406f-8b37-f988f3c823b7" />

## Apply Metadata is Not Available

To regenerate the example at the top of this article, we will try the first method: load the image into the Image Metadata window at the bottom of the Settings pane. But from the image above we see that the "Apply Metadata" button cannot be activated, so this is a deadend.

<img width="700" height="402" alt="A1111 Metadata" src="https://github.com/user-attachments/assets/3d43b7f5-a0e1-4dcf-b311-d3757b2a34cb" />

## Preview Metadata to Check Fooocus Compatibility

By opening the "Preview Metadata" accordion and scrolling to the bottom, we see that the image was saved with A1111 metadata. This metadata cannot be used for regeneration with FooocusPlus.

<img width="890" height="991" alt="Copy from Log" src="https://github.com/user-attachments/assets/2b8e15a2-7d80-439e-a80e-c8625c3de8fa" />

## Copy Metadata from Log to Clipboard

Fortunately the log is intact. Press "Copy to Clipboard" to retrieve the parameters.

<img width="890" height="305" alt="Load Parameters" src="https://github.com/user-attachments/assets/1f878934-31e9-4bac-be50-cdd649cc87ed" />

## Paste into the Prompt & Load Parameters

If using Windows, use Control-V to paste the metadata into the main prompt. Then press "Load Parameters".

<img width="700" height="977" alt="Fooocus Metadata Scheme" src="https://github.com/user-attachments/assets/b179203b-e389-478e-8c81-e9eb81f8097e" />

## Save Images with Fooocus Metadata 

For the purpose of this exercise, we will ensure that this time the image is created with Fooocus metadata. Select the Advanced tab then open the Image Control accordion. Enable the Save Metadata to Images checkbox and select the Fooocus Metadata Scheme, as shown above.

<img width="890" height="852" alt="Regenerate Image" src="https://github.com/user-attachments/assets/5ef03c0b-733e-4e18-af62-174e1f8f7917" />

## Regenerate from Log Metadata

The image can be successfully regenerated as shown above.

<img width="700" height="639" alt="Apply Metadata" src="https://github.com/user-attachments/assets/35f47446-1d1e-40fd-b90a-a8dc1a150881" />

## Apply Metadata from a Fooocus Image 

The newly regenerated image contains Fooocus metadata, so it could be loaded as shown. This is not necessary at this point, but typically the "Apply Metadata" method saves a couple of steps.

<img width="890" height="656" alt="Regenerate from Catalog" src="https://github.com/user-attachments/assets/3113144c-c4aa-4eba-b51e-3df7e0db026c" />

## Regenerate from Catalogue

Or find the image in the catalogue, load the log metadata from there and press Generate.

## Obsolete FooocusPlus Versions Prevent Regeneration

But there are cases where regeneration is not possible, as with the log image shown below. Although the metadata loads perfectly, the same image cannot be recreated. The image was created with FooocusPlus 1.0.6 and in order to support new graphics card technologies the Python libraries involved in generation have been changed. "Describe Image" could be of some use in recreating a similar image but it would not be an exact copy.

<img width="890" height="745" alt="Not Recoverable" src="https://github.com/user-attachments/assets/4b417f6e-00ba-4608-977e-b3eb30f9b268" />

