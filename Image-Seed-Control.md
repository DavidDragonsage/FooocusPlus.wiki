<img width="890" height="498" alt="Image Seed Control Header" src="https://github.com/user-attachments/assets/0b3c1cb3-0df9-4176-b286-dcf0d5f7e93d" />

# Image Diversity & Seeds

FooocusPlus and other generative AI interfaces typically generate images using a reverse diffusion process. This process starts with an image composed of random noise that is intelligently refined into a coherent image. The initial noisy image is generated using a random noise generator and that noise generator must be _seeded_ with a numerical value.

Using the same prompt (including styles) and the same image processing parameters, a particular seed value will ultimately produce an identical image. Basic image diversity - the ability to produce a variety of images - is introduced by starting with a different seed value, even while the prompt and all the other processing parameters remain the same.

<img width="890" height="498" alt="Random Number Generator" src="https://github.com/user-attachments/assets/afa107dc-095e-455b-84d3-a87fb0a353ca" />

## Random Number Generation

To maximize diversity, it is important that the seed value is chosen in a truly random way. While personal computers typically use a pseudo-random number generator that does not achieve the highest possible degree of randomness, the randomness they supply is good enough for the generative process.

<img width="700" height="539" alt="Random Seed" src="https://github.com/user-attachments/assets/7101ceac-8ea7-4b5b-a5be-0b7086052185" />

## Random Seed Mode

By default, FooocusPlus starts with Random Seed selected, as shown above. In this mode a new random seed is chosen at the beginning of a generative batch. For each image created within the batch the seed is incremented by one. Adding one to the initial seed value should create a new and completely random image.

<img width="890" height="498" alt="Batch of Four Random Images" src="https://github.com/user-attachments/assets/8e068a1f-568f-4030-911c-48fc126efbe9" />

## A Standard Batch of Random Images

In this example, an [Image Grid](https://github.com/DavidDragonsage/FooocusPlus/wiki/Image-Grid) was created using four random images. The Image Log shows that the first image used a seed of 7509075761779731798. After each image generation the seed was incremented so that the last image had a seed of 7509075761779731801.

What if we wanted to change the prompt and see how this batch turned out?

<img width="700" height="645" alt="Specific Seed" src="https://github.com/user-attachments/assets/5557f009-fc76-4825-b2d3-e4323d1bde8c" />

## Specific Seed Mode

When the Random Seed checkbox is deselected, the Specific Seed box appears. The seed number shown is the first number used in the last batch of images. In this case the number is 7509075761779731798 as revealed above. This number could be changed by typing a new 19 digit number into the box but in this case we will leave it as is.

The first batch used this prompt:

`a __canadian__ man and a __canadian__ woman smile in a New Year's greeting on the street of a __canadian_city__`

A simple prompt using three wildcards and the Default preset.

<img width="890" height="498" alt="Same Subjects - Different City" src="https://github.com/user-attachments/assets/b3e2e341-1a1c-429a-93cc-b1fec9aa2d60" />

## Same Subjects, Different City

But using the same sequence of seeds, this example shows the results of changing the __canadian_city__ wildcard to the __nationality__ wildcard plus the word "city":

`a __canadian__ man and a __canadian__ woman smile in a New Year's greeting on the street of a __nationality__ city`

Our four sets of subjects have been transported elsewhere to celebrate New Year!

<img width="700" height="645" alt="Freeze Seed" src="https://github.com/user-attachments/assets/0ce50746-1f21-4ae2-a8f8-36874086dc8b" />

## Freeze Seed

Using a Specific Seed is the key to maintaining [Character Consistency](https://github.com/DavidDragonsage/FooocusPlus/wiki/Character-Consistency-&-Storyboards#character-consistency). With Freeze Seed enabled the Specific Seed will not increment for each new image in a batch. By using [wildcards](https://github.com/DavidDragonsage/FooocusPlus/wiki/Language-Interpretation-and-Wildcards#what-is-a-wildcard) or a [prompt array](https://github.com/DavidDragonsage/FooocusPlus/wiki/Prompt-Arrays), the same subject or subjects can be shown in different situations, with different clothing, or doing different things.

<img width="890" height="498" alt="Same Pair - Different Activities" src="https://github.com/user-attachments/assets/9ee898b2-5d38-4384-b6ae-6b39eb0809f7" />

## Same Pair, Different Activities

For this set we are using the description and seed for the initial pair with a prompt array containing four options:

`a Multi-Ethnic Canadian man and a English Canadian woman [[run through the forest | walk across the desert | embrace on a mountain top | dance on the beach]]`

In theory, a frozen seed should enable a batch of images to display the same subjects in different scenarios. However, we are using an SDXL model and the inconsistent results in the example demonstrate that character consistency typically requires the use of a more advanced model such as a one in the Flux1 Dev series, as illustrated in [Character Consistency & Storyboards](https://github.com/DavidDragonsage/FooocusPlus/wiki/Character-Consistency-&-Storyboards).

<img width="700" height="662" alt="Extra Variation" src="https://github.com/user-attachments/assets/d10aa45a-3f67-49b9-bf6e-bf7f53a57a7a" />

## Extra Variation

With the Extra Variation option, the seed for each image in a batch is not incremented by one. Instead a new nonconsecutive random number is chosen for each image. The big disadvantage to this is that it is impossible to automatically repeat the sequence if so desired. As to whether using a nonconsecutive number actually causes more randomness, that is a subject for debate. While I understand the arguments that this does not cause extra randomness - even though we are dealing with pseudo-random numbers rather than truly random ones - there are times when I have been pleased to use this option when I become impatient with seeing the same patterns repeat over and over again.

Like Frozen Seed, Extra Variation can be used in either the Random Seed or Specific Seed modes. In the final example, Extra Variation is used with the original prompt and the same specific seed. The first image is therefore identical to the original example, but the remaining three images are quite different.

<img width="890" height="498" alt="Batch of Four Extra Variations" src="https://github.com/user-attachments/assets/d8dec784-b3b4-4242-aa48-854071dfe872" />

