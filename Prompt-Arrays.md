<img width="890" height="572" alt="Watercolour City and Forest" src="https://github.com/user-attachments/assets/20ab9975-8398-4cd8-81be-cf913bd15929" />

# Prompt Array Syntax

Prompt arrays combine several different [prompts](https://github.com/DavidDragonsage/FooocusPlus/wiki/Prompting) into one prompt statement. FooocusPlus will process each of these sub-prompts in order, automatically. Provided that the Image Quantity equals or exceeds the number of these separate prompts, unique images will be created for each one of them.

In the main prompt box, a prompt array is surrounded by double square brackets with each option or sub-prompt separated by a vertical bar:
`__ethnic__ woman walking [[in the city | in the forest]]`

The keywords that are outside of the arrays are used with each possible combination, and the use of the `__ethnic__` wildcard introduces some randomness into the results.

For convenient viewing of the example images, the [Image Grid](https://github.com/DavidDragonsage/FooocusPlus/wiki/Image-Grid) feature was enabled.

<img width="890" height="1483" alt="Two Prompt Arrays" src="https://github.com/user-attachments/assets/69d0d735-9ded-4adf-a177-5735f354ef65" />

## Multiple Prompt Arrays

A prompt can contain more than one prompt array, as shown in this example.

Each of the two arrays contains two options, so in combination there are four possible outcomes. Therefore the Image Quantity should be set to 4 (or a multiple of 4) to show all possible results:
`a __ethnic__ [[man | woman]] wearing a [[red | blue]] jacket`

The resulting prompts are:
`a Lezgin man wearing a red jacket`
`a Ogoni woman wearing a red jacket`
`a Chinese man wearing a blue jacket`
`a Algerian woman wearing a blue jacket`

<img width="890" height="445" alt="Comma vs Bar" src="https://github.com/user-attachments/assets/c83c872e-7337-4d20-9214-09b19830908f" />

## The Vertical Line Separator

Prompt Array: `write gold shiny text: [["comma, " | "bar ", vertical bar]]`

In original Fooocus, the comma was used as the separator between elements of the array. Unfortunately this was a frustrating decision because standard punctuation is an important part of prompt writing that affects how the words will be interpreted. Starting with FooocusPlus 1.0.9, the default separator changed to the vertical bar, the original standard used in Automatic1111.

This default can be changed using the config.txt option, "prompt_array_separator".

<img width="890" height="890" alt="Woodroffe Stylesheet Prompt Array" src="https://github.com/user-attachments/assets/05ef6976-d56e-4d7b-906d-9a8b3213f28f" />

## Prompt Arrays in Depth

When creating the sample images for [The FooocusPlus Stylesheet](https://daviddragonsage-fooocusplus.static.hf.space/index.html), a prompt array is used for each style, as follows: `[[Redhead girl on sea shores | bedroom with big window | a futuristic transparent concrete bunker | little cute kitten outdoors]]`

The example above is for the TC Patrick Woodroffe style, and at the bottom is TC Textural Oil Masterwork. 

Detailed longer prompts can be used in each element of the array. Please see the [Storyboard](https://github.com/DavidDragonsage/FooocusPlus/wiki/Character-Consistency-&-Storyboards) article for an example. And [this article](https://github.com/DavidDragonsage/FooocusPlus/wiki/Image-Grid) has more information on creating Image Grids.

<img width="890" height="890" alt="Textural Oil Stylesheet Prompt Array" src="https://github.com/user-attachments/assets/1342bb73-17d0-4ea1-92a3-57de08c75bbe" />
