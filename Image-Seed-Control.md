<img width="890" height="498" alt="Image Seed Control Header" src="https://github.com/user-attachments/assets/0b3c1cb3-0df9-4176-b286-dcf0d5f7e93d" />

# Image Diversity

FooocusPlus and other generative AI interfaces typically generate images using a reverse diffusion process. This process starts with an image composed of random noise that is intelligently refined into a coherent image. The initial noisy image is generated using a random noise generator and that noise generator must be _seeded_ with a numerical value.

Using the same prompt (including styles) and the same image processing parameters, a particular seed value will ultimately produce an identical image. Basic image diversity - the ability to produce a variety of images - is introduced by starting with a different seed value, even while the prompt and all the other processing parameters remain the same.

To maximize diversity, it is important that the seed value is chosen in a truly random way. While personal computers typically use pseudo-random number generators that do not actually achieve perfect randomness, they are random enough for the generative process.

<img width="1344" height="752" alt="Random Number Generator" src="https://github.com/user-attachments/assets/416e23d2-91f8-486f-b423-42cbc5886d94" />



🚧👷
*** UNDER CONSTRUCTION ***
