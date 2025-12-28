<img width="700" height="674" alt="Freeze Specific Seed" src="https://github.com/user-attachments/assets/4305bafb-ac3b-47ba-bc82-876776d0e0e7" />

# Character Consistency

It is not uncommon for a generative AI user to want the same subject or character to appear in several images. FooocusPlus has several ways to maintain character consistency:

1) Freeze a Specific Seed, selected from the Seed Control accordion (under the Settings tab), as shown above.

2) Use the same prompt words to describe the subject. For convenience these words could be saved to a wildcard text file with a single entry. The file typically would be given the name of the subject.

3) Use Inpainting, with the same specific prompt words and seed, to maintain similar facial or other characteristics

4) Use ControlNet tools such as ImagePrompt or FaceSwap to maintain character consistency

In the case of storyboard creation, only the first two options - Freeze a Specific Seed and prompt consistency - are practical because the image grid must be created from a single batch of images.

<img width="890" height="750" alt="Image log for Chadian warrior" src="https://github.com/user-attachments/assets/4bab62c6-828b-48c9-92ec-c0e08b061049" />

## Regenerate Image from Log

While tuning the Rossetti Science Fiction style, I came across a subject that I thought would be interesting as a character in a story, the one shown above. To continue the story from the scene we will need to regenerate this image, as well as create three new ones.

Note that this image was saved using Automatic1111 metadata so we cannot regenerate it from the image. Fortunately we still have an intact log and can [Copy to Clipboard](https://github.com/DavidDragonsage/FooocusPlus/wiki/Image-Regeneration#copy-metadata-from-log-to-clipboard) and [Load Parameters](https://github.com/DavidDragonsage/FooocusPlus/wiki/Image-Regeneration#copy-metadata-from-log-to-clipboard).

*** Under Construction
