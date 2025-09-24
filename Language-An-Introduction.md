<img width="935" height="849" alt="Language Spanish UI" src="https://github.com/user-attachments/assets/2647e38e-0f18-469f-8cd7-8d2d567f92a2" />

# Translation & Localization Support

FooocusPlus has two language systems to assist international users:

> 1. User Interface (UI) Support that depends on custom language files created by volunteers. Internally, FooocusPlus calls this system "Localization".
> 
> 2. Offline Prompt Translation services using the [Argos Translate](https://www.argosopentech.com/) software library, including its Language Packs

In the illustration above, we see both systems at work. Not only is the whole user interface in Spanish, but in addition the user has entered a Spanish language prompt and pressed the Generate ("Generar") button to create the image. Because most generative base models only operate in English, FooocusPlus auto-translates prompts entered in the supported language prior to submitting them to the image creation system.

As an option, the user can press the Translate button to immediately convert the prompt to English. This is essential for the use of Wildcards, which are in English and must be inserted into English language text. Typically, the auto-translate function and the Translate button will produce identical results, as they did in this case. This example uses unofficial words for the chorus to the Spanish National Anthem.

Note that on some computers it is necessary to press the Translate button twice to activate it.

## IMPORTANT: Enter English with an Initial Space!

When the Translation service is activated and you type English text into any of the prompt boxes (including the Negative Prompt and Inpainting prompts), always put an initial space at the front of the text. This will prevent the program trying from to auto-translate English _into English_. The Translate button adds this initial space automatically. And if you use the Translate button with English text marked in this way, it will do a reverse translation - translating English into the selected language.

Unlike most other language services, Argos Translate does not operate online. This enhances privacy and security and is suitable for locations with intermittent or restricted Internet access. The only time that Argos Translate needs to go online is to install or update the selected Language Packs.

The image below shows the automatic activation of the Spanish Language Pack:

<img width="835" height="457" alt="Language Activate Spanish Pack" src="https://github.com/user-attachments/assets/480677c6-802f-4a35-8fd9-595b0d36e930" />

## Translator & Interpreter

The Prompt Translator has three other functions besides translating the prompt to and from the supported language and English. The Interpret function not only converts most of the messages in the console window into the supported languages, but the Wildcards and the status updates shown in the User Interface are also "Interpreted" into the chosen language. In the attachment below, the status update "Paso de muestereo 14/30, imagen 1/1" is Spanish for "Sampling step 14/30, image 1/1".

<img width="921" height="245" alt="Language Spanish Status Messages" src="https://github.com/user-attachments/assets/9a82c996-9b10-4e45-bf9d-8594d7bd239b" />

## Prompt Translator Enable

By default the Prompt Translator is active if a supported language has been selected. If you would prefer to always prompt in English use the Prompt Translator control (located under the Extras tab as shown below) and deselect it.

To change this option on a more permanent basis, set the "default_prompt_translator_enable" option in config.txt to "false". If this new option cannot be found, the easiest way to initiate it is to make a copy of UserDir/config.txt (to preserve your current edits, if any) and then delete config.txt. It will be rebuilt automatically the next time you start FooocusPlus.

<img width="470" height="761" alt="Language Enable Prompt Translator" src="https://github.com/user-attachments/assets/a7f34618-0031-43c9-94b9-1e60a7593da2" />

## Language Selection

Language selection depends on Language Batch Files and Language Pack Codes, as described in the FooocusPlus Wiki article [Language Packs for Prompt Translation](https://github.com/DavidDragonsage/FooocusPlus/wiki/Language-Packs-for-Prompt-Translation).


