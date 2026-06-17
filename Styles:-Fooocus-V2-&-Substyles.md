<img width="890" height="498" alt="No Styles" src="https://github.com/user-attachments/assets/e15a293f-c4a1-4d8c-9ccd-5740a21cc97d" />

# The Fooocus V2 GPT-2 Prompt Expansion

Like the other [Styles](https://github.com/DavidDragonsage/FooocusPlus/wiki/Styles), the Fooocus V2 style adds words to the prompt to help refine it. Each of these other styles are fairly short word lists and every word in the list is added to the prompt. So the standard styles add to the prompt in a very specific way.

In contrast, Fooocus V2 uses [GPT-2](https://en.wikipedia.org/wiki/GPT-2) artificial intelligence (AI) to expand on the prompt by adding hopefully appropriate words from a dictionary of at least 642 entries. And in addition, randomness is introduced using the same seed used by the generative model. When using Fooocus V2, the generative process is actually functioning with two AI sources, the base model itself and the GPT-2 prompt expander.

The images shown in this article all use the HyperFlux5 preset with the same seed, using the prompt "Doukhobor adult man", derived from the wildcards "__ethnic__ __grownup__". At the top of the page is the control image that does not use Fooocus V2 - or any other styles. 

<img width="700" height="955" alt="Fooocus V2 Substyle Selector" src="https://github.com/user-attachments/assets/4bd4563a-8b20-43e0-82a6-aafcbf4f3da1" />

# Selecting & Using Fooocus V2 Substyles

Fooocus V2 can use alternative word lists called substyles which make its prompt expansion more suitable for certain genres. Substyle selection is straightforward. If Fooocus V2 has been selected from the Styles tab, a Fooocus V2 Substyle dropdown menu overlays the bottom of the styles list to enable substyle selection. And a few presets are associated with specific substyles. For example, the FaeTastic and Magick presets default to using _Spellcasting Druid_. 

While Fooocus V2 can be effective in building a powerful image, it does have some drawbacks. While its purpose is to strengthen the main prompt there are times when it may take it in an undesirable direction. It can also reduce the effectiveness of other styles, although Fooocus V2 is always added to the prompt after any other styles so that its influence is somewhat reduced. 

<img width="890" height="498" alt="Default" src="https://github.com/user-attachments/assets/5f90bfbf-e18e-4247-a76a-3412c9ef8183" />

# The Fooocus V2 _Default_ Substyle

The original or _Default_ substyle was designed to be generic, and often that is exactly what an image needs.

_Default_ uses 642 words which represent 834 tokens. A token is a unique numeric code used in the GPT-2 master dictionary. For example, a word such as "towering" will cause the AI to search for all available variations on this word and supply them as tokens for processing. In the case of "towering" there are four variations in the master dictionary: "tower', "Tower", "towers" and "Towers". Including the actual word in the substyle that makes a total of five possible tokens. Most likely the listed word, "towering", will be chosen, but the other possibilities enrich the lexical resources available to the AI. This brings more diversity and flexibility to the prompt building process.

As found in the image log, this is the Fooocus V2 Expansion for the image above:

"Doukhobor adult man, dramatic light, gorgeous, amazing, delicate, elegant, highly detailed, complex, artistic, sharp focus, fine detail, professional, winning, singular, best, creative, cool, unique, awesome, epic, stunning, cute, perfect, colorful, illuminated, pretty, attractive, pure, smart, focused, positive, loving, excellent"

<img width="890" height="498" alt="Unlit" src="https://github.com/user-attachments/assets/1a359b9f-7981-4244-9859-141ba0e01472" />

# The Fooocus V2 _Unlit_ Substyle

The words in the _Default_ substyle that are associated lighting would be incompatible with [IC-Light](https://github.com/DavidDragonsage/FooocusPlus/wiki/IC%E2%80%90Light) feature. The _Unlit_ substyle was created to be compatible with IC-Light, and it is the only substyle that IC-Light can use.

_Unlit_ was created from _Default_ by removing all lighting references, as well as other words that are unlikely to have an influence on generation, such as "trustworthy" - how would generative AI depict "trustworthy"?

In their place a lot of more influential words were added, bringing the total to 700 words, representing 951 tokens. _Unlit_ provides a richer and potentially more interesting generic V2 substyle and, as shown in the image above, it does not actually exclude lighting objects.

"Doukhobor adult man, urban exotic city, gorgeous atmosphere, perfect, cinematic, dynamic, wide, sharp focus, highly detailed, fine detail, intricate, elegant, complex, epic color, ambient, dramatic sky, professional, composed, vivid, beautiful, emotional, shiny, marvelous, awesome, creative, pure, wonderful, fancy, breathtaking, symmetry, amazing"

<img width="890" height="498" alt="Lovecraftian Damnation" src="https://github.com/user-attachments/assets/833f24b4-db88-4a6a-9301-854910d4180d" />

# The Fooocus V2 _Lovecraftian Damnation_ Substyle

_Lovecraftian Damnation_ includes words from the vocabulary of author [H. P. Lovecraft](https://en.wikipedia.org/wiki/H._P._Lovecraft), and to a lesser extent [Edgar Allan Poe](https://en.wikipedia.org/wiki/Edgar_Allan_Poe) and [Ambrose Bierce](https://en.wikipedia.org/wiki/Ambrose_Bierce). This substyle sets the stage for Lovecraft inspired insanity and horror, with even Arkham, Cerberus and Cthulhu putting in an appearance. And on Poe's behalf, the raven may say a word or two!

Like all the custom substyles _Lovecraftian Damnation_ contains 700 words, in this case representing 984 tokens. This is the expansion associated with the Lovecraftian image above:

"Doukhobor adult man, Lovecraftian Damnation, cosmic horror, monster, eerie, evil, mist, magic, dark, gloomy, crystal, golden, detailed, very complex, extremely advanced fog, wizard, witch, cinematic light, incredible colors, painted, fine detail, polished, intricate, powerful, stone, artifact, glowing, strong, epic, forest"

<img width="890" height="498" alt="Sci-Fi" src="https://github.com/user-attachments/assets/0882a9ed-ba3c-4fe7-9e67-94cb1b7bfbb9" />

# The Fooocus V2 _Sci-Fi_ Substyle

With an emphasis on space science fiction and an optimistic future, [Star Trek](https://en.wikipedia.org/wiki/Star_Trek) is represented by words such as "borg", "Klingon", "shuttle", "Starfleet", "starship", "transporter" and "Vulcan" (and most of the real planets in the solar system). [Star Wars](https://en.wikipedia.org/wiki/Star_Wars) is represented by "blaster", "droid", "Jedi", "lightsaber", "master", "pods" and "Sith".

However _Sci-Fi_ avoids specific character references like Kirk or Skywalker. It is likely better to put character names in the prompt if you want them, rather than have them popup at random.

_Sci-Fi_ contains 984 tokens, and the image above was guided by this GPT-2 expansion:

"Doukhobor adult man, Sci-Fi, surreal, majestic, dramatic, intricate, elegant, sharp, digital engine, steam, epic composition, android, detailed, cinematic, dynamic, full moon, New fascinating city, star, planet, metal, shiny, colorful, light, dark, determined, creative, amazing, beautiful, attractive, delicate, cool, charming"

<img width="890" height="498" alt="Spellcasting Druid" src="https://github.com/user-attachments/assets/32fd7860-1222-435d-948b-a356f792723b" />

# The Fooocus V2 _Spellcasting Druid_ Substyle

In many ways the opposite of _Lovecraftian Damnation_, _Spellcasting Druid_ emphasizes the light side of natural magic, wild mystery and supernatural beauty - all words in the list. This is the richest of all the substyles, with its 700 words expressed in 1008 tokens. The image above represents this prompt expansion:

"Doukhobor adult man, Spellcasting Druid, Gold Ring, decorative magic crystal, field background, beautiful dynamic dramatic bright rainy atmosphere, cinematic lightning, storm, night, spring, realistic, golden, detailed, clay, focused, extremely, highly, majestic, artistic, nature, scenic, wool, rough, painted, pattern, light, legend, lore, wide open"

<img width="890" height="498" alt="Victorian Steampunk" src="https://github.com/user-attachments/assets/38cff4ed-905b-4424-99a9-7e43cae23b75" />

# The Fooocus V2 _Victorian Steampunk_ Substyle

While _Sci-Fi_ represents the imagined future of technology, _Victorian Steampunk_ depicts the technology of a reimagined past. But not only is this the age of innovation and discovery, but the dystopian London of Dickens with its poverty and disease is included. From its collection of 985 tokens, this is the _Victorian Steampunk_ prompt expansion for the image above.

"Doukhobor adult man, Victorian Steampunk, oil engineering intricate, metal, brass, leather, steam, gears, cart, glowing, dramatic, lens, detailed, excellent composition, cinematic dystopian vibrant colors, dynamic serious atmosphere, artistic, very inspirational, stunning, inspiring, creative, realistic, gorgeous, color, highly detail, incredible quality, inspired, rich vivid colorful"

And to round out this picture album, I could not omit a Lovecraftian image of a monster, this one with a different seed:

<img width="890" height="498" alt="Lovecraftian Bonus" src="https://github.com/user-attachments/assets/a55a2e02-ea68-4cdb-a37a-bca976d902d0" />
