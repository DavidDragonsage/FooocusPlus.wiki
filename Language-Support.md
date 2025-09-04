
<img width="1699" height="1080" alt="Language Spanish" src="https://github.com/user-attachments/assets/be064600-4dfd-4144-8322-d9583a8a6d3f" />


FooocusPlus has two language systems to assist international users:

> 1. User Interface (UI) Support that depends on custom language files produced by volunteers
> 
> 2. Offline Prompt Translation services using the [Argos Translate](https://www.argosopentech.com/) software library, including its Language Packs

In the illustration above, we see both systems at work. Not only is the whole user interface in Spanish, but in addition the user has entered a Spanish language prompt and pressed the Generate ("Generar") button to create the image. Because most generative base models only operate in English, FooocusPlus auto-translates prompts entered in other languages prior to submitting them to the image creation system.

As an option, the user can press the Translate button to immediately convert the prompt to English. This is essential for the use of Wildcards, which currently must be inserted into English language text. In typical cases the auto-translate function and the Translate button will produce identical results.

Unlike the precise translation tables created by hand for the User Interface, the Prompt Translator is not as accurate. While often good enough for the translation of conversational text it is not as reliable with less common words and with poetic or archaic language. In the example shown, the first verse of [_La Noche Oscura Del Alma_](https://poemsintranslation.blogspot.com/2009/09/saint-john-of-cross-dark-night-of-soul.html) (The Dark Night of the Soul) by St. John of the Cross, the Translator had difficulty. This caused a degree of randomness to occur and the auto-translate prompt text did not match the text created with the Translate button.



Language selection depends on Language Batch Files and Language Pack Codes, as described in the FooocusPlus Wiki article [Language Packs for Prompt Translation](https://github.com/DavidDragonsage/FooocusPlus/wiki/Language-Packs-for-Prompt-Translation).


