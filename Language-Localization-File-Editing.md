<img width="1085" height="947" alt="Language Full Spanish UI - cropped" src="https://github.com/user-attachments/assets/f8cab98b-eb35-4263-bd51-1ff687b5b5f5" />

The Spanish User Interface (UI), shown above, was the first supported language localization file to be completed. Without a localization file, most of the UI - apart from the Prompt Translator, Wildcards and Status Updates - would remain in English. The language localization file is therefore an essential component in supporting alternate language use.

Unlike the Prompt Translator, a localization file reaches a much higher standard of translation, with the ideal that each word and phrase should exactly convey the meaning of each FooocusPlus function and description. This relies on the language skills and dedication of volunteer translators.

For any given language, the degree of effort required is variable. These were examples at the time this article was first written:

1. The French and Simplified Chinese localization files already exist in FooocusPlus but need updating for changes and expansions to the UI
2. There are several localization files available for original Fooocus that were never used but could be expanded for FooocusPlus - German for example.
3. And for Hindi and many other languages that are supported by Argos Translate, there are no localization files at all

Regardless of which category a language falls into, the FooocusPlus developers will ensure that an up-to-date localization template is available for a language volunteer to work with.

<img width="1466" height="445" alt="Language Localization File" src="https://github.com/user-attachments/assets/35d19b43-7605-43ec-b476-1d30dc8f628c" />

The image above depicts a portion of en_master.json, the basic startup file for languages that currently do not have any localization files. The column on the left represents the keywords as they actually exist in the UI. The second column represents the translation. Note that all languages, including English, are actually translated from the keywords to the translation. And even in English, there are a few differences between the two.

For example, the "Use via API" row (line 624 above) is translated to "", i.e. to nothing. This is a way to suppress messages that are built-in to the UI but are not actually true. In this case FooocusPlus is intentionally not available via an API (connectivity to another program) so the UI should not advertise that this is the case.

When building or editing a localization file, always use the second column as the source for translation, _not_ the original keywords in the first column!

<img width="1139" height="314" alt="Language - the supported language" src="https://github.com/user-attachments/assets/1ad3729f-eb8e-410a-bfd7-28befa873928" />

<img width="1034" height="323" alt="Language - Failed Localization" src="https://github.com/user-attachments/assets/cc184e3a-6a43-42c8-a409-02bb57ce48bd" />

`[UI]初始化用户界面.`
`Expecting ',' delimiter: line 18 column 22 (char 1328)`
`model_type EPS`
`UNet ADM Dimension 2816`


<img width="600" height="400" alt="JSON Validator" src="https://github.com/user-attachments/assets/1478d815-cd82-40bb-8215-0bc753a10578" />

In this case the error was actually in the previous line: the portion of the line that was intended to be translated was completely missing. Note that both the console window and the JSON Validator will only identify one error at a time.

[json_validator.zip](https://github.com/user-attachments/files/22240678/json_validator.zip)
